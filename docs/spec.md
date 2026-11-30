# Zwinger: product spec

Nov 22, 2026 · @Robin

Zwinger is a macOS app that creates and supervises Docker sbx sandboxes running Claude Code and other coding agents such as opencode and pi, keeping their remote access servers alive, replacing the sbx-rc.sh script and LaunchAgent with a Rust daemon, a GPUI control app and a CLI.

## Goals and scope

One tool to run several always-on, sandboxed Claude Code projects on a Mac and see at a glance that each is running, reachable from the phone, and up to date. Single user, single Mac; local sbx sandboxes only.

**Goals**

1. Create a project sandbox end to end (sandbox, agent login, trust, remote access server) without typing sbx commands. Choose the sbx kit it runs, and change it later.
2. Keep every registered sandbox's remote access server alive and its base branch fast-forwarded, as `sbx-rc.sh` does today (see Current setup).
3. Show the four status facts per sandbox: running, connected, git up to date, CPU and memory.
4. Manage sbx network policies, global and per sandbox.
5. Offer every action in both the GUI and the CLI, backed by the same daemon.

**Out of scope (v1)**

- Cloud sandboxes (`sbx --cloud`).
- Viewing or driving Claude sessions themselves; that stays in the Claude app and claude.ai/code.
- Agents without a driver. v1 drivers: Claude Code, opencode, pi.
- Other platforms than macOS, and multiple users per Mac.
- Distribution beyond a signed build for personal use (no App Store, no auto-update).

## Current setup (what this replaces)

Today a shell script and a LaunchAgent do the supervision job. The app must keep this behaviour; migrating from it to the app is done by hand.

- **Sandboxes:** one Docker sbx sandbox (a microVM) per project, created with `sbx run -d --clone --cpus 4 --memory 8g --name <name> claude <repo>`. Clone mode gives the sandbox a private copy of the repo at the same path; the host checkout is mounted read-only at `/run/sandbox/source`. Work leaves the sandbox only as pushed branches.
- **One-time setup per sandbox:** `sbx exec -it <name> claude`, then `/login` and accepting the folder-trust question. Optional: an SSH signing key with git config for signed commits, `sbx secret set github` for pushing, and a Claude Code SessionStart hook running `git submodule update --init --recursive`.
- **Remote Control server:** inside each sandbox a tmux session named `rc` runs `claude remote-control --name <name> --spawn worktree --permission-mode <mode> --no-create-session-in-dir`. It serves the Claude app and claude.ai/code over an outbound connection, and each session started from the phone gets its own git worktree. On first start it asks "Enable Remote Control? (y/n)", answered by sending `y` to the tmux session; "Connected" on its screen means it is up.
- **Health check:** `sbx-rc.sh`, run by the LaunchAgent `com.robin.sbx-rc` at login and every 5 minutes. For each name in `SBX_RC_SANDBOXES` it starts the sandbox if stopped (`sbx exec` does this), starts the `rc` session if missing, answers the prompt and waits for "Connected". In worktree mode it then fast-forwards the main checkout to its upstream: skipped when dirty, logged when diverged, submodules updated when HEAD moved. Settings are environment variables in the plist (`SBX_RC_PERMISSION_MODE`, `SBX_RC_SPAWN`, `SBX_RC_FF`); output goes to `~/Library/Logs/sbx-rc.log`.
- **Gaps the app closes:** no status beyond `sbx ls` and the log, no notifications, adding a project means editing the plist and reloading the agent, no policy management, Claude Code only.

## Architecture

&#91;embedded content: Architecture · clients, daemon, sbx, sandboxes\]

The GUI and CLI never call `sbx` themselves; they send requests to the daemon, which owns the registry, supervises the sandboxes and pushes status changes. The Remote Control servers connect outbound to Anthropic, so nothing listens on the network.

**Crate layout** (one Cargo workspace):

| Crate | Kind | Contents |
| --- | --- | --- |
| `core` | lib | Domain types, status model, registry and settings storage |
| `sbx` | lib | Adapter trait, real implementation over the sbx CLI, fake for tests |
| `api` | lib | API types (serde), JSON-RPC client used by GUI and CLI |
| `daemon` | bin | IPC server, supervisor, status collectors, event log |
| `cli` | bin | clap commands mapping 1:1 to API methods |
| `app` | bin | gpui-kit control app |
| `bundle/` | files | Info.plist, LaunchAgent plist, build, sign and notarize scripts |
| `agents` | lib | Agent driver trait and drivers (Claude Code, opencode, pi), screen parsers with fixtures |

## Functional requirements

IDs are referenced by the feature breakdown at the end.

**Sandbox lifecycle**

- **FR-1 Create.** From a repo path: name, CPU and memory limits, clone mode on by default, spawn mode (worktree / same-dir / session), permission mode. Runs `sbx run -d --clone …`.
- **FR-2 First-run setup.** Opens an interactive terminal for `/login` and folder trust; detects completion by checking that Claude is logged in (Claude Code: claude auth status returns JSON with loggedIn). Optional steps: commit signing key, GitHub secret, submodule hook.
- **FR-3 Register / unregister.** A sandbox is supervised only when registered. Unregistering stops supervision but keeps the sandbox.
- **FR-4 Start, stop, remove.** Remove warns about unpushed commits in the clone before `sbx rm`.
- **FR-5 Attach and shell.** Opens an embedded terminal on `sbx exec -it <sb> tmux attach -t rc` or a shell.
- **FR-6 Import existing.** Lists sandboxes from `sbx ls` that aren't registered and adopts them.

**Sandbox profile**

- **FR-29 Profile per sandbox.** Everything set up inside a sandbox beyond sbx's own settings is stored in the daemon's database and applied on create and on every recreate: git identity and signing config, Claude settings (`worktree.baseRef`, SessionStart hooks such as the submodule init), agent-specific setup from the driver. The Claude login needs no step: it survives a recreate. Signing keys don't survive, so a recreate generates a new one and reminds the user to register it on GitHub and remove the old one.

**Supervision (replaces sbx-rc.sh)**

- **FR-7 Keep servers alive.** Every interval: start the sandbox if stopped, start the `rc` tmux session if missing, answer the one-time Remote Control prompt, wait for "Connected".
- **FR-8 Restart server.** On demand, and automatically after a settings change that needs it.
- **FR-9 Fast-forward.** In worktree mode, fast-forward the main checkout to its upstream; skip when dirty or diverged; update submodules when HEAD moved. Fast-forwarding only matters when the worktree base is head; with fresh (Claude Code's default, branching from origin's default branch) the supervisor only fetches, so new worktrees start from current upstream.
- **FR-10 Wake handling.** After the Mac wakes, run a check immediately instead of waiting for the interval.

**Status**

- **FR-11 Status per sandbox.** The fields in the Status model, refreshed on their own intervals and pushed to clients.
- **FR-12 Event log.** Every supervisor action and state change, with timestamps, per sandbox.
- **FR-13 Notifications.** macOS notifications for: server down after retries, branch diverged, login expired, sandbox failed to start.

**Policies**

- **FR-14 View rules.** `sbx policy ls`, global and per sandbox, showing scope, allow/deny and source (local, kit, org).
- **FR-15 Edit rules.** Allow, deny and remove network rules, global or per sandbox.
- **FR-16 Default preset.** Show and set `allow-all` / `balanced` / `deny-all`.
- **FR-17 Traffic log.** `sbx policy log`, filterable by sandbox, with "allow this host" from a blocked entry.
- **FR-18 Check.** `sbx policy check network` for a host before adding a rule.

**Settings**

- **FR-19 Per-sandbox settings.** Spawn mode, permission mode, worktree base (fresh or head, written to the sandbox's worktree.baseRef Claude setting), fast-forward on/off, notification toggles.
- **FR-20 Global settings.** Check interval, sbx path, launch at login, log retention.

**Agents**

- **FR-21 Agent drivers.** Each sandbox runs one agent, handled by a driver. A driver defines the sbx agent name or kit, the command started in the `rc` tmux session, first-run prompts and how to answer them, login detection, how to read connection state, and its capabilities (remote access, worktree per session, permission modes).
- **FR-22 v1 drivers.** Claude Code: Remote Control, full support. opencode: an sbx built-in agent; remote access through its own server mode, mechanism to confirm. pi: runs from the kit docker.io/sbx/pi-kit; remote access to confirm.
- **FR-23 Capability-aware clients.** GUI and CLI hide actions a driver doesn't support; status fields it can't report show "n/a".
- **FR-24 Per-agent setup.** The login step of FR-2 is delegated to the driver (Claude `/login`, provider keys via `sbx secret` for the others).

**Kits**

sbx builds each sandbox from a kit: an agent kit (the image and setup for one agent, e.g. `docker.io/sbx/claude`) plus optional mixins added with `--kit`. Kits can be built-in names, OCI references, local directories, ZIP files or git repositories, and take arguments with `--kit-arg`. sbx records the resolved digest per sandbox.

- **FR-25 Choose a kit at creation.** Agent kit (default from the agent driver), mixins, kit arguments, optional template image; pin by tag or by digest.
- **FR-26 Show the kit per sandbox.** Agent kit reference and digest, mixins and their arguments.
- **FR-27 Kit updates.** Detect when a kit tag points to a newer digest than the sandbox runs; offer to recreate the sandbox on the new kit or to stay pinned. Recreate = sbx rm, then sbx run with the same settings. Nothing inside the sandbox survives, so the daemon first checks every branch and worktree for unpushed commits, uncommitted changes and stashes, and refuses unless they are pushed (it offers "push all") or the user forces it. Afterwards it re-applies the sandbox profile (FR-29).
- **FR-28 Kit library and defaults.** List the kits in use and local kits; set the default kit per agent (sbx's `kit.shortcuts.<agent>` setting); add, edit and remove saved mixin sets to reuse across sandboxes.

## Status model

Each sandbox has one status record held by the daemon; clients subscribe to changes. Intervals are starting values, configurable later.

| Field | Values | Source | Refresh |
| --- | --- | --- | --- |
| Running | running, stopped, missing, error | `sbx ls` (JSON output) | 10 s, one call for all sandboxes |
| Connected | connected, starting, waiting for prompt, login required, down | `sbx exec <sb> tmux capture-pane -pt rc`, parsed | 30 s, and right after any server action |
| Git up to date | up to date, behind n, diverged, dirty, no upstream, unknown | `git fetch` + `git rev-list --left-right --count HEAD...@{u}` via `sbx exec` | 5 min, and after each fast-forward |
| CPU | % of allocated CPUs | host process info of the sandbox's VM process (CPU time delta via libproc) | 5 s while a client is visible, else 60 s |
| Memory | used / limit (GiB) | VM metrics socket, /v1/stats/memory (guest used = total − available; host footprint) | same as CPU |
| Last check | timestamp + result | supervisor | each supervisor run |

**Overall state** shown as one badge: green when running, connected and up to date or behind; amber when starting, behind with fast-forward off, or dirty; red when stopped, down, login required, or diverged.

Parsing `capture-pane` is the fragile part: the parser lives in one module with fixture tests built from captured screens ("Connected", the y/n prompt, login errors).

**Connected** is reported by the sandbox's agent driver (FR-21). Each driver ships its own parser and fixtures; an agent without remote access reports "n/a" instead of "down".

## Daemon API and CLI

The daemon is the only component that calls `sbx`. GUI and CLI are clients of one API, so every GUI action has a CLI command by construction.

**Transport:** JSON-RPC 2.0 over a Unix domain socket in `~/Library/Application Support/Zwinger/daemon.sock`, mode 0600. Requests for actions, plus a `subscribe` stream of status and event notifications. The API is versioned; clients refuse a daemon with a different major version.

| Method | CLI command | Purpose |
| --- | --- | --- |
| `sandbox.list` | `ls` | All registered sandboxes with status |
| `sandbox.get` | `status <sb>` | One sandbox, full status and recent events |
| `sandbox.create` | `create <path> [--name --cpus --memory --spawn --permission-mode --kit --mixin --kit-arg]` | FR-1 |
| `sandbox.setup` | `setup <sb>` | FR-2; the CLI runs the interactive step in the current terminal |
| `sandbox.register` / `unregister` | `register <sb>` / `unregister <sb>` | FR-3, FR-6 |
| `sandbox.start` / `stop` / `remove` | `start` / `stop` / `rm <sb>` | FR-4 |
| `sandbox.attach_command` | `attach <sb>` / `shell <sb>` | FR-5; returns the command, the client runs it |
| `server.restart` | `restart <sb>` | FR-8 |
| `git.sync` | `sync <sb>` | FR-9 on demand |
| `supervisor.run` | `check [<sb>]` | Run a check now |
| `settings.get` / `set` | `config get` / `config set` | FR-19, FR-20 |
| `policy.list` / `allow` / `deny` / `remove` | `policy ls` / `allow` / `deny` / `rm` | FR-14, FR-15 |
| `policy.default` | `policy default [preset]` | FR-16 |
| `policy.log` | `policy log [--sandbox] [--follow]` | FR-17 |
| `policy.check` | `policy check <host>` | FR-18 |
| `events.subscribe` | `watch` / `logs [-f]` | FR-11, FR-12 |
| `daemon.info` | `daemon status` | Version, uptime, sbx version, registration state |
| `kit.list / kit.inspect` | `kit ls / kit show <sb>` | FR-26, FR-28 |
| `kit.outdated` | `kit outdated` | FR-27: sandboxes whose kit has a newer digest |
| `sandbox.recreate` | `recreate <sb> [--kit --mixin]` | FR-27: same settings, new or updated kit |
| `kit.defaults` | `kit default <agent> [<ref>]` | FR-28 |
| — (client only) | `completions <bash\|zsh\|fish>` | Shell completion script; dynamic values via the daemon |
| `profile.get / profile.set` | `profile show <sb> / profile edit <sb>` | FR-29: view and change the sandbox profile re-applied on recreate |

Every CLI command takes `--json`. Exit codes: 0 ok, 1 action failed, 2 usage error, 3 daemon not running.

**Shell completions:** `completions <bash|zsh|fish>` prints a completion script generated from the clap command definitions (`clap_complete`), so it never drifts from the commands. Arguments that name things complete dynamically: sandbox names, agents, kits and policy rule IDs are fetched from the daemon at completion time, with a 1-second timeout and static completion as the fallback when the daemon isn't running. The GUI's "install CLI" step also offers to install the zsh completion into `~/.zfunc` (or the directory the user picks).

## Non-functional requirements

- **Platform:** macOS 27 on Apple silicon only (sbx doesn't support Intel Macs). No support for older macOS versions.
- **Language:** Rust, one Cargo workspace, stable toolchain.
- **GUI:** GPUI via [gpui-kit](https://docs.rs/gpui-kit/), which pins a matching GPUI release and re-exports gpui-base and gpui-component, so the app depends on one crate. The app has a main window plus a menu bar status item (gpui-tray), and an embedded terminal view (gpui-terminal) for setup and attach.
- **Background task:** the daemon is a LaunchAgent inside the app bundle (`Contents/Library/LaunchAgents/`), registered with `SMAppService.agent(plistName:)` through [smappservice-rs](https://docs.rs/smappservice-rs). It shows under System Settings → Login Items → Allow in the Background; the app handles the "requires approval" state and links to that pane. It must re-register after an app update.
- **No root:** everything runs as the user; no LaunchDaemon, no privileged helper.
- **Bundle:** one signed, notarized `.app` containing the GUI, the daemon binary and the CLI binary; the GUI offers to symlink the CLI into `~/.local/bin`.
- **Security:** socket readable only by the user; the daemon never stores secrets (sbx keeps them); commands are built from arguments, never shell strings with user input.
- **Performance:** daemon idle below 30 MB RAM and \~0% CPU; `sbx exec` calls throttled and run with a concurrency limit; status polling slows down when no client is connected.
- **Resilience:** the daemon survives sbx errors, sandbox removal outside the app and `sandboxd` restarts; every external call has a timeout.
- **sbx compatibility:** all sbx calls go through one adapter module; the daemon records the sbx version and warns when it's outside the tested range. Prefer JSON output wherever sbx offers it.
- **Persistence:** one SQLite database in Application Support for registry, settings and events (events capped by age and count).
- **Testing:** the sbx adapter behind a trait with a fake implementation, so supervisor logic is tested without sandboxes.

## Decisions and open questions

| Question | Decision |
| --- | --- |
| CPU and memory source | Not in sbx JSON; sandboxd has no stats endpoint. Each running sandbox is one `docker-docklet` host process. Map process to sandbox by its open files: it holds `…/com.docker.volume.driver.v1.block/images/<name>-workspace.img` open (libproc fd vnode paths, done once per process start). Then sample CPU time and resident memory with libproc; no `sbx exec`. Fallback: in-guest sampler reading `/proc` |
| JSON output | `ls`, `inspect`, `policy ls` and `policy log` support `--json`; the adapter uses JSON only |
| Login after restart | Survives `sbx stop` and restart, and even sbx rm and recreate (tested); first-run setup runs once per sandbox |
| Login detection | Claude Code: `claude auth status` in the sandbox returns JSON with `loggedIn` |
| Worktree base | Claude Code's `worktree.baseRef` setting: `fresh` (default, branches from origin's default branch) or `head` (local HEAD); exposed as a per-sandbox setting |
| Window model | Main window plus a menu bar status item |
| Terminal for setup and attach | Embedded terminal view |
| Storage | SQLite |
| Migration from the current setup | Done by hand; no migration feature |
| pi kit | `docker.io/sbx/pi-kit` |
| Agents per sandbox | One |
| Changing the kit | Only by recreating the sandbox (tested). A recreate loses everything inside it: the clone with unpushed commits, uncommitted files and the home directory. The Claude login survives |
| Kit info | In `sbx inspect --json` |
| Status item library | [gpui-tray](https://github.com/Tryanks/gpui_tray) (works with upstream GPUI); verify it builds against the GPUI version gpui-kit pins in F9 |
| Terminal component | [gpui-terminal](https://docs.rs/gpui-terminal) (alacritty\_terminal underneath); verify it builds against the GPUI version gpui-kit pins in F9 |
| Usage figures | Load test confirmed: a busy loop in the sandbox drove its docklet process to 100% CPU while the others stayed near 0%. Process CPU is per core (100% = one core), so show it as cores used and as a share of the allocated CPUs (one busy core of 4 = 25%). Memory comes from the VM's metrics socket (GET /v1/stats/memory on \~/.sbx/vm-run-\<uid>/v-\<n>/metrics.sock): guest used = total\_kb − available\_kb, shown against the limit, plus host\_total\_bytes as what the sandbox costs the Mac. The response's process\_diagnostics.vmm\_pid ties the socket to the docklet process; its per-process list (comm, rss\_kb, cpu\_percent) feeds a top-processes view in the sandbox detail. Fallback when the socket is missing or changes shape: the process's resident size. |
| App name | Zwinger (German: a kennel, and the guarded outer ward between a castle's walls). CLI `zwinger`, daemon `zwingerd`. No clash found in agent tools; confirm with cargo search, brew search and GitHub before publishing |

**Still open**

- [ ] **opencode remote access (deferred until F14):** which server mode does it offer, and how is it reached from the phone without opening ports?

## Feature breakdown

Sixteen features, each sized for one plan-feature epic. Rule: from F9 on, a feature ships its daemon method, CLI command and GUI view together, so the CLI never lags the GUI. After F8 and F4 the daemon and CLI can replace `sbx-rc.sh` before any GUI exists.

| # | Feature | Covers | Depends on | Size |
| --- | --- | --- | --- | --- |
| F0 | Project setup: git repo and branch rules, Cargo workspace with empty crates, pinned toolchain (rust-toolchain.toml), rustfmt and clippy config with warnings as errors, cargo-deny for licences and advisories, GitHub Actions on a macOS arm64 runner (fmt, clippy, test, build), README, licence, agent instructions (CLAUDE.md / AGENTS.md) | NFR language, testing | — | S |
| F1 | Workspace and core types: crates, domain types, registry and settings storage, sbx adapter trait with a fake | NFR testing, persistence | F0 | M |
| F2 | sbx adapter: `ls`, `exec`, `run`, `stop`, `rm`, `policy` wrappers, JSON parsing, timeouts, version check | NFR sbx compatibility | F1 | M |
| F3 | Daemon and IPC: JSON-RPC over the socket, subscriptions, `daemon.info`, client library | Daemon API | F1 | M |
| F4 | Background registration and bundle: LaunchAgent in the app, SMAppService, approval state, signing, CLI symlink | NFR background task, bundle | F3 | M |
| F5 | Supervisor: keep servers alive, answer the prompt, restart, wake handling | FR-7, FR-8, FR-10 | F2, F3 | L |
| F6 | Status collection: running, connected, git, CPU and memory (VM process mapping, libproc, metrics socket), screen parser with fixtures | FR-11 | F2, F3 | L |
| F7 | Git sync: fast-forward, submodules, on-demand sync | FR-9 | F6 | S |
| F8 | CLI core: `ls`, `status`, `check`, `restart`, `start`, `stop`, `watch`, `--json`, shell completions | CLI | F3, F5, F6 | M |
| F9 | GUI shell and sandbox list: gpui-kit app, menu bar status item, daemon connection, list with badges, detail view, basic actions, attach in an embedded terminal | FR-4, FR-5, FR-11 | F3, F6 | L |
| F10 | Create and setup wizard: create, first-run login and trust, register, import existing, optional signing and submodule steps, sandbox profile stored and applied | FR-1, FR-2, FR-3, FR-6, FR-29 | F5, F9 | L |
| F11 | Policies: rules list and edit, default preset, traffic log, check | FR-14 to FR-18 | F2, F9 | M |
| F12 | Events, logs and notifications | FR-12, FR-13 | F5, F6, F9 | M |
| F13 | Settings: per-sandbox and global | FR-19, FR-20 | F3, F9 | S |
| F14 | Agent drivers: driver trait and capabilities, opencode driver, pi via docker.io/sbx/pi-kit, capability-aware GUI and CLI | FR-21 to FR-24 | F5, F6, F9, F10 | L |
| F15 | Kit management: kit choice at creation, kit view, update detection and recreate, kit defaults and saved mixin sets | FR-25 to FR-28 | F2, F10 | M |

**Suggested order:** F0 → F1 → F2 + F3 → F5 + F6 → F8 → F4 (daemon and CLI replace the script) → F9 → F7, F10, F11, F12, F13 → F14, F15. F5 and F6 already call the agent only through the driver trait, with Claude Code as the single driver; F14 adds opencode and pi.

---
type: Capability
title: "Setup, guided tasks and configuration"
description: "A person installs and sets up RelayLM, starts and stops it, measures its speed, and connects coding agents and cloud providers from the app, with progress and clear errors."
tags: [feature-spec]
x-fs-id: FS-004
x-fs-status: approved
x-fs-repo: relaylm-ui
x-fs-requirement: "DA-3, DA-5, ADR-003"
x-fs-parent: "FS-001"
x-fs-depends-on: ["FS-003", "FS-006", "relaylm-design@v0.1.0", "relaylm@v0.8.0"]
x-fs-deprecates: []
x-fs-created: "2026-12-31"
---

# FS-004 Setup, guided tasks and configuration

Original prompt: [FS-001 prompt](prompts/FS-001.md).

## 1. Context

These are the "workflows" of the first release: each one runs a RelayLM command and shows what it does. The first is setup, which has to work for someone who has never used a terminal.

- Tasks: `relaylm-design:products/desktop-app/requirements.md`
- Commands and error codes: `relaylm-design:contracts/cli.md`
- Installing RelayLM on first run: `relaylm-design:adr/ADR-003-installation.md`

## 2. Scope

### In scope

- Installing RelayLM, and first-run setup
- Start, stop, speed measurement, coding agents, and cloud providers
- Stopping RelayLM on Quit
- The Start and Stop items in the tray menu

### Out of scope

- Installing a container runtime. The app says which one is missing and how to get it.
- Running commands and reading events: FS-003
- Putting `uv` in the installer: FS-006
- The commands themselves, including which providers exist: spec in `relaylm`

## 3. Requirements

- **FS-004.3.1** When no fitting RelayLM is found, the app says what it will install (RelayLM and its exact version, the Python it needs, and where they come from), and installs nothing until the person agrees. When an older RelayLM is present, it also says that terminals will use the new one. When the app needs an update, it says that and installs no RelayLM.
- **FS-004.3.2** The app installs RelayLM with the `uv` inside the app, and only the exact version that this app release names. Installing counts as a command that changes something, with the progress, Busy state, and Cancel that FS-003 gives to one.
- **FS-004.3.3** The first-run screen offers the setup that RelayLM recommends for this computer. Under "Advanced" the person can name a model and choose the backend `vllm` or `llamacpp` instead. The screen also shows the first-run line from `src/brand.json`. The app refuses a model name that starts with `-` or has characters other than letters, digits, `.`, `_`, `-`, `/`, and `:`.
- **FS-004.3.4** Setup shows each step with its message, shows the amount done when the event has one, and ends by naming the models that the next status reports as running.
- **FS-004.3.5** When setup ends with `runtime_missing` or `runtime_stopped`, the app shows the message and the hint, links to RelayLM's own instructions, and offers Try again. It never installs or starts a container runtime.
- **FS-004.3.6** The dashboard and the tray menu offer Start when RelayLM is configured and a part is not running, and Stop when any part is not stopped. Neither is offered while the app runs a command. When RelayLM is not installed or needs an update the dashboard offers Install instead, when the app needs an update it offers that update, and when RelayLM is not configured, Set up. Start runs setup again, and Stop stops the router and every server.
- **FS-004.3.7** Quit stops RelayLM before the app ends. It ends at once only when RelayLM is not installed or the last status says that every part is stopped. When the RelayLM present does not fit, Quit says that the app cannot stop that version, and ends after the person confirms. When stopping fails or takes longer than 60 seconds, the app says so and offers Try again and Quit anyway.
- **FS-004.3.8** When a task runs, Quit asks first, and after Yes it cancels the task, stops RelayLM, and ends the app. When the computer shuts down or the person signs out, the app ends without waiting for RelayLM to stop.
- **FS-004.3.9** "Measure speed" shows the model, the time to the first token in seconds, and the tokens per second.
- **FS-004.3.10** "Connect coding agents" first shows each file that would change and what would change in it, and changes nothing until the person agrees. "Disconnect" puts the files back. Claude Code is changed only when the person ticks it.
- **FS-004.3.11** The person can add Anthropic or OpenAI as a cloud provider with a key, and remove one after confirming. The key goes to `relaylm` only through standard input. The app clears the field after sending, and never logs, stores, or shows the key.
- **FS-004.3.12** Every task ends as completed, failed, or cancelled, and a failed one shows the error's message, its hint, and Try again. The error `busy` says that another RelayLM command is running.
- **FS-004.3.13** When the RelayLM in use is older than the version this app release names, the dashboard offers to install the named version, and does so only after the person agrees.
- **FS-004.3.14** Settings says that Quit stops RelayLM, which also cuts off a coding agent that uses it, and that closing the window does not when there is a tray.
- **FS-004.3.15** An app update that the person accepted waits until no task runs, and its restart does not stop RelayLM.

## 4. Design

**Install.** `src-tauri/src/install.rs` holds the RelayLM version as one constant and runs the bundled `uv tool install` with that exact version. This puts `relaylm` where `uv` puts tools, so terminals find it too, and where FS-003 looks first. It reports its steps in the same form as RelayLM's events, so the interface has one progress view.

**Tasks.** `src-tauri/src/tasks.rs` has one named command per task, with checked arguments. The window never sends a command line.

| Task | `relaylm` arguments |
| --- | --- |
| Set up, Start | `setup --yes --json`, with `--models` and `--backend` when chosen |
| Stop, Quit | `stop --all --json` |
| Measure speed | `bench --json` |
| Connect, preview | `autoconfig --dry-run --json`, with `--claude-code` when ticked |
| Connect | `autoconfig --yes --json`, with `--claude-code` when ticked |
| Disconnect | `autoconfig revert --json` |
| Add a provider | `providers add <name> --key-stdin --json` |
| Remove a provider | `providers remove <name> --json` |

**Interface.** `src/views/Setup.tsx`, `src/views/Tasks.tsx`, `src/views/Providers.tsx`, `src/views/Agents.tsx`, and `src/components/TaskProgress.tsx`, with buttons in `src/views/Dashboard.tsx` and routes in `src/App.tsx`. The first-run screen shows the first-run line from `src/brand.json`, which is "An Agentic AI Tools project" in official builds.

**Quit.** `src-tauri/src/quit.rs` is used by the tray's Quit, by closing the window without a tray, and by nothing else. An update restart does not go through it, and `src-tauri/src/update.rs` asks FS-003's runner whether a task runs. `src-tauri/src/tray.rs` gains Start and Stop.

`autoconfig` takes `--claude-code` with and without `--dry-run` today, so the preview shows exactly what Connect will do.

## 5. Security and reliability

- Builds the controls for T-2 and I-1 in `relaylm-design:products/desktop-app/threat-model.md`.
- An exact RelayLM version does not fix the versions of the packages it needs. A malicious release of one of those remains possible, as T-2 accepts.
- Every task can be cancelled and run again, as the contract promises. Installing has no total time limit, because downloads can be slow. FS-003's notice covers a stalled one.
- Coding agents' files are changed only by RelayLM, which also puts them back.
- Rollback: a bad RelayLM version is replaced by a fixed, higher one and an app release that names it, which FS-004.3.13 then offers. Disconnect undoes the change to coding agents.

## 6. Acceptance criteria

- **FS-004.6.1** Verifies FS-004.3.1. Without RelayLM, the screen names the version, Python, and the sources, and `uv` has not been started. It starts only after Install is pressed. With an older one present, the sentence about terminals is shown. With a `schema_version` that is too high, no Install is offered.
- **FS-004.6.2** Verifies FS-004.3.2. `installs_only_the_pinned_version`: the fake `uv` at the app's own path receives exactly the named version, and a different `uv` on the `PATH` is not started. While it runs, the state is Busy, and Cancel ends it.
- **FS-004.6.3** Verifies FS-004.3.3. The first-run line changes when `src/brand.json` does. The recommended choice sends neither `--models` nor `--backend`. A chosen model and backend are sent as given, and `--help`, `a b`, and `a;b` are refused before anything starts.
- **FS-004.6.4** Verifies FS-004.3.4. A fake setup with a download event shows the message and "512 of 2500 MB", and then the model's name from the status that follows.
- **FS-004.6.5** Verifies FS-004.3.5. For both error codes, the message, the hint, the link, and Try again are shown, and Try again runs setup once more.
- **FS-004.6.6** Verifies FS-004.3.6. A table test covers not installed, not configured, all running, all stopped, some running, unhealthy, starting, a running command, and both kinds of needed update. The dashboard and the tray menu offer exactly the actions that FS-004.3.6 gives, and each action sends the arguments in section 4.
- **FS-004.6.7** Verifies FS-004.3.7. Quit while Running runs `stop --all` and then ends the app. Quit does the same when a part is starting or unhealthy and when the last status failed. Quit while every part is stopped, or without RelayLM, ends the app without running anything. With a RelayLM that does not fit, it shows the message first. A failed stop, and one still running after 60 simulated seconds, show both choices, and Quit anyway ends the app.
- **FS-004.6.8** Verifies FS-004.3.8. Quit during setup asks. No leaves setup running, and Yes ends it, runs `stop --all`, and ends the app. A session-end event ends the app without starting `stop`.
- **FS-004.6.9** Verifies FS-004.3.9. A fake result with 0.21 and 41.5 is shown with the model's name, seconds, and tokens per second.
- **FS-004.6.10** Verifies FS-004.3.10. The preview lists agent, file, and change, and the fake program has received only the dry run. Connect without the tick does not send `--claude-code`, and Disconnect sends `autoconfig revert`.
- **FS-004.6.11** Verifies FS-004.3.11. `provider_key_not_in_arguments_or_logs`: after a key is added, the fake program received it on standard input, and it is not in the arguments, the log, the app's files, or the window's text. Remove does nothing until it is confirmed.
- **FS-004.6.12** Verifies FS-004.3.12. For every task, a result, an error, and a cancel each leave a final state and no running indicator, and `busy` shows its own text.
- **FS-004.6.14** Verifies FS-004.3.13. With an older fitting RelayLM the offer names the new version, and `uv` starts only after the person agrees. With the named or a newer version there is no offer.
- **FS-004.6.15** Verifies FS-004.3.14. Settings contains the three statements.
- **FS-004.6.16** Verifies FS-004.3.15. An update accepted while a fake task runs starts after the task ends, and the fake program receives no `stop`.
- **FS-004.6.13** Verifies FS-004.3.2, FS-004.3.4, FS-004.3.6. A manual check with the real RelayLM release this spec depends on, on Windows and on Linux: install, set up, stop, and start.

## 7. Decomposition and dependencies

Needs FS-003 to run commands and FS-006 for the bundled `uv`.

Building and every automated test use fake programs, so the work can start before the RelayLM release exists. FS-004.6.13 and any public release need it.

## 8. Open questions

None.

## 9. Deprecations

None.

## 10. Changelog

- 2026-12-31: created.
- 2027-01-01: approved.

---
type: Capability
title: "RelayLM connection and status"
description: "The app finds RelayLM, runs its commands safely, and shows its current state on the dashboard and in the tray."
tags: [feature-spec]
x-fs-id: FS-003
x-fs-status: approved
x-fs-repo: relaylm-ui
x-fs-requirement: "DA-1, DA-2, ADR-002"
x-fs-parent: "FS-001"
x-fs-depends-on: ["FS-002", "relaylm-design@v0.1.0"]
x-fs-deprecates: []
x-fs-created: "2026-12-31"
---

# FS-003 RelayLM connection and status

Original prompt: [FS-001 prompt](prompts/FS-001.md).

## 1. Context

The app learns everything about RelayLM from the `relaylm` command's JSON output. This spec builds the one place that runs the command, and the status that the tray and the dashboard show. Setup, tasks, and chat use it.

- Commands, rules, and schemas: `relaylm-design:contracts/cli.md`, `relaylm-design:contracts/cli/status.schema.json`, `relaylm-design:contracts/cli/event.schema.json`
- When to ask for status: `relaylm-design:adr/ADR-002-cli-json-contract.md`

## 2. Scope

### In scope

- Finding a RelayLM that fits the contract
- Running commands, reading their events, and cancelling them
- Working out the state, and the dashboard view
- The check of this app against the contract

### Out of scope

- Installing RelayLM, and the buttons that start tasks: FS-004
- The router key and chat: FS-005
- The commands' JSON output itself: spec in `relaylm`

## 3. Requirements

- **FS-003.3.1** The app looks for `relaylm` first in the folder where `uv` puts tools and then on the `PATH`, and uses the first one whose status output has a `schema_version` the app knows. Without one, it reports "not installed" when it found no program, "the app needs an update" when it found one with a higher `schema_version`, and "RelayLM needs an update" when it found only others that do not fit.
- **FS-003.3.2** The app starts `relaylm` directly with a list of arguments, without a shell and without showing a terminal window.
- **FS-003.3.3** The app asks for status when it starts, when a command that changes something ends, and when the router's health check changes. It ends a status command that has not answered after 10 seconds.
- **FS-003.3.4** While the last status has a router, the app calls the router's `GET /health/liveliness` every 5 seconds with a limit of 2 seconds and without a key, and only at a loopback address.
- **FS-003.3.5** The app shows the first state in the table in section 4 whose condition is true. Busy shows the name of the task that runs, such as "Setting up", and "Starting" when no task of the app runs.
- **FS-003.3.6** The dashboard shows the router's state and address, each model server with its model, backend, state, and context size, each cloud provider with whether it is on and has a key, each coding agent with whether it is connected, and the container runtime when one is needed.
- **FS-003.3.7** The app runs at most one command that changes something at a time, and refuses to start a second one.
- **FS-003.3.8** While a command runs, the app passes on each progress event as it arrives. It ends as completed after a `result`, as failed after an `error`, and as failed when the output ends without either or cannot be read.
- **FS-003.3.9** Cancelling a command ends its whole process tree within 5 seconds and marks it as cancelled. A command that completes, or an app that closes, never ends the servers that the command started.
- **FS-003.3.10** When a command has sent no event for 2 minutes, the app says so, shows how long it has waited, and keeps Cancel available.
- **FS-003.3.11** On `main` and on maintainers' branches, continuous integration checks the app's readers against the schemas and example outputs of the contracts release this spec depends on. For a fork it skips the check and says so.
- **FS-003.3.12** When a command fails, the app offers the last 20 lines of its standard error under "Details", and writes them to no log or file.

## 4. Design

**States.** The app takes the first row that is true.

| Order | State | Condition |
| --- | --- | --- |
| 1 | Busy | The app is running a command that changes something, or any part is `starting` |
| 2 | Trouble | Status failed or timed out, RelayLM or the app needs an update, any part is `unhealthy`, or some parts run while others are stopped |
| 3 | Running | There is at least one part, and all are `running` |
| 4 | Stopped | Anything else, including not installed and not configured |

A part is the router or a model server. When the health check fails while the last status said `running`, the app asks for status again and does not guess.

**Core.** `src-tauri/src/relaylm/mod.rs` finds and starts the program, `src-tauri/src/relaylm/contract.rs` has the types for status and events, `src-tauri/src/relaylm/runner.rs` runs one command at a time and cancels it, and `src-tauri/src/status.rs` works out the state and sends it to `src-tauri/src/tray.rs` and the window. Types ignore fields they do not know and refuse an unknown `schema_version`. While looking for a program, one that does not answer in time is the one the app uses, and the state is Trouble. One that ends with other output does not fit.

**Process tree.** On Windows, a job object that the app ends only on Cancel. It must not be set to end its processes when it closes, because the model servers that `setup` starts are in it. On macOS and Linux, a process group.

**Interface.** `src/views/Dashboard.tsx`, `src/state/status.ts`, and a route in `src/App.tsx`. When RelayLM is not set up, the dashboard says so. FS-004 adds the button.

**Tests.** `src-tauri/tests/fake_relaylm.rs` is a small program that prints outputs written for this repository, so anyone can run the tests without the private contract. `.github/workflows/contract.yml` checks out the contract with a read-only deploy key kept as the repository secret `RELAYLM_DESIGN_DEPLOY_KEY`, and runs `src-tauri/tests/contract.rs` against it. No contract file is copied into this repository.

## 5. Security and reliability

- Builds the control for D-1 in `relaylm-design:products/desktop-app/threat-model.md`. `docs/threat-model.md` gains the boundary between the core and the `relaylm` command.
- Someone who can write to the person's tool folder or `PATH` can already run programs as the person, so the app does not defend against a replaced `relaylm`.
- The health check is a local call that starts nothing. It is not retried faster after a failure.
- The contract check sees the deploy key only in `.github/workflows/contract.yml`, which does not run for forks.
- Rollback: reverting the pull request is enough. The app stores nothing.

## 6. Acceptance criteria

- **FS-003.6.1** Verifies FS-003.3.1. With a fitting program in both places, the one in the tool folder is used. With one that does not fit there and a fitting one on the `PATH`, the second is used. With none, the result is "not installed". A program that prints a usage error gives "RelayLM needs an update", and one with `schema_version` 2 gives "the app needs an update".
- **FS-003.6.2** Verifies FS-003.3.2. An argument that contains spaces, quotes, `&`, and `;` reaches the fake program unchanged, and on Windows the process is created without a console window.
- **FS-003.6.3** Verifies FS-003.3.3. `status_times_out`: a fake status command that never answers is ended after 10 seconds and the state is Trouble. Status runs once at start, once after a command ends, and once when the health check changes.
- **FS-003.6.4** Verifies FS-003.3.4. The fake router receives a health request without an `Authorization` header about every 5 seconds, a router that does not answer counts as down after 2 seconds, and an address that is not loopback receives no request.
- **FS-003.6.5** Verifies FS-003.3.5. A table test covers every row in section 4, two rows that are true together, a router without model servers, and model servers without a router. Busy has the task's name during a task and "Starting" without one.
- **FS-003.6.6** Verifies FS-003.3.6. With a running status, the dashboard shows every listed value, and with an unconfigured one it says that RelayLM is not set up.
- **FS-003.6.7** Verifies FS-003.3.7. Starting a second command that changes something while one runs is refused, and the fake program is started once.
- **FS-003.6.8** Verifies FS-003.3.8. Two progress events arrive separately and before the command ends. A `result`, an `error`, an unknown error code, an early end, and a line that is not JSON give completed, failed, failed, failed, and failed.
- **FS-003.6.9** Verifies FS-003.3.9. After Cancel, the fake program and the child it started are both gone within 5 seconds. After a normal end, and after the app closes, the child still runs.
- **FS-003.6.10** Verifies FS-003.3.10. With a simulated clock, the notice appears after 2 minutes without an event, its waiting time counts on, Cancel still works, and it disappears with the next event.
- **FS-003.6.11** Verifies FS-003.3.11. The workflow runs the contract test on `main` and maintainers' branches, and a test of its conditions shows that a fork skips it with a message. Changing a required field in a local copy of a schema makes the contract test fail.
- **FS-003.6.12** Verifies FS-003.3.12. After a failed command that wrote 30 lines to standard error, Details has the last 20, and no log or file has any.

## 7. Decomposition and dependencies

Needs FS-002 for the tray, the window, and the list of allowed commands.

## 8. Open questions

None.

## 9. Deprecations

None.

## 10. Changelog

- 2026-12-31: created.
- 2027-01-01: approved.

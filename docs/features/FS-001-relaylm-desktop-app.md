---
type: Capability
title: "RelayLM desktop app"
description: "A desktop app for Windows, macOS, and Linux that shows RelayLM's status in the tray and lets a person set it up, run its tasks, and chat with its models without a terminal."
tags: [feature-spec]
x-fs-id: FS-001
x-fs-status: approved
x-fs-repo: relaylm-ui
x-fs-requirement: "DA-1, DA-2, DA-3, DA-4, DA-5, DA-6, DA-7, DA-8"
x-fs-parent: ""
x-fs-depends-on: ["relaylm-design@v0.1.0"]
x-fs-deprecates: []
x-fs-created: "2026-12-30"
---

# FS-001 RelayLM desktop app

Original prompt: [FS-001 prompt](prompts/FS-001.md).

## 1. Context

RelayLM runs local models and a router, but only from a terminal. This keeps out people who do not use one, and gives nobody a quick way to see whether it is running. This app fills that gap. It is part of the Agentic AI Tools suite.

This repository holds the app. `relaylm` holds the command-line program that the app runs, and `relaylm-design` holds the design and the contract between them.

Design references:

- Requirements: `relaylm-design:products/desktop-app/requirements.md`
- Platform (Tauri 2, chosen over Electron, Flutter, and React Native): `relaylm-design:adr/ADR-001-tauri-desktop-app.md`
- Connection to RelayLM: `relaylm-design:adr/ADR-002-cli-json-contract.md` and `relaylm-design:contracts/cli.md`
- Installation: `relaylm-design:adr/ADR-003-installation.md`
- Brand protection: `relaylm-design:adr/ADR-004-brand-protection.md`
- Threats: `relaylm-design:products/desktop-app/threat-model.md`

## 2. Scope

### In scope

- A tray icon with status and a menu, and a dashboard window
- Guided setup, tasks, and configuration of RelayLM
- Chat with the models behind the RelayLM router
- Installers for Windows and Linux, and updates
- App icons, tray icons, and what the Microsoft Store listing needs from this repository

### Out of scope

- The JSON output of the `relaylm` command: spec in `relaylm`
- The RelayLM mark, the logo without GitHub's mark, the listing texts, and the final images: spec in `relaylm-design`
- Agents that use tools, multi-step workflows that a person defines, and starting Claude Code or OpenCode
- Team mode and `relaylm cloud`
- A macOS download, until there is an Apple Developer account

## 3. Requirements

None of its own. The requirements are in the child specs in section 7.

## 4. Design

A Tauri app with two parts. The Rust core in `src-tauri/` runs `relaylm`, holds the router key, and calls the router. The React and TypeScript interface in `src/` gets only results. Each child spec names the files it adds.

## 5. Security and reliability

The system threat model is `relaylm-design:products/desktop-app/threat-model.md`. Each child lists the rows whose controls it builds. FS-002 adds this repository's own `docs/threat-model.md`.

The app changes nothing in RelayLM's files itself, so removing the app or going back to an older version leaves RelayLM as it was.

## 6. Acceptance criteria

- **FS-001.6.1** Verifies FS-003.3.5, FS-004.3.4, FS-005.3.2. In one test with a fake `relaylm` and a fake router, a person who starts with RelayLM not set up completes setup, sees Running on the dashboard, sends a chat message, and sees the reply, using only the keyboard. The second of FS-004 and FS-005 to merge adds this test.
- **FS-001.6.2** Verifies FS-004.3.2, FS-006.3.2, FS-006.3.3. A manual check before the first release: on a clean Windows 11 computer without Python, the official installer runs, and the app installs RelayLM and answers a chat message.

## 7. Decomposition and dependencies

| Wave | Spec | Needs first |
| --- | --- | --- |
| 1 | FS-002 App shell and tray | |
| 2 | FS-003 RelayLM connection and status | FS-002 |
| 2 | FS-006 Installers and updates | FS-002 |
| 3 | FS-004 Setup, guided tasks and configuration | FS-003, FS-006 |
| 3 | FS-005 Model chat | FS-003 |
| 4 | FS-007 Microsoft Store listing and app icons | FS-004, FS-005, FS-006 |

Before the first public release, the owner also needs a code-signing account, the artwork, and a RelayLM release that implements the contract.

## 8. Open questions

None.

## 9. Deprecations

None.

## 10. Changelog

- 2026-12-30: created.
- 2027-01-01: approved.

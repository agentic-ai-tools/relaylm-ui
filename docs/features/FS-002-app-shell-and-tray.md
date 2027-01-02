---
type: Capability
title: "App shell and tray"
description: "The app opens from a tray icon into a branded window, runs on Windows, macOS, and Linux, and carries no official marks when built from the public code."
tags: [feature-spec]
x-fs-id: FS-002
x-fs-status: approved
x-fs-repo: relaylm-ui
x-fs-requirement: "DA-1, DA-6, DA-8, ADR-001, ADR-004"
x-fs-parent: "FS-001"
x-fs-depends-on: ["relaylm-design@v0.1.0"]
x-fs-deprecates: []
x-fs-created: "2026-12-31"
---

# FS-002 App shell and tray

Original prompt: [FS-001 prompt](prompts/FS-001.md).

## 1. Context

The repository has no code. This spec creates the app that the other specs add to: the window, the tray icon, the settings, the theme, and the checks that run on every pull request.

- Platform and tray limits: `relaylm-design:adr/ADR-001-tauri-desktop-app.md`
- Names, theme, states, and lockup: `relaylm-design:products/desktop-app/branding.md`
- What a public build may carry: `relaylm-design:adr/ADR-004-brand-protection.md`
- Colour, type, and accessibility values: `d3-forge-design:engineering/ui-foundations.md`

## 2. Scope

### In scope

- The Tauri project, its window, tray icon, tray menu, and settings
- Theme tokens, fonts, header, and footer
- Continuous integration, Semgrep, Dependabot, and this repository's threat model
- `TRADEMARKS.md` and placeholder branding

### Out of scope

- Working out the real status: FS-003
- The Start, Stop, and Chat menu items, and stopping RelayLM on Quit: FS-004 and FS-005
- Final icons: FS-007
- The suite's name and logo in the header: FS-006 adds the name to official builds, and the logo waits until there is a version without GitHub's mark (spec in `relaylm-design`)

## 3. Requirements

- **FS-002.3.1** Every pull request builds the app and runs its tests on Windows x64, macOS arm64, and Linux x64.
- **FS-002.3.2** The tray icon and its tooltip show one of four states (Running, Busy, Stopped, Trouble) with the text and shape that `relaylm-design:products/desktop-app/branding.md` gives for it, and show Busy with the text "Checking RelayLM" until the first state is known.
- **FS-002.3.3** A left click on the tray icon shows the window and gives it focus.
- **FS-002.3.4** A right click on the tray icon opens a menu that contains, in this order, Open, the status text as a disabled item, Settings, and Quit. Items that other specs add go between the status text and Settings, in the order Start, Stop, Chat.
- **FS-002.3.5** Closing the window hides it while a tray is available. When no tray is available, closing it does the same as Quit, after the person confirms.
- **FS-002.3.6** Starting the app while it is already running shows the running app's window and starts no second copy.
- **FS-002.3.7** Settings offers the themes Dark, Light, and System, with Dark as the default, and keeps the choice after a restart.
- **FS-002.3.8** Settings offers "Start when I sign in", which is off by default. When it is on, the app starts at sign-in without showing its window if a tray is available.
- **FS-002.3.9** Every view shows the standard footer and a header with the text from `src/brand.json`, which in this repository is the development name. A link to a website opens in the person's browser, and the window itself loads only pages that are inside the app.
- **FS-002.3.10** Colours come only from `src/styles/tokens.css`, text has a contrast of at least 4.5:1, and control borders and status shapes at least 3:1, in both themes. Fonts are files inside the app.
- **FS-002.3.11** Every control can be reached and used with the keyboard and shows a visible focus.
- **FS-002.3.12** A build from the public repository is named "Desktop for RelayLM (development build)", uses a placeholder icon and its own application identifier, contains no logo, and has no updater.
- **FS-002.3.13** The window can call only the commands that the core names, has no permission to run programs or read files, and runs no inline script. The core logs each call it refuses, without the call's arguments.
- **FS-002.3.14** `TRADEMARKS.md` states the rules in `relaylm-design:adr/ADR-004-brand-protection.md`, and the README and the About view link to it.
- **FS-002.3.15** Semgrep runs on every pull request and on `main` and fails on a High or Critical finding, and Dependabot watches the Rust, npm, and GitHub Actions dependencies.
- **FS-002.3.16** `docs/threat-model.md` describes this repository's parts and passes the `org-core` threat model check.

## 4. Design

**Core.** `src-tauri/Cargo.toml` uses Tauri 2 with the `tray-icon` and `linux-ksni` features, and the official single-instance, autostart, and opener plugins. `src-tauri/src/lib.rs` starts the app, and `src-tauri/src/tray.rs` holds the tray. The tray takes a state and its text from the core, so FS-003 only has to send them. `src-tauri/src/tray.rs` chooses a file from `src-tauri/icons/tray/` by state and by light or dark theme.

**Tray available.** On Windows and macOS, always. On Linux, when a StatusNotifier host is on the session bus. The app checks when it starts and each time the window closes, because GNOME has a host only with an extension.

**Names.** `src-tauri/tauri.conf.json` has the development name and the identifier `org.agenticaitools.relaylm.dev`. `src/brand.json` has the header text and the first-run line. FS-006 replaces all of these in official builds, where the header reads `Agentic AI Tools / RelayLM`. Other interface text that refers to the RelayLM program says RelayLM in words, which the trademark rules allow.

**Interface.** `package.json`, `vite.config.ts`, `index.html`, `src/main.tsx`, `src/App.tsx`, `src/components/Header.tsx`, `src/components/Footer.tsx`, `src/views/Settings.tsx`, `src/views/About.tsx`. React and TypeScript with plain CSS, as the suite's standard says. The theme choice is in the window's local storage, so no settings file is needed. `src/styles/tokens.css` has the standard's values, and `src/assets/fonts/` has Syne and Figtree with their licence texts.

**Permissions.** `src-tauri/capabilities/main.json` lists the core's own commands and nothing else. The content security policy is in `src-tauri/tauri.conf.json`. External links go through one core command that accepts only `https` addresses, and text with any other address is not a link.

**Repository.** `.github/workflows/ci.yml`, `.github/workflows/semgrep.yml`, `.github/dependabot.yml`, `docs/threat-model.md`, `AGENTS.md`, `TRADEMARKS.md`, `README.md`, and `.claude/settings.json`, which enables the `org-core`, `feature-spec`, and `react-portal` plugins.

## 5. Security and reliability

- Builds the controls for E-1 and S-2 in `relaylm-design:products/desktop-app/threat-model.md`, and the operating-system half of chain C-1. `docs/threat-model.md` covers this repository's parts and links to the system model.
- Actions are pinned to full commit SHAs. A High or Critical Semgrep finding fails the build.
- If the tray cannot be created, the app opens its window and works without it.
- Rollback: nothing is released yet, so reverting the pull request is enough.

## 6. Acceptance criteria

- **FS-002.6.1** Verifies FS-002.3.1. A test reads `.github/workflows/ci.yml` and finds the three platforms, each running the build and the tests, and every action pinned to a full commit SHA.
- **FS-002.6.2** Verifies FS-002.3.2. For each of the four states, the tray receives the matching icon file and text, and before any state arrives it has the Busy icon and "Checking RelayLM".
- **FS-002.6.3** Verifies FS-002.3.3. A left-click event on a hidden or minimized window leaves it visible and focused.
- **FS-002.6.4** Verifies FS-002.3.4. Without items from other specs, the menu's items are Open, the status text, Settings, and Quit in that order, the status text is disabled, and choosing Quit ends the app.
- **FS-002.6.5** Verifies FS-002.3.5. With a tray, a close request hides the window and the app keeps running. Without one, it asks, ends the app on Yes, and keeps the window open on No.
- **FS-002.6.6** Verifies FS-002.3.6. A second start shows the first app's window, and the second process ends.
- **FS-002.6.7** Verifies FS-002.3.7. With no saved choice the theme is Dark. Choosing Light and loading the interface again shows Light, and System follows a change of the system theme.
- **FS-002.6.8** Verifies FS-002.3.8. A new installation has no sign-in entry. Turning the setting on creates one and turning it off removes it. A start from that entry shows no window when a tray is available, and shows it when none is.
- **FS-002.6.9** Verifies FS-002.3.9. Every view contains the footer and the header text, and the header changes when `src/brand.json` does. Clicking a footer link asks the system to open it, and a page outside the app is refused in the window.
- **FS-002.6.10** Verifies FS-002.3.10. A test computes the contrast of each text, border, and status token pair in both themes and fails below the limits, a second test fails on a colour outside `src/styles/tokens.css`, and a third fails on a font address outside the app.
- **FS-002.6.11** Verifies FS-002.3.11. A test moves through every view with the Tab key, reaches every control, and finds a focus style on each.
- **FS-002.6.12** Verifies FS-002.3.12. `public_build_has_no_official_marks`: the configuration in the repository has the development name and identifier and no updater, `src/brand.json` has no suite name, and the icon files are the placeholders.
- **FS-002.6.13** Verifies FS-002.3.13. `window_cannot_run_a_shell`: a call to a command that is not on the list is refused and logged without its arguments, the capability file grants no shell or file permission, and the content security policy does not allow inline script.
- **FS-002.6.14** Verifies FS-002.3.14. `TRADEMARKS.md` exists, and both the README and the About view link to it.
- **FS-002.6.16** Verifies FS-002.3.15. A test reads `.github/workflows/semgrep.yml` and `.github/dependabot.yml` and finds both triggers, the failing severity, and the three kinds of dependency.
- **FS-002.6.17** Verifies FS-002.3.16. Continuous integration runs the threat model check on `docs/threat-model.md`, and it passes.
- **FS-002.6.15** Verifies FS-002.3.3, FS-002.3.4. A manual check on Windows 11, macOS, KDE Plasma, and GNOME with and without its tray extension: left click, right click, and working without a tray.

## 7. Decomposition and dependencies

Nothing in this repository comes first.

## 8. Open questions

None.

## 9. Deprecations

None.

## 10. Changelog

- 2026-12-31: created.
- 2027-01-01: approved.

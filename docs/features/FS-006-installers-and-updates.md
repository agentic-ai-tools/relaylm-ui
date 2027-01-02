---
type: Capability
title: "Installers and updates"
description: "A person installs the official app from one signed Windows installer or a Linux package, and it offers signed updates."
tags: [feature-spec]
x-fs-id: FS-006
x-fs-status: approved
x-fs-repo: relaylm-ui
x-fs-requirement: "DA-5, DA-8, ADR-003, ADR-004"
x-fs-parent: "FS-001"
x-fs-depends-on: ["FS-002", "relaylm-design@v0.1.0"]
x-fs-deprecates: []
x-fs-created: "2026-12-31"
---

# FS-006 Installers and updates

Original prompt: [FS-001 prompt](prompts/FS-001.md).

## 1. Context

People need an installer that Windows trusts, that needs nothing else first, and that the Microsoft Store accepts. Only these official builds carry the name and the marks.

- Formats and signing: `relaylm-design:adr/ADR-003-installation.md`
- How marks get into a build: `relaylm-design:adr/ADR-004-brand-protection.md`
- Official files: `relaylm-design:brand/README.md`

## 2. Scope

### In scope

- The release workflow, signing, and applying official branding
- The Windows installer, the Linux packages, and the bundled `uv`
- Updates

### Out of scope

- A macOS download. The app is built and tested there, as FS-002 says.
- ARM computers with Windows or Linux
- Making icons from the mark, and the Store: FS-007
- The official configuration file and the marks: spec in `relaylm-design`
- Installing RelayLM with the bundled `uv`: FS-004

## 3. Requirements

- **FS-006.3.1** A version tag on `main` starts the release workflow, which uses signing keys and official files only in a protected environment that a maintainer approves, and creates a draft release that a maintainer publishes.
- **FS-006.3.2** The Windows download is one installer for x64 that installs for the current person without administrator rights, downloads nothing while installing, and runs without any window when started with `/S`.
- **FS-006.3.3** The installer and every program file it installs, including `uv`, have a valid, timestamped signature by Agentic AI Tools LLC.
- **FS-006.3.4** The Linux downloads are an AppImage and a deb for x64.
- **FS-006.3.5** The app contains a `uv` of one exact version, and the build stops when its SHA-256 does not match the value in the repository.
- **FS-006.3.6** An official build has the name RelayLM, the official identifier, the header `Agentic AI Tools / RelayLM`, the first-run line "An Agentic AI Tools project", the official icons, and the updater. The release stops when an official file is missing or a placeholder is left.
- **FS-006.3.7** The workflow and the public repository never publish official files by themselves: they are not in logs, build caches, or artifacts other than the installers.
- **FS-006.3.8** An official build checks GitHub Releases for an update when it starts and once a day, shows the new version with a link to its notes, and installs it only after the person agrees. A failed check is silent, and is shown only when the person asked for it in Settings.
- **FS-006.3.9** The app installs an update only when its signature matches the public key inside the app.
- **FS-006.3.10** An update restarts only the app and starts no RelayLM command that changes something. The app installed from the deb links to the download instead of updating itself.
- **FS-006.3.11** On Windows, removing the app removes its files and its sign-in entry, and leaves RelayLM, its models, and its settings.
- **FS-006.3.12** The About view shows the licences of the fonts, `uv`, and the libraries inside the app.

## 4. Design

**Workflow.** `.github/workflows/release.yml` runs in the environment `release`. It reads `relaylm-design` at a fixed tag with a read-only deploy key that only this environment has, and applies its `brand/` folder with `scripts/apply-brand.mjs`. The folder holds `brand.json`, which replaces `src/brand.json`, a second Tauri configuration file with the official name, identifier, update address, and update public key, and `icons/`, which replaces `src-tauri/icons/`. The check for placeholders is the last step before the build. Until FS-007, `icons/` must hold every icon file. FS-007 changes this to one SVG, from which it makes them before that check.

**Environment secrets.** The deploy key, the update signing key with its password, and the code-signing account. The owner creates them, and no value is in this repository.

**Installer.** Tauri's NSIS bundle for the current user, with the offline WebView2 installer. `src-tauri/tauri.conf.json` names `uv` as an extra program. `scripts/fetch-uv.mjs` downloads it and checks it against `scripts/uv.json`, which has the version and one hash per platform. Dependabot does not update this file, so a maintainer does.

**Signing.** Tauri's signing command calls the signing service, Azure Artifact Signing or a certificate, whichever the owner gets. `scripts/verify-signatures.ps1` then installs the result, and checks every program file it finds.

**Updates.** Tauri's updater plugin with the release's `latest.json`. `src-tauri/src/update.rs` holds the checks. FS-004 makes it wait for a running task. `src/views/Settings.tsx` gains "Check for updates", and `src/views/About.tsx` the licences, from a file that the build makes.

**README.** `README.md` gains the install steps, how to remove RelayLM after removing the app, and that on Linux the sign-in setting should be turned off before the app is removed.

## 5. Security and reliability

- Builds the controls for T-1 and T-3 in `relaylm-design:products/desktop-app/threat-model.md`, both breaking controls of chain C-2, and the signing half of S-2. `docs/threat-model.md` gains the release pipeline and the update boundary.
- Losing the update signing key means that installed apps can no longer update, so the owner keeps a copy outside GitHub. A leaked key is replaced first. People then install the next version by hand.
- The update check has a limit of 10 seconds and sends only the app's version and platform.
- Rollback: a published release cannot be taken back from a computer. The fix is a new, higher version. Until then, a maintainer makes the previous release the latest one, so nobody else gets the bad one.
- The release workflow needs a second reviewer, because a mistake there reaches everyone.

## 6. Acceptance criteria

- **FS-006.6.1** Verifies FS-006.3.1. A test of `.github/workflows/release.yml` finds the tag trigger, the `release` environment on every job that uses a secret, a draft release, and every action pinned to a full commit SHA.
- **FS-006.6.2** Verifies FS-006.3.2. In continuous integration, the unsigned installer runs with `/S` as a normal user with the network blocked, ends with code 0, and the installed app starts.
- **FS-006.6.3** Verifies FS-006.3.3. `scripts/verify-signatures.ps1` passes for a folder signed with a test certificate that it is told to trust, and fails when one program file is unsigned, has no timestamp, or has another publisher.
- **FS-006.6.4** Verifies FS-006.3.4. Continuous integration builds both packages, and the app starts from each on Ubuntu.
- **FS-006.6.5** Verifies FS-006.3.5. The build stops when one digit of a hash in `scripts/uv.json` is changed.
- **FS-006.6.6** Verifies FS-006.3.6. With made-up brand files, `scripts/apply-brand.mjs` gives the name, identifier, header, first-run line, icons, and updater of those files, and fails when one is missing or a placeholder is left.
- **FS-006.6.7** Verifies FS-006.3.7. A test of the workflow finds no cache or upload step that includes the brand folder, and the script prints only file names.
- **FS-006.6.8** Verifies FS-006.3.8. With a fake release address and a simulated clock, the app checks at start and after a day, shows the version and the link, and downloads nothing before the person agrees. A failed check shows a message only after "Check for updates".
- **FS-006.6.9** Verifies FS-006.3.9. `rejects_update_with_bad_signature`: a changed package and one signed with another key are both refused, and the installed version stays.
- **FS-006.6.10** Verifies FS-006.3.10. After an accepted update the app restarts, and the fake `relaylm` has received no command that changes something. In the deb build, the update notice has a link and no Install.
- **FS-006.6.11** Verifies FS-006.3.11. After a silent uninstall, the app's folder and its sign-in entry are gone, and a fake `relaylm` with its settings folder is unchanged.
- **FS-006.6.12** Verifies FS-006.3.12. The About view lists both fonts, `uv`, and every library in the two lock files.
- **FS-006.6.13** Verifies FS-006.3.1, FS-006.3.3, FS-006.3.6. A manual check of the first official release: the approval was asked for, Windows shows Agentic AI Tools LLC as the publisher, and the app has the official name and icon.
- **FS-006.6.14** Verifies FS-006.3.1, FS-006.3.7. A manual check, the manual review of the release workflow that the threat model names for T-3 and C-2: a second person reviews `.github/workflows/release.yml` before the first release and after each change to it.

## 7. Decomposition and dependencies

Needs FS-002. Can be built at the same time as FS-003.

FS-006.6.13 also needs the signing account and the official files. Everything else can be built and tested without them.

## 8. Open questions

None.

## 9. Deprecations

None.

## 10. Changelog

- 2026-12-31: created.
- 2027-01-01: approved.

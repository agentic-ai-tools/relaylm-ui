---
type: Capability
title: "Microsoft Store listing and app icons"
description: "The app has complete Windows app and tray icons, and a maintainer can prepare and check everything the Microsoft Store listing needs with scripts."
tags: [feature-spec]
x-fs-id: FS-007
x-fs-status: approved
x-fs-repo: relaylm-ui
x-fs-requirement: "DA-7, DA-8"
x-fs-parent: "FS-001"
x-fs-depends-on: ["FS-004", "FS-005", "FS-006", "relaylm-design@v0.1.0"]
x-fs-deprecates: []
x-fs-created: "2026-12-31"
---

# FS-007 Microsoft Store listing and app icons

Original prompt: [FS-007 prompt](prompts/FS-007.md).

## 1. Context

Windows needs the app icon and the tray icon in many sizes, and the Microsoft Store needs a logo, screenshots, and texts. Made by hand, these go out of date. This spec makes them from one drawing and from the running app, so that each release can repeat it.

The marks and the listing are not public. This repository holds the scripts, the placeholder, and the instructions. The results go to `relaylm-design`.

- Sizes, listing items, and image rules: `relaylm-design:products/desktop-app/windows-store.md`
- Icon design: `relaylm-design:products/desktop-app/branding.md`
- Ownership: `relaylm-design:adr/ADR-004-brand-protection.md`

## 2. Scope

### In scope

- Making every icon file from one SVG, and the placeholder set made the same way
- Choosing the tray icon by Windows theme and scale
- Taking the screenshots
- Checking the listing folder, and the submission instructions

### Out of scope

- Drawing the RelayLM mark, writing the listing texts, and making the Store logo and poster: spec in `relaylm-design`
- The privacy page on agenticaitools.org: work for the owner of that site
- Reserving the name, opening the Partner Center account, and submitting: the owner does these
- MSIX tile images, which an EXE app does not use
- Sending the listing to Partner Center automatically

## 3. Requirements

- **FS-007.3.1** One command makes, from one square SVG, the app icon `icon.ico` with layers of 16, 24, 32, 48, 64, and 256 pixels, and the Linux and macOS app icons.
- **FS-007.3.2** The same command makes a Windows and Linux tray icon for each of the four states, for light and for dark taskbars, at 16, 20, 24, 32, 40, 48, and 64 pixels, and a macOS template image for each state.
- **FS-007.3.3** The tray icon is the mark in one colour without the ring, which is the SVG element with the id `ring`. The command stops when there is no such element. The four states differ by shape at every size, as `relaylm-design:products/desktop-app/branding.md` describes.
- **FS-007.3.4** On Windows, the tray icon follows the theme of the taskbar, not that of the app or of other apps, and changes within 2 seconds when it changes. It uses the size that fits the display scale.
- **FS-007.3.5** The public repository contains only icons that this command made from the placeholder SVG.
- **FS-007.3.6** When a hand-drawn 16, 24, or 32 pixel image is next to the SVG, the command uses it for that layer.
- **FS-007.3.7** One command starts an installed build on Windows with made-up data and saves five screenshots in the dark theme: dashboard, first-run setup, chat, a task with progress, and the tray menu. They contain no real name, key, or path. Files from a build that is not official have names that start with `dev-`, which the listing check refuses.
- **FS-007.3.8** One command checks a listing folder against the limits in `relaylm-design:products/desktop-app/windows-store.md`, and lists every problem. A missing required item, a text that is too long, and an image with the wrong size or format make it fail. A missing recommended item is only a warning.
- **FS-007.3.9** That check also fails when a sentence listed in `scripts/store/limits.json` is missing from the description or the licence text, or when the description does not start with the first of them. The sentences cover the dependency on RelayLM, the possible container runtime, generative AI, "An Agentic AI Tools project", and that the licence does not include the names and logos.
- **FS-007.3.10** `docs/store-submission.md` lists each step and answer for Partner Center, including the installer's address for one exact version, the `/S` switch, the age rating, and the generative AI declaration.

## 4. Design

**Icons.** `scripts/make-icons.mjs` takes an SVG and an output folder. It uses `tauri icon` for the app icons, and composes each tray icon from the mark's outline and the state's shape. `assets/placeholder.svg` is the source of the files in `src-tauri/icons/`. `.github/workflows/release.yml` runs the same script on the official SVG after it applies the brand folder and before it checks for placeholders, so the brand folder's `icons/` then needs only `mark.svg` and any hand-drawn small layers. This spec changes `scripts/apply-brand.mjs` and its test to match.

**Taskbar theme.** `src-tauri/src/tray.rs` reads the Windows setting `SystemUsesLightTheme`, because people can have a dark taskbar with light apps. Linux has no such setting that works everywhere, so the system theme decides there.

**Screenshots.** `scripts/store/take-screenshots.ps1` puts a fake `relaylm` first in the tool folder of a temporary home folder and starts a fake router on loopback. The app then needs no demonstration mode. The script uses WebDriver for the window, and Windows UI Automation to open the tray menu. It saves 1920 × 1080 PNG files to a folder outside this repository.

**Listing check.** `scripts/store/check-listing.mjs` reads a folder with one text file per item and the images. Its limits, image sizes, and required sentences are in `scripts/store/limits.json`, because Microsoft gives no image sizes for EXE apps and the real ones are known only from Partner Center's upload page.

## 5. Security and reliability

- Completes the control for S-2 in `relaylm-design:products/desktop-app/threat-model.md`: official artwork exists only in the release environment and in the published app.
- No script here sends anything to Microsoft.
- The screenshot script works in a temporary home folder, and does not read or change the person's RelayLM.
- Rollback: the previous icons come back with the previous release's SVG. A Store listing is changed by submitting it again, which Microsoft reviews.

## 6. Acceptance criteria

- **FS-007.6.1** Verifies FS-007.3.1. From the placeholder SVG, the made `icon.ico` has exactly the six layers, each with transparency, and the Linux and macOS files that `src-tauri/tauri.conf.json` names exist and open.
- **FS-007.6.2** Verifies FS-007.3.2. The output has all 56 Windows and Linux tray images with the right sizes, and four macOS images in black with transparency.
- **FS-007.6.3** Verifies FS-007.3.3. At every size, the outlines of any two states of the same theme differ, each image has one colour apart from transparency, and nothing is drawn where the ring was. An SVG without `ring` stops the command.
- **FS-007.6.4** Verifies FS-007.3.4. With a light taskbar and dark apps, the icon for a light taskbar is used. Changing the taskbar setting changes the icon within 2 seconds, and a scale of 150% uses the 24 pixel file.
- **FS-007.6.5** Verifies FS-007.3.5. Running the command on `assets/placeholder.svg` in continuous integration gives the same files as those in `src-tauri/icons/`.
- **FS-007.6.6** Verifies FS-007.3.6. With a hand-drawn 16 pixel image, that layer is equal to it and the others come from the SVG.
- **FS-007.6.7** Verifies FS-007.3.7. Run against a development build on Windows, the command saves the five named views with `dev-` names and the right size, the window has the dark theme in each, and the text shown contains only made-up names and paths: not the computer's user name, its home folder, or a key.
- **FS-007.6.8** Verifies FS-007.3.8. A complete made-up folder passes. Folders with no logo, a description of 10,001 characters, a feature of 201 characters, an image of the wrong size, and a `dev-` image each fail with a line that names the item. A folder without a poster passes with a warning.
- **FS-007.6.9** Verifies FS-007.3.9. Removing each required statement in turn makes the check fail and name it.
- **FS-007.6.10** Verifies FS-007.3.10. `docs/store-submission.md` has a heading for each item in the listing table, and the switch and the address pattern match the release workflow.
- **FS-007.6.11** Verifies FS-007.3.1, FS-007.3.3. A manual check of the official icons: the app icon is readable at 16, 24, and 32 pixels, and the four tray states can be told apart on a light and a dark taskbar at 100% scale.
- **FS-007.6.12** Verifies FS-007.3.8, FS-007.3.10. A manual check in Partner Center before the artwork is final: the upload page accepts the sizes in `scripts/store/limits.json`.

## 7. Decomposition and dependencies

Needs FS-006 for the release workflow. The screenshots need FS-004 and FS-005, and with them FS-002 and FS-003. The icon work needs only FS-002 and FS-006, so it can be merged first.

The mark, the listing texts, and the privacy page are needed for the submission, not for building or testing this spec.

## 8. Open questions

None.

## 9. Deprecations

None.

## 10. Changelog

- 2026-12-31: created.
- 2027-01-01: approved.

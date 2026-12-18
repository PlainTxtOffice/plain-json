<!-- last_updated: 2026-12-18 -->
<!-- Authoring guidance: dev-docs/specs/README_SPEC.instructions.md -->
<!-- rumdl-disable MD033 MD041 -->
<p align="center">
  <img src="assets/icons/icon-github-readme.svg" alt="PlainJSON icon" width="96">
</p>

<h1 align="center">PlainJSON</h1>

<p align="center">
  A read-only viewer for exploring JSON, JSON Lines, and JSONC files.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Proprietary-blue" alt="License: Proprietary"></a>
  <a href="https://apps.apple.com/app/id6837601261"><img src="https://img.shields.io/badge/platform-iOS-555555" alt="Platform: iOS"></a>
  <a href="https://play.google.com/store/apps/details?id=com.plaintxtoffice.plainjson"><img src="https://img.shields.io/badge/platform-Android-3DDC84" alt="Platform: Android"></a>
  <a href="https://apps.microsoft.com/detail/9PC1SWFKVB5K"><img src="https://img.shields.io/badge/platform-Windows-0078D4" alt="Platform: Windows"></a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="docs/USER_MANUAL.md">User manual</a> ·
  <a href="https://plaintxtoffice.com/apps/plain-json/">Website</a>
</p>
<!-- rumdl-enable MD033 MD041 -->

---

## About

PlainJSON helps you inspect structured documents and line-oriented logs
without the risk of changing them. Browse nested values as a tree alongside
the original text, and get a readable error when a file cannot be parsed.

The viewer reads files on your device and never edits them.

## Features

- `.json` files up to 20 MiB
- A tree of nested objects and arrays that shows each key, type, and value,
  loading large lists 200 entries at a time
- The original source next to the tree, including JSONC comments
- The path of the selected entry, with copies of the path or its JSON value
- Numbers kept exactly as written, including large integers and long decimals
- Search of the displayed text
- On Windows, opening a file from File Explorer's **Open with** menu or by
  dragging one file onto the PlainJSON window
- Reloading of a file changed elsewhere, keeping the previous document open if
  the new load fails
- A preview of the first 50 records of `.jsonl` and `.ndjson` files
- `.jsonc` files with comments and trailing commas: in full on iPhone, iPad,
  and Android, and the first 50 lines on Windows
- On iPhone, iPad, and Android, going to a JSON Lines record by its number,
  filtering the records by text, and a list of each top-level field with how
  many records have it and its types
- On iPhone, iPad, and Android, the selected value indented or on one line,
  and sharing of a formatted copy of a file
- On iPhone, iPad, and Android, a check of a file for errors and warnings with
  each problem's place in the source, and files with errors opened as text with
  their problems listed

Full access opens whole `.jsonl` and `.ndjson` files and files over 20 MiB,
and on Windows whole `.jsonc` files. It is a one-time purchase with no
subscription: an In-App Purchase on iPhone and iPad, a purchase through Google
Play on Android, and the Microsoft Store version on Windows. On Windows, the
installer on GitHub has the standard features and needs no purchase: `.json`
files up to 20 MiB, the first 50 records of JSON Lines files, and a preview of
JSONC files.

## App Screenshot

<!-- rumdl-disable MD033 -->
<p align="center">
  <a href="platform/windows/assets/screenshots/viewer.png">
    <img src="platform/windows/assets/screenshots/viewer.png" alt="PlainJSON on Windows showing a JSON inventory file as an expandable tree beside its original source, with the selected entry's path above" width="640">
  </a>
</p>
<p align="center">
  Windows
</p>
<!-- rumdl-enable MD033 -->

## Download

| Platform | Download | Notes |
| --- | --- | --- |
| iPhone and iPad | [App Store](https://apps.apple.com/app/id6837601261) | Requires iOS 26 or later. Full access is an In-App Purchase. |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.plaintxtoffice.plainjson) | Requires Android 7.0 or later. Full access is a one-time purchase through Google Play. |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9PC1SWFKVB5K) | Full access with a one-time purchase and automatic updates. |
| Windows | [Installer on GitHub](https://github.com/PlainTxtOffice/plain-json/releases/latest) | Requires 64-bit Windows 10 version 1809 or later, or Windows 11. Signed installer with the standard features. |

## User Manual

See the [User Manual](docs/USER_MANUAL.md) for installation, usage, supported
formats, licensing, limits, and troubleshooting.

## Feedback

Send bug reports and feature requests to
[feedback@plaintxtoffice.com](mailto:feedback@plaintxtoffice.com) or through the
[feedback form](https://plaintxtoffice.com/feedback/). You can also send them
from the app on every platform: choose **Send Feedback** on the opening screen
or main window, in **Settings**, or in **About**. See
[Feedback](docs/USER_MANUAL.md#feedback) in the user manual.

## License

PlainJSON is proprietary software. Copyright © 2026 Plain Text Office LLC.
All rights reserved. See [LICENSE](LICENSE) for terms and permission requests.

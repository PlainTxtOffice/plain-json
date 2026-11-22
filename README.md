<!-- last_updated: 2026-11-22 -->
<!-- Authoring guidance: dev-docs/specs/README_SPEC.instructions.md -->
<!-- rumdl-disable MD033 MD041 -->
<p align="center">
  <img src="assets/icons/icon-github-readme.svg" alt="Plain JSON icon" width="96">
</p>

<h1 align="center">Plain JSON</h1>

<p align="center">
  A read-only viewer for exploring JSON, JSONL, and JSONC files on Android,
  iPhone, and iPad.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Proprietary-blue" alt="License: Proprietary"></a>
  <a href="#download"><img src="https://img.shields.io/badge/platform-Android-3DDC84" alt="Platform: Android"></a>
  <a href="#download"><img src="https://img.shields.io/badge/platform-iOS-555555" alt="Platform: iOS"></a>
  <a href="docs/USER_MANUAL.md#windows"><img src="https://img.shields.io/badge/platform-Windows-0078D4" alt="Platform: Windows"></a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="docs/USER_MANUAL.md">User manual</a> ·
  <a href="https://plaintxtoffice.com/apps/">Website</a>
</p>
<!-- rumdl-enable MD033 MD041 -->

---

## About

**Development status:** The Android app is available on
[Google Play](https://play.google.com/store/apps/details?id=com.plaintxtoffice.plainjson),
and the iPhone and iPad app, version 0.1.0, is available on the
[App Store](https://apps.apple.com/app/id6837601261). The Windows version is
still in development and has no public download yet.

Plain JSON helps you inspect structured documents and line-oriented logs
without the risk of changing them. Browse nested values as a tree alongside
the original text, and get a readable error when a file cannot be parsed.

Your files stay on your device. The viewer reads them locally and never edits
them, and there is no account to create and no advertising.

## Features

- Open `.json` files up to 20 MiB.
- Expand nested objects and arrays in a tree that shows each key, type, and
  value, loading large lists 200 entries at a time.
- Read the original source next to the tree, including JSONC comments.
- See the path of the selected entry, and copy the path or its JSON value.
- Keep numbers exactly as written, including large integers and long decimals.
- Search the displayed text.
- Reload a file after changing it elsewhere; the previous document stays open
  if the new load fails.
- Open `.jsonc` files with comments and trailing commas on Android and iOS,
  up to 20 MiB.
- Preview the first 50 records of `.jsonl` and `.ndjson` files.

Paid, on Android and iOS (released): a one-time purchase with no subscription
adds full access. It costs $9.99 on Google Play, and Full Access costs $9.99
(US) as an In-App Purchase on the App Store.

- Open whole `.jsonl` and `.ndjson` files of any size.
- Open `.json` and `.jsonc` files over 20 MiB.
- Jump to a record by number, filter records by text, and list the fields
  across all records of a JSON Lines file.

Paid, on Windows (in development, not yet on sale): full `.jsonl`, `.ndjson`,
and `.jsonc` files and files over 20 MiB. Until then Windows shows a preview
of those formats.

## App Screenshot

<!-- rumdl-disable MD033 -->
<p align="center">
  <a href="platform/windows/assets/screenshots/viewer.png">
    <img src="platform/windows/assets/screenshots/viewer.png" alt="Plain JSON on Windows showing a JSONC document as an expandable tree beside its original source with comments" width="640">
  </a>
</p>
<p align="center">
  Windows, in development and not yet available to download.
</p>
<!-- rumdl-enable MD033 -->

## Download

| Platform | Download | Notes |
| --- | --- | --- |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.plaintxtoffice.plainjson) | Optional one-time in-app purchase for full access. |
| iPhone and iPad | [App Store](https://apps.apple.com/app/id6837601261) | Optional one-time In-App Purchase for full access. Version 0.1.0. Requires iOS 26.0 or later. |

## User Manual

See the [User Manual](docs/USER_MANUAL.md) for installation, usage, supported
formats, licensing, limits, and troubleshooting.

## Feedback

Send bug reports and feature requests to
[support@plaintxtoffice.com](mailto:support@plaintxtoffice.com) or through the
[contact page](https://plaintxtoffice.com/contact/). You can also send them from
the app: choose **Menu → Send feedback…** on Android, or
**More → Send Feedback** on iPhone and iPad. See
[Send feedback](docs/USER_MANUAL.md#send-feedback) in the user manual.

## License

Plain JSON is proprietary software. Copyright © 2026 Plain Text Office LLC.
All rights reserved. See [LICENSE](LICENSE) for terms and permission requests.

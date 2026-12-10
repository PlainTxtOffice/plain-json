<!-- last_updated: 2026-12-03 -->
<!-- Authoring guidance: dev-docs/specs/README_SPEC.instructions.md -->
<!-- rumdl-disable MD033 MD041 -->
<p align="center">
  <img src="assets/icons/icon-github-readme.svg" alt="Plain JSON icon" width="96">
</p>

<h1 align="center">Plain JSON</h1>

<p align="center">
  A read-only viewer for exploring JSON, JSONL, and JSONC files.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Proprietary-blue" alt="License: Proprietary"></a>
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="docs/USER_MANUAL.md">User manual</a> ·
  <a href="https://plaintxtoffice.com/apps/">Website</a>
</p>
<!-- rumdl-enable MD033 MD041 -->

---

## About

Plain JSON helps you inspect structured documents and line-oriented logs
without the risk of changing them. Browse nested values as a tree alongside
the original text, and get a readable error when a file cannot be parsed.

The viewer reads files on your device and never edits them.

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
- Preview the first 50 records of `.jsonl` and `.ndjson` files.
- Open `.jsonc` files with comments and trailing commas: in full on iPhone,
  iPad, and Android, and the first 50 lines on Windows.
- On iPhone, iPad, and Android, go to a JSON Lines record by its number, filter
  the records by text, and list each top-level field with how many records
  have it and its types.
- On iPhone and iPad (version 1.1.0), show the selected value indented or on
  one line, and share a formatted copy of a file.
- On iPhone and iPad (version 1.1.0), check a file for errors and warnings and
  see each problem's place in the source. A file with errors opens as text
  with its problems listed.

Paid: full access opens whole `.jsonl` and `.ndjson` files and files over
20 MiB, and on Windows whole `.jsonc` files. It is a one-time purchase with no
subscription: an In-App Purchase on iPhone and iPad, a purchase through Google
Play on Android, and a license key on Windows (planned).

## App Screenshot

<!-- rumdl-disable MD033 -->
<p align="center">
  <a href="platform/windows/assets/screenshots/viewer.png">
    <img src="platform/windows/assets/screenshots/viewer.png" alt="Plain JSON on Windows showing a JSONC document as an expandable tree beside its original source with comments" width="640">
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

## User Manual

See the [User Manual](docs/USER_MANUAL.md) for installation, usage, supported
formats, licensing, limits, and troubleshooting.

## Feedback

Send bug reports and feature requests to
[feedback@plaintxtoffice.com](mailto:feedback@plaintxtoffice.com) or through the
[contact page](https://plaintxtoffice.com/contact/). You can also send them from
the app: choose **Help → Send Feedback…** on Windows, **Send Feedback** in the
**More** menu on iPhone and iPad, or **Menu → Send feedback…** on Android. See
[Feedback](docs/USER_MANUAL.md#feedback) in the user manual.

## License

Plain JSON is proprietary software. Copyright © 2026 Plain Text Office LLC.
All rights reserved. See [LICENSE](LICENSE) for terms and permission requests.

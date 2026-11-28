<!-- last_updated: 2026-11-28 -->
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
  <a href="docs/USER_MANUAL.md">User manual</a> ·
  <a href="https://plaintxtoffice.com/apps/">Website</a>
</p>
<!-- rumdl-enable MD033 MD041 -->

---

## About

**Development status:** Since 2026-11-28, Plain JSON is developed as a desktop
app. The Windows version is still in development and has no public download
yet. The Android app and the iPhone and iPad app were withdrawn from Google
Play and the App Store on 2026-11-28. They stay usable where they are already
installed and get no further updates.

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

Paid, in the withdrawn Android and iPhone and iPad apps: full access, a
one-time purchase with no subscription, adds these features.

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

## User Manual

See the [User Manual](docs/USER_MANUAL.md) for installation, usage, supported
formats, licensing, limits, and troubleshooting.

## Feedback

Send bug reports and feature requests to
[feedback@plaintxtoffice.com](mailto:feedback@plaintxtoffice.com) or through the
[contact page](https://plaintxtoffice.com/contact/). You can also send them from
the app: choose **Menu → Send feedback…** on Android, or
**More → Send Feedback** on iPhone and iPad. See
[Feedback](docs/USER_MANUAL.md#feedback) in the user manual.

## License

Plain JSON is proprietary software. Copyright © 2026 Plain Text Office LLC.
All rights reserved. See [LICENSE](LICENSE) for terms and permission requests.

<!-- last_updated: 2026-12-01 -->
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

Your files stay on your computer. The viewer reads them locally and never edits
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
- Preview the first 50 records of `.jsonl` and `.ndjson` files, and the first
  50 lines of `.jsonc` files with comments and trailing commas.

Paid (in development, not yet on sale): full access, a one-time license key
with no subscription, opens whole `.jsonl`, `.ndjson`, and `.jsonc` files and
files over 20 MiB.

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
the app: choose **Help → Send Feedback…**. See
[Feedback](docs/USER_MANUAL.md#feedback) in the user manual.

## License

Plain JSON is proprietary software. Copyright © 2026 Plain Text Office LLC.
All rights reserved. See [LICENSE](LICENSE) for terms and permission requests.

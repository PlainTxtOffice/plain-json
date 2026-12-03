---
last_updated: 2026-12-02
version: 7.0.2
product_versions:
  ios: "1.0.0"
  windows: "0.1.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

Plain JSON is a read-only viewer for JSON, JSON Lines, and JSON with Comments
files. It is for anyone who needs to look inside a data file, a log, or a
configuration file without risking changes to it. Files are read locally and
are never edited by the viewer.

Plain JSON is a Windows desktop app. It is in development and has no version
available to download yet; this manual describes how it works.
<!-- Verified from: app registry dev-docs/APPS.md [Published Apps, Store Status: Plain JSON]; GitHub releases (none); platform/windows/plain_json/ui/gui/views/actions.py [show_about] -->

JSON files open in full up to 20 MiB. JSON Lines and JSON with Comments are
paid formats in part: without full access, JSON Lines files show their first
50 records, and JSON with Comments files show a preview. Full access will be a
license key, which is not on sale yet. See
[Unlock full access](#unlock-full-access).
<!-- Verified from: platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/ui/gui/views/help.py [GUIDE] -->

## Installation and Setup

### Install the app

The Windows version is in development. It has no download or installer yet,
so it cannot be installed.
<!-- Verified from: app registry dev-docs/APPS.md [Published Apps: Windows Code]; GitHub releases (none) -->

## Starting the Program

### Launch and close the app (in development)

The Windows version has no download yet. When it starts, the window shows
**Open a JSON, JSONL, or JSONC file to begin.** A file named on the command line
opens right away; see
[Windows terminal options](#windows-terminal-options-in-development).

To quit, choose **File → Exit** (**Ctrl+Q**) or close the window. If a file is
still being read, Plain JSON waits for the read to finish before it closes.
<!-- Verified from: platform/windows/plain_json/main.py [main]; platform/windows/plain_json/ui/gui/views/window.py [ViewerWindow, closeEvent]; platform/windows/plain_json/ui/gui/views/actions.py [_file_menu] -->

## Getting Around

### Find your way around the viewer

The viewer has three areas:

- A message line above the tree shows the open file, preview notices, and
  errors.
- The tree lists the document's objects, arrays, and values. Its columns show
  the key or index, the JSON type, and a short value preview.
- The text panel has two tabs. **Original source** shows the file's text,
  including comments. **Selected value** shows the selected entry as JSON.
  Above the tabs, the path bar shows where the selected entry is.

The tree and the text panel appear side by side, and you can drag the divider
between them.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py; platform/windows/plain_json/ui/gui/views/text.py -->

Commands are in the **File**, **Edit**, **View**, and **Help** menus.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py -->

### Get help in the app

**Help → Using Plain JSON…** (**F1**) opens an offline guide to navigation,
formats, shortcuts, and limits. **Help → About Plain JSON…** describes the app
and shows its version.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py; platform/windows/plain_json/ui/gui/views/actions.py [show_help, show_about] -->

## Everyday Tasks

### Open a file

1. Choose **File → Open…** or press **Ctrl+O**.
1. Pick a `.json`, `.jsonl`, `.ndjson`, or `.jsonc` file.

The tree shows the document. If the file cannot be read, the message line
explains why, and any document that was already open stays visible.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py [open_file, show_error] -->

### Browse the tree

1. Expand objects and arrays in the tree.
1. Select an entry to see its path in the path bar and its JSON in the
   **Selected value** tab.
1. To reveal more children of a large object or array, double-click the
   **Load next 200** row, or select it and press **Enter**.
1. To fold the tree, choose **View → Collapse all**.

Trees load 200 children at a time. Array indices and JSON Lines record numbers
start at zero.

The selected path starts with `$`, meaning the root of the document. For JSON
Lines, `$` represents all records, `$[0]` is the first record, and
`$[0]["answers"]` is that record's `answers` field. Paths are navigation labels
shown by the viewer, not text added to your file.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/tree.py; platform/windows/plain_json/ui/gui/views/help.py [GUIDE] -->

### Copy a path or value

1. Select an entry in the tree.
1. Choose **Edit → Copy path** or **Edit → Copy value**.

The text goes to the system clipboard. A copied object or array uses compact
JSON without JSONC comments. Copying the JSON Lines root produces a JSON array
of records. **Copy value** refuses a value whose display was cut short; select a
smaller entry first.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [copy_path, copy_value] -->

### Find text

1. Choose **Edit → Find…** or press **Ctrl+F** to open the search field.
1. Enter your search text.
1. Press **Enter** or **F3**, or choose **Find next**.

Search covers the active text tab, ignores upper and lower case, and wraps at
its end. It covers displayed text only.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [_edit_menu]; platform/windows/plain_json/ui/gui/views/text.py [find_next] -->

### Reload or cancel a file

To reread the current file after editing it in another application, choose
**File → Reload** or press **Ctrl+R**.

While a file is opening, you can cancel it. **File → Cancel load** discards the
result after the current read finishes, and the previous document stays open.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py [reload_file, cancel_load, finish_load] -->

### Unlock full access

Full access is a paid, one-time purchase with no subscription, and it does not
expire. It will be a **$19.99** license key; license keys are not on sale yet.

| | Without full access | Full access |
| --- | --- | --- |
| `.json` | Full file, up to 20 MiB | Full file, no size limit |
| `.jsonl`, `.ndjson` | First 50 records | Full file, no size limit |
| `.jsonc` | First 50 lines, top-level keys only | Full file, no size limit |

In a JSON with Comments preview, nested objects and arrays appear as locked
rows that show their size but not their contents. A message above the tree
appears whenever a preview leaves part of a file out.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/windows/plain_json/premium/preview.py; platform/windows/plain_json/premium/documents.py; app registry dev-docs/APPS.md [Published Apps: Windows Code] -->

To unlock, choose **Help → Enter license key…**, paste your key, and choose
**OK**. Plain JSON checks the key on your computer without going online, and
your key holds no personal details. After unlocking, the open file reloads in
full.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [enter_license]; platform/windows/plain_json/premium/licensing.py; platform/windows/plain_json/ui/gui/views/window.py [apply_license] -->

## Settings and Preferences

Not Applicable.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py -->

## Importing and Exporting

### Supported file formats

Plain JSON opens these formats. It never writes files, so there is no export;
use **Copy value** to take a value elsewhere.

| Extension | Behavior |
| --- | --- |
| `.json` | Strict JSON; objects, arrays, and scalar roots are supported. |
| `.jsonl`, `.ndjson` | One JSON value per physical line, displayed as a record array. |
| `.jsonc` | JSON with `//` line comments, `/* block comments */`, and optional trailing commas. |

Numbers keep their original spelling and precision, including large integers
and decimal exponents. Duplicate object keys, `NaN`, and `Infinity` are
rejected rather than silently changing the displayed meaning. JSONC does not
accept other JSON5 features such as single-quoted strings or unquoted keys.

JSON Lines requires a value on every line; blank records are errors. A final
line ending is accepted. JSON Lines error messages count lines from one. Files
must be UTF-8; a leading UTF-8 byte-order mark is accepted.

These choices follow [JSON Lines](https://jsonlines.org/) for record
boundaries. Trailing commas are an extension to the
[JSONC specification](https://jsonc.org/trailingcommas.html).
<!-- Verified from: platform/windows/plain_json/domains/documents/parsing.py; platform/windows/plain_json/premium/parsing.py; platform/windows/plain_json/premium/comments.py; platform/windows/plain_json/adapters/document_files.py -->

### Size and display limits

- Without full access, files may be up to **20 MiB**. JSON Lines previews are
  the exception: they read only the start of the file, so any size can be
  previewed.
- With full access, the size limit is your computer's memory. Plain JSON loads
  the whole document into memory, so a log-style file can need about
  **12 times its size** in memory: about 1.3 GiB for a 100 MiB file. A file
  that does not fit shows an error.
- The text panels show at most **200,000 characters**. Shortened text is
  labeled. **Find** covers displayed text only.
- Very deep nesting is rejected with a readable error.
<!-- Verified from: platform/windows/plain_json/adapters/document_files.py; platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/ui/gui/views/help.py [GUIDE] -->

## Commands and Shortcuts

### Windows menus and shortcuts (in development)

| Menu | Command | Shortcut | What it does |
| --- | --- | --- | --- |
| File | **Open…** | **Ctrl+O** | Open a supported file |
| File | **Reload** | **Ctrl+R** | Reread the current file |
| File | **Cancel load** | None | Discard the file being opened |
| File | **Exit** | **Ctrl+Q** | Close the viewer |
| Edit | **Copy path** | None | Copy the selected path |
| Edit | **Copy value** | None | Copy the selected value as JSON |
| Edit | **Find…** | **Ctrl+F** | Focus the search field |
| Edit | **Find next** | **F3** | Find the next match |
| View | **Collapse all** | None | Fold the tree |
| Help | **Using Plain JSON…** | **F1** | Open the offline guide |
| Help | **Enter license key…** | None | Unlock full access with a license key |
| Help | **Send Feedback…** | None | Report a bug or request a feature |
| Help | **About Plain JSON…** | None | Describe the app and show its version |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py -->

### Windows terminal options (in development)

The Windows app accepts these command-line options.

| Command or option | Accepted values | What it does |
| --- | --- | --- |
| `FILE` | Path to a supported file | Open the file in the viewer |
| `--gui` | None | Open the viewer without the startup menu |
| `-h`, `--help` | None | Show usage and exit |
<!-- Verified from: platform/windows/plain_json/main.py [main] -->

## Your Data Files

Plain JSON keeps no copies of your files and no list of files you opened. The
files you open stay where they are, unchanged.

The app stores `license.key`, once you enter a license key, in the `data`
folder under `%LOCALAPPDATA%/plain-json/`, and log files in its `logs` folder.
A portable build keeps these under a `plain-json-data` folder beside the
program.

Do not edit these files by hand.
<!-- Verified from: platform/windows/plain_json/config/path_handler.py [resolve_storage, DATA_DIR, LOGS_DIR]; platform/windows/plain_json/premium/licensing.py; platform/windows/plain_json/config/logging/log_config.py -->

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| **Files up to 20 MiB open without a license…** | The file is larger than 20 MiB and full access is not unlocked | Unlock full access, or open a smaller file. |
| **The file is not UTF-8. Convert its encoding and try again.** | The file uses another text encoding | Save the file as UTF-8 and open it again. |
| **Duplicate object key** or another parse error above the tree | The file is not valid for its format | Fix the file, using the line in the message when it gives one, then choose **Reload**. |
| **The first line is over 20 MiB, so it cannot be previewed.** | A JSON Lines preview cannot read a line that long | Unlock full access to open the whole file. |
| **This file is too large for this computer's available memory.** | The whole document does not fit in memory | Close other apps, or open a smaller file. |
| **Copy value** does not copy | The selected value is too long to show in full | Select a smaller entry first. |
| **That license key is not valid. Check that you pasted it all.** | The key was pasted incompletely or changed | Paste the whole key again. |
<!-- Verified from: platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/adapters/document_files.py; platform/windows/plain_json/domains/documents/parsing.py; platform/windows/plain_json/premium/licensing.py; platform/windows/plain_json/ui/gui/views/actions.py [copy_value] -->

## FAQ

**Can Plain JSON change my files?** No. It only reads them, and it keeps no
copies.
<!-- Verified from: platform/windows/plain_json/application/documents.py; platform/windows/plain_json/adapters/document_files.py -->

**Why does the first record have number 0?** Arrays and JSON Lines records are
numbered from zero, as in most programming tools. Error messages for JSON Lines
use line numbers starting at 1.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE] -->

**Is full access a subscription?** No. It is a one-time purchase that does not
expire.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/windows/plain_json/premium/licensing.py -->

## Feedback

Send bug reports and feature requests by email to
<feedback@plaintxtoffice.com> or through the contact form at
<https://plaintxtoffice.com/contact/>. The app also has a command that prepares
the email for you: choose **Help → Send Feedback…**.

Choose **Report a Bug** or **Request a Feature**. Your email app opens a
message to <feedback@plaintxtoffice.com> with the app version and Windows
version filled in. **Open Contact Form** opens the contact form in your
browser. Nothing is sent until you send it.
<!-- Verified from: platform/windows/plain_json/ui/gui/feedback.py [add_feedback_action, FeedbackDialog] -->

## Glossary

| Term | Meaning |
| --- | --- |
| JSON | A text format for structured data made of objects, arrays, strings, numbers, `true`, `false`, and `null`. |
| JSON Lines (JSONL, NDJSON) | A text format with one JSON value on each line, often used for logs. Plain JSON shows each line as a record. |
| JSON with Comments (JSONC) | JSON that also allows comments and trailing commas, often used for configuration files. |
| Record | One line of a JSON Lines file. |
| Path | The location of the selected entry, starting with `$` for the root. |
| Preview | The part of a file shown without full access. |
| Full access | The paid one-time purchase that opens every supported file in full. |
| License key | The text you enter to unlock full access. |
| MiB | Mebibyte, 1,048,576 bytes. |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE] -->

---
last_updated: 2026-11-28
version: 6.2.0
product_versions:
  android: "0.2.0"
  ios: "0.1.0"
  windows: "0.1.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

Plain JSON is a read-only viewer for JSON, JSON Lines, and JSON with Comments
files. It is for anyone who needs to look inside a data file, a log, or a
configuration file without risking changes to it. Files are read locally and
are never edited by the viewer.

Plain JSON has no version available to download at present. The Android
version and the iPhone and iPad (iOS) version, which have touch interfaces,
were withdrawn from Google Play and the App Store on 2026-11-28; they stay
usable where they are already installed, and the Android and iOS sections of
this manual describe how they work. A Windows desktop version is in
development and has no download yet; the Windows sections of this manual
describe how it works.
<!-- Verified from: app registry dev-docs/APPS.md [Published Apps, Store Status: Plain JSON]; Play Console [Advanced settings, App availability, unpublished 2026-11-28]; App Store Connect [Pricing and Availability, removed from sale 2026-11-28]; GitHub releases (none); platform/windows/plain_json/ui/gui/views/actions.py [show_about] -->

JSON files open in full up to 20 MiB. JSON Lines and JSON with Comments are
paid formats in part: without full access, JSON Lines files show their first
50 records, and on Windows JSON with Comments files show a preview. Full access
is a one-time purchase on Android and iOS; on Windows it will be a license key,
which is not on sale yet. See [Unlock full access](#unlock-full-access).
<!-- Verified from: platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/premium/PremiumDocuments.kt; platform/ios/PlainJSON/Application/DocumentLoader.swift; platform/ios/PlainJSON/UI/UnlockView.swift -->

## Installation and Setup

### Install the app

The Windows version is in development. It has no download or installer yet,
so it cannot be installed.
<!-- Verified from: app registry dev-docs/APPS.md [Published Apps: Windows Code]; GitHub releases (none) -->

#### Install on Android

Plain JSON for Android was withdrawn from Google Play on 2026-11-28 and is no
longer offered to new users. If you installed it before then, you can still
find it on Google Play with the same Google account. It requires Android 7.0
or later. No account or initial configuration is required.
<!-- Verified from: platform/android/app/build.gradle.kts [minSdk = 24]; app registry dev-docs/APPS.md [Store Status: Plain JSON]; Play Console [Unpublish app dialog] -->

#### Install on iOS

Plain JSON for iPhone and iPad was withdrawn from the App Store on 2026-11-28
and is no longer offered to new users. If you downloaded it before then, you
can install it again from your App Store purchase history. Version 0.1.0
requires iOS 26.0 or later. No account or initial configuration is required.
<!-- Verified from: platform/ios/PlainJSON.xcodeproj/project.pbxproj [MARKETING_VERSION, IPHONEOS_DEPLOYMENT_TARGET, TARGETED_DEVICE_FAMILY]; app registry dev-docs/APPS.md [Store Status: Plain JSON]; App Store Connect Help [Manage availability for your app on the App Store] -->

## Starting the Program

### Launch and close the app

#### Start on Windows (in development)

The Windows version has no download yet. When it starts, the window shows
**Open a JSON, JSONL, or JSONC file to begin.** A file named on the command line
opens right away; see
[Windows terminal options](#windows-terminal-options-in-development).

To quit, choose **File → Exit** (**Ctrl+Q**) or close the window. If a file is
still being read, Plain JSON waits for the read to finish before it closes.
<!-- Verified from: platform/windows/plain_json/main.py [main]; platform/windows/plain_json/ui/gui/views/window.py [ViewerWindow, closeEvent]; platform/windows/plain_json/ui/gui/views/actions.py [_file_menu] -->

#### Start on Android

Open **Plain JSON** from your device's app launcher, or choose **Plain JSON**
when opening a `.json`, `.jsonl`, `.ndjson`, or `.jsonc` file from another app,
such as Files. With no file open, the screen shows
**Open a JSON, JSONL, or JSONC file to browse its structure.** and an
**Open file** button. Close the app the way you close any Android app.
<!-- Verified from: platform/android/app/src/main/AndroidManifest.xml [intent-filter VIEW]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt -->

#### Start on iOS

Open **Plain JSON** from the Home Screen, or open a supported file in Plain
JSON from another app, such as Files. With no file open, the screen shows
**No File Open** with **Open File** and **Open Sample** buttons. On iPad, each
window can show a different file. Close the app the way you close any iOS app.
<!-- Verified from: platform/ios/PlainJSON/PlainJSONApp.swift [onOpenURL, ViewerWindow]; platform/ios/PlainJSON/Info.plist [CFBundleDocumentTypes]; platform/ios/PlainJSON/UI/TreePanel.swift; platform/ios/PlainJSON/UI/SampleMenu.swift -->

## Getting Around

### Find your way around the viewer

The viewer has three areas:

- A message line above the tree shows the open file, preview notices, and
  errors.
- The tree lists the document's objects, arrays, and values. Its columns show
  the key or index, the JSON type, and a short value preview.
- The text panel has two tabs. **Original source** (iOS:
  **Original Source**) shows the file's text, including comments.
  **Selected value** (iOS: **Selected Value**) shows the selected entry as
  JSON. Above the tabs, the path bar shows where the selected entry is.

On Windows and wide Android screens, the tree and the text panel appear side
by side, and on Windows you can drag the divider between them. On narrow
Android screens and on iPhone, switch between the **Tree** and
**Source & Value** tabs, or tap **View** next to the path bar. On iPad, the
tree and the text appear side by side.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py; platform/windows/plain_json/ui/gui/views/text.py; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [compactSection, PathBar]; platform/ios/PlainJSON/UI/ViewerScreen.swift; platform/ios/PlainJSON/UI/TextPanel.swift; platform/ios/PlainJSON/UI/PathBar.swift -->

Commands are in these places:

| Platform | Where commands are |
| --- | --- |
| Windows (in development) | The **File**, **Edit**, **View**, and **Help** menus |
| Android | **Open** and **Reload** in the top bar, and the **Menu** button for everything else |
| iOS | **Open** (the folder button) and **Reload** in the toolbar, and the **More** menu for everything else |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [TopAppBar]; platform/ios/PlainJSON/UI/ViewerScreen.swift -->

### Get help in the app

**Using Plain JSON** opens an offline guide to navigation, formats, shortcuts,
and limits. **About Plain JSON** describes the app.

| Platform | Open the guide | Open About |
| --- | --- | --- |
| Windows (in development) | **Help → Using Plain JSON…** or **F1** | **Help → About Plain JSON…** |
| Android | **Menu → Using Plain JSON…** | **Menu → About Plain JSON…** |
| iOS | **More → Using Plain JSON** | **More → About Plain JSON** |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py; platform/windows/plain_json/ui/gui/views/actions.py; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt; platform/ios/PlainJSON/UI/HelpView.swift; platform/ios/PlainJSON/UI/ViewerScreen.swift -->

## Everyday Tasks

### Open a file

1. Choose the open command for your platform:
   - On Windows, choose **File → Open…** or press **Ctrl+O**.
   - On Android, tap **Open** in the top bar.
   - On iOS, tap **Open** (the folder button).
1. Pick a `.json`, `.jsonl`, `.ndjson`, or `.jsonc` file.

The tree shows the document. If the file cannot be read, the message line
explains why, and any document that was already open stays visible.

On iOS, you can also choose **Open Sample** on the first screen or in the
**More** menu to try a bundled example JSON, JSON with Comments, or JSON Lines
file.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py [open_file, show_error]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt; platform/ios/PlainJSON/UI/ViewerScreen.swift; platform/ios/PlainJSON/UI/SampleMenu.swift; platform/ios/PlainJSON/Samples -->

### Browse the tree

1. Expand objects and arrays in the tree.
1. Select an entry to see its path in the path bar and its JSON in the
   **Selected value** tab.
1. To reveal more children of a large object or array, use the
   **Load next 200** row: on Windows, double-click it or select it and press
   **Enter**; on Android and iOS, tap it (iOS: **Load Next 200**).
1. To fold the tree, choose **View → Collapse all** on Windows,
   **Menu → Collapse all** on Android, or **More → Collapse All** on iOS.

Trees load 200 children at a time. Array indices and JSON Lines record numbers
start at zero.

The selected path starts with `$`, meaning the root of the document. For JSON
Lines, `$` represents all records, `$[0]` is the first record, and
`$[0]["answers"]` is that record's `answers` field. Paths are navigation labels
shown by the viewer, not text added to your file.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/tree.py; platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt; platform/ios/PlainJSON/UI/TreePanel.swift; platform/ios/PlainJSON/Domain/Presentation.swift [pageSize] -->

### Copy a path or value

1. Select an entry in the tree.
1. Choose **Edit → Copy path** or **Edit → Copy value** on Windows. On Android,
   tap **Copy path** or **Copy value** by the path bar or in the menu. On iOS,
   tap **Copy Path** or **Copy Value** by the path bar or in the **More** menu.

The text goes to the system clipboard. A copied object or array uses compact
JSON without JSONC comments. Copying the JSON Lines root produces a JSON array
of records. **Copy value** refuses a value whose display was cut short; select a
smaller entry first.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [copy_path, copy_value]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt; platform/ios/PlainJSON/UI/PathBar.swift; platform/ios/PlainJSON/UI/ViewerScreen.swift -->

### Find text

1. Open the search field: on Windows, choose **Edit → Find…** or press
   **Ctrl+F**; on Android, tap **Find** or choose **Menu → Find…**; on iOS, tap
   the magnifying glass next to the text tabs or choose **More → Find**.
1. Enter your search text.
1. Press **Enter** or **F3**, or choose **Find next**, on Windows. Tap
   **Find next** on Android or **Find Next** on iOS.

Search covers the active text tab, ignores upper and lower case, and wraps at
its end. It covers displayed text only.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [_edit_menu]; platform/windows/plain_json/ui/gui/views/text.py [find_next]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt; platform/ios/PlainJSON/UI/TextPanel.swift; platform/ios/PlainJSON/UI/ViewerScreen.swift -->

### Reload or cancel a file

To reread the current file after editing it in another application, choose
**File → Reload** or press **Ctrl+R** on Windows, or tap **Reload** on Android
or iOS.

While a file is opening, you can cancel it. **File → Cancel load** on Windows
or **Cancel load** on Android discards the result after the current read
finishes. On iOS, **Cancel Load** (the × button) stops the read. In each case
the previous document stays open.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py [reload_file, cancel_load, finish_load]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [TopAppBar]; platform/ios/PlainJSON/UI/ViewerScreen.swift -->

### Work with JSON Lines records

Android and iOS have extra commands for the records of an open `.jsonl` or
`.ndjson` file, in the Android **Menu** and the iOS **More** menu.

| Android | iOS | What it does |
| --- | --- | --- |
| **Go to record…** | **Go to Record…** | Shows and selects the record with the number you enter. Records are numbered from 0, so enter 0 for the first record and 9 for the tenth. Tap **Load previous 200** or **Load next 200** to see the records around it. |
| **Filter records…** | **Filter Records…** | Keeps only the records that contain your text. It searches every record as written, ignoring upper and lower case, and the message above the tree shows how many match. Records keep their original numbers. |
| **Clear filter** | **Clear Filter** | Shows all records again. |
| **Record fields…** | **Record Fields…** | Lists each top-level field, how many records have it, and the JSON types it holds, most common first. |

Without full access, these commands cover the 50 records in the preview. With
full access, they cover the whole file.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/RecordDialogs.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/premium/Records.kt; platform/ios/PlainJSON/UI/ViewerScreen.swift; platform/ios/PlainJSON/UI/RecordFieldsView.swift; platform/ios/PlainJSON/Domain/FieldSummary.swift -->

### Unlock full access

Full access is a paid, one-time purchase with no subscription, and it does not
expire. On Android it is a **$9.99** in-app purchase through Google Play, and on
iOS a **$9.99** (US) In-App Purchase through the App Store; each store may show
the price in your currency. On Windows, which is in development, full access
will be a **$19.99** license key; license keys are not on sale yet.

| | Without full access | Full access |
| --- | --- | --- |
| `.json` | Full file, up to 20 MiB | Full file, no size limit |
| `.jsonl`, `.ndjson` | First 50 records | Full file, no size limit |
| `.jsonc` on Android and iOS | Full file, up to 20 MiB | Full file, no size limit |
| `.jsonc` on Windows (in development) | First 50 lines, top-level keys only | Full file, no size limit |

In a JSON with Comments preview on Windows, nested objects and arrays appear as
locked rows that show their size but not their contents. A message above the
tree appears whenever a preview leaves part of a file out.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/windows/plain_json/premium/preview.py; platform/windows/plain_json/premium/documents.py; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt [UnlockDialog]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/premium/Preview.kt; platform/ios/PlainJSON/UI/UnlockView.swift; platform/ios/PlainJSON/Premium/FullAccess.swift; app registry dev-docs/APPS.md [Published Apps: Windows Code] -->

To unlock on Android:

1. Choose **Menu → Unlock full access…**.
1. Tap **Unlock for** and the price, then complete the purchase in Google Play.

The purchase stays with your Google account, so it returns when you reinstall
the app or change phones, and it keeps working offline. If the payment is
pending, full access starts when Google Play confirms it.

To unlock on iOS:

1. Choose **More → Unlock Full Access…**.
1. Tap **Unlock for** and the price, then buy it in the App Store sheet.

The purchase stays with your Apple Account and keeps working offline. On a new
device, choose **Restore Purchases** on the same screen if it does not unlock by
itself.

On Windows, choose **Help → Enter license key…**, paste your key, and choose
**OK**. Plain JSON checks the key on your computer without going online, and
your key holds no personal details.

After unlocking, the open file reloads in full.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt [UnlockDialog, PrivacyDialog]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/premium/PlayStore.kt; platform/ios/PlainJSON/UI/UnlockView.swift; platform/windows/plain_json/ui/gui/views/actions.py [enter_license]; platform/windows/plain_json/premium/licensing.py; platform/windows/plain_json/ui/gui/views/window.py [license_entered] -->

### Read the privacy summary

Choose **Menu → Privacy…** on Android or **More → Privacy** on iOS to read what
the app reads, stores, and sends: your files, the full access purchase,
feedback, and removing data. **Contact Plain Text Office** at the end opens the
contact form in your browser.

The Android **Privacy…** command arrives in the next Google Play update; the
version on Google Play now does not have it.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt [PrivacyDialog]; platform/ios/PlainJSON/UI/HelpView.swift; app registry dev-docs/APPS.md [Store Status: Plain JSON] -->

## Settings and Preferences

Not Applicable.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt; platform/ios/PlainJSON/UI/ViewerScreen.swift -->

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
<!-- Verified from: platform/windows/plain_json/domains/documents/parsing.py; platform/windows/plain_json/premium/comments.py; platform/windows/plain_json/adapters/document_files.py; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/premium/Comments.kt; platform/ios/PlainJSON/Domain/JSONParser.swift; platform/ios/PlainJSON/Domain/JSONCMasking.swift -->

### Size and display limits

- Without full access, files may be up to **20 MiB**. JSON Lines previews are
  the exception: they read only the start of the file, so any size can be
  previewed.
- With full access on Android and iOS, JSON Lines files of any size open.
  Plain JSON checks every record once while opening, then keeps only the
  records on screen in memory, so a very large file takes longer to open but
  does not run out of memory. On Android, a file from a source that cannot be
  read at any position, such as some cloud storage, is loaded whole instead.
- For other files with full access, and for all files on Windows, the size
  limit is your device's memory. Plain JSON loads the whole document into
  memory, so a log-style file can need about **12 times its size** in memory:
  about 1.3 GiB for a 100 MiB file. On Android and Windows, a file that does not
  fit shows an error.
- The text panels show at most **200,000 characters**. Shortened text is
  labeled. **Find** covers displayed text only; on Android and iOS,
  **Filter records…** searches a whole JSON Lines file.
- Very deep nesting is rejected with a readable error.
<!-- Verified from: platform/windows/plain_json/adapters/document_files.py; platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/adapters/DocumentFiles.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/premium/Records.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerViewModel.kt; platform/ios/PlainJSON/Adapters/StreamedRecords.swift; platform/ios/PlainJSON/Application/DocumentLoader.swift -->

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
| Help | **About Plain JSON…** | None | Describe the app |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py -->

### Windows terminal options (in development)

The Windows app accepts these command-line options.

| Command or option | Accepted values | What it does |
| --- | --- | --- |
| `FILE` | Path to a supported file | Open the file in the viewer |
| `--gui` | None | Open the viewer without the startup menu |
| `-h`, `--help` | None | Show usage and exit |
<!-- Verified from: platform/windows/plain_json/main.py [main] -->

### Android and iOS menu commands

| Android **Menu** | iOS **More** menu | What it does |
| --- | --- | --- |
| **Copy path** | **Copy Path** | Copy the selected path |
| **Copy value** | **Copy Value** | Copy the selected value as JSON |
| **Find…** | **Find** | Open the search field |
| **Collapse all** | **Collapse All** | Fold the tree |
| **Go to record…**, **Filter records…**, **Clear filter**, **Record fields…** | **Go to Record…**, **Filter Records…**, **Clear Filter**, **Record Fields…** | Work with JSON Lines records |
| **Using Plain JSON…** | **Using Plain JSON** | Open the offline guide |
| **Send feedback…** | **Send Feedback** | Report a bug or request a feature |
| **Unlock full access…** | **Unlock Full Access…** | Buy full access |
| **Privacy…** | **Privacy** | Read the privacy summary |
| **About Plain JSON…** | **About Plain JSON** | Describe the app |
| None | **Open Sample** | Open a bundled example file |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt; platform/ios/PlainJSON/UI/ViewerScreen.swift; platform/ios/PlainJSON/UI/SampleMenu.swift -->

## Your Data Files

Plain JSON keeps no copies of your files and no list of files you opened. The
files you open stay where they are, unchanged.

| Platform | What the app stores |
| --- | --- |
| Windows (in development) | `license.key`, once you enter a license key, in the `data` folder under `%LOCALAPPDATA%/plain-json/`, and log files in its `logs` folder. A portable build keeps these under a `plain-json-data` folder beside the program. |
| Android | A small marker in the app's private storage saying full access is unlocked. Uninstalling the app removes it. If Android backup is turned on, the backup may include it. |
| iOS | Nothing of its own. The App Store keeps the full access purchase with your Apple Account. |

Do not edit these files by hand.
<!-- Verified from: platform/windows/plain_json/config/path_handler.py [resolve_storage, DATA_DIR, LOGS_DIR]; platform/windows/plain_json/premium/licensing.py; platform/windows/plain_json/config/logging/log_config.py; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/config/PathHandler.kt [unlockFile]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt [PrivacyDialog]; platform/android/app/src/main/AndroidManifest.xml [allowBackup]; platform/ios/PlainJSON/Premium/FullAccess.swift -->

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| **Files up to 20 MiB open without unlocking…** (Windows: **…without a license…**) | The file is larger than 20 MiB and full access is not unlocked | Unlock full access, or open a smaller file. |
| **The file is not UTF-8. Convert its encoding and try again.** | The file uses another text encoding | Save the file as UTF-8 and open it again. |
| **Duplicate object key** or another parse error above the tree | The file is not valid for its format | Fix the indicated line in the file, then choose **Reload**. |
| **The first line is over 20 MiB, so it cannot be previewed.** | A JSON Lines preview cannot read a line that long | Unlock full access to open the whole file. |
| **This file is too large for this device's available memory.** (Windows: **…this computer's…**) | The whole document does not fit in memory | Close other apps, or open a smaller file. |
| **Copy value** does not copy | The selected value is too long to show in full | Select a smaller entry first. |
| **This record could not be read. The file may have changed; choose Reload.** (Android and iOS) | The JSON Lines file changed while it was open | Tap **Reload**. |
| **The App Store is not available right now.** (iOS) | The App Store cannot be reached | Check your connection, then tap **Try Again**. |
| **Your payment is pending.** (Android) | Google Play has not confirmed the payment yet | Wait; full access starts when Google Play confirms it. |
| **That license key is not valid. Check that you pasted it all.** (Windows) | The key was pasted incompletely or changed | Paste the whole key again. |
<!-- Verified from: platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/adapters/document_files.py; platform/windows/plain_json/domains/documents/parsing.py; platform/windows/plain_json/premium/licensing.py; platform/windows/plain_json/ui/gui/views/actions.py [copy_value]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/premium/PremiumDocuments.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/adapters/DocumentFiles.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/premium/Records.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt [UnlockDialog]; platform/ios/PlainJSON/Application/DocumentLoader.swift; platform/ios/PlainJSON/Adapters/StreamedRecords.swift; platform/ios/PlainJSON/Adapters/DocumentFiles.swift; platform/ios/PlainJSON/Domain/JSONParser.swift; platform/ios/PlainJSON/UI/UnlockView.swift -->

## FAQ

**Can Plain JSON change my files?** No. It only reads them, and it keeps no
copies.
<!-- Verified from: platform/windows/plain_json/application/documents.py; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt [PrivacyDialog] -->

**Why does the first record have number 0?** Arrays and JSON Lines records are
numbered from zero, as in most programming tools. Error messages for JSON Lines
use line numbers starting at 1.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE] -->

**Is full access a subscription?** No. It is a one-time purchase that does not
expire.
<!-- Verified from: platform/ios/PlainJSON/UI/UnlockView.swift; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt [PrivacyDialog] -->

**Does a purchase on one platform unlock the others?** No. Each store's purchase
unlocks the app on that platform.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/premium/Entitlement.kt; platform/ios/PlainJSON/Premium/FullAccess.swift; platform/windows/plain_json/premium/licensing.py -->

## Feedback

Send bug reports and feature requests by email to
<feedback@plaintxtoffice.com> or through the contact form at
<https://plaintxtoffice.com/contact/>. Each app also has a command that
prepares the email for you:

| Platform | How to open feedback |
| --- | --- |
| Android | Choose **Menu → Send feedback…**. |
| iOS | Choose **More → Send Feedback**. |
| Windows (in development) | Choose **Help → Send Feedback…**. |

On Android, choose **Report a bug** or **Request a feature**. Your email app
opens a message to <feedback@plaintxtoffice.com> with the app version, Android
version, and device model filled in. Nothing is sent until you send it, and you
can edit or remove anything first. If no email app is installed, the address is
copied to the clipboard instead. If you attach a file, remove anything private
from it first.

The same dialog has **Open contact form**, which opens
<https://plaintxtoffice.com/contact/> in your browser so you can write to us
without an email app. If no browser is installed, the link is copied to the
clipboard instead. This button arrives in the next Google Play update; the
version on Google Play now does not have it.

On iOS, choose **Report a Bug** or **Request a Feature**. Your email app opens a
message to <feedback@plaintxtoffice.com> (<support@plaintxtoffice.com> in
version 0.1.0) with the app version, build number, iOS version, and device model
filled in, which you can edit or remove before sending. If no email app is set
up, the address is copied to the clipboard instead. **Open Contact Form** opens
the contact form in your browser.

On Windows, choose **Report a Bug** or **Request a Feature**. Your email app
opens a message to <feedback@plaintxtoffice.com> with the app version and
Windows version filled in. **Open Contact Form** opens the contact form in your
browser. Nothing is sent until you send it.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt [FeedbackDialog]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/Feedback.kt; platform/ios/PlainJSON/UI/ViewerScreen.swift; platform/ios/PlainJSON/UI/FeedbackView.swift; platform/ios/PlainJSON/Application/Feedback.swift; platform/windows/plain_json/ui/gui/feedback.py [add_feedback_action]; app registry dev-docs/APPS.md [Store Status: Plain JSON] -->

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
| MiB | Mebibyte, 1,048,576 bytes. |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/HelpDialogs.kt -->

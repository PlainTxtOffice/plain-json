---
last_updated: 2026-12-07
version: 7.1.0
product_versions:
  android: "0.2.0"
  ios: "1.1.0"
  windows: "0.1.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

Plain JSON is a read-only viewer for JSON, JSON Lines, and JSON with Comments
files. It is for anyone who needs to look inside a data file, a log, or a
configuration file without risking changes to it. Files are read locally and
are never edited by the viewer.

Plain JSON has an app for iPhone and iPad (iOS), with a touch interface, and a
Windows desktop app.

- The iOS app is on the App Store, where version 1.0.0 is the current version.
  Version 1.1.0 is in development and is not on the App Store yet; this manual
  marks what it adds as "iOS 1.1.0, in development".
- The Windows app is in development and has no version available to download
  yet; this manual describes how it works.
<!-- Verified from: public App Store page apps.apple.com/us/app/plain-json/id6837601261 [Version 1.0.0, checked 2026-12-07]; platform/ios/PlainJSON.xcodeproj/project.pbxproj [MARKETING_VERSION, TARGETED_DEVICE_FAMILY]; app registry dev-docs/APPS.md [Published Apps, Store Status: Plain JSON]; GitHub releases (none); platform/windows/plain_json/ui/gui/views/actions.py [show_about] -->

JSON files open in full up to 20 MiB. Other formats are paid in part: without
full access, JSON Lines files show their first 50 records, and on Windows JSON
with Comments files show a preview. Full access is a paid, one-time In-App
Purchase on iOS; on Windows it will be a license key, which is not on sale
yet. See [Unlock full access](#unlock-full-access).
<!-- Verified from: platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/ios/PlainJSON/Application/DocumentLoader.swift; platform/ios/PlainJSON/UI/UnlockView.swift -->

## Installation and Setup

### Install the app

#### Install on iOS

Plain JSON for iPhone and iPad is on the App Store. It requires iOS 26.0 or
iPadOS 26.0 or later.

1. On your iPhone or iPad, open
   [Plain JSON on the App Store](https://apps.apple.com/us/app/plain-json/id6837601261),
   or search the App Store for **Plain JSON**.
1. Tap **Get**, or the download button if you had the app before.

No account or initial configuration is required. The App Store has version
1.0.0; the features marked "iOS 1.1.0, in development" arrive in a later
update.

The App Store also offers the app on a Mac with Apple silicon and macOS 26.0
or later, where it runs as the iPad app. Apple lists it there as "Designed for
iPad. Not verified for macOS."
<!-- Verified from: public App Store page apps.apple.com/us/app/plain-json/id6837601261 [Version 1.0.0, Compatibility, checked 2026-12-07]; platform/ios/PlainJSON.xcodeproj/project.pbxproj [IPHONEOS_DEPLOYMENT_TARGET, TARGETED_DEVICE_FAMILY] -->

#### Install on Windows (in development)

The Windows version is in development. It has no download or installer yet,
so it cannot be installed.
<!-- Verified from: app registry dev-docs/APPS.md [Published Apps: Windows Code]; GitHub releases (none) -->

## Starting the Program

### Launch and close the app

#### Start on iOS

Open **Plain JSON** from the Home Screen, or open a `.json`, `.jsonl`,
`.ndjson`, or `.jsonc` file in Plain JSON from another app, such as Files.
With no file open, the screen shows **No File Open** with **Open File** and
**Open Sample** buttons. On iPad, each window can show a different file. Close
the app the way you close any iOS app.
<!-- Verified from: platform/ios/PlainJSON/PlainJSONApp.swift [onOpenURL, ViewerWindow]; platform/ios/PlainJSON/Info.plist [CFBundleDocumentTypes]; platform/ios/PlainJSON.xcodeproj/project.pbxproj [INFOPLIST_KEY_UIApplicationSupportsMultipleScenes]; platform/ios/PlainJSON/UI/TreePanel.swift [noFileState] -->

#### Start on Windows (in development)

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
- The tree lists the document's objects, arrays, and values. Each row shows
  the key or index, the JSON type, and a short value preview.
- The text panel has two tabs. **Original source** (iOS: **Original Source**)
  shows the file's text, including comments. **Selected value** (iOS:
  **Selected Value**) shows the selected entry as JSON.
- The path bar shows where the selected entry is. It is above the text tabs on
  Windows and above the tree on iOS.

On Windows, the tree and the text panel appear side by side, and you can drag
the divider between them. On iPad and other wide screens, they also appear
side by side. On iPhone, switch between **Tree** and **Source & Value**, or
tap **View** next to the path to see the selected value.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py; platform/windows/plain_json/ui/gui/views/text.py; platform/ios/PlainJSON/UI/ViewerScreen.swift [compactLayout, wideLayout, MessageBanner]; platform/ios/PlainJSON/UI/TreePanel.swift; platform/ios/PlainJSON/UI/TextPanel.swift; platform/ios/PlainJSON/UI/PathBar.swift -->

Commands are in these places:

| Platform | Where commands are |
| --- | --- |
| iOS | **Open** (the folder button) and **Reload** in the toolbar, and the **More** menu (the … button) for everything else |
| Windows (in development) | The **File**, **Edit**, **View**, and **Help** menus |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py; platform/ios/PlainJSON/UI/ViewerScreen.swift [toolbarContent, menuContent] -->

### Get help in the app

**Using Plain JSON** opens an offline guide to navigation, formats, and
limits; on Windows it also covers shortcuts. **About Plain JSON** describes
the app and shows its version.

| Platform | Open the guide | Open About |
| --- | --- | --- |
| iOS | **More → Using Plain JSON** | **More → About Plain JSON** |
| Windows (in development) | **Help → Using Plain JSON…** or **F1** | **Help → About Plain JSON…** |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py; platform/windows/plain_json/ui/gui/views/actions.py [show_help, show_about]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView, AboutView]; platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent] -->

## Everyday Tasks

### Open a file

1. Choose the open command for your platform:
   - On iOS, tap **Open** (the folder button), or **Open File** on the first
     screen.
   - On Windows, choose **File → Open…** or press **Ctrl+O**.
1. Pick a `.json`, `.jsonl`, `.ndjson`, or `.jsonc` file.

The tree shows the document. If the file cannot be read, the message line
explains why, and any document that was already open stays visible.

On iOS, **Open Sample**, on the first screen and in the **More** menu, opens
a bundled example of each format: **Inventory (JSON)**,
**Settings (JSON with Comments)**, and **Event Log (JSON Lines)**. iOS 1.1.0,
in development, adds **Order with Problems (JSON)**, a file with one error and
two warnings for trying
[Check File](#check-a-file-for-problems-ios-110-in-development).
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py [open_file, show_error]; platform/ios/PlainJSON/UI/ViewerScreen.swift [fileImporter, toolbarContent]; platform/ios/PlainJSON/Application/ViewerModel.swift [open]; platform/ios/PlainJSON/UI/SampleMenu.swift; platform/ios/PlainJSON/Application/SampleFile.swift; platform/ios/PlainJSON/Samples/order-problems.json -->

### Browse the tree

1. Expand objects and arrays in the tree. On iOS, tapping an object or array
   selects it and expands or collapses it.
1. Select an entry to see its path in the path bar and its JSON in the
   **Selected value** tab.
1. To reveal more children of a large object or array, use the
   **Load next 200** row (iOS: **Load Next 200**): on Windows, double-click
   it, or select it and press **Enter**; on iOS, tap it.
1. To fold the tree, choose **View → Collapse all** on Windows or
   **More → Collapse All** on iOS.

Trees load 200 children at a time. Array indices and JSON Lines record numbers
start at zero.

The selected path starts with `$`, meaning the root of the document. For JSON
Lines, `$` represents all records, `$[0]` is the first record, and
`$[0]["answers"]` is that record's `answers` field. Paths are navigation labels
shown by the viewer, not text added to your file.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/tree.py; platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/ios/PlainJSON/UI/TreePanel.swift; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/ios/PlainJSON/Domain/Presentation.swift [pageSize, childPath] -->

### Copy a path or value

1. Select an entry in the tree.
1. Choose **Edit → Copy path** or **Edit → Copy value** on Windows. On iOS,
   tap **Copy Path** or **Copy Value** beside the path, or choose them in the
   **More** menu.

The text goes to the system clipboard. A copied object or array uses compact
JSON without JSONC comments. Copying the JSON Lines root produces a JSON array
of records. **Copy value** refuses a value whose display was cut short; select a
smaller entry first.

In iOS 1.1.0, in development, **Copy Value** copies the layout shown in
**Selected Value**, which is indented unless you
[choose Compact](#choose-a-layout-for-the-selected-value-ios-110-in-development).
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [copy_path, copy_value]; platform/ios/PlainJSON/UI/PathBar.swift; platform/ios/PlainJSON/UI/ViewerScreen.swift [copyPath, copyValue]; platform/ios/PlainJSON/Application/ViewerModel.swift [copyPath, copyValue, valueLayout]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView] -->

### Find text

1. Open the search field: on Windows, choose **Edit → Find…** or press
   **Ctrl+F**; on iOS, tap the magnifying glass beside the text tabs or choose
   **More → Find**.
1. Enter your search text.
1. Press **Enter** or **F3**, or choose **Find next**, on Windows. On iOS, tap
   **Find Next** or the keyboard's search key.

Search covers the active text tab, ignores upper and lower case, and wraps at
its end. It covers displayed text only. On iOS, **Filter Records…** searches a
whole JSON Lines file; see
[Work with JSON Lines records on iOS](#work-with-json-lines-records-on-ios).
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [_edit_menu]; platform/windows/plain_json/ui/gui/views/text.py [find_next]; platform/ios/PlainJSON/UI/TextPanel.swift [findBar]; platform/ios/PlainJSON/UI/ViewerScreen.swift [showFind]; platform/ios/PlainJSON/Application/ViewerModel.swift [findNext] -->

### Reload or cancel a file

To reread the current file after editing it in another application, choose
**File → Reload** or press **Ctrl+R** on Windows, or tap **Reload** on iOS.

While a file is opening, you can cancel it. **File → Cancel load** on Windows
discards the result after the current read finishes. On iOS, **Cancel Load**
(the × button, shown in place of **Reload**) stops the read, and it also stops
a record search. In each case the previous document stays open.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py [reload_file, cancel_load, finish_load]; platform/ios/PlainJSON/UI/ViewerScreen.swift [toolbarContent]; platform/ios/PlainJSON/Application/ViewerModel.swift [reload, cancelLoad] -->

### Work with JSON Lines records on iOS

The iOS app has extra commands for the records of an open `.jsonl` or
`.ndjson` file, under **Records** in the **More** menu.

| Command | What it does |
| --- | --- |
| **Go to Record…** | Shows and selects the record with the number you enter. Records are numbered from 0, so enter 0 for the first record and 9 for the tenth. Tap **Load Previous 200** or **Load Next 200** to see the records around it. |
| **Filter Records…** | Keeps only the records that contain your text. It searches every record as written, ignoring upper and lower case, and the message line shows how many match. Records keep their original numbers. |
| **Clear Filter** | Shows all records again. It appears while a filter is on. |
| **Record Fields…** | Lists each top-level field, how many records have it, and the JSON types it holds, most common first. |

Without full access, these commands cover the 50 records in the preview. With
full access, they cover the whole file.
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent, Go to Record, Filter Records]; platform/ios/PlainJSON/Application/ViewerModel.swift [goToRecord, filterRecords, clearRecordFilter]; platform/ios/PlainJSON/UI/RecordFieldsView.swift; platform/ios/PlainJSON/Domain/FieldSummary.swift; platform/ios/PlainJSON/UI/HelpView.swift [HelpView] -->

### Choose a layout for the selected value (iOS 1.1.0, in development)

iOS 1.1.0 shows the selected value indented, one entry to a line, and lets you
switch to a compact layout. Version 1.0.0 on the App Store shows it as compact
JSON and has no **Layout** button.

1. Open the **Selected Value** tab.
1. Tap the **Layout** button beside the tabs.
1. Choose **Indented** or **Compact**. **Compact** keeps a value on one line.

**Copy Value** copies the layout you see, and **Share Formatted Copy…** uses
it for the whole document. The choice lasts until you close the app.
<!-- Verified from: platform/ios/PlainJSON/UI/TextPanel.swift [Layout]; platform/ios/PlainJSON/Application/ViewerModel.swift [valueLayout, setValueLayout]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; public App Store page apps.apple.com/us/app/plain-json/id6837601261 [Version 1.0.0, checked 2026-12-07] -->

### Share a formatted copy (iOS 1.1.0, in development)

**Share Formatted Copy…** writes the whole document as a new JSON file and
hands it to the share sheet. The file you opened is not changed.

1. Open the file, and choose **Indented** or **Compact** on the
   **Selected Value** tab if you want a different layout.
1. Choose **More → Share Formatted Copy…**.
1. In the share sheet, save the copy to Files or send it to another app.

The copy is named after your file with `-formatted.json` at the end, so
`inventory.json` becomes `inventory-formatted.json`. It is always JSON: a JSON
Lines file becomes one array of records, and JSON with Comments comments are
left out. The 200,000-character display limit does not apply to it. Without
full access, the copy of a JSON Lines file holds the 50 records in the
preview.

The app deletes its own temporary copy when sharing ends. A file that has
errors cannot be shared this way until it is fixed.
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent, formattedCopyBinding]; platform/ios/PlainJSON/Application/ViewerModel.swift [shareFormattedCopy, discardFormattedCopy]; platform/ios/PlainJSON/Adapters/FormattedExport.swift [fileName, write, remove]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView, PrivacyView] -->

### Check a file for problems (iOS 1.1.0, in development)

**Check File…** reads the open file again and lists what is wrong or risky in
it.

1. Open the file.
1. Choose **More → Check File…**. The **Check File** screen lists each problem
   with its line and column, or shows **No Problems Found**.
1. Tap a problem to see its place highlighted in **Original Source**.
1. Fix the file in another app, tap **Reload**, and check again.

Problems come in two kinds:

- **Errors** make a file invalid for its format, such as a missing comma, a
  duplicate key, or a blank line in a JSON Lines file.
- **Warnings** mark valid JSON that some programs read differently.

| Warning | What it means |
| --- | --- |
| **Integer beyond 9,007,199,254,740,991 (2^53 - 1). Some programs round it.** | The whole number is too large for programs that keep numbers in double precision. |
| **Number too large for double precision. Some programs read it as infinity.** | The number is beyond the range of double precision. |
| **Empty key. Some programs cannot read a field with no name.** | An object has a field whose name is `""`. |
| **Half of a surrogate pair on its own. It is shown as U+FFFD.** | A `\u` escape in a string holds half of a two-part character. |
| **This record is not an object, unlike other records in the file.** | A JSON Lines file mixes objects with other values. |

A JSON or JSON with Comments file lists only its first syntax error, with the
duplicate keys and warnings before it, because the text after a syntax error
cannot be read reliably. A JSON Lines file is checked a line at a time, so
every bad record is listed. A check lists at most 500 problems. Without full
access, a JSON Lines check covers the 50 records in the preview.
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [checkFile, showFinding]; platform/ios/PlainJSON/UI/ProblemsView.swift; platform/ios/PlainJSON/Application/DocumentChecker.swift [check]; platform/ios/PlainJSON/Domain/DocumentCheck.swift; platform/ios/PlainJSON/Domain/JSONParser.swift; platform/ios/PlainJSON/Domain/Finding.swift [FindingList.limit]; platform/ios/PlainJSON/Application/ViewerModel.swift [checkFile, showFinding]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView] -->

### View a file that has errors (iOS 1.1.0, in development)

In iOS 1.1.0, a file that can be read but has errors opens as text only.
Version 1.0.0 on the App Store does not open such a file: the message line
gives the reason, and any document that was already open stays visible.

1. Open the file. In place of the tree, the screen shows
   **This File Has Problems**.
1. Tap **Show Problems** to list the errors and warnings.
1. Tap a problem, or open **Original Source**, to read the file's text.
1. Fix the file in another app, then tap **Reload**.

While a file has errors it has no tree, path, or selected value, so
**Copy Path**, **Copy Value**, **Collapse All**, and
**Share Formatted Copy…** are unavailable. **Find** and **Check File…** still
work.
<!-- Verified from: platform/ios/PlainJSON/Application/ViewerModel.swift [open, showInvalid, hasTree]; platform/ios/PlainJSON/UI/TreePanel.swift [emptyState]; platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent, showProblems]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; public App Store page apps.apple.com/us/app/plain-json/id6837601261 [Version 1.0.0, checked 2026-12-07] -->

### Unlock full access

Full access is a paid, one-time purchase with no subscription, and it does not
expire. On iOS it is a **$9.99** (US) In-App Purchase through the App Store,
which may show the price in your currency. On Windows, which is in
development, it will be a **$19.99** license key; license keys are not on sale
yet.

| | Without full access | Full access |
| --- | --- | --- |
| `.json` | Full file, up to 20 MiB | Full file, no size limit |
| `.jsonl`, `.ndjson` | First 50 records | Full file, no size limit |
| `.jsonc` on iOS | Full file, up to 20 MiB | Full file, no size limit |
| `.jsonc` on Windows (in development) | First 50 lines, top-level keys only | Full file, no size limit |

In a JSON with Comments preview on Windows, nested objects and arrays appear
as locked rows that show their size but not their contents. A message above
the tree appears whenever a preview leaves part of a file out.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/windows/plain_json/premium/preview.py; platform/windows/plain_json/premium/documents.py; app registry dev-docs/APPS.md [Published Apps: Windows Code]; platform/ios/PlainJSON/Application/DocumentLoader.swift [load, readSource, previewRecords]; platform/ios/PlainJSON/Adapters/DocumentFiles.swift [defaultLimit]; platform/ios/PlainJSON/UI/UnlockView.swift; public App Store page apps.apple.com/us/app/plain-json/id6837601261 [In-App Purchases: Full Access $9.99, checked 2026-12-07] -->

To unlock on iOS:

1. Choose **More → Unlock Full Access…**.
1. Tap **Unlock for** and the price, then confirm the purchase in the App
   Store sheet.

The purchase stays with your Apple Account and keeps working offline. On
another device signed in to the same Apple Account, tap **Restore Purchases**
on the **Full Access** screen if it does not unlock by itself. A purchase that
needs approval, such as Ask to Buy, unlocks full access when it is approved.

To unlock on Windows, choose **Help → Enter license key…**, paste your key,
and choose **OK**. Plain JSON checks the key on your computer without going
online, and your key holds no personal details.

After unlocking, the open file reloads in full.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [enter_license]; platform/windows/plain_json/premium/licensing.py; platform/windows/plain_json/ui/gui/views/window.py [apply_license]; platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent]; platform/ios/PlainJSON/UI/UnlockView.swift; platform/ios/PlainJSON/Premium/FullAccess.swift [FullAccess, PurchaseOutcome]; platform/ios/PlainJSON/Application/ViewerModel.swift [setFullAccess] -->

### Read the privacy summary on iOS

Choose **More → Privacy** to read what the app reads, stores, and sends: your
files, the full access purchase, feedback, and removing data. At the end,
**Privacy Policy** opens the policy on the Plain Text Office website, and
**Contact Plain Text Office** opens the contact form in your browser.
<!-- Verified from: platform/ios/PlainJSON/UI/HelpView.swift [PrivacyView]; platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent, openContactForm]; platform/ios/PlainJSON/Application/Feedback.swift [Links] -->

## Settings and Preferences

Not Applicable.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py; platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent]; platform/ios/PlainJSON/Application/ViewerModel.swift [valueLayout] -->

## Importing and Exporting

### Supported file formats

Plain JSON opens these formats. It never changes the files you open. On
Windows and in iOS 1.0.0 it never writes files, so there is no export; use
**Copy value** to take a value elsewhere. iOS 1.1.0, in development, adds
[Share a formatted copy](#share-a-formatted-copy-ios-110-in-development),
which writes a new JSON file and leaves yours as it is.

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
<!-- Verified from: platform/windows/plain_json/domains/documents/parsing.py; platform/windows/plain_json/premium/parsing.py; platform/windows/plain_json/premium/comments.py; platform/windows/plain_json/adapters/document_files.py; platform/ios/PlainJSON/Domain/JSONParser.swift; platform/ios/PlainJSON/Domain/JSONCMasking.swift; platform/ios/PlainJSON/Domain/DocumentParsing.swift [splitLines]; platform/ios/PlainJSON/Domain/JSONValue.swift; platform/ios/PlainJSON/Adapters/DocumentFiles.swift [format, decodeUTF8]; platform/ios/PlainJSON/Adapters/FormattedExport.swift -->

### Size and display limits

- Without full access, files may be up to **20 MiB**. JSON Lines previews are
  the exception: they read only the start of the file, so any size can be
  previewed.
- With full access on iOS, JSON Lines files of any size open. Plain JSON
  checks every record once while opening, then keeps only the records on
  screen in memory, so a very large file takes longer to open but does not run
  out of memory.
- For other files with full access on iOS, and for all files with full access
  on Windows, the size limit is your device's memory. On Windows, Plain JSON
  loads the whole document into memory, so a log-style file can need about
  **12 times its size** in memory: about 1.3 GiB for a 100 MiB file. A file
  that does not fit shows an error.
- The text panels show at most **200,000 characters**. Shortened text is
  labeled. **Find** covers displayed text only.
- Very deep nesting is rejected with a readable error.
<!-- Verified from: platform/windows/plain_json/adapters/document_files.py; platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/ios/PlainJSON/Adapters/DocumentFiles.swift [readSource, readLines]; platform/ios/PlainJSON/Adapters/StreamedRecords.swift; platform/ios/PlainJSON/Application/DocumentLoader.swift; platform/ios/PlainJSON/Domain/Presentation.swift [previewLimit]; platform/ios/PlainJSON/Domain/JSONParser.swift [maxNestingDepth]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView] -->

## Commands and Shortcuts

### iOS toolbar and More menu commands

The iOS app has no keyboard shortcuts of its own.

| Where | Command | What it does |
| --- | --- | --- |
| Toolbar | **Open** | Open a supported file |
| Toolbar | **Reload** | Reread the current file |
| Toolbar | **Cancel Load** | Stop a load or record search; shown in place of **Reload** while one runs |
| More | **Open Sample** | Open a bundled example file |
| More | **Copy Path** | Copy the selected path |
| More | **Copy Value** | Copy the selected value as JSON |
| More | **Find** | Show the search field |
| More | **Collapse All** | Fold the tree |
| More | **Share Formatted Copy…** (iOS 1.1.0, in development) | Share the whole document as a new JSON file |
| More | **Check File…** (iOS 1.1.0, in development) | List the file's errors and warnings |
| More, under **Records** | **Go to Record…**, **Filter Records…**, **Clear Filter**, **Record Fields…** | Work with the records of a JSON Lines file |
| More | **Unlock Full Access…** | Buy or restore full access; hidden once it is unlocked |
| More | **Using Plain JSON** | Open the offline guide |
| More | **Send Feedback** | Report a bug or request a feature |
| More | **Privacy** | Read the privacy summary |
| More | **About Plain JSON** | Describe the app and show its version |
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [toolbarContent, menuContent]; platform/ios/PlainJSON/UI/SampleMenu.swift -->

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

| Platform | What the app stores |
| --- | --- |
| iOS | Nothing of its own. The App Store keeps the full access purchase with your Apple Account. In iOS 1.1.0, in development, **Share Formatted Copy…** writes a temporary copy for the share sheet and deletes it when sharing ends. |
| Windows (in development) | `license.key`, once you enter a license key, in the `data` folder under `%LOCALAPPDATA%/plain-json/`, and log files in its `logs` folder. A portable build keeps these under a `plain-json-data` folder beside the program. |

Do not edit the Windows files by hand.
<!-- Verified from: platform/windows/plain_json/config/path_handler.py [resolve_storage, DATA_DIR, LOGS_DIR]; platform/windows/plain_json/premium/licensing.py; platform/windows/plain_json/config/logging/log_config.py; platform/ios/PlainJSON/Premium/FullAccess.swift; platform/ios/PlainJSON/Adapters/FormattedExport.swift [write, remove, removeAll]; platform/ios/PlainJSON/PlainJSONApp.swift [init]; platform/ios/PlainJSON/UI/HelpView.swift [PrivacyView] -->

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| **Files up to 20 MiB open without unlocking…** (Windows: **…without a license…**) | The file is larger than 20 MiB and full access is not unlocked | Unlock full access, or open a smaller file. |
| **The file is not UTF-8. Convert its encoding and try again.** | The file uses another text encoding | Save the file as UTF-8 and open it again. |
| **Duplicate object key** or another parse error above the tree | The file is not valid for its format | Fix the file, using the line in the message when it gives one, then choose **Reload**. |
| **The first line is over 20 MiB, so it cannot be previewed.** | A JSON Lines preview cannot read a line that long | Unlock full access to open the whole file. |
| **This file is too large for this computer's available memory.** (Windows) | The whole document does not fit in memory | Close other apps, or open a smaller file. |
| **Copy value** does not copy | The selected value is too long to show in full | Select a smaller entry first. |
| **That license key is not valid. Check that you pasted it all.** (Windows) | The key was pasted incompletely or changed | Paste the whole key again. |
| **Choose a .json, .jsonl, .ndjson, or .jsonc file.** (iOS) | The file's name ends in another extension | Rename the file with the extension that matches its format, then open it again. |
| **This File Has Problems** (iOS 1.1.0, in development) | The file was read but is not valid for its format | Tap **Show Problems**, fix the file in another app, then tap **Reload**. |
| **Line … is past the text shown here.** (iOS 1.1.0, in development) | The problem is beyond the 200,000 characters that **Original Source** shows | Open the file in another app and go to that line. |
| **This record could not be read. The file may have changed; choose Reload.** (iOS) | The JSON Lines file changed while it was open | Tap **Reload**. |
| **The App Store is not available right now.** (iOS) | The App Store cannot be reached | Check your connection, then tap **Try Again**. |
| **Your purchase could not be verified. Tap Restore Purchases to try again.** (iOS) | The App Store could not confirm the purchase on this device | Choose **More → Unlock Full Access…**, then tap **Restore Purchases**. |
| **No full access purchase was found for this Apple Account.** (iOS) | The device is signed in to an Apple Account that has not bought full access | Sign in to the Apple Account that bought it, then tap **Restore Purchases**. |
| **Your purchase is waiting for approval.** (iOS) | The purchase needs approval, such as Ask to Buy | Wait; full access starts when it is approved. |
<!-- Verified from: platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/adapters/document_files.py; platform/windows/plain_json/domains/documents/parsing.py; platform/windows/plain_json/premium/licensing.py; platform/windows/plain_json/ui/gui/views/actions.py [copy_value]; platform/ios/PlainJSON/Application/DocumentLoader.swift [readSource]; platform/ios/PlainJSON/Adapters/DocumentFiles.swift [format, readLines, decodeUTF8]; platform/ios/PlainJSON/Domain/JSONParser.swift; platform/ios/PlainJSON/Application/ViewerModel.swift [open, copyValue, showFinding]; platform/ios/PlainJSON/UI/TreePanel.swift [emptyState]; platform/ios/PlainJSON/Adapters/StreamedRecords.swift [unreadableRecord]; platform/ios/PlainJSON/UI/UnlockView.swift; platform/ios/PlainJSON/Premium/FullAccess.swift [PurchaseOutcome, restore] -->

## FAQ

**Can Plain JSON change my files?** No. It only reads them, and it keeps no
copies. In iOS 1.1.0, in development, **Share Formatted Copy…** gives you a
separate new file and deletes its own temporary copy when sharing ends.
<!-- Verified from: platform/windows/plain_json/application/documents.py; platform/windows/plain_json/adapters/document_files.py; platform/ios/PlainJSON/Adapters/DocumentFiles.swift; platform/ios/PlainJSON/Adapters/FormattedExport.swift; platform/ios/PlainJSON/UI/HelpView.swift [PrivacyView] -->

**Why does the first record have number 0?** Arrays and JSON Lines records are
numbered from zero, as in most programming tools. Error messages for JSON Lines
use line numbers starting at 1.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView] -->

**Is full access a subscription?** No. It is a one-time purchase that does not
expire.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/windows/plain_json/premium/licensing.py; platform/ios/PlainJSON/UI/UnlockView.swift -->

**Does full access on iOS come back after I reinstall the app or change
devices?** Yes. The purchase stays with your Apple Account. If it does not
unlock by itself, tap **Restore Purchases** on the **Full Access** screen.
<!-- Verified from: platform/ios/PlainJSON/UI/HelpView.swift [HelpView, PrivacyView]; platform/ios/PlainJSON/UI/UnlockView.swift; platform/ios/PlainJSON/Premium/FullAccess.swift [restore] -->

## Feedback

Send bug reports and feature requests by email to
<feedback@plaintxtoffice.com> or through the contact form at
<https://plaintxtoffice.com/contact/>. Each app also has a command that
prepares the email for you:

| Platform | How to open feedback |
| --- | --- |
| iOS | Choose **More → Send Feedback**. |
| Windows (in development) | Choose **Help → Send Feedback…**. |

Choose **Report a Bug** or **Request a Feature**. Your email app opens a
message to <feedback@plaintxtoffice.com> with the app version filled in,
along with the Windows version on Windows, or the build number, iOS version,
and device model on iOS. **Open Contact Form** opens the contact form in your
browser. Nothing is sent until you send it.

On iOS, you can change or remove anything in the message before you send it.
If no email app is set up, the address is copied to the clipboard instead, and
if no browser can open the contact form, its link is copied. If you attach a
file, remove anything private from it first.
<!-- Verified from: platform/windows/plain_json/ui/gui/feedback.py [add_feedback_action, FeedbackDialog]; platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent, sendFeedback, openContactForm]; platform/ios/PlainJSON/UI/FeedbackView.swift; platform/ios/PlainJSON/Application/Feedback.swift [Links, FeedbackEmail]; platform/ios/PlainJSON/Application/ViewerModel.swift [emailUnavailable, browserUnavailable] -->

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
| License key | The text you enter to unlock full access on Windows. |
| Layout | How **Selected Value** and a formatted copy arrange JSON on iOS: **Indented**, one entry to a line, or **Compact**, on one line. |
| Error | A problem that makes a file invalid for its format, as listed by **Check File…** on iOS. |
| Warning | Something in a valid file that some programs read differently, as listed by **Check File…** on iOS. |
| MiB | Mebibyte, 1,048,576 bytes. |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/ios/PlainJSON/UI/TextPanel.swift; platform/ios/PlainJSON/Domain/Finding.swift -->

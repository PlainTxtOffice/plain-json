---
last_updated: 2026-12-18
version: 7.1.0
product_versions:
  android: "1.2.0"
  ios: "1.2.0"
  windows: "0.3.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

PlainJSON is a read-only viewer for JSON, JSON Lines, and JSON with Comments
files. It is for anyone who needs to look inside a data file, a log, or a
configuration file without risking changes to it. Files are read locally and
are never edited by the viewer.

PlainJSON has apps for iPhone and iPad (iOS) and for Android, with touch
interfaces, and a Windows desktop app.

- The iOS app is on the App Store.
- The Android app is on Google Play.
- The Windows app is on the Microsoft Store, with full access, and is also a
  signed installer on GitHub, with the standard features.

This manual describes iOS 1.2.0, Android 1.2.0, and the Windows desktop app.
<!-- Verified from: public App Store page apps.apple.com/us/app/plain-json/id6837601261 [Version 1.2.0, checked 2026-12-17 by the PlainJSON session]; public Google Play page play.google.com/store/apps/details?id=com.plaintxtoffice.plainjson [Version 1.2.0, checked 2026-12-17 by the PlainJSON session]; public Microsoft Store page apps.microsoft.com/detail/9PC1SWFKVB5K; platform/ios/PlainJSON.xcodeproj/project.pbxproj [MARKETING_VERSION, TARGETED_DEVICE_FAMILY]; platform/android/app/build.gradle.kts [applicationId, versionName]; github.com/PlainTxtOffice/plain-json/releases/latest; platform/windows/pyproject.toml [version]; platform/windows/plain_json/application/edition.py -->

JSON files open in full up to 20 MiB. Other formats are paid in part: without
full access, JSON Lines files show their first 50 records, and on Windows JSON
with Comments files show a preview. Full access is a paid, one-time purchase:
an In-App Purchase on iOS, a purchase through Google Play on Android, and on
Windows the Microsoft Store version. See
[Unlock full access](#unlock-full-access).
<!-- Verified from: platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/application/edition.py [has_full_access]; platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/ios/PlainJSON/Application/DocumentLoader.swift; platform/ios/PlainJSON/UI/UnlockView.swift -->

## Installation and Setup

### Install the app

#### Install on iOS

PlainJSON for iPhone and iPad is on the App Store. It requires iOS 26.0 or
iPadOS 26.0 or later.

1. On your iPhone or iPad, open
   [PlainJSON on the App Store](https://apps.apple.com/us/app/plain-json/id6837601261),
   or search the App Store for **PlainJSON**.
1. Tap **Get**, or the download button if you had the app before.

No account or initial configuration is required.

The App Store also offers the app on a Mac with Apple silicon and macOS 26.0
or later, where it runs as the iPad app. Apple lists it there as "Designed for
iPad. Not verified for macOS."
<!-- Verified from: public App Store page apps.apple.com/us/app/plain-json/id6837601261 [Compatibility, checked 2026-12-07; Version 1.2.0, checked 2026-12-17 by the PlainJSON session]; platform/ios/PlainJSON.xcodeproj/project.pbxproj [IPHONEOS_DEPLOYMENT_TARGET, TARGETED_DEVICE_FAMILY] -->

#### Install on Android

PlainJSON for Android is on Google Play. It requires Android 7.0 or later.

1. On your Android device, open
   [PlainJSON on Google Play](https://play.google.com/store/apps/details?id=com.plaintxtoffice.plainjson),
   or search Google Play for **PlainJSON**.
1. Tap **Install**.
<!-- Verified from: public Google Play page play.google.com/store/apps/details?id=com.plaintxtoffice.plainjson [listed, checked 2026-12-14]; platform/android/app/build.gradle.kts [applicationId, minSdk 24] -->

#### Install on Windows from the Microsoft Store

The Microsoft Store version is a one-time purchase with full access, and the
Microsoft Store updates it automatically.

1. Open
   [PlainJSON on the Microsoft Store](https://apps.microsoft.com/detail/9PC1SWFKVB5K),
   or search the Microsoft Store app for **PlainJSON**.
1. Choose the purchase button and confirm the purchase.
1. When the download finishes, choose **Open**, or open **PlainJSON** from the
   Start menu. The window shows **Open a JSON file to begin.**

To uninstall, open Windows **Settings → Apps → Installed apps**, choose the
**…** button beside **PlainJSON**, then **Uninstall**. Windows removes the
app's settings and logs with it.
<!-- Verified from: public Microsoft Store page apps.microsoft.com/detail/9PC1SWFKVB5K [listed, checked 2026-12-17 by the PlainJSON session]; platform/windows/plain_json/application/edition.py [has_full_access] -->

#### Install on Windows from GitHub

The installer on GitHub has the standard features; see
[Unlock full access](#unlock-full-access). It requires 64-bit Windows 10
version 1809 or later, or Windows 11.

1. Open the
   [latest PlainJSON release on GitHub](https://github.com/PlainTxtOffice/plain-json/releases/latest).
1. Under **Assets**, download `plain-json-setup.exe`.
1. Open `plain-json-setup.exe`. When Windows asks whether to allow the app to
   make changes, choose **Yes**, because the installer adds PlainJSON for
   every user of the PC.
1. Follow the installer's steps, then choose **Finish**.
1. Open **PlainJSON** from the Start menu. The window shows
   **Open a JSON file to begin.**

The installer puts PlainJSON in
`C:\Program Files\Plain Text Office\PlainJSON` and adds a Start menu
shortcut. The installer is signed by Plain Text Office LLC, and the release's
`SHA256SUMS` file lists its checksum. Installing a newer version over an older
one replaces it and keeps your settings.

To uninstall, open Windows **Settings → Apps → Installed apps**, choose the
**…** button beside **PlainJSON**, then **Uninstall**. Your settings and logs
stay; see [Your Data Files](#your-data-files).
<!-- Verified from: GitHub release windows-v0.2.0 [plain-json-setup.exe, SHA256SUMS]; platform/windows/dev-docs/packaging/advanced_installer/plain-json.aip [ALLUSERS, SHORTCUTDIR, APPDIR]; .agents/umem windows-packaging; PySide6 6.8 Windows minimum -->

## Starting the Program

### Launch and close the app

#### Start on iOS

Open **PlainJSON** from the Home Screen, or open a `.json`, `.jsonl`, `.ndjson`,
or `.jsonc` file in PlainJSON from another app, such as Files. With no file
open, the screen shows **No File Open** with **Open File**, **Open Sample**, and
**Send Feedback** buttons. On iPad, each window can show a different file. Close
the app the way you close any iOS app.
<!-- Verified from: platform/ios/PlainJSON/PlainJSONApp.swift [onOpenURL, ViewerWindow]; platform/ios/PlainJSON/Info.plist [CFBundleDocumentTypes]; platform/ios/PlainJSON.xcodeproj/project.pbxproj [INFOPLIST_KEY_UIApplicationSupportsMultipleScenes]; platform/ios/PlainJSON/UI/TreePanel.swift [noFileState] -->

#### Start on Android

Open **PlainJSON** from your apps. With no file open, the screen shows
**No File Open** with **Open File**, **Open Sample**, and **Send Feedback**
buttons. Close the app the way you close any Android app.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [opening screen] -->

#### Start on Windows

Open **PlainJSON** from the Start menu. The window shows
**Open a JSON file to begin.** A file named on the command line opens right
away; see [Windows terminal options](#windows-terminal-options).
The status bar, the strip along the bottom of the window, has a
**Send Feedback…** button at its right end.

To quit, choose **File → Exit** (**Ctrl+Q**) or close the window. If a file is
still being read, PlainJSON waits for the read to finish before it closes.
<!-- Verified from: platform/windows/plain_json/main.py [main]; platform/windows/plain_json/ui/gui/views/window.py [ViewerWindow.__init__ message, feedback_button, closeEvent]; platform/windows/plain_json/ui/gui/views/actions.py [_file_menu] -->

## Getting Around

### Find your way around the viewer

The viewer has three areas:

- A message line above the tree shows the open file, preview notices, and
  errors.
- The tree lists the document's objects, arrays, and values. Each row shows
  the key or index, the JSON type, and a short value preview.
- The text panel has two tabs. **Original Source** shows the file's text,
  including comments. **Selected Value** shows the selected entry as JSON.
- The path bar shows where the selected entry is. It is above the text tabs on
  Windows and above the tree on iOS and Android.

On Windows, the tree and the text panel appear side by side, and you can drag
the divider between them. On iPad and other wide screens, they also appear
side by side. On iPhone and Android phones, switch between **Tree** and
**Source & Value**, or tap **View** next to the path to see the selected
value.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py; platform/windows/plain_json/ui/gui/views/text.py; platform/ios/PlainJSON/UI/ViewerScreen.swift [compactLayout, wideLayout, MessageBanner]; platform/ios/PlainJSON/UI/TreePanel.swift; platform/ios/PlainJSON/UI/TextPanel.swift; platform/ios/PlainJSON/UI/PathBar.swift; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [Tree, Source & Value, View] -->

Commands are in these places:

| Platform | Where commands are |
| --- | --- |
| iOS | **Open** (the folder button), **Reload**, and **Settings** (the gear button) in the toolbar, and the **More** menu (the … button) for most other commands |
| Android | **Open**, **Reload**, and **Menu** at the top of the screen; **Settings** is the last command in **Menu** |
| Windows | The **File**, **Edit**, **View**, and **Help** menus, and **Send Feedback…** in the status bar |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py; platform/windows/plain_json/ui/gui/views/window.py [feedback_button]; platform/ios/PlainJSON/UI/ViewerScreen.swift [toolbarContent, menuContent]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [top bar, DropdownMenu] -->

### Get help in the app

**Using PlainJSON** opens an offline guide to navigation, formats, and
limits; on Windows it also covers shortcuts and settings. The **About** screen
shows the app icon, the app name, and the version, then links to the app's
web pages.

| Platform | Open the guide | Open About |
| --- | --- | --- |
| iOS | **More → Using PlainJSON** | Tap **Settings** (the gear button), then **About** |
| Android | **Menu → Using PlainJSON…** | **Menu → Settings → About** |
| Windows | **Help → Using PlainJSON…** or **F1** | **Help → About PlainJSON…**, or **About PlainJSON…** in the **Settings** window |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py; platform/windows/plain_json/ui/gui/views/actions.py [show_help, show_about]; platform/windows/plain_json/ui/gui/settings_dialog.py [SettingsDialog]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/ios/PlainJSON/UI/SettingsView.swift [SettingsView, AboutView]; platform/ios/PlainJSON/UI/ViewerScreen.swift [toolbarContent, menuContent]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [DropdownMenu]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/Settings.kt [SettingsScreen] -->

The **About** screen lists these links, in this order:

- **Website**, the PlainJSON page on the Plain Text Office website
- **Privacy Policy**, the PlainJSON privacy policy
- **Terms of Service**, the PlainJSON terms of service
- **User Manual**, this manual on GitHub
- **Send Feedback**, the feedback screen described in [Feedback](#feedback)

Each web link opens in your browser. On iOS and Android, the version line also
shows the build number in parentheses. On Windows, **Close** closes the
window.
<!-- Verified from: platform/ios/PlainJSON/UI/SettingsView.swift [AboutView]; platform/ios/PlainJSON/Application/Feedback.swift [Links, AboutLink]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/About.kt [AboutLink, aboutVersion, AboutScreen]; platform/windows/plain_json/ui/gui/about.py [LINKS, version_text, AboutDialog] -->

## Everyday Tasks

### Open a file

1. Choose the open command for your platform:
   - On iOS, tap **Open** (the folder button), or **Open File** on the first
     screen.
   - On Android, tap **Open**, or **Open File** on the first screen.
   - On Windows, choose **File → Open…** or press **Ctrl+O**.
1. Pick a `.json`, `.jsonl`, `.ndjson`, or `.jsonc` file.

The tree shows the document. If the file cannot be read, the message line
explains why, and any document that was already open stays visible.

On Windows, you can also right-click a file in File Explorer and choose
**Open with → PlainJSON**. If PlainJSON isn't listed, select **Choose another
app** and look for **PlainJSON**. Choose **Just once** to keep your current
default app or **Always** to use PlainJSON for that file type.

If PlainJSON is already open, drag one file from File Explorer onto the
window. The file stays in its original folder. Wait for the current file to
finish opening before you drop another one.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py [dropped_file, dragEnterEvent, dropEvent]; platform/windows/plain_json/ui/gui/views/help.py [_GUIDE_START]; platform/windows/dev-docs/packaging/advanced_installer/plain-json.aip [OpenWith]; platform/windows/scripts/msix/build_msix.ps1 [windows.fileTypeAssociation] -->

On iOS and Android, **Open Sample** on the first screen, and on iOS also in
the **More** menu, opens a bundled example of each format: **Inventory (JSON)**,
**Settings (JSON with Comments)**, **Event Log (JSON Lines)**, and
**Order with Problems (JSON)**, a file with one error and two warnings for
trying [Check File](#check-a-file-for-problems-on-ios-and-android).
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/application/SampleFile.kt; platform/windows/plain_json/ui/gui/views/window.py [open_file, show_error]; platform/ios/PlainJSON/UI/ViewerScreen.swift [fileImporter, toolbarContent]; platform/ios/PlainJSON/Application/ViewerModel.swift [open]; platform/ios/PlainJSON/UI/SampleMenu.swift; platform/ios/PlainJSON/Application/SampleFile.swift; platform/ios/PlainJSON/Samples/order-problems.json -->

### Browse the tree

1. Expand objects and arrays in the tree. On iOS, tapping an object or array
   selects it and expands or collapses it.
1. Select an entry to see its path in the path bar and its JSON in the
   **Selected Value** tab.
1. To reveal more children of a large object or array, use the
   **Load next 200** row (iOS: **Load Next 200**): on Windows, double-click
   it, or select it and press **Enter**; on iOS, tap it.
1. To fold the tree, choose **View → Collapse All** on Windows or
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
1. Choose **Edit → Copy Path** or **Edit → Copy Value** on Windows. On iOS
   and Android, tap **Copy Path** or **Copy Value** beside the path, or
   choose them in the **More** menu (iOS) or **Menu** (Android).

The text goes to the system clipboard. A copied object or array uses compact
JSON without JSONC comments. Copying the JSON Lines root produces a JSON array
of records. **Copy Value** refuses a value whose display was cut short; select
a smaller entry first. On Windows, it copies nothing from a value that a
preview leaves out.

On iOS and Android, **Copy Value** copies the layout shown in
**Selected Value**, which is indented unless you
[choose Compact](#choose-a-layout-for-the-selected-value-on-ios-and-android).
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [copy_path, copy_value]; platform/ios/PlainJSON/UI/PathBar.swift; platform/ios/PlainJSON/UI/ViewerScreen.swift [copyPath, copyValue]; platform/ios/PlainJSON/Application/ViewerModel.swift [copyPath, copyValue, valueLayout]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView] -->

### Find text

1. Open the search field: on Windows, choose **Edit → Find…** or press
   **Ctrl+F**; on iOS, tap the magnifying glass beside the text tabs or choose
   **More → Find**; on Android, choose **Menu → Find…**.
1. Enter your search text.
1. Press **Enter** or **F3**, or choose **Find Next**, on Windows. On iOS and
   Android, tap **Find Next**, or on iOS the keyboard's search key.

Search covers the active text tab, ignores upper and lower case, and wraps at
its end. It covers displayed text only. On iOS and Android,
**Filter Records…** searches a whole JSON Lines file; see
[Work with JSON Lines records on iOS and Android](#work-with-json-lines-records-on-ios-and-android).
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [_edit_menu]; platform/windows/plain_json/ui/gui/views/text.py [find_next]; platform/ios/PlainJSON/UI/TextPanel.swift [findBar]; platform/ios/PlainJSON/UI/ViewerScreen.swift [showFind]; platform/ios/PlainJSON/Application/ViewerModel.swift [findNext] -->

### Reload or cancel a file

To reread the current file after editing it in another application, choose
**File → Reload** or press **Ctrl+R** on Windows, or tap **Reload** on iOS or
Android.

While a file is opening, you can cancel it. **File → Cancel Load** on Windows
discards the result after the current read finishes. On iOS, **Cancel Load**
(the × button, shown in place of **Reload**) stops the read, and it also stops
a record search. In each case the previous document stays open.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/window.py [reload_file, cancel_load, finish_load]; platform/ios/PlainJSON/UI/ViewerScreen.swift [toolbarContent]; platform/ios/PlainJSON/Application/ViewerModel.swift [reload, cancelLoad] -->

### Work with JSON Lines records on iOS and Android

The iOS and Android apps have extra commands for the records of an open
`.jsonl` or `.ndjson` file: under **Records** in the **More** menu on iOS, and
in **Menu** on Android.

| Command | What it does |
| --- | --- |
| **Go to Record…** | Shows and selects the record with the number you enter. Records are numbered from 0, so enter 0 for the first record and 9 for the tenth. Tap **Load Previous 200** or **Load Next 200** to see the records around it. |
| **Filter Records…** | Keeps only the records that contain your text. It searches every record as written, ignoring upper and lower case, and the message line shows how many match. Records keep their original numbers. |
| **Clear Filter** | Shows all records again. It appears while a filter is on. |
| **Record Fields…** | Lists each top-level field, how many records have it, and the JSON types it holds, most common first. |

Without full access, these commands cover the 50 records in the preview. With
full access, they cover the whole file.
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent, Go to Record, Filter Records]; platform/ios/PlainJSON/Application/ViewerModel.swift [goToRecord, filterRecords, clearRecordFilter]; platform/ios/PlainJSON/UI/RecordFieldsView.swift; platform/ios/PlainJSON/Domain/FieldSummary.swift; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerMenu.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/RecordDialogs.kt -->

### Choose a layout for the selected value on iOS and Android

On iOS and Android, the selected value is shown indented, one entry to a
line, and you can switch to a compact layout.

1. Open the **Selected Value** tab.
1. On iOS, tap the **Layout** button beside the tabs. On Android, use the
   **Layout** row at the top of the tab.
1. Choose **Indented** or **Compact**. **Compact** keeps a value on one line.

**Copy Value** copies the layout you see, and **Share Formatted Copy…** uses
it for the whole document. The choice lasts until you close the app.
<!-- Verified from: platform/ios/PlainJSON/UI/TextPanel.swift [Layout]; platform/ios/PlainJSON/Application/ViewerModel.swift [valueLayout, setValueLayout]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [Layout row]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/domain/documents/Presentation.kt [ValueLayout] -->

### Share a formatted copy on iOS and Android

**Share Formatted Copy…** writes the whole document as a new JSON file and
hands it to the share sheet. The file you opened is not changed.

1. Open the file, and choose **Indented** or **Compact** on the
   **Selected Value** tab if you want a different layout.
1. Choose **More → Share Formatted Copy…** on iOS, or
   **Menu → Share Formatted Copy…** on Android.
1. In the share sheet, save the copy or send it to another app.

The copy is named after your file with `-formatted.json` at the end, so
`inventory.json` becomes `inventory-formatted.json`. It is always JSON: a JSON
Lines file becomes one array of records, and JSON with Comments comments are
left out. The 200,000-character display limit does not apply to it. Without
full access, the copy of a JSON Lines file holds the 50 records in the
preview.

On iOS, the app deletes its own temporary copy when sharing ends. Android
cannot tell when the receiving app has finished reading the copy, so it keeps
one copy in PlainJSON's private storage, where only the app you chose can read
it, and deletes it when you share the next copy or open PlainJSON again. A
file that has errors cannot be shared this way until it is fixed.
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent, formattedCopyBinding]; platform/ios/PlainJSON/Application/ViewerModel.swift [shareFormattedCopy, discardFormattedCopy]; platform/ios/PlainJSON/Adapters/FormattedExport.swift [fileName, write, remove]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/adapters/FormattedCopies.kt [fileName, write, removeAll] -->

### Check a file for problems on iOS and Android

**Check File…** reads the open file again and lists what is wrong or risky in
it.

1. Open the file.
1. Choose **More → Check File…** on iOS, or **Menu → Check File** on Android.
   The **Check File** screen lists each problem with its line and column, or
   shows **No Problems Found**.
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
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [checkFile, showFinding]; platform/ios/PlainJSON/UI/ProblemsView.swift; platform/ios/PlainJSON/Application/DocumentChecker.swift [check]; platform/ios/PlainJSON/Domain/DocumentCheck.swift; platform/ios/PlainJSON/Domain/JSONParser.swift; platform/ios/PlainJSON/Domain/Finding.swift [FindingList.limit]; platform/ios/PlainJSON/Application/ViewerModel.swift [checkFile, showFinding]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/CheckFile.kt; .agents side-session notes android-1.2.0-docs.md [same behavior as iOS] -->

### View a file that has errors on iOS and Android

On iOS and Android, a file that can be read but has errors opens as text
only.

1. Open the file. In place of the tree, the screen shows
   **This File Has Problems**.
1. Tap **Show Problems** to list the errors and warnings.
1. Tap a problem, or open **Original Source**, to read the file's text.
1. Fix the file in another app, then tap **Reload**.

While a file has errors it has no tree, path, or selected value, so
**Copy Path**, **Copy Value**, **Collapse All**, and
**Share Formatted Copy…** are unavailable. **Find** and **Check File** still
work.
<!-- Verified from: platform/ios/PlainJSON/Application/ViewerModel.swift [open, showInvalid, hasTree]; platform/ios/PlainJSON/UI/TreePanel.swift [emptyState]; platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent, showProblems]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [This File Has Problems, Show Problems]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerMenu.kt [enabled = state.hasTree] -->

### Unlock full access

Full access is a paid, one-time purchase with no subscription, and it does not
expire. On iOS it is an In-App Purchase through the App Store, which shows the
price in your currency. On Android it is a purchase through Google Play, from
**Menu → Unlock Full Access…**. On Windows, full access comes with the
[PlainJSON version on the Microsoft Store](https://apps.microsoft.com/detail/9PC1SWFKVB5K),
a one-time purchase. The installer on GitHub has the standard features, shown
under **Without full access**.

| | Without full access | Full access |
| --- | --- | --- |
| `.json` | Full file, up to 20 MiB | Full file, no size limit |
| `.jsonl`, `.ndjson` | First 50 records | Full file, no size limit |
| `.jsonc` on iOS and Android | Full file, up to 20 MiB | Full file, no size limit |
| `.jsonc` on Windows | First 50 lines, top-level keys only | Full file, no size limit |

In a JSON with Comments preview on Windows, nested objects and arrays appear
as locked rows that show their size but not their contents. A message above
the tree appears whenever a preview leaves part of a file out, and on Windows
it names the Microsoft Store version.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/windows/plain_json/premium/preview.py [_UPGRADE]; platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/application/edition.py [has_full_access]; platform/ios/PlainJSON/Application/DocumentLoader.swift [load, readSource, previewRecords]; platform/ios/PlainJSON/Adapters/DocumentFiles.swift [defaultLimit]; platform/ios/PlainJSON/UI/UnlockView.swift; public App Store page apps.apple.com/us/app/plain-json/id6837601261 [In-App Purchases: Full Access, checked 2026-12-07] -->

To unlock on iOS:

1. Choose **More → Unlock Full Access…**.
1. Tap **Unlock for** and the price, then confirm the purchase in the App
   Store sheet.

The purchase stays with your Apple Account and keeps working offline. On
another device signed in to the same Apple Account, tap **Restore Purchases**
on the **Full Access** screen if it does not unlock by itself. A purchase that
needs approval, such as Ask to Buy, unlocks full access when it is approved.

After unlocking, the open file reloads in full.
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [menuContent]; platform/ios/PlainJSON/UI/UnlockView.swift; platform/ios/PlainJSON/Premium/FullAccess.swift [FullAccess, PurchaseOutcome]; platform/ios/PlainJSON/Application/ViewerModel.swift [setFullAccess] -->

### Read the privacy policy

The PlainJSON privacy policy is on the Plain Text Office website, at
<https://plaintxtoffice.com/apps/plain-json/privacy/>. The app does not keep
a copy of it.

1. Open the **About** screen, as shown in
   [Get help in the app](#get-help-in-the-app).
1. Choose **Privacy Policy**. The policy opens in your browser.
<!-- Verified from: platform/ios/PlainJSON/Application/Feedback.swift [Links.privacyPolicy, AboutLink]; platform/ios/PlainJSON/UI/SettingsView.swift [AboutView]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/About.kt [PRIVACY_POLICY_URL, AboutLink]; platform/windows/plain_json/ui/gui/about.py [PRIVACY_URL, LINKS]; git history of platform/ios/PlainJSON/UI/HelpView.swift [PrivacyView before it was removed] -->

## Settings and Preferences

PlainJSON has one setting, **Appearance**, which chooses light or dark colors.
The **Settings** screen on iOS and Android, and the **Settings** window on
Windows, also lead to **Send Feedback** and **About**, with **About** last.

### Change the Appearance

1. Open **Settings**:
   - On iOS, tap **Settings** (the gear button) in the toolbar.
   - On Android, choose **Menu → Settings**.
   - On Windows, choose **File → Settings…** or press **Ctrl+,**.
1. Under **Appearance**, choose **System**, **Light**, or **Dark**. The app's
   colors change at once.
1. Close **Settings**: on iOS, tap **Done**; on Android, tap the back arrow; on
   Windows, choose **Close**.

Your choice is saved right away and applies each time the app starts.
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [toolbarContent]; platform/ios/PlainJSON/UI/SettingsView.swift [SettingsView]; platform/ios/PlainJSON/Application/Appearance.swift; platform/ios/PlainJSON/PlainJSONApp.swift [ViewerWindow preferredColorScheme]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [DropdownMenu Settings]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/Settings.kt [SettingsScreen]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ScreenParts.kt [SubScreen]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerViewModel.kt [setAppearance]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/MainActivity.kt [PlainJSONTheme]; platform/windows/plain_json/ui/gui/views/actions.py [_file_menu, show_settings]; platform/windows/plain_json/ui/gui/settings_dialog.py [SettingsDialog, _choose_appearance]; platform/windows/plain_json/ui/gui/app.py [run_gui] -->

### Settings reference

The setting is the same on every platform.

| Setting | What it does | Values | Default |
| --- | --- | --- | --- |
| **Appearance** | Chooses the app's colors | **System**, which follows the light or dark mode of your device or Windows; **Light**; **Dark** | **System** |

On Windows, if the choice cannot be saved, the **Settings** window shows
**Your choice applies now but couldn't be saved:** and the reason. The choice
then lasts only until you close PlainJSON.
<!-- Verified from: platform/ios/PlainJSON/Application/Appearance.swift [Appearance, init(storedValue:)]; platform/ios/PlainJSON/UI/SettingsView.swift [Appearance.colorScheme]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/config/AppSettings.kt [Appearance, AppSettings.appearance]; platform/windows/plain_json/config/settings.py [ViewerSettings, load_settings]; platform/windows/plain_json/ui/gui/settings_dialog.py [APPEARANCE_LABELS, _SAVE_FAILURE, _save]; platform/windows/plain_json/ui/gui/appearance.py [color_scheme] -->

## Importing and Exporting

### Supported file formats

PlainJSON opens these formats. It never changes the files you open. On
Windows it never writes files, so there is no export; use **Copy Value** to
take a value elsewhere. On iOS and Android,
[Share a formatted copy](#share-a-formatted-copy-on-ios-and-android) writes a
new JSON file and leaves yours as it is.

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
- With full access on iOS, JSON Lines files of any size open. PlainJSON
  checks every record once while opening, then keeps only the records on
  screen in memory, so a very large file takes longer to open but does not run
  out of memory.
- For other files with full access on iOS, and for all files with full access
  on Windows, the size limit is your device's memory. On Windows, PlainJSON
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
| Toolbar | **Settings** | Open **Appearance**, **Send Feedback**, and **About** |
| **No File Open** screen | **Open File** | Open a supported file |
| **No File Open** screen | **Open Sample** | Open a bundled example file |
| **No File Open** screen | **Send Feedback** | Report a bug or request a feature |
| More | **Open Sample** | Open a bundled example file |
| More | **Copy Path** | Copy the selected path |
| More | **Copy Value** | Copy the selected value as JSON |
| More | **Find** | Show the search field |
| More | **Collapse All** | Fold the tree |
| More | **Share Formatted Copy…** | Share the whole document as a new JSON file |
| More | **Check File…** | List the file's errors and warnings |
| More, under **Records** | **Go to Record…**, **Filter Records…**, **Clear Filter**, **Record Fields…** | Work with the records of a JSON Lines file |
| More | **Unlock Full Access…** | Buy or restore full access; hidden once it is unlocked |
| More | **Using PlainJSON** | Open the offline guide |
<!-- Verified from: platform/ios/PlainJSON/UI/ViewerScreen.swift [toolbarContent, menuContent]; platform/ios/PlainJSON/UI/TreePanel.swift [noFileState]; platform/ios/PlainJSON/UI/SampleMenu.swift -->

### Android commands

The Android app has no keyboard shortcuts of its own.

| Where | Command | What it does |
| --- | --- | --- |
| Top of the screen | **Open** | Open a supported file |
| Top of the screen | **Reload** | Reread the current file |
| Top of the screen | **Cancel Load** | Stop a load; shown in place of **Reload** while one runs |
| Top of the screen | **Menu** | Show the commands below |
| **No File Open** screen | **Open File** | Open a supported file |
| **No File Open** screen | **Open Sample** | Open a bundled example file |
| **No File Open** screen | **Send Feedback** | Report a bug or request a feature |
| Menu | **Copy Path** | Copy the selected path |
| Menu | **Copy Value** | Copy the selected value as JSON |
| Menu | **Find…** | Show the search field |
| Menu | **Collapse All** | Fold the tree |
| Menu | **Check File** | List the file's errors and warnings |
| Menu | **Share Formatted Copy…** | Share the whole document as a new JSON file |
| Menu | **Go to Record…**, **Filter Records…**, **Clear Filter**, **Record Fields…** | Work with the records of a JSON Lines file |
| Menu | **Using PlainJSON…** | Open the offline guide |
| Menu | **Unlock Full Access…** | Buy full access; hidden once it is unlocked |
| Menu | **Settings** | Open **Appearance**, **Send Feedback**, and **About** |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerMenu.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [top bar, opening screen] -->

### Windows menus and shortcuts

| Where | Command | Shortcut | What it does |
| --- | --- | --- | --- |
| File | **Open…** | **Ctrl+O** | Open a supported file |
| File | **Reload** | **Ctrl+R** | Reread the current file |
| File | **Cancel Load** | None | Discard the file being opened |
| File | **Settings…** | **Ctrl+,** | Open **Appearance**, **Send Feedback…**, and **About PlainJSON…** |
| File | **Exit** | **Ctrl+Q** | Close the viewer |
| Edit | **Copy Path** | None | Copy the selected path |
| Edit | **Copy Value** | None | Copy the selected value as JSON |
| Edit | **Find…** | **Ctrl+F** | Focus the search field |
| Edit | **Find Next** | **F3** | Find the next match |
| View | **Collapse All** | None | Fold the tree |
| Help | **Using PlainJSON…** | **F1** | Open the offline guide |
| Help | **Keyboard Shortcuts** | **Ctrl+/** | List every keyboard shortcut |
| Help | **About PlainJSON…** | None | Show the app's version and links to its web pages |
| Status bar | **Send Feedback…** | None | Report a bug or request a feature |
| Window | Close PlainJSON | **Alt+F4** | Close the viewer |
| Tree | Collapse an entry, or go to its parent | **Left** | Fold the selected entry, or select its parent |
| Tree | Expand an entry | **Right** | Unfold the selected entry |
| Tree | Load the next 200 children | **Enter** | Load more children when the **Load next 200** row is selected |
| Find | Find the next match | **Enter** | Search again from the search field |

**Help → Keyboard Shortcuts** opens the **Keyboard Shortcuts** window, a table
of every shortcut with the columns **Menu**, **Command**, and **Shortcut**. It
reads the menu shortcuts from the menus each time it opens, so it always
matches the keys the app uses.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/actions.py [ViewerActions.__init__, _file_menu, _edit_menu]; platform/windows/plain_json/ui/gui/views/window.py [feedback_button]; platform/windows/plain_json/ui/gui/shortcuts.py [PANE_KEYS, shortcut_rows, ShortcutsDialog]; platform/windows/plain_json/ui/gui/settings_dialog.py [SettingsDialog] -->

### Windows terminal options

The Windows app accepts these command-line options.

| Command or option | Accepted values | What it does |
| --- | --- | --- |
| `FILE` | Path to a supported file | Open the file in the viewer |
| `--gui` | None | Open the viewer; the installed app always does |
| `-h`, `--help` | None | Show usage and exit |
<!-- Verified from: platform/windows/plain_json/main.py [main] -->

## Your Data Files

PlainJSON keeps no copies of your files and no list of files you opened. The
files you open stay where they are, unchanged.

| Platform | What the app stores |
| --- | --- |
| iOS | The App Store keeps the full access purchase with your Apple Account. **Share Formatted Copy…** writes a temporary copy for the share sheet and deletes it when sharing ends. The app also keeps your **Appearance** choice in its own settings, and a file another app sends as a copy is kept only while it is open. It is deleted when you close it or open another file, or the next time the app starts. |
| Android | A record of your full access purchase, and a settings file with your **Appearance** choice, both in the app's private storage. **Share Formatted Copy…** keeps one copy there until you share the next copy or open PlainJSON again. |
| Windows | `settings.json`, which holds your **Appearance** choice, in the `data` folder under `%LOCALAPPDATA%\plain-json\`, and log files in its `logs` folder. Uninstalling the installer version keeps this folder; delete it to remove them. The Microsoft Store version keeps them in its own storage, which Windows removes with the app. |

Do not edit the Windows files by hand. If `settings.json` is missing or
damaged, PlainJSON starts with **Appearance** set to **System**.
<!-- Verified from: platform/windows/plain_json/config/path_handler.py [resolve_storage, DATA_DIR, LOGS_DIR]; platform/windows/plain_json/config/settings.py [SETTINGS_FILE_NAME, load_settings, save_settings]; platform/windows/plain_json/config/logging/log_config.py; .agents/umem windows release plan [installer keeps data, Store data removed]; platform/ios/PlainJSON/Premium/FullAccess.swift; platform/ios/PlainJSON/Adapters/FormattedExport.swift [write, remove, removeAll]; platform/ios/PlainJSON/PlainJSONApp.swift [init, ViewerWindow]; platform/ios/PlainJSON/Application/Appearance.swift [storageKey]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/config/AppSettings.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/config/PathHandler.kt [settingsFile, dataDir]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/adapters/FormattedCopies.kt -->

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| **Files up to 20 MiB open without unlocking…** (Windows: **Files up to 20 MiB open in this version…**) | The file is larger than 20 MiB and full access is not unlocked | Open a smaller file, or unlock full access; on Windows, install the Microsoft Store version. |
| **The file is not UTF-8. Convert its encoding and try again.** | The file uses another text encoding | Save the file as UTF-8 and open it again. |
| **Duplicate object key** or another parse error above the tree | The file is not valid for its format | Fix the file, using the line in the message when it gives one, then choose **Reload**. |
| **The first line is over 20 MiB, so it cannot be previewed.** | A JSON Lines preview cannot read a line that long | Unlock full access to open the whole file. |
| **This file is too large for this computer's available memory.** (Windows) | The whole document does not fit in memory | Close other apps, or open a smaller file. |
| **Copy Value** does not copy | The selected value is too long to show in full | Select a smaller entry first. |
| **This value is not available in the preview, so nothing was copied.** (Windows) | The value is in a part of the file that the preview leaves out | Select a value that the preview shows. |
| **Choose a .json, .jsonl, .ndjson, or .jsonc file.** (iOS) | The file's name ends in another extension | Rename the file with the extension that matches its format, then open it again. |
| **This File Has Problems** (iOS) | The file was read but is not valid for its format | Tap **Show Problems**, fix the file in another app, then tap **Reload**. |
| **Line … is past the text shown here.** (iOS) | The problem is beyond the 200,000 characters that **Original Source** shows | Open the file in another app and go to that line. |
| **This record could not be read. The file may have changed; choose Reload.** (iOS) | The JSON Lines file changed while it was open | Tap **Reload**. |
| **The App Store is not available right now.** (iOS) | The App Store cannot be reached | Check your connection, then tap **Try Again**. |
| **Your purchase could not be verified. Tap Restore Purchases to try again.** (iOS) | The App Store could not confirm the purchase on this device | Choose **More → Unlock Full Access…**, then tap **Restore Purchases**. |
| **No full access purchase was found for this Apple Account.** (iOS) | The device is signed in to an Apple Account that has not bought full access | Sign in to the Apple Account that bought it, then tap **Restore Purchases**. |
| **Your purchase is waiting for approval.** (iOS) | The purchase needs approval, such as Ask to Buy | Wait; full access starts when it is approved. |
| **Your choice applies now but couldn't be saved:** and a reason (Windows) | PlainJSON cannot write to its `data` folder | Make sure the folder can be written to, then choose the **Appearance** again. |
| **No email app is set up on this computer. Use the Web Form instead.** (Windows) | No email app opens `mailto:` links on this computer | Choose **Use the Web Form**, or set up an email app. |
| **The web form couldn't be opened. Use Report a Bug or Request a Feature to write an email instead.** (Windows) | No browser opened the feedback form | Choose **Report a Bug** or **Request a Feature**. |
| **The page couldn't be opened. Visit … in your browser.** (Windows) | No browser opened a link in the **About** window | Type the address from the message into your browser. |
<!-- Verified from: platform/windows/plain_json/ui/gui/settings_dialog.py [_SAVE_FAILURE]; platform/windows/plain_json/ui/gui/feedback.py [_EMAIL_FAILURE, _WEB_FORM_FAILURE]; platform/windows/plain_json/ui/gui/about.py [_OPEN_FAILURE]; platform/windows/plain_json/premium/documents.py; platform/windows/plain_json/adapters/document_files.py; platform/windows/plain_json/domains/documents/parsing.py; platform/windows/plain_json/ui/gui/views/actions.py [copy_value]; platform/ios/PlainJSON/Application/DocumentLoader.swift [readSource]; platform/ios/PlainJSON/Adapters/DocumentFiles.swift [format, readLines, decodeUTF8]; platform/ios/PlainJSON/Domain/JSONParser.swift; platform/ios/PlainJSON/Application/ViewerModel.swift [open, copyValue, showFinding]; platform/ios/PlainJSON/UI/TreePanel.swift [emptyState]; platform/ios/PlainJSON/Adapters/StreamedRecords.swift [unreadableRecord]; platform/ios/PlainJSON/UI/UnlockView.swift; platform/ios/PlainJSON/Premium/FullAccess.swift [PurchaseOutcome, restore] -->

## FAQ

**Can PlainJSON change my files?** No. It only reads them, and it keeps no
copies. On iOS and Android, **Share Formatted Copy…** gives you a separate new
file. iOS deletes its own temporary copy when sharing ends, and Android deletes
it when you share the next copy or open PlainJSON again.
<!-- Verified from: platform/windows/plain_json/application/documents.py; platform/windows/plain_json/adapters/document_files.py; platform/ios/PlainJSON/Adapters/DocumentFiles.swift; platform/ios/PlainJSON/Adapters/FormattedExport.swift -->

**Why does the first record have number 0?** Arrays and JSON Lines records are
numbered from zero, as in most programming tools. Error messages for JSON Lines
use line numbers starting at 1.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView] -->

**Is full access a subscription?** No. It is a one-time purchase that does not
expire.
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/ios/PlainJSON/UI/UnlockView.swift -->

**Does full access on iOS come back after I reinstall the app or change
devices?** Yes. The purchase stays with your Apple Account. If it does not
unlock by itself, tap **Restore Purchases** on the **Full Access** screen.
<!-- Verified from: platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/ios/PlainJSON/UI/UnlockView.swift; platform/ios/PlainJSON/Premium/FullAccess.swift [restore] -->

## Feedback

Send bug reports and feature requests by email to
<feedback@plaintxtoffice.com> or through the web form at
<https://plaintxtoffice.com/feedback/>. Each app also has a
**Send Feedback** screen that prepares the email for you. Each platform
reaches it from three places or more:

| Platform | How to open feedback |
| --- | --- |
| iOS | Tap **Send Feedback** on the **No File Open** screen, in **Settings**, or on the **About** screen. |
| Android | Tap **Send Feedback** on the opening screen, below **Open file**, in **Settings**, or on the **About** screen. |
| Windows | Choose **Send Feedback…** at the right end of the status bar, or in the **Settings** or **About PlainJSON** window. |

The **Send Feedback** screen offers three choices:

- **Report a Bug**, an email draft for a problem
- **Request a Feature**, an email draft for an idea
- **Use the Web Form**, the feedback form in your browser, for sending
  feedback without an email app

**Report a Bug** and **Request a Feature** open a message in your email app,
addressed to <feedback@plaintxtoffice.com>, with a subject such as
`PlainJSON bug report (iOS)`. The message ends with details that help with a
problem:

| Platform | Details in the message |
| --- | --- |
| iOS | App version and build number, iOS version, and device model |
| Android | App version, Android version, and device maker and model |
| Windows | App version, how the app was installed, Windows version and build, processor type, and the version of Qt (the toolkit the app is built with) |

The message never includes your files or their names. You can change or
remove anything in it before you send it, and nothing is sent until you send
it. If you attach a file, remove anything private from it first.

If no email app opens on iOS or Android, PlainJSON copies the feedback address
to the clipboard and says so. If no browser opens the web form, iOS and
Android copy its link. On Windows, the **Send Feedback** window stays open and
shows what to try instead.
<!-- Verified from: platform/ios/PlainJSON/UI/TreePanel.swift [noFileState]; platform/ios/PlainJSON/UI/SettingsView.swift [SettingsView, AboutView]; platform/ios/PlainJSON/UI/FeedbackView.swift; platform/ios/PlainJSON/UI/ViewerScreen.swift [sendFeedback, openWebForm]; platform/ios/PlainJSON/Application/Feedback.swift [Links, FeedbackEmail]; platform/ios/PlainJSON/Application/ViewerModel.swift [emailUnavailable, browserUnavailable]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerScreen.kt [DropdownMenu, opening screen]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/Settings.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/About.kt [AboutLink]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/Feedback.kt [FeedbackRow, draftFeedbackEmail, openAndReport]; platform/android/app/src/main/res/values/strings.xml [feedback_privacy]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plainjson/ui/ViewerViewModel.kt [onFeedbackEmailResult, onLinkResult]; platform/windows/plain_json/ui/gui/feedback.py [FeedbackDialog, system_summary, feedback_subject]; platform/windows/plain_json/ui/gui/views/window.py [feedback_button]; platform/windows/plain_json/ui/gui/views/actions.py [ViewerActions.__init__]; platform/windows/plain_json/ui/gui/settings_dialog.py [SettingsDialog]; platform/windows/plain_json/ui/gui/about.py [AboutDialog]; public page plaintxtoffice.com/feedback/ [live, checked 2026-12-14] -->

## Glossary

| Term | Meaning |
| --- | --- |
| JSON | A text format for structured data made of objects, arrays, strings, numbers, `true`, `false`, and `null`. |
| JSON Lines (JSONL, NDJSON) | A text format with one JSON value on each line, often used for logs. PlainJSON shows each line as a record. |
| JSON with Comments (JSONC) | JSON that also allows comments and trailing commas, often used for configuration files. |
| Record | One line of a JSON Lines file. |
| Path | The location of the selected entry, starting with `$` for the root. |
| Preview | The part of a file shown without full access. |
| Full access | The paid one-time purchase that opens every supported file in full. |
| Layout | How **Selected Value** and a formatted copy arrange JSON on iOS and Android: **Indented**, one entry to a line, or **Compact**, on one line. |
| Error | A problem that makes a file invalid for its format, as listed by **Check File** on iOS and Android. |
| Warning | Something in a valid file that some programs read differently, as listed by **Check File** on iOS and Android. |
| MiB | Mebibyte, 1,048,576 bytes. |
| Appearance | The setting that chooses the app's colors: **System**, **Light**, or **Dark**. |
| Status bar | The strip along the bottom of the Windows window, with messages at the left and **Send Feedback…** at the right. |
| Web form | The feedback form at <https://plaintxtoffice.com/feedback/>, for sending feedback without an email app. |
<!-- Verified from: platform/windows/plain_json/ui/gui/views/help.py [GUIDE]; platform/ios/PlainJSON/UI/HelpView.swift [HelpView]; platform/ios/PlainJSON/UI/TextPanel.swift; platform/ios/PlainJSON/Domain/Finding.swift; platform/ios/PlainJSON/Application/Appearance.swift; platform/windows/plain_json/ui/gui/views/window.py [statusBar]; platform/windows/plain_json/ui/gui/feedback.py [WEB_FORM_URL] -->

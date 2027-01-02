# ZeugmaDF

A two-panel file manager for macOS, with a modern Mac look.

The name comes from the ancient Greek word Ζεύγμα (*zeûgma*): a pair, a yoke, a bridge.

> **Beta.** Try it on files you have a copy of.

> **This repository has no source code.** ZeugmaDF is not open source yet, so the code is not published here. The repository is for reporting problems and asking for changes.

![ZeugmaDF showing two panels](screenshots/panels.png)

## Download

Get the latest version from the **[Releases](../../releases/latest)** page: download `ZeugmaDF-Modern.zip`, unzip it and drag `ZeugmaDF.app` to your Applications folder.

Requirements: macOS 14 or later, Apple silicon or Intel.

**Coming from the old ZeugmaDF (0.12.2 or earlier)?** That app is now [ZeugmaDF Retro](https://github.com/dimfilhub/ZeugmaDF-Retro). Get its new version first: this app has the old name and would replace it.

**First launch:** the app is not notarized by Apple, so macOS blocks it. Open **System Settings → Privacy & Security** and press **Open Anyway**. You only do this once.

**Or from the Terminal:**

```bash
xattr -d com.apple.quarantine /Applications/ZeugmaDF.app
```

## What it does

- **Two panels** with folder tabs, full and brief views, an info panel and a directory tree. Function keys as buttons: F3 view, F4 edit, F5 copy, F6 move, F7 new folder, F8 delete to the Trash. **F1** lists all keys.
- **Mouse and drag and drop:** between the panels and with Finder. Right-click or ⌘-click marks files.
- **Previews:** quick view and F3 show text, pictures, PDF, sound and film.
- **Archives as folders:** zip, 7z, rar and tar files; pack, unpack and convert them. F4 edits files inside a zip or 7z.
- **Tools:** find by name or content, compare and synchronize folders, multi-rename with a live preview and undo, checksums, built-in viewer and editor.
- **Network shares** (SMB), bookmarks and Places, a command line and your own user menu.
- **Retro disk images** (Atari ST, Amiga, Amstrad CPC, ZX Spectrum, Commodore 64, Atari 8-bit) open like folders.
- **Your look:** a toolbar you can customize, light and dark themes, fonts, icon sets, sizes and colors.

Optional: [7-Zip](https://www.7-zip.org) (`brew install sevenzip`) adds passwords and split archives. RAR support uses your own copy of `rar`; it is not included.

If you like the Norton Commander look, see [ZeugmaDF Retro](https://github.com/dimfilhub/ZeugmaDF-Retro).

## Screenshots

**Quick view shows the picture under the cursor**

![Quick view shows the picture under the cursor](screenshots/quickview.png)

**Pack files into zip, 7z or rar**

![Pack files into zip, 7z or rar](screenshots/pack.png)

**Move or rename**

![Move or rename](screenshots/move.png)

**Find files by name or content**

![Find files by name or content](screenshots/find.png)

**Multi-rename shows the new names as you type**

![Multi-rename shows the new names as you type](screenshots/multirename.png)

**The built-in editor**

![The built-in editor](screenshots/editor.png)

**Connect to an SMB share**

![Connect to an SMB share](screenshots/connect.png)

**The appearance settings**

![The appearance settings](screenshots/settings.png)

## Report a problem or ask for something

Please use **[Issues](../../issues/new/choose)** (needs a free GitHub account):

- **Bug report:** say what you did, what you expected and what happened. Include the version from *About ZeugmaDF* and your macOS version.
- **Feature request:** describe what you want to do and why.

## Licence

© 2026 Dimitris Filios. All rights reserved. The app is free to download and use. The source code is not published (yet), and until it is, no licence to copy or redistribute it is granted.

The colored icons are from [Phosphor Icons](https://phosphoricons.com), MIT licence.

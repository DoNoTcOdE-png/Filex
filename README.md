# Filex

**Android file management for gamers and modders** · by Uthpal Acharjee

[Download Filex v0.9](https://github.com/DoNoTcOdE-png/Filex/releases/download/v0.9/Filex-v0.9-release.apk) · [User manual](USER_MANUAL.md) · [Verify your download](#verify-your-download) · [Personal use license](LICENSE)

Filex helps you answer three questions before installing a mod. Which files will change? Which mod wins when two packages include the same file? How do you get your original files back?

Start in the built-in explorer, open a ZIP and inspect its folder layout. Add it to a library, choose a destination and preview the load order. Filex records replacements so you can review the changes later. When you want to try a different setup, save your game files to a named slot and keep a separate copy somewhere safe.

Filex also works as an everyday file manager. Browse two folders together, find duplicates, edit a configuration file, unpack an archive or send files between a phone and a computer over trusted Wi-Fi. The interface uses Material You colors with adjustable motion, density and navigation.

## Inside Filex

<p>
  <img src="home.png" width="19%" alt="Filex Home" />
  <img src="browse.png" width="19%" alt="Filex Browse" />
  <img src="games.png" width="19%" alt="Filex Games" />
  <img src="mods.png" width="19%" alt="Filex Mods" />
  <img src="tools.png" width="19%" alt="Filex Tools" />
</p>

Home, Browse, Games, Mods and Tools, captured from the v0.9 interface in an Android test environment. Storage usage and paths are simulated.

## What you can do

| Task | Where to start | What to expect |
| --- | --- | --- |
| Manage mod packs | Mods | Import ZIPs, group versions, set dependencies and load order, review overlaps and restore originals. |
| Protect saves | Games | Name save slots, compare paths and sizes, restore selected files and export backups. |
| Manage game folders | Tools → Android storage manager | Check access to data, OBB and media. Use a granted folder, Shizuku or authorized root where supported. |
| Organize files | Browse | Multi-select, copy, move, rename in batches, compare two folders and preview sync. |
| Inspect assets | Editors & file tools | Work with text, JSON, XML, hexadecimal data, selected texture formats, Unity headers and SQLite copies. |
| Handle archives | Browse → select an archive | Browse ZIPs, extract individual entries, create encrypted or split ZIPs, and work with 7Z and older RAR archives. |
| Free up space | Tools → Power tools | Review large files, duplicate hashes and empty folders before deleting anything. |
| Share locally | Wi-Fi transfer | Pair a browser by QR code, upload to Inbox and download from Outbox. |
| Protect a small file | File vault | Create a password-protected AES-256-GCM copy. The original stays in place. |

## Install

Download the signed APK from [Releases](https://github.com/DoNoTcOdE-png/Filex/releases). Android 8.0 or newer is required. Open the download, allow installation from that app if Android asks, then review the install prompt. You can revoke that permission afterward.

**Coming from a debug build?** Export private files, saves and rollback copies first. The public release uses a different key. Android may require removing the debug build, which erases its private data.

## Verify your download

| Release detail | Value |
| --- | --- |
| Version | 0.9 (12) |
| Package | com.uthpal.filex |
| Android | Minimum API 26 · Target API 36 |
| APK signatures | V1, V2 and V3 |
| APK SHA-256 | `9b685fc32da33078806c0c81789b58c465b35c4fd55f5f45443255c1bf5e9f1c` |
| Signing certificate SHA-256 | `94f8cf42b213c479ee139adaf1205dcc5513117d3acd2eb30d7451be842fbcc7` |

On Windows, open PowerShell in the download folder and run `Get-FileHash .\Filex-v0.9-release.apk -Algorithm SHA256`. Compare the result with the APK hash above. If it differs, discard the file.

## Before editing game files

Close the game and keep an independent backup. Some games disallow modifications. Check the rules for your game. Android and device manufacturers can block access to protected folders even with broad file access. Filex cannot guarantee access on every phone.

## Support and license

For a bug report, include the Filex version, Android version, device model, storage method and steps to reproduce it. Remove passwords, pairing links, personal paths and game saves from screenshots.

This repository distributes the signed app and documentation for personal use. Please link to this page instead of reuploading the APK. See [LICENSE](LICENSE) and [third-party notices](THIRD_PARTY.md).

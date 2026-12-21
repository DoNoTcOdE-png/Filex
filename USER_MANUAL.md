# Filex v0.9 user manual

[Download and verification](README.md#verify-your-download) · [Game backups](#game-backups) · [Mods](#mods) · [Troubleshooting](#troubleshooting)

## First launch

1. Install the signed release from the [official release page](https://github.com/DoNoTcOdE-png/Filex/releases/tag/v0.9). If an installer blocks it, check the hash and the device policy. Never turn off security scanning to force an install.
2. Tap **Internal storage**. Android may open Settings to request file access. Grant it only if you want Filex to manage shared storage. Return to Filex to browse. A system folder picker may appear when connecting an individual folder.
3. Open **Tools → Settings** or use the Settings button in the side pane. Choose your palette, motion and density. Reduce motion if transitions feel slow.
4. Create a practice folder in Download. Put two subfolders inside it called Originals and Changes. Use copies of files you can afford to lose.

## Everyday file operations

Tap a folder to open it. Use the breadcrumb path to return to a parent. Long-press an item to begin a selection. Choose Copy or Move, open the destination, then paste. When names collide, review the destination before continuing.

| Choice | Effect |
| --- | --- |
| Keep both | Preserves the existing item and gives the incoming copy a different name. |
| Skip | Leaves the matching destination alone. |
| Replace | Backs up a conflicting original before writing the incoming file. |
| Replace all | Applies that choice across the selected conflicts. Check the entire list first. |

Try copying a configuration file from Originals to Changes. Edit the copy, then paste it back into Originals and choose **Keep both**. Confirm that both versions open. Practice recovery in this folder before replacing real saves.

For two folders, open the explorer's two-folder view. Use **More** for stacking and linked scrolling. Preview sync before accepting it. Newer-file sync skips missing or tied timestamps and does not propagate deletions. Check contents separately if two files have the same size.

## Android game folders

Open **Tools → Android storage manager** and check folder access. The data, obb and media branches are separate. A readable directory can still be read-only. Android 11 and newer can hide other apps' folders even after broad storage access is granted.

Start with Automatic. A saved system folder grant can work where Android permits it. For Shizuku, start its service first and authorize Filex. Direct root requires a device that is already rooted and explicit approval. Neither method guarantees access. Avoid granting elevated access for routine browsing.

Use **Test current folder** on a disposable folder you own. The write test creates, renames and removes a small test file. Check for leftovers if cleanup fails. A restricted listing is not evidence that your game files were deleted.

## Game backups

1. Close the game. Choose **Games → your game → Back up accessible game folders**. Review omitted branches. This covers readable shared files only. Private app storage and cloud saves are excluded.
2. Keep the package name in the archive filename and store split parts together. Copy the backup outside Filex and check it before modifying any files.
3. Use **Save slots & timeline** to name and compare snapshots. The comparison uses paths and sizes. Equal sizes can hide content changes.
4. Choose **Restore game backup**, select the matching ZIP and branch, and confirm the destination. Restore one file first when possible. Restore unrelated branches separately.

## Mods

1. Select a trusted ZIP in Browse. Inspect the paths. If a mod contains a top-level GameData directory, targeting an existing GameData folder can create a second nested directory.
2. Choose **Import mod**. Open the intended destination in Browse. In **Mods**, check **Install destination** and switch libraries if needed.
3. Open **Load order & game profiles**. Enable the desired versions and put dependencies first. When paths overlap, the later entry wins.
4. Choose **Apply profile here** and inspect the preview. Applying another profile to the same destination may restore earlier originals first. Keep the game closed until processing finishes.
5. Review **Installation history** or use **Restore original files** to undo deployment. A merged ZIP contains the resulting files without the profile metadata.

Replacements happen file by file. If interrupted, reconnect the same storage backend and open **Tools → Backups & rollback → Replacement history & rollback**. Do not assume every change was reversed. Private recovery copies can be lost when Filex is uninstalled or its data is cleared.

## Editors, archives and storage

- Tap a configuration file to open **Text & code editor**. Save a copy before regex replacements. Manually saved drafts are plaintext. For binary data, use the hex editor on a duplicate.
- Inspect supported assets and SQLite tables under Editors & file tools. SQLite preview is limited to 50 rows. Cell edits work on a copy. Asset recognition does not imply complete decoding.
- Tap a ZIP to inspect entries or extract a selection. Choose a new empty folder, check available space and keep all split parts together. RAR5 is unsupported.
- Under **Tools → Power tools**, review large files and duplicates. Identical contents at different paths may be required by separate games.
- The vault encrypts one file at a time up to 16 MiB. Verify that you can decrypt the result before deciding what to do with the unencrypted original. Keep the password separately.

## Wi-Fi transfer

Use a trusted private network. Transfers use unencrypted HTTP. Anyone with the link and network access can use the session.

1. Review Outbox and remove anything you do not want to share. Its contents persist across sessions.
2. Open **Tools → Power tools → Wi-Fi transfer**. Start sharing and scan the QR code or open the pairing link on a second device connected to the same Wi-Fi.
3. Send files from the browser to Inbox, up to 1 GiB per file. Download shared files from Outbox.
4. Stop sharing from the notification when finished. Sessions expire after 15 minutes. Remove files from Outbox before starting another session.

Remote downloads require a specific file path. For SFTP verify the server host key with the administrator. FTP exposes passwords in plaintext.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| App will not update | Check the installed signing certificate. Export private data before changing signing keys. |
| Folder unavailable | Recheck permission, backend and service state. Try a regular Download folder to isolate restrictions. |
| Missing saves | Confirm the game's package and storage branch. Cloud-only and private files may be inaccessible. |
| Wi-Fi page will not open | Confirm the same network, a live session and the current link. Guest Wi-Fi may isolate devices. |
| Interrupted transfer | Inspect the destination and rollback history before retrying. Preserve the original backup. |

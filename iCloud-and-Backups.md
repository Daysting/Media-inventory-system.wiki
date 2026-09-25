# iCloud and Backups

[Home](Home) · [Troubleshooting](Troubleshooting-and-Support)

DaystingInventory keeps a working database on your Mac. Optional iCloud sync copies inventory between Macs signed into the same Apple Account. Exported backups provide separate recovery copies you control.

## Set up iCloud sync

1. Sign into the same Apple Account on each Mac and enable **iCloud Drive** in macOS System Settings.
2. Check that iCloud has available storage and the Macs are online.
3. Open the app’s **Settings** and check **Enable iCloud inventory sync**. It is on by default when available.
4. On the Mac with the inventory you want to use, select **Sync Now** and wait for **Up to date**.
5. Open the app on the other Mac, select **Sync Now**, and verify the expected items and images.

If both Macs already contain different inventories, do not assume they will be combined. Export a backup from each Mac before resolving any prompt.

The working inventory remains available when iCloud is unavailable. Offline edits may need conflict resolution when connectivity returns. Before switching between Macs, finish editing, sync, and check the status.

## What sync includes

The database contains inventory records, borrower details, lending history, and embedded cover images. Those travel together. A legacy image URL or inaccessible external image file may still need to be selected again with **Choose Image…**.

Sync compares inventory content with the last common version. A change on only one side can sync automatically. If both sides changed, you must choose an inventory. It does not merge individual items or fields.

## Resolve an inventory conflict

1. Stop editing on both Macs while deciding which inventory to keep.
2. Export a backup on each Mac if possible. In Settings, **Open Sync Backups** shows the preserved recovery files on that Mac.
3. Identify which complete inventory contains the data you want to use.
4. Choose one of the available actions:

| Action | Result |
| --- | --- |
| **Use This Mac…** → **Keep This Mac’s Inventory** | Keeps this Mac’s inventory and replaces the cloud inventory. Other Macs can subsequently receive that chosen version. |
| **Use iCloud Copy…** → **Keep the iCloud Inventory** | Replaces this Mac’s inventory with the cloud inventory. |

5. Read the confirmation carefully. The app preserves both available inventories and iCloud conflict versions before replacement, but edits unique to the unchosen copy are not merged into the active inventory.
6. Wait for **Up to date**, sync the other Mac, and verify records and images.

Keep recovery copies until you have verified the result. If you need changes from both versions, use the backups to review the missing information and re-enter it into the chosen inventory. There is no automatic record-by-record merge tool.

An Apple Account change or a missing previously synchronized cloud inventory may also require an explicit choice. Confirm the intended Apple Account before publishing a local inventory into it. Do not choose Use This Mac merely to dismiss an unexplained error.

## Export a backup

1. Finish the current add/edit/checkout action and check for errors.
2. Open **Settings → Export Inventory…**.
3. Save the database file in a location you control. The suggested filename is **media-inventory-backup.db**; adding a date helps distinguish copies.
4. Keep another copy somewhere independent of the active inventory if you need protection against device loss.

Export includes embedded cover images and borrower information. It is a database backup, not a spreadsheet, CSV file, or PDF. There is no scheduled-backup control in the app; make exports regularly and before imports, repairs, or account changes.

## Restore or import an inventory

1. Export your current inventory first.
2. If you want to inspect a restored copy before synchronizing it, temporarily turn off iCloud sync on this Mac.
3. Choose **Settings → Import Inventory…** and select a compatible inventory database backup.
4. Read **Replace this Mac’s inventory?** and confirm **Import and Replace Inventory** only for the intended file.
5. Verify the imported records and images. The app validates the database and saves a recovery copy of the existing inventory before replacement.
6. Re-enable sync when ready, then review any conflict before choosing a version.

Import replaces the active inventory; it does not append or merge records. A PDF, CSV, arbitrary SQLite file, or incompatible old database is not a supported import. For an older **media_inventory.db**, use Import Inventory rather than placing the file beside the app. Keep the original file untouched as a backup.

## Recovery copies and privacy

Use **Open Sync Backups** to locate preserved inventories. To recover one, keep a copy and use the import process above. Recovery copies and exports may include full borrower contact details and images.

Turning sync off does not erase existing iCloud copies. Deleting an active record does not remove older copies from backups, exports, or other Macs. Backups are retained until you remove them. See the [privacy policy](https://github.com/Daysting/Media-inventory-system/blob/main/PRIVACY.md) or contact support for help identifying files before deleting anything.

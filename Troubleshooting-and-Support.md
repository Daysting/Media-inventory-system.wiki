# Troubleshooting and Support

[Home](Home) · [iCloud and Backups](iCloud-and-Backups) · [Reports](Reports-and-Printing)

## Contact Daysting

**Erick Hofer / Daysting**

- **Email:** [daysting@daysting.com](mailto:daysting@daysting.com)
- **Phone:** [+1 763-334-6555](tel:+17633346555) — **voice calls only. This number cannot receive text messages or SMS.**
- [Open a GitHub issue](https://github.com/Daysting/Media-inventory-system/issues/new)
- [Support document](https://github.com/Daysting/Media-inventory-system/blob/main/SUPPORT.md)
- [Privacy policy](https://github.com/Daysting/Media-inventory-system/blob/main/PRIVACY.md)

Include your macOS version, app version/build, steps to reproduce, exact error text, and whether iCloud sync was enabled. A screenshot with personal information removed can help. GitHub issues are public: do not post database backups, borrower contact details, private images, or credentials. Email is available for matters you do not want to post publicly.

## Common problems

| Problem | Steps to try |
| --- | --- |
| An Add or Save button is unavailable | Fill in the required title, or both borrower names. Enter years as whole numbers and costs as plain decimals. |
| A saved item does not appear | Clear the collection search, check the correct category, and inspect the error panel at the bottom of the window. Reopen the collection or restart the app if the view is stale. |
| An image will not load | Use Choose Image… to select a readable local image smaller than 8 MB. Older external links may be unavailable; select the image again and save. |
| A barcode is not found | Use the full app-assigned ID from Reports. Retail ISBN/UPC values are not automatically looked up. Check field focus and the scanner’s keyboard-input mode. |
| A report looks outdated | Use Refresh for summary/activity reports. Catalogs use loaded collection data; revisit the collection and Reports, or restart the app. |
| Checkout says no items are out | The bottom list is a placeholder in 1.6. Use Reports → History or Borrowers instead. |
| Sync is unavailable | Check the Apple Account, iCloud Drive, internet connection, iCloud storage, and the status text in Settings. Export a backup before changing accounts. |
| The inventory is still in use | Close other copies of the app, then try Sync Now again. Do not overwrite a live database in Finder. |
| A database import is rejected | Use a compatible inventory .db backup, not a PDF or CSV. Keep the original and contact support if an older inventory is incompatible. |
| Printing does not work | Wait for report loading to finish; check the macOS printer and paper settings. Try PDF → Save as PDF to distinguish a report problem from a printer problem. |
| No overdue notification arrives | Automatic overdue reminders and borrower messages are not wired into the current workflow. Check Reports → Overdue yourself. |

If an iCloud message says both inventories changed, the account changed, or the cloud inventory is missing, follow [iCloud and Backups](iCloud-and-Backups). Do not choose a replacement inventory until you know which complete copy you want to keep.

## Use Diagnostics

### System Stats

Open **Diagnostics** and click **Refresh** beside System Stats. It displays counts for books, games, movies, electronics, borrowers, and currently checked-out items.

### Check Integrity

Click **Check Integrity**. The current check looks for expected tables and selected record problems, including checkout entries whose borrower is missing, invalid checkout statuses, blank book/electronic titles, and blank borrower names.

A healthy result is useful for those checks; it does not certify every database relationship, your disk, backups, or live iCloud synchronization.

### Repair Database

1. Export a backup from Settings first, if the inventory is readable.
2. Run **Check Integrity** and note the result.
3. If appropriate, choose **Repair Database** and read the confirmation.
4. Choose **Repair** to run the available actions, or **Cancel** to leave records unchanged.
5. Read the completion message and recheck the inventory and reports.

The repair actions can:

- Remove checkout-history entries whose borrower no longer exists.
- Change unrecognized checkout statuses to returned.
- Replace blank book titles with **[Unknown Title]** and blank electronic titles with **[Unknown Item]**.
- Replace blank borrower first or last names with **[Unknown]**.

Repair modifies records. It does not recover deleted items, merge inventories, restore lost images, or repair every kind of file corruption. Contact support if errors remain; keep your original files and recovery copies.

## Current limits and version differences

- Some add/edit fields are not fully supported. See the precise game, movie, and borrower notes in [Inventory and Borrowers](Inventory-and-Borrowers).
- Report labels have a few special meanings; read [Reports and Printing](Reports-and-Printing) before interpreting totals or statuses.
- Lending batches contain up to five items. There is no custom due-date editor, built-in barcode-label generator, retail metadata lookup, or automatic borrower email/text feature.
- Import and conflict resolution replace whole inventories. They do not merge individual records.
- A developer Debug build may show a startup diagnostic panel and an optional Spotlight-indexing switch. That switch is off by default and is not a normal App Store Settings control.

No server URL, administrator login, or separate Daysting account is required for normal use. Follow this Wiki’s version 1.6 instructions if older repository documents describe a different setup.

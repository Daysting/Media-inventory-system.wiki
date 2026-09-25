# Getting Started

[Home](Home) · [Next: Inventory and Borrowers](Inventory-and-Borrowers)

## Requirements and installation

- **macOS 13 or later**, on an Intel or Apple silicon Mac.
- Use the publisher’s released Mac App Store version when available, or the test build supplied by the publisher. This guide covers version 1.6 (162); it is not a download or release announcement.
- iCloud synchronization additionally needs iCloud Drive, available storage, an internet connection, and the same Apple Account on the Macs you want to sync.

Launch **Daysting’s Home Inventory System** from your Applications folder or Spotlight. The App Store name is **DaystingInventory**. You do not need to create an app account, enter a server address, or install a database server.

## Choose how to store your inventory

Your working inventory is saved automatically on your Mac. There is no separate Save Database command.

Open **Settings** from the application menu, or use **Command–Comma**. The **Enable iCloud inventory sync** switch is on by default when iCloud is available. Turn it off if you want to keep this installation local. Turning it off does not delete existing cloud copies.

If you already have an inventory, export a backup before connecting another Mac or changing accounts. Follow [iCloud and Backups](iCloud-and-Backups) for conflict handling and migration.

## Create your first records

1. Choose **Books** in the sidebar and click **Add Book**.
2. Enter a title. Add any optional author, year, genre, cost, or description information.
3. Use **Choose Image…** to select a cover from your Mac, if desired.
4. Click **Add Book**. Check that the new card appears and that no error is shown at the bottom of the window.
5. Choose **Borrowers → Add Borrower**. Enter a first and last name; contact details are optional.
6. Open **Reports**. The **Books** report shows the item’s ID; the **Borrowers** report shows the borrower’s ID.
7. Use those IDs in **Checkout/Return** to lend and return the item. See the [step-by-step lending guide](Checkout-and-Returns).
8. In Settings, use **Export Inventory…** to save your first backup.

The app assigns inventory and borrower IDs automatically. They are different from a retail product’s ISBN or UPC.

## Find your way around

| Sidebar section | Purpose |
| --- | --- |
| Dashboard | Collection counts and most-popular book, game, and movie. Click a card to open its category. |
| Books / Video Games / Movies / Electronics | Your collections, search, and add/edit/delete controls. |
| Borrowers | Contact records for people who borrow items. |
| Checkout/Return | Record lending and returns using IDs. |
| Reports | Summaries, history, overdue items, catalogs, and printing. |
| Diagnostics | Counts, consistency checks, and repair tools. |

Dashboard popular items are chosen using recorded checkout history, with title order breaking ties. A collection can display a top item even before its first loan.

## Useful controls

- **File → New Book**, or **Command–Shift–N**, opens the book form.
- **Escape** cancels supported add/edit dialogs.
- **Return** submits the focused scan field in Checkout/Return.
- **Help → DaystingInventory Support** and **Help → Privacy Policy** open the published documents. The same links appear in Settings in build 162.

Use the Mac App Store for updates to the App Store edition. Before a major update or migration, keep an exported backup.

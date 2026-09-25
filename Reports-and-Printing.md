# Reports and Printing

[Home](Home) · [Checkout and Returns](Checkout-and-Returns) · [Backups](iCloud-and-Backups)

Open **Reports** in the sidebar and choose a report from the **Report:** menu. Use **Refresh** for the selected summary/activity report. Catalogs use the collection data already loaded in the app; if a catalog looks stale, revisit its collection and reopen Reports, or restart the app.

## Available reports

| Report menu choice | What it shows |
| --- | --- |
| Summary | Total and owned counts by category, number of borrowers, current loans, and the returned-loan count labeled Total Checkouts. |
| Borrowers | Borrower IDs and names, current loans, returned-loan counts, and the latest checkout date. Use this report to find IDs for lending. |
| History | Item and borrower IDs, title/type, borrower name, checkout and return dates, and Out/Returned status. |
| Genres | Counts and bars grouped by genre for Books, Video Games, or Movies. Choose the category within the report. |
| Overdue | Items still checked out more than 30 days after checkout, with borrower and item IDs, checkout date, and Days Out. |
| Books | IDs, titles, authors, years, genres, costs, and statuses. |
| Games | IDs, titles, platforms, years, genres, costs, and statuses. |
| Movies | IDs, titles, directors, years, genres, costs, and statuses. |
| Electronics | IDs, titles, serial numbers, costs, and statuses. |

Some table headers support sorting; click a sortable header to change its order. Use the print preview to check the actual printed layout and order.

## Preview a report

1. Select the report you need.
2. Wait for any loading indicator to finish.
3. Click **Show Preview** for the printable presentation.
4. Click **Hide Preview** to return to the interactive report.

Preview does not export or change inventory data.

## Print or save a PDF

1. Choose the report, then click **Print**.
2. Review the macOS print dialog, printer, paper size, page range, and scaling.
3. Print normally, or use the dialog’s **PDF → Save as PDF** option.
4. Choose a filename and save location.

Reports can include borrower contact or lending information. Check their contents before sharing them. A printed report or PDF is for reference; it cannot be imported as an inventory backup. Use **Settings → Export Inventory…** for a restorable database file.

## How to interpret version 1.6’s labels

- **Overdue** uses a fixed 30-day threshold. **Days Out** is total elapsed days since checkout, not days beyond that threshold. More than 60 days is highlighted red.
- **Summary → Total Checkouts** currently counts returned history entries only. Add the current-loan count if you need the combined total of retained active and returned loan records.
- **Borrowers → Last Activity** is the latest checkout date, not the most recent edit or return date.
- In catalog tables, a status badge labeled **Returned** means the item is not checked out; a newly owned item may therefore show Returned even if it has never been lent.
- Electronics can appear by ID instead of title in History and Overdue. Match that ID to the Electronics catalog.
- Deleting records can also remove lending history. These reports describe retained records and are not an immutable audit log.

For current loans, use **History**, **Borrowers**, and **Overdue**. The bottom list on the Checkout/Return screen is not a reliable live list in this version.

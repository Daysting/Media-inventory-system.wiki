# Inventory and Borrowers

[Home](Home) · [Checkout and Returns](Checkout-and-Returns)

## Add an inventory item

Choose a category in the sidebar, then click **Add Book**, **Add Game**, **Add Movie**, or **Add Electronic**. A title is required. Fill in the optional fields you need and click the form’s Add button. Check that the record appears; read any error shown at the bottom of the main window.

Use a whole number for a year and a plain decimal such as **19.95** for cost. Cost records your entered amount; the app does not fetch market prices or convert currencies.

| Category | Information supported by the current saved record |
| --- | --- |
| Books | Title, author, publisher, year published, Fiction/Non-Fiction, genre, cost, description, cover image. |
| Video Games | Title, platform, year released, genre, cost, cover image. |
| Movies | Title, director, year released, genre, rating/format value, cost, cover image; cast and studio through Edit. |
| Electronics | Title, serial number, cost, description. Electronics do not have a cover-image picker. |

The app generates an ID and initially marks a new item **owned**. Checkout changes its status to **checked_out**; return changes it back to **owned**. Use Checkout/Return to manage lending status.

### Fields to be aware of in version 1.6

- **Games:** Add Game also shows Developer and Rating. Developer is used only as a platform fallback when Platform is blank; it is not retained as a separate field. Game Rating is not saved. Use Platform for the console or system.
- **Movies:** Add Movie shows Cast, Studio, and Runtime. Cast and Studio are not saved by the Add action; after creating the movie, use its pencil/Edit control to enter and save them. Runtime is not stored. The Rating field is stored in the existing format field.
- Do not rely on those unsupported fields to retain information. These are current application limits, not extra setup steps.

## Search

Type in the search box above the collection. Clear the search to show all records again. Searches ignore letter case.

| Screen | Search matches |
| --- | --- |
| Books | Title or author |
| Video Games | Title |
| Movies | Title or director |
| Electronics | Title or serial number |
| Borrowers | Full name, phone number, or email |

Search applies to the current screen. For an item’s assigned ID, open its category catalog in Reports.

## Edit or remove an item

Use the **pencil** control on a card to edit, then choose **Save Changes**. If card controls are hidden, move the pointer over the card. **Cancel** leaves the record unchanged.

Use the **trash** control to remove a record. Treat this as an immediate deletion: these screens do not provide a general Undo or a confirmation step. Export a backup first if you might need the record again, and return loaned items before deleting them.

Deleting a book, game, or movie also removes its lending-history entries. Electronics deletion does not perform the same history cleanup, so an old electronic’s ID can remain in lending reports. Do not use record deletion as a substitute for recording a return.

## Cover images

For books, games, and movies:

1. Open the add or edit form.
2. Under **Image**, choose **Choose Image…** and select an image file.
3. Use an image smaller than **8 MB**. PNG or JPEG are practical choices.
4. Confirm the form to save the item. **Cover saved with inventory** indicates embedded image data.
5. To remove a cover, click **Remove**, then save the form.

Embedded images travel with database exports and iCloud snapshots. An Image URL can also point to an internet image, but loading it contacts that host and depends on its availability. Older inaccessible image links may need to be replaced with **Choose Image…**. See the [privacy policy](https://github.com/Daysting/Media-inventory-system/blob/main/PRIVACY.md).

## Manage borrowers

1. Open **Borrowers → Add Borrower**.
2. Enter the required first and last name.
3. Optionally enter email, phone number, and address.
4. Click **Add Borrower**.

The pencil control edits the name, phone number, and address. In version 1.6, email can be entered when adding a borrower but is not exposed in the edit form; editing other details preserves the existing email.

Find the assigned **Borrower ID** in **Reports → Borrowers**. This is the ID needed for checkout.

Deleting a borrower marks that borrower’s active loaned items as owned, removes that borrower’s checkout history, and deletes the contact record. Return items normally and export any history you need before deleting a borrower. Do not delete and recreate a borrower merely to change an email if you need to preserve their lending history.

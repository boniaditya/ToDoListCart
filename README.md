# ToDoListCart

A Chrome extension by boni aditya that turns a todo list into a compact shopping cart.

Create todo items as products, search by product name, browse department tabs, add products into the cart, and check them out when the work is done.

Current version: `206.0.0`.

After each fix or new feature, increment the first number in `manifest.json`, keep the version in `x.0.0` format, and add a release note below.

## Recent versions

### 206.0.0

- Added catalog sorting by total price, priority, date created, name, and available stock.

### 205.0.0

- Save Add to Cart from product details without rewriting the live catalog and show immediate progress.

### 204.0.0

- Save Buy Now and popup checkout orders without rewriting the live catalog, including order notes.

### 203.0.0

- Save wishlist changes from catalog cards without reloading or rewriting the catalog.

### 202.0.0

- Fixed catalog startup when older product edits contain vendor selections stored in an incompatible format.

### 201.0.0

- Save duplicated products separately and open their editor as soon as saving completes.

### 200.0.0

- Show the product title and description immediately when opening details from the listing, and load icon collections after the detail view is ready.

### 199.0.0

- Save product edits separately from the catalog and reuse unchanged gallery images.

### 198.0.0

- Save comment changes separately from the catalog and refresh only the comment panel and header badges.

### 197.0.0

- Store demo and live products separately. Switching stores no longer copies the live catalog or waits for images.

### 196.0.0

- Removed catalog-wide thumbnail processing and store rewrites on startup.
- Load backup history on demand and remove fixed delays from settings tabs and wishlist saves.

### 195.0.0

- Update stock at checkout. Selecting or removing a cart item leaves stock unchanged.

### 194.0.0

- Save cart removals and checkouts without rewriting the entire store, reducing the storage load on Yandex.
- Run cart actions one at a time and show an error if a change fails to save.

### 193.0

- Release packaging update with the same backup functionality introduced in version 192.0.

### 192.0

- Added separate Export Folder, Export JSON, Import Folder, and Import JSON actions.
- Added complete restoration of version 2 folder backups, including extracted resources.
- Increased legacy JSON import capacity for existing large backups.

### 191.0

- Replaced very large single-file exports with permission-based folder backups.
- Stores products as individual JSON files and store sections as separate files.
- Extracts and deduplicates embedded images into a shared resources folder.
- Creates a manifest for every timestamped backup folder.

### 190.0

- Added Show in folder and Delete backup actions to backup history.
- Added lightweight history records for downloaded backups.
- Separated lightweight records from large local snapshots to avoid rewriting large browser storage entries.

### 189.0

- Added Add to Wishlist and Remove from Wishlist controls to the product detail page.

### 188.0

- Added Yandex Browser backup safeguards.
- Reduced repeated backup serialization and memory usage.
- Limited retained local backup snapshots to prevent excessive storage growth.

### 187.0

- Previous Chrome Web Store release baseline.

## Load in Chrome

1. Open `chrome://extensions`.
2. Turn on Developer mode.
3. Choose Load unpacked.
4. Select this folder.

Click the ToDoList Cart toolbar button to open the popup.
Click Full Tab in the popup to open the full-page cart workspace.
Click Products to open the product listing page, then Details on any product to view its description page.
Click Orders to review checked-out carts, or Account to update plugin settings.

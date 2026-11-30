# 🛒 Little Market

A small pretend online shop, made as a beginner learning project.
Everything is in **one file**: `index.html` (HTML + CSS + JavaScript).

> ⚠️ **Practice project only.** There is no real payment, no server and no real security.
> See [Why it is not secure](#-why-it-is-not-secure).

## How to run it

No installing needed.

1. Download or clone this folder.
2. Double-click `index.html` to open it in your browser (Chrome, Firefox, Safari or Edge).

## Features

### 🛍️ Shop
- 10 starting products, shown as cards with emoji pictures
- **Search** by product name
- **Category filter** (Fruit, Vegetables, Dairy, Bakery, Drinks, …)
- **Sort by price** (low to high, high to low)
- Search, filter and sort all work together

### 🧺 Cart
- Add products, then change amounts with **+** and **−**
- Subtotal, discount and total
- Discount code **`SAVE10`** gives 10% off (upper or lower case both work)
- The cart is saved, so it is still there after a refresh

### 📝 Pretend order
- Asks only for a **nickname** and a **pickup day**: no payment, no personal data
- Friendly error messages when something is missing
- Each order gets a number (#1001, #1002, …)
- **Order history** shows past orders, newest first

### 🔧 Owner page
- Open it with the **Owner page** button in the header (or add `#owner` to the end of the address)
- **Add**, **edit** and **delete** products
- Checks the form: name needed and not already used, emoji only, category needed, price from $0.01 to $1000
- **Reset** button to go back to the starting 10 products

## How saving works

Everything is saved in the browser with `localStorage`:

| Saved key | What it holds |
|---|---|
| `littleMarketProducts` | the product list (after the owner changes it) |
| `littleMarketCart` | what is in the cart (product id → amount) |
| `littleMarketDiscount` | whether the discount is applied |
| `littleMarketOrders` | the order history |
| `littleMarketNextOrder` | the next order number |

Good to know:
- Saved data stays **only in that one browser** on that one computer.
- In a private window, nothing is kept after you close it.
- If the shop is open in two tabs, each tab updates when the other one saves.
- To start fresh, open the browser's developer tools → **Application** → **Local Storage** → **Clear**.

## How the code is organized

`index.html` has three parts:

1. **`<style>`**: how things look, grouped by part of the page. On screens narrower than 760px, everything stacks into one column.
2. **HTML**: a `<header>` with the menu, then `#shop-page` and `#owner-page`. Only one of the two pages is shown at a time.
3. **`<script>`**: split into sections marked with `// ---------- name ----------` comments:

| Section | Main functions |
|---|---|
| Products | `DEFAULT_PRODUCTS`, `loadProducts()`, `saveProducts()` |
| Helpers | `money()`, `findProduct(id)`, `escapeHtml()` |
| Saving | `loadCart()`, `loadDiscount()`, `saveAll()` |
| Search, category, sort | `fillCategories()`, `showProducts()` |
| Cart | `addToCart()`, `removeFromCart()`, `updateCart()` |
| Discount code | `applyDiscount()` |
| Order form | `checkForm()`, `placeOrder()`, `showHistory()` |
| Owner page | `showPage()`, `showOwnerList()`, `checkProductForm()`, `saveProduct()`, `startEditing()`, `deleteProduct()` |
| Tab sync | the `storage` event listener |

**The main pattern:** when something changes, the code
1. **changes** the data (`products`, `cart`, `discountApplied`, `orders`),
2. **saves** it to `localStorage`, and
3. **redraws** that part of the page with a `show…()` or `update…()` function.

## Changing things

- **Products:** use the owner page, or edit `DEFAULT_PRODUCTS` in the script.
  If you edit the code, click **Reset to the starting 10 products** to see the change.
- **Discount code:** change `DISCOUNT_CODE` (and `DISCOUNT_RATE`, where `0.10` = 10%).
- **Colors:** the main green is `#2e8b57` in the `<style>` section.

## 🔒 Why it is not secure

Everything runs in the visitor's own browser, so:

- **Anyone** can open the owner page. A password written in the code would not help, because anyone can read the code with **View Page Source**.
- Owner changes are saved only in the owner's browser. Customers on other devices never see them.
- Customers can change prices in their own copy (with the owner page or developer tools).
- The discount code can be read in the source code.
- Orders are saved only in the customer's browser, so the owner never receives them.

A real shop would need a **server** with a **database**, a real **owner login** checked on the server, prices and discounts **worked out on the server**, and **HTTPS**.

## Known limits

- Search looks at product names only, not categories.
- There is no stock limit, so you can add any amount of a product.
- The pickup day is a weekday name, not a date.
- `Fruit` and `fruit` count as two different categories.
- Keycap emoji like 1️⃣ are not accepted as product pictures, because they contain a number.

# WISHBOX

A responsive static gift-store frontend with product listings, categories, and a client-side shopping cart.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: TODO](https://img.shields.io/badge/license-TODO-lightgrey)](#license)

## Overview

WISHBOX is a front-end demo for an online gift shop. It presents a polished landing page with gift categories, twenty product cards, an about section, and contact information. The interactive portion is a shopping cart that lets visitors add products, change quantities, remove items, and view a total.

The project is intentionally simple: it uses plain HTML, CSS, and JavaScript with no backend, framework, database, or build step. Cart data is stored only in memory while the page is open, so it is cleared when the page is refreshed.

## Features

- Responsive gift-store landing page.
- Sticky navbar with navigation links and cart/wishlist buttons.
- Hero section, gift categories, product grid, about section, contact section, and footer.
- Twenty hardcoded gift products with emoji visuals, descriptions, and INR prices.
- Add products to a shopping cart.
- Increase or decrease item quantities.
- Remove items from the cart.
- Live cart item count and total price.
- Smooth scrolling to the cart section.
- Placeholder alerts for wishlist, checkout, and contact actions.
- Mobile-friendly layout using CSS media queries.

## Tech stack

| Area | Technology |
| --- | --- |
| Markup | HTML5 |
| Styling | CSS3 |
| Interactivity | Vanilla JavaScript |
| Backend | None |
| Framework | None |
| Build tool | None |
| Database | None |
| Cart persistence | None; in-memory only |
| Currency | Indian Rupee (`₹`) |

## System architecture / workflow

```mermaid
flowchart LR
    User([User]) --> Page[index.html]
    Page --> Styles[style.css]
    Page --> Script[script.js]
    Script --> Cart[in-memory cart array]
    Cart --> Badge[Navbar item count]
    Cart --> Items[Cart item list]
    Cart --> Total[Cart total]
```

Product information is hardcoded in `index.html`. When a visitor clicks **Add to Cart**, `script.js` reads the product name, price, and icon from the card's DOM elements, updates the in-memory `cart` array, and rerenders the cart section. There are no API calls or server-side operations.

## Project structure

```text
wishbox/
├── index.html   Complete static page: navbar, hero, categories, products, cart, about, contact, and footer.
├── script.js    Client-side cart logic, quantity controls, removal, totals, and placeholder actions.
└── style.css    Responsive pink gift-store theme and layout styles.
```

## Installation

There are no dependencies to install and no build step.

### Option 1: Open the file directly

Open `index.html` in a web browser.

### Option 2: Serve it locally

Clone the repository and enter the project directory:

```bash
git clone https://github.com/Hemasundhar414/wishbox.git
cd wishbox
```

Start any static file server. For example, with Python:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

## Usage

1. Open the website in a browser.
2. Scroll through the hero, categories, and product sections, or use the navbar links.
3. Click **Shop Now** or **Add to Cart** on a product.
4. The navbar cart badge shows the total number of items.
5. Click the cart icon to scroll to the cart section.
6. Use `+` and `−` to change quantities, or **Remove** to delete an item.
7. The cart total updates automatically.
8. Click **Proceed to Checkout** to see the current placeholder message.

Example interaction:

- Add **Cute Teddy Bear** (`₹599`) twice.
- The cart shows `Cute Teddy Bear` with quantity `2`.
- The navbar badge shows `2`.
- The cart total shows `₹1198`.

## Results / screenshots

Add screenshots of the running application here.

![Homepage](images/homepage.png)

![Product grid](images/products.png)

![Shopping cart](images/cart.png)

![Mobile view](images/mobile.png)

## Known limitations

- The cart exists only in JavaScript memory and is cleared on refresh.
- Wishlist, checkout, and contact buttons are placeholders.
- Product data is hardcoded in HTML rather than loaded from a data source.
- There is no search, filtering, sorting, pagination, or product detail page.
- There is no checkout, payment, order, or inventory system.
- Product visuals are emoji characters rather than image assets.
- On screens 900px wide or narrower, the navbar links are hidden and no mobile menu is provided.
- The project does not include automated tests.

## Future improvements

- Persist the cart in `localStorage`.
- Move product data into a separate JSON file or JavaScript data module.
- Render products dynamically instead of hardcoding twenty cards in HTML.
- Add product images, categories filtering, search, and sorting.
- Implement a real wishlist.
- Add a checkout flow and order summary.
- Add a mobile navigation menu.
- Improve accessibility with semantic controls, labels, and keyboard support.
- Add backend support if real products, payments, or orders are needed.

## Team and acknowledgements

- Project members: TODO — add member names.
- Project guide: TODO — add guide name.
- Repository: https://github.com/Hemasundhar414/wishbox

Built with HTML, CSS, and vanilla JavaScript.

## License

No `LICENSE` file is currently included in the repository. The footer contains `© 2026 WISHBOX. All Rights Reserved.`, but TODO: choose and add an appropriate license file if the project will be reused or distributed.

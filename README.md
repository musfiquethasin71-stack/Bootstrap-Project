# OpenAir Adventure

[**Visit the website**](https://musfiquethasin71-stack.github.io/Bootstrap-Project/index.html) · [Plan a first trip](https://musfiquethasin71-stack.github.io/Bootstrap-Project/index.html#trip-builder) · [Browse the shop](https://musfiquethasin71-stack.github.io/Bootstrap-Project/shop.html) · [Meet the team](https://musfiquethasin71-stack.github.io/Bootstrap-Project/about.html#team-title)

[![OpenAir Adventure — Slow down. Look up.](./openair-adventure-logo.png)](https://musfiquethasin71-stack.github.io/Bootstrap-Project/index.html)

What should you pack for your first night outside? Our team built this responsive storefront for a fictional camping brand. Visitors can start with a trip recommendation or go straight to the 17-product catalog.

**My contribution · Syed Hoque, Code Supervisor**  
I organized the code shared across the three pages and built the shopping cart. A visitor can add gear in the shop, return to the trip planner and still see the same items and quantities.

## Try it in a minute

1. Open the [trip builder](https://musfiquethasin71-stack.github.io/Bootstrap-Project/index.html#trip-builder). Compare the suggested gear for a short stay with the recommendation for cold weather.
2. Follow a [filtered link to tents](https://musfiquethasin71-stack.github.io/Bootstrap-Project/shop.html?category=Tents). Open **Quick View** to inspect a product and add it to the cart.
3. Change the quantity, switch pages and reopen the cart. The selection stays in the same browser. Checkout is a simulation. No payment is taken or order shipped.

## How it works

| Feature | Implementation |
| --- | --- |
| Responsive layout | Bootstrap 5.3.8 handles the grid, navigation and dialogs. [Custom CSS](./styles.css) defines the brand styles and light and dark themes. |
| Catalog | [Shop HTML](./shop.html) holds the product cards. JavaScript reads the category from the URL so a filtered view can be shared. |
| Trip builder | [Shared JavaScript](./script.js) checks weather, group size and trip duration to select a kit. Cold weather takes priority. |
| Cart | Product buttons carry an action and product ID. A shared handler updates quantities and totals. The cart restores known products from browser storage. |

## Run locally

Clone the repository and run these commands from its root with Python 3 installed.

```sh
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000/) and stop the server with Ctrl+C. No build step or database is required. Bootstrap, Google Fonts and Unsplash photography load over the internet.

## Team

| Contributor | Responsibility |
| --- | --- |
| David Gaibor | Project management and presentation planning |
| Syed Hoque | Code structure and shopping cart |
| Liliany Castro | Page copy and product descriptions |
| Jarin Jahra | Content and visual design |
| Eric Mejia | Visual system and styling |

AI tools assisted with formatting, targeted code simplifications, browser checks, packaging and repository documentation.

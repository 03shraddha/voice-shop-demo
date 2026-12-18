# Voice tools

The model calls these seven tools, defined in `src/voice/tools.ts`. The [README](../README.md) says what they give a reader.

| Tool | Parameters | What it does |
|---|---|---|
| `add_to_cart` | `product`, `quantity` (default 1), `size`, `color` | Adds a product. A missing size or color becomes the first one listed for that product |
| `remove_from_cart` | `product` | Removes a product, or reports that it is not in the cart |
| `update_quantity` | `product`, `quantity` | Sets the quantity, and 0 removes the product |
| `apply_promo_code` | `code` | Applies a promo code, or returns the error |
| `navigate_to_page` | `page`: `products` or `checkout` | Opens the product list or the checkout page |
| `fill_shipping_field` | `field`, `value` | Fills one shipping field |
| `get_cart` | none | Returns the items, subtotal, promo code, discount and total |

## Values

- `product` is one of Classic Hoodie, Runner Sneakers, Canvas Backpack, Slim Sweatpants.
- `field` is one of name, email, phone, address, city, state, zip, country.

## Ghost cursor

`add_to_cart`, `apply_promo_code` and `fill_shipping_field` move the ghost cursor to the element first. When the cursor is not available, the element gets a short highlight instead.

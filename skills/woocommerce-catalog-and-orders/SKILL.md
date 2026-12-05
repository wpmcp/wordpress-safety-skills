---
name: woocommerce-catalog-and-orders
description: Edit WooCommerce products, prices, stock, variations, coupons and orders without breaking the store. Use when the user asks to change prices, update stock, bulk-edit products, fix a product, create a coupon, change an order status, or look up orders on a WooCommerce site.
license: GPL-2.0-or-later
compatibility: Any agent with WP-CLI and the WooCommerce CLI (wp wc), or the WooCommerce REST API with keys or an application password. WPMCP is optional.
metadata:
  maintainer: WPMCP
  source: https://github.com/wpmcp/wordpress-safety-skills
---

# Working on a WooCommerce store

A product is a post, but editing it as a post is wrong. Price, stock, tax
class and visibility live in meta that WooCommerce keeps in sync with its own
lookup tables. Writing `_price` with `wp post meta update` or SQL leaves a
product that shows one price and sorts or filters by another.

**Use WooCommerce's own commands or REST endpoints. Always.**

## Catalog reads

- Find before you page: `wp wc product list --user=<admin> --search="hoodie"
  --fields=id,name,sku,price,stock_status` or
  `GET /wp-json/wc/v3/products?search=hoodie&per_page=20`.
- One product in full: `wp wc product get <id> --user=<admin>`.
- Categories before you assign them: `wp wc product_cat list --user=<admin>`,
  so you reuse "T-Shirts" instead of creating "Tshirts".

`wp wc` commands need `--user=<id or login>` of a user who can manage
WooCommerce.

## Catalog writes

- Change only the fields you mean to: `wp wc product update <id>
  --user=<admin> --regular_price=24.00`. REST: `PUT /wc/v3/products/<id>`
  with just those fields.
- Prices are customer-visible at once. Confirm the number and the currency
  with the user before writing, and read the product back after.
- Stock: decide with the user whether you are setting a quantity
  (`--manage_stock=true --stock_quantity=12`) or a status
  (`--stock_status=outofstock`). A quantity on a product that does not manage
  stock changes nothing visible.
- Do not delete products that appear in past orders; it damages reports. Set
  them to draft or out of stock and say why.

## Variations, coupons and tax

- Variations: `wp wc product_variation list <product_id> --user=<admin>`, then
  `wp wc product_variation update <product_id> <id> ...`. Check the parent's
  attributes first.
- Coupons: create them as drafts first (`--status=draft`) unless the user says
  publish, and check the rules (expiry, usage limit, minimum spend) with them.
- Tax rates change what every checkout charges. Confirm rate, country and
  class before `wp wc tax create` or `update`.

## Bulk changes

For "raise every product in Hoodies by 5%":

1. List the affected products with their current prices.
2. Show the user the list and the new prices (rounded the way the store
   rounds), and get a yes.
3. Save the before list (id, regular price, sale price) to a file.
4. Update one product, read it back, then the rest in small groups, reading
   back each group. A single SQL update is faster and is the wrong trade on a
   live store.
5. Undo is writing the saved prices back the same way.

## Orders

Orders are financial records. Read freely, write narrowly.

- Look ups: `wp wc shop_order list --user=<admin> --status=processing` or
  `GET /wc/v3/orders?status=processing`.
- Status changes (`wp wc shop_order update <id> --status=completed`) send
  customer emails and can restock items or start refunds. Say the effect
  before you make the call; emails cannot be taken back.
- To record what happened, add an order note
  (`POST /wp-json/wc/v3/orders/<id>/notes` with `note`, or the matching
  `wp wc` note command) instead of changing order data.
- Never edit totals or line items through SQL or meta. A wrong total is a
  refund or an adjustment, and that is a human decision.

## With WPMCP (optional)

On a site with the free [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=woocommerce-catalog-and-orders)
plugin, `wpmcp/list-products`, `wpmcp/get-product` and `wpmcp/update-product`
do this over MCP with a snapshot before each product write, and
`wpmcp/bulk-update-products` returns a session id that undoes the whole batch
with `wpmcp/rollback-session`. `wpmcp/add-order-note` and
`wpmcp/update-order-status` cover orders; emails already sent by a status
change are not undone.

=== Prrint — Photo Print Studio for WooCommerce ===
Contributors: masudrana175
Tags: woocommerce, photo prints, print shop, image upload, product designer, photo printing
Requires at least: 5.8
Tested up to: 6.6
Requires PHP: 7.2
Stable tag: 1.44.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Turn WooCommerce products into a photo print shop: multi-photo upload, crop editor, sizes, papers, borders, live pricing, print-ready files.

== Description ==

Prrint adds a complete photo print ordering studio to WooCommerce product
pages, the way dedicated print sites work:

* Multi-photo drag & drop upload with progress bars
* Full editor per photo: crop/zoom/rotate, one-click filters (B&W, Warm,
  Cold, Vintage, DuoTone, Legacy, Smooth), brightness/contrast/saturation
  adjustment, text/caption layers, sticker shapes, a freehand draw brush,
  and a custom-color border
* Crop frame locked to the selected print size aspect ratio
* Configurable print sizes and paper/finish options with surcharges
* Quantity stepper and live per-item + total pricing
* Live DPI print-quality indicator
* EXIF orientation normalization for phone photos
* Cart thumbnails showing the customer's actual crop
* Print-ready 300 DPI JPEGs generated on checkout, with admin download
  buttons and a per-order "Download all as ZIP"
* Global settings page plus per-product overrides
* "My Prints" order history in My Account with one-click reorder
* "My Photos" — a permanent, personal saved-photo library for signed-in
  customers, filled automatically as they upload
* HPOS compatible, no jQuery, no template overrides, GD-only requirement

== Installation ==

1. Upload the `prrint` folder to `wp-content/plugins/`.
2. Activate the plugin (WooCommerce must be active).
3. Publish the auto-created draft "Photo Prints" product, or enable the
   Print Studio checkbox in any simple product's "Print Studio" tab.
4. Adjust sizes/papers under WooCommerce → Prrint Studio.

== Frequently Asked Questions ==

= Where are customer photos stored? =
In `wp-content/uploads/prrint/` with random unguessable names. Temporary
uploads are purged after the configured retention window (default 14
days; WooCommerce → Prrint Studio → Quality & uploads); files attached to
orders, and a signed-in customer's saved photo library, are kept.

= Do customers need an account to save/reuse their photos? =
No — uploading without signing in still gets a "Your Photos" section on
the studio page, remembered via a cookie for an admin-configurable window
(default 90 days, resets on each new upload) instead of forever. Signing
in gets a permanent library instead, viewable in My Account.

= Does it work with variable products? =
This version targets simple products; sizes/papers replace variations.

== Changelog ==

= 1.44.3 =
* The studio product page (e.g. "Custom Design") now also redirects to Customize Your Image when the studio page names its product with [prrint_studio id="…"], not only when it is the product set in the settings.

= 1.44.2 =
* Order screen: the plugin's internal item data (file paths, crop and design data) is no longer listed under each print; the print files stay available as buttons.

= 1.44.1 =
* The studio's own product page (e.g. "Custom Design", reached from the
  product link in the cart) now forwards to the studio page, keeping any
  choices in the link, instead of showing the studio squeezed into the
  product summary column.
* On any other product with Print Studio enabled, the studio moves below
  the product summary and uses the full page width.

= 1.44.0 =
* Sales tax set up the way ColorPlak asked: approved framers with a
  seller's permit / resale number on file buy tax-free (the number is
  saved on the order with a note); everyone else is taxed normally.
  Shipping (box rates and freight quotes) is never taxed.
* Cart and checkout show "We ship within the United States. For Canadian
  orders, please contact us at 951-302-4600 or Printing@colorplak.com."
  under the shipping options (filter: prrint_shipping_area_note).

= 1.43.2 =
* Fix: after updating, carts that already existed could keep showing the
  old shipping options (e.g. only Local Pickup instead of "Freight —
  quoted after you order"), because WooCommerce reuses each cart's saved
  rates. Shipping rates are now refreshed after each plugin update, when
  the quote-request setting is switched, and after the one-click setup.

= 1.43.1 =
* Oversized carts taken as quote requests keep the "Call 951-302-4600"
  button under "Proceed to checkout", for questions about the freight.

= 1.43.0 =
* Oversized orders can now be placed online as freight quote requests
  ("order now, pay later"). Shipping shows "Freight — quoted after you
  order" ($0) and the only payment option is "Request a freight quote —
  pay after we confirm shipping". The order is saved as "Quote requested"
  with no payment; the store gets the New order email and the customer a
  note explaining the next step.
* Staff add the freight to the order (edit the shipping line, Recalculate)
  and choose Order actions → "Send freight quote to customer (payment
  link)", which emails the invoice with a "Pay for this order" link (card,
  Apple Pay, payment plans…). Paying moves the order to Processing.
* New Colorplak Box Shipping option "Take the order as a quote request"
  (now the default). Methods still on the old default "Block checkout" are
  switched once; "Block checkout" and "Charge the box" remain available.
* Local Pickup – Temecula stays a normal paid checkout for oversized orders.

= 1.42.0 =
* Automatic updates from GitHub: new Prrint versions now appear in
  Dashboard → Updates and on the Plugins screen with "Update now",
  "View details" (changelog) and the "Enable auto-updates" toggle, like any
  other plugin. WordPress checks twice a day; "Check for updates" under
  Prrint on the Plugins screen checks right away.
* For a private repository, add define( 'PRRINT_GITHUB_TOKEN', '…' ); to
  wp-config.php (a read-only token; it is only sent to GitHub).

= 1.41.1 =
* Oversized carts: "Proceed to checkout" (which led to WooCommerce's
  generic "issues with your cart" page) is replaced by "Request a freight
  quote" — an email to Printing@colorplak.com pre-filled with the cart's
  items and sizes — and a "Call 951-302-4600" button. Opening the checkout
  page with such a cart goes back to the cart.

= 1.41.0 =
* New Settings → Shipping tab with a one-click "Set up Colorplak shipping"
  button: creates a "United States" zone (or uses the zone already covering
  the US) and adds Colorplak Box Shipping (default settings) and "Local
  Pickup – Temecula" (free). Only what's missing is added, so it's safe to
  run again; existing methods and settings are kept. The tab also shows
  where the method is active (with Edit zone links) and the box chart.
* `wp prrint shipping-setup` does the same from the command line.

= 1.40.0 =
* New shipping method "Colorplak Box Shipping" (WooCommerce → Settings →
  Shipping → a zone → Add shipping method). Prices shipping from each
  print's size in square inches and the number of prints, using the box
  chart: up to 224 sq in $8 box + $14 freight (10 per box); 225–600 $17 +
  $19.50 (6); 601–1200 $24 + $28 (4); 1201–1728 $34 + $55 (2); over 1728
  oversized ($45 box, freight quoted). The table is filterable
  (prrint_shipping_tiers).
* Sizes come from the "Size" variation attribute (pa_size or a custom
  "size"; 8x12, 8 x 12, 8×12, decimals) or from the print size of items
  made in "Customize your image" (custom sizes included). Virtual,
  downloadable, "Custom Design" and framer wholesale lines are skipped;
  other items with no size ship as the smallest box and are logged
  (WooCommerce → Status → Logs, source "prrint-shipping").
* Per method: title (rate reads "Standard Shipping (2 boxes)"), calculation
  (upgrade the whole order to the largest print's box — default — or
  separate boxes per size tier), oversized prints (block checkout with a
  "contact us for a freight quote" notice — default — or charge the $45
  box only) and an optional free shipping threshold.
* The cart shows a "Shipping estimate" line before an address is entered.
* `wp prrint shipping-test` runs the shipping test cases on the live site.

= 1.39.1 =
* Fix: the remove (trash) button under each photo was invisible on themes
  that make button text white. It's now a labelled "Remove" pill next to
  "Add size", with its own colors (red on hover), so a wrongly added size
  can always be removed.

= 1.39.0 =
* Redesigned the options panel next to each photo: a "Print options"
  heading, fields starting at the top, the style description in a soft
  info box, White border + quantity in one bordered row, and the line total
  (with "2 × $53.60" underneath) pinned to the bottom with Add size/remove.
* "Use this photo" (My Photos) now shows a spinner and "Adding photo…",
  ignores extra clicks, and a "Preparing your photo…" card appears where
  the photo will land until it's ready.

= 1.38.0 =
* Customers can change the background behind their photo previews: a small
  swatch bar at the bottom-left of each photo offers the store's default,
  white, light grey, grey, charcoal, black, or any color from the rainbow
  picker. It's a viewing aid only (never printed or sent with the order),
  applies to every photo, and is remembered on that device.

= 1.37.0 =
* The photo preview area (and My Photos thumbnails) use a solid background
  instead of the checkerboard pattern: light grey by default, editable
  under Settings → Colors → "Photo preview background".

= 1.36.1 =
* A crop that fills the photo keeps filling it when the print size or
  custom size changes (e.g. typing 48 then 13 now gives the full-width
  48x13 crop); a zoomed-in crop keeps its zoom.

= 1.36.0 =
* Fix: a print size could be billed wrongly if a shop variation sold out
  (or came back) while a customer was designing. The studio now sends the
  size's dimensions with it and the server matches by dimensions; a size
  that's no longer sold is refused with a message instead.
* Fix: typing a custom size no longer shrinks the crop. Custom sizes apply
  when the customer leaves the field (Tab/Enter), not per keystroke, and a
  size change keeps the crop's zoom instead of its width.
* No more red "at least 4"" errors flashing while a number is being typed.
* Theme button padding can no longer stretch the studio's icon buttons
  (editor tools, My Photos icons): one reset for every studio button.
* Product size caches are only cleared when a product a style uses (or
  could use) changes, or a page is saved — not on every sale or post
  deletion. Publishing the studio page now shows "Customize your image"
  right away.
* Downloads of custom sizes are named like print-48x13-colorbox.jpg.
* The card and editor custom size inputs share one implementation, and
  inch values use one formatter.

= 1.35.1 =
* My Photos: the download and delete icons under each saved photo are now
  matching circles. The theme's button padding was stretching the delete
  button into an oval; the "Use this photo" button is also protected from
  theme button styles.

= 1.35.0 =
* Custom size in the image editor: the Common size grid ends with a
  "Custom" tile. It opens width × height inputs (inches, to 1/8") that
  reshape the crop box as the customer types, with the size, price and the
  style's maximum shown underneath. Same limits and pricing as the photo
  card; Done carries the custom size back to the card, Undo/Redo and Reset
  include it.

= 1.34.0 =
* Custom sizes: the Size dropdown ends with "Custom size…", where the
  customer types any width × height in inches (to 1/8"), e.g. ColorBox
  48 x 13. The preview, crop and editor take that exact shape, and the
  order line reads "48×13 (custom)".
* Priced the way ColorPlak's price sheet prices custom sizes: a listed
  size costs its own price; any other size costs the next listed size up
  by square inches; above the largest listed size, that size's price per
  square inch. The server re-checks and re-prices every custom size.
* Limits per style: at least 4" a side (setting), up to each style's
  maximum — automatic: metal 40x60, Hi-Lite 20x30, others 48x96 — or a
  "Max custom size" set per style in the styles table. Switching to a
  smaller style shrinks the size to fit; out-of-range entries show an
  error and keep the last valid size.
* Product pages with "Customize your image" also get "Need a custom size?
  Enter any size here", which opens the studio on that style with Custom
  size selected.
* New Settings → Products → Custom sizes card: turn custom sizes on/off and
  set the smallest side.

= 1.33.1 =
* The download button on each photo now saves the customized image —
  crop, rotation, flips, filters, text, stickers, drawing, overlay and
  white border — as a JPEG at the photo's own resolution, instead of the
  original upload. Named after the size and style, e.g.
  print-8x10-colorlite.jpg. The edge color isn't part of the file (it's
  the product's side, not the print).

= 1.33.0 =
* Style dropdown now lists ColorPlak's full range: Metal only, Metal Float,
  Metal Lite, Acrylic mount only, Acrylic Float, ColorLite, ColorFloat,
  ColorBox, Hi-Lite, LitePlus, Lam & Mount, Unstretched Canvas, CanvasLite,
  CanvasFloat, CanvasBox, Canvas Lam & Mount and Stretched Canvas (after
  Paper print). Edge colors are offered on ColorLite, ColorBox, Metal Lite
  and CanvasLite. Stores still on the old untouched list get the new one.
* Styles take their sizes and prices from the matching shop product: a
  style is linked to the variable product of the same name ("COLOR LITE" =
  ColorLite), or one picked under Settings → Product styles → "Sizes &
  prices from". The studio then shows exactly that product's sizes at its
  prices (per orientation), so a ColorLite 8x10 costs the same in the
  studio and on the product page. Paper is hidden for linked styles; the
  server re-prices from the product, and the order line records the
  product and variation. Unlinked styles keep the Print sizes and Paper.
* Linked product pages show "Customize your image" instead of quantity +
  Add to cart. It unlocks once the customer picks the options and opens the
  studio with that style, size and orientation already chosen.
* Style is now the first dropdown on each photo; the editor's size grid
  follows the photo's style.
* New "Studio page" setting chooses where "Customize your image" goes
  (automatic: the Create Your Print page, else a page with [prrint_studio]).

= 1.32.0 =
* [prrint_framers_corner] on its own now renders the whole Framers Corner —
  no other shortcodes needed. Visitors get a welcome header with the
  benefits, a login box and the application form side by side; pending and
  declined framers get a status card; approved framers get a dashboard with
  tabs: New order, Wholesale prices, Edge colors and My orders.
* Wholesale prices are now collapsible toggles, one per product line (Wood,
  Metal, Acrylic, Canvas, Print only) plus Boxing & freight, each showing
  its products, maximum size and lowest price; sizes a line isn't offered
  in are left out.
* Edge colors tab shows the chart as swatches (code + name, ColorBox
  exceptions marked). My orders lists recent wholesale orders with P.O.,
  status and total, plus the mail-in address.
* New look for the whole Framers Corner, using the Studio colors from the
  settings and protected against theme button/input styles.
* The Framers Corner page is switched to the single shortcode automatically
  if its content was never edited. Pages that put their own content inside
  [prrint_framers_corner]…[/prrint_framers_corner] keep showing it, and the
  order form / price list shortcodes still work on their own.

= 1.31.1 =
* Settings page (WooCommerce → Prrint Studio) split into tabs — Products,
  Editor, Colors, Quality & uploads, Studio page, Framers — instead of one
  very long page. The tab bar and Save button stay pinned at the top while
  scrolling, the open tab is remembered after saving, and Save still saves
  every tab at once.
* The 33-row edge color list now scrolls inside its own box with its column
  headers pinned.

= 1.31.0 =
* New: online framer order form ([prrint_framer_order_form]), the web version
  of ColorPlak's paper order form, for approved framers only. One row per
  piece: title, length x width, quantity, product/style, edge color, print
  condition, Mat/Colored Border (+33%), Recut ($5), Trim ($2), leather
  lamination (prints), special instructions. Whole order: P.O. number, date
  needed by, Rush (+50%) and Blind ship. Live prices and totals as they type,
  "Save draft" to come back later, then normal WooCommerce checkout, so any
  installed gateway (Stripe, PayPal…) takes payment.
* Wood products can be mailed in (framer price sheet) or printed from an
  uploaded file ("Digital print" — printed-by-ColorPlak prices); metal,
  acrylic, canvas and paper are always printed from a file. Mailed-in rows
  require a print condition and show the mail-in address.
* Pricing follows ColorPlak's rules: a listed size is billed as itself, any
  other size by square inch at the next size up (within 1/8"); maximum sizes
  Wood 48x96, Metal 40x60, Acrylic 48x96, Canvas 48x96, Print only 48x96.
  Boxing and freight come from the price sheet's per-box rules (oversized
  freight is quoted after ordering). Optional per-framer discount %.
* New: WooCommerce → Wholesale prices — every price from the 2025 price sheet,
  editable per product line, plus the boxing/freight rules, with a reset to
  the sheet. 16x24 Metal Float set to $124 as ColorPlak confirmed.
* New: [prrint_framer_price_list] shows approved framers the price list.
* Price sheet note: it lists 24x30 as 700 sq in (it is 720); sizes now use
  their real square inches so a 24x30 isn't billed at 24x32.
* Orders show the framer, P.O., needed-by date, rush and a prominent
  BLIND SHIP flag in the admin; each line keeps all its details and the
  uploaded file. The Framers Corner page gets the form and price list.

= 1.30.0 =
* New: framer (trade) accounts. Framers apply on a "Framers Corner" page
  (business name, contact, phone, address, optional website and seller's
  permit number). New applicants get an account in "pending" status and you
  approve or decline them under WooCommerce → Framers, which shows a count of
  waiting applications. You get an email for each new application (address
  set in Prrint Studio settings → Framer accounts) and framers are emailed
  when they are approved or declined.
* New: [prrint_framers_corner]…[/prrint_framers_corner] shortcode. Approved
  framers see what's inside it; everyone else sees a login + application
  form or their application's status. A draft "Framers Corner" page using it
  is created automatically.
* Framer status and business details are editable on each user's profile,
  and shown in a "Framer" column on the Users list.
* Remove the Classic, Deco and Empire styles and the V – Electric Purple
  edge color, which ColorPlak no longer offers. Sites still on the
  unedited 1.29 lists get the updated lists automatically.

= 1.29.0 =
* Load ColorPlak's real Style list as the default: Paper print, ColorLite,
  ColorFloat, ColorBox, Classic, Hi-Lite, Canvas, Deco and Empire, each with
  its description, which is now shown to customers under the Style dropdown.
* Load ColorPlak's 34-color edge chart as the default Edge Colors, each with
  its chart code ("A - Matte Black", "CF - Carbon Fiber", ...). Colors are
  sampled from the chart itself; marble/wood finishes use their average tone.
* Edge colors can now be marked "Not available for" specific styles: Navy
  Blue (J) and Hammer Copper (HC) are hidden for ColorBox, as on the chart,
  and the server refuses them for ColorBox too.
* Stores still holding the old 5-color / 3-style placeholder lists get the
  real lists automatically; lists an admin has edited are left untouched.
* Raise the edge color limit from 30 to 100 (the chart alone has 34).

= 1.28.0 =
* Make the photo the main element on the order screen: each uploaded
  photo is now a full-width row with a large preview (up to ~800px wide on
  desktop) and its Size/Paper/Style/Edge Color options in a column beside
  it, instead of a small fixed-width card. On phones the options stack
  under the photo. Previews are rendered at a higher resolution to stay
  sharp at the larger size, and the edge-color frame is thicker to match.

= 1.27.0 =
* Rebuild the Transform (crop) tool to work like a classic crop tool: the
  whole photo stays still and a crop box sits on top of it — drag the box
  to move it, drag any corner (or scroll) to resize it. Outside the box is
  dimmed; the box shows a rule-of-thirds grid and corner handles, and can
  never be moved or sized off the photo, even when straightened.
* Add a "Common" grid of print sizes to the Transform panel (each store
  size in landscape and portrait, e.g. 6 X 4 / 4 X 6). Picking one changes
  the print size right in the editor, and Save updates the photo card.
* Move flip, straighten and rotate to a bar under the photo: flip
  horizontal/vertical, a dotted Straighten dial (drag sideways,
  double-click to reset) and separate rotate left/right buttons.
* Undo/Redo now also steps back through crop box moves and resizes.
* Remove the inch/pixel rulers (and their "Editor ruler units" setting)
  and the zoom slider/buttons, which the crop box replaces.

= 1.26.0 =
* Add a "Style" dropdown under Paper (e.g. Paper print, ColorLite,
  Color Box), configured under WooCommerce → Prrint Studio → Product
  styles, each with an optional surcharge added to the price.
* Add an "Edge Color" dropdown for styles marked as having a colored
  edge. The chosen color is drawn around the customer's photo preview as
  they pick it, and shown on the cart thumbnail. Edge colors are managed
  under Prrint Studio → Edge colors. Style and edge color are recorded on
  the cart line, the order, and replayed by Reorder.
* Add a "Studio colors" section to the settings page: primary/button
  color, button text, text, photo card background and the Total bar.
* Stop themes from restyling the studio's buttons (e.g. turning them
  pink and uppercase): all studio styles are now scoped to the studio
  container so they out-rank typical theme button/select rules.
* Replace the studio's section spacing rule with a flex column gap, and
  stop an empty photo list from adding a blank gap.
* Fix the Straighten (fine rotation) angle not being sent when adding to
  cart, and not being kept by "Add size" — both now carry it through.

= 1.25.0 =
* Add a continuous "Straighten" slider to the photo editor's Transform
  panel (-45° to +45°, half-degree steps) for fine leveling of tilted
  horizons, on top of the existing 90°-quarter-turn rotate buttons. The
  live preview, the cart/card thumbnail, and the final print-ready file
  all apply the same rotation, and panning is automatically clamped so a
  straightened photo can never expose an empty corner.
* Restyle the cart-page photo item cards: larger rounded corners, a
  subtle hover lift, roomier spacing around the size/paper dropdowns and
  border checkbox, and a custom-styled select arrow in place of the
  browser default.

= 1.24.0 =
* Redesign the studio page's "Your Photos" tiles: bigger photos, a
  roomier "Use this photo" button, and larger download/delete icons in
  a bigger tap target — was cramped at ~120px wide, now ~190px+ with
  proportionally larger everything.
* Harden every icon against being squished or resized by a theme's own
  CSS (some themes apply `svg { width: 100%; height: auto }` globally
  for responsive images) or an HTML-minifying cache plugin — icons now
  explicitly reassert their own fixed size regardless.
* Change the default "Keep guest photo libraries for" setting from 90
  days to 20. Only affects sites that have never saved the settings
  page since this was added — if you already saved it once, the 90
  saved to your database won't change on its own; edit the number in
  WooCommerce → Prrint Studio → Quality & uploads if you want 20 now.

= 1.23.0 =
* Replace every emoji/Unicode symbol used as a UI icon (editor tool rail,
  Transform panel buttons, text alignment, refresh/download/delete/add-size,
  admin settings card icons) with a consistent set of hand-drawn inline SVG
  icons. No icon font, no CDN — matches the plugin's existing "no external
  libraries" design, and renders identically across every OS/browser instead
  of relying on however that system happens to render 🔖/☼/⯇/🗑/etc.
* Fix a bug caught while doing this: the studio page's Refresh button
  temporarily swapped its own `textContent` to show "Refreshing…" and back —
  which would have silently deleted its new icon the first time it was
  clicked, since `textContent` replaces *all* children, icon included. The
  label is now a separate span so only the text swaps.

= 1.22.0 =
* Redesign the WooCommerce → Prrint Studio settings page: a proper header,
  an icon + consistent hierarchy on every card, the Editor tools/Filters/
  Overlays/Elements/Text Design checkboxes now read as toggle chips
  instead of plain checkbox rows, and cleaner tables. Previously it was
  almost entirely stock WordPress `form-table` styling.
* Fix a bug caught while building that redesign: an initial "sticky save
  bar" pinned itself to the viewport bottom for the *entire* scroll of
  the (long) settings page, since it's the last element in a very tall
  form — covering later cards' content the whole way down instead of
  only appearing near the true end. Reverted to a plain, non-sticky
  save button.

= 1.21.0 =
* Add a "Your Photos" library for customers who upload without signing
  in, remembered via a cookie (not tied to any account) — same "Use this
  photo" / download / delete controls a signed-in customer's permanent
  library already has, on the studio page. A new admin setting ("Keep
  guest photo libraries for (days)", default 90) controls how long an
  inactive one is kept before automatic cleanup; any new upload resets
  the clock. A signed-in customer's library remains permanent, unchanged.
* Fix: the AJAX endpoints backing the photo library (list/use/delete)
  were never registered for non-logged-in requests at all (no `nopriv`
  hook), so this whole feature was unreachable for guests until now.
* Full review pass across the plugin's PHP: cart/checkout integration,
  admin order tools, and the product-editor tab all checked for
  correctness — no other issues found.

= 1.20.0 =
* Add admin control over exactly which Filters, Overlays and Elements
  (shapes) show in the editor, matching the existing whole-tool on/off
  switches — e.g. keep the Filters tool on but only offer B&W and Warm.
  "None" always stays available for Filters/Overlays so a customer can
  clear one they applied.
* Add a "Preview" button next to the studio product picker in
  WooCommerce → Prrint Studio that opens the live [prrint_studio] page
  in a new tab.
* Fix a double-escaped "&" in the new settings card's heading.

= 1.19.0 =
* Font Family in the Text tool is now a proper styled dropdown: click to
  open a searchable list of popular Google Fonts, each option rendered in
  its own font, or type any Google Fonts name and press Enter — still
  "unlimited," just easier to browse. Fixed a bug (only reachable if a
  site's localized strings are incomplete, e.g. right after an update)
  where the search box could throw and leave the list stuck half-filtered.
* Polish pass across every editor tool: sliders (Adjust, Text, Border,
  Focus, Draw) now have a custom thumb/track instead of the plain browser
  default; color swatches, filter/overlay preview tiles, shape buttons and
  the tool rail icons all got hover/active micro-interactions (lift, glow,
  scale) for a more polished, consistent feel across every panel.
* Verified the crop tool (drag, scroll/slider/typed-number zoom, the
  numeric Crop Size fields, Keep Resolution) end-to-end with an automated
  browser test against the real plugin code — found no bugs in it. If
  crop still isn't working on your site, please confirm you're on this
  version and describe exactly what happens (nothing responds? an error?
  the final print looks wrong?) so it can be reproduced and fixed.

= 1.18.0 =
* Add unlimited Google Fonts to the Text tool: type any Google Fonts family
  name (with autocomplete suggestions for popular ones) instead of only
  the bundled Liberation Sans. The browser preview loads it live from
  Google Fonts; the print pipeline downloads and caches a matching TTF the
  first time it's used (falling back to Liberation Sans automatically if
  a site has no outbound internet access or the name doesn't match a real
  font, so a print never fails to render).
* Add an on-canvas floating toolbar (Edit, Move To Front, Duplicate,
  Delete) above the selected text or shape layer, alongside the existing
  side-panel controls.

= 1.17.0 =
* Add a numeric "Crop Size" (W × H, in source-photo pixels) to the Transform
  panel — type exact numbers instead of only dragging the zoom slider or
  scroll-wheeling; the two fields stay locked to the selected print size's
  aspect ratio, so entering one updates the other.
* Add a "Keep Resolution" checkbox next to it: turn it on and the editor
  won't let you zoom in past the point where the print would drop below
  the configured target DPI.

= 1.16.0 =
* Polish the Transform panel's buttons (Rotate, Orientation, Flip H/V,
  Reset): proper padding and a subtle fill instead of a faint outline,
  plus consistent spacing between rows and above/below the zoom slider.
* Add a typeable Zoom % field next to the slider for precise numeric
  zoom control.
* Add an inch/pixel ruler along the editor's print frame, with a new
  admin setting (Quality & uploads → "Editor ruler units") to choose
  which.
* Add 5 more Elements shapes: Triangle, Diamond, Pentagon, Hexagon,
  Cross — 11 total now.

= 1.15.0 =
* Add a "Keep uploaded photos for (days)" setting (default 14, applies
  to every upload, signed in or not) — replaces a hardcoded 8-day
  cleanup, and the upload token's own expiry now matches it so it
  never goes stale before the file does.
* Fix: the customer's actual edited/cropped photo now shows correctly
  in cart and checkout on stores using the WooCommerce Cart/Checkout
  Blocks (the now-default React-based checkout), which don't respect
  the classic PHP template filter Prrint already used.
* Add the print preview and a Download image link to the customer's
  order-received/View order page and to order emails — previously
  neither showed any image or download link at all.
* Polish the studio page's overall layout: consistent spacing between
  sections, a divider before "Your uploaded photos," and a max-width
  so it doesn't feel sprawling on very wide screens.

= 1.14.0 =
* Add "Your uploaded photos" directly to the studio page for signed-in
  customers: their saved photo library shows by default, with Use
  this photo (starts a new size/paper/qty/cart item from it), Delete,
  Download, and a Refresh button next to Upload.
* Add a Download link to every item card and saved photo, so
  customers can save their original file locally.
* Filters and Overlays swatches now preview on the customer's own
  photo instead of a generic color gradient, so it's clear what each
  style actually does before picking one.

= 1.13.0 =
* Redesign the My Account pages (My Prints, My Photos), which had
  never gotten the same visual attention as the studio/editor. Uses
  the studio's own design tokens for a consistent look: card-style
  print history rows with pill action buttons, hover-lift photo
  tiles, and a mobile layout where the table collapses into stacked
  cards below 700px.

= 1.12.0 =
* Add admin controls under WooCommerce → Prrint Studio: pick which
  product the [prrint_studio] standalone page designs against, turn
  whole editor tools on/off, choose which Text Design layouts show,
  and edit the text/background/border/shape/draw color palettes
  offered to customers (comma-separated hex, with a live preview).

= 1.11.2 =
* Fix: the editor and the sticky "Add to cart" bar showed on page load
  even before a photo was uploaded, permanently covering the upload
  dropzone underneath — on every page (product page and [prrint_studio]
  alike). A CSS `display: flex` declaration on both elements silently
  overrode the browser's own `[hidden]` behavior, since author
  stylesheet rules always take precedence over the user-agent default
  regardless of specificity. Added explicit `[hidden] { display: none }`
  rules for both.

= 1.11.1 =
* Fix: [prrint_studio] on a Page rendered unstyled and non-functional —
  its CSS/JS were enqueued from inside the shortcode callback, which
  runs too late (after wp_head() has already printed styles in
  virtually every theme). Assets are now enqueued at the correct time
  by detecting the shortcode on the current page during the standard
  wp_enqueue_scripts hook, matching how the product-page integration
  already worked.

= 1.11.0 =
* Add a [prrint_studio] shortcode: the full upload/design/order studio on
  any WordPress Page, independent of the WooCommerce single-product
  template. Designs against one product behind the scenes purely to
  process the order (pricing, cart, checkout) — [prrint_studio id="123"]
  targets a specific product, or it falls back to the store's default.
  Activation now drafts a "Create Your Print" page with the shortcode
  already in it. The existing product-page integration is unchanged and
  still works alongside it.
* Add a Text Design tool to the editor: 6 pre-made word-art layouts
  (Banner, Stacked, Quote, Corner Tag, Stamp, Side Strip), plus Shuffle
  Layout and Invert.

= 1.9.0 =
* Add a Focus tool to the editor: Radial, Linear, Mirrored and Gaussian
  tilt-shift style blur, with adjustable position/size/feather, rendered
  identically fast (~1s) at full 300 DPI print resolution.

= 1.8.0 =
* Add Flip Horizontal / Flip Vertical to the editor's Transform panel
  (mirrors the cropped photo, identical in the browser preview and the
  print pipeline), plus a Reset to Default button that clears rotation
  and flip and re-centers the crop/zoom.

= 1.7.1 =
* Editor top bar now shows a live zoom percentage ("− 105% +") in place of
  the static hint text, synced with wheel zoom, the zoom slider, and new
  ± step buttons — matching the reference site's top bar.

= 1.7.0 =
* Add an Overlays tool to the editor: Vignette, Glow, Light Leak, Grain,
  Bokeh, and Scratches texture composites, confined to the photo area
  (not the border), rendered identically in the browser preview and the
  print pipeline. Textures are bundled, procedurally-generated PNGs.

= 1.6.0 =
* Expand the editor's Adjust panel: Gamma, Exposure, Clarity, Shadows,
  Highlights, alongside the existing Brightness/Contrast/Saturation.
  Gamma/Exposure use GD's native gamma correction; Clarity uses a real
  (not approximated) GD convolution sharpen kernel. Shadows/Highlights
  are global brightness/contrast approximations — true per-pixel
  luminance masking is too slow at print resolution without a job queue.

= 1.5.0 =
* Redesigned the Print Studio editor to a full-screen dark theme matching
  a top bar (Undo/Redo, Save/Close), large filter preview tiles, and a
  restructured Text panel (Font Family, Font Size + Alignment, Font/
  Background Color, Line Spacing).
* Add Undo/Redo for filter, adjust, border, rotate/orientation, and text/
  shape layer edits (crop/zoom/pan stay live camera state, not tracked).
* Fixed a layout overflow in the tool panel at narrow widths.

= 1.4.0 =
* DuoTone is now a true 2-stop color gradient (palette remapping), not a
  single-tint approximation — stays fast (~250ms) at full print resolution.
* Add "Add size" on each photo card — order the same photo (same crop and
  edits) in a second size/paper/quantity as its own cart line, without
  re-uploading.

= 1.3.0 =
* Add Elements (sticker shapes: circle, square, star, heart, arrow, line —
  colored, resizable, rotatable) and Draw (freehand doodle brush) to the
  Print Studio editor, alongside the existing Filters/Adjust/Text/Border.
* Sticker shapes are drawn from identical geometry in the browser preview
  and the GD print render, so what you place is exactly what prints.

= 1.2.0 =
* Add a full photo editor to the Print Studio: one-click filters, brightness/
  contrast/saturation adjustment, text/caption layers (font size, bold,
  alignment, color, background, rotation), and a custom-color/width border.
* Bundle Liberation Sans (SIL OFL) so text renders consistently regardless
  of server fonts.
* "My Prints" reorder and the print-ready/preview pipeline now carry the
  full editor design, not just the crop.

= 1.1.0 =
* Add "My Prints" order/print history tab in My Account, with a one-click
  Reorder that re-adds a past print with its exact crop, size and paper.
* Add "My Photos" — a permanent per-customer saved-photo library, filled
  automatically as signed-in customers upload, with delete support.

= 1.0.0 =
* Initial release.

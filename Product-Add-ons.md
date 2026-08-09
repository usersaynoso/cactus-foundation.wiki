# Product Add-ons

The **Product Add-ons for Shop** module (`product-addons-for-shop`) lets a product offer other products alongside itself - screens with a bench desk, a cable tray, extra shelves with a cupboard. The shopper ticks what they want in a small panel under the Add to basket button, makes any remaining choices, and one press puts the whole set in the basket as a tidy group.

It needs the Shop and Shop Variations modules. Product 3D Views and the Space Planner are optional - with them, the product picture can become the product *with* its add-ons.

## What the shopper sees

- **The add-ons panel** sits under Add to basket (place the `Shop: Product add-ons` block beneath `Shop: Add to basket` in the product layout - it renders nothing on products without add-ons). Each add-on is a row: tick it and its remaining choices appear.
- **Sizes sort themselves out.** An option set to *match* follows the main product silently - pick a 1400mm desk and the screens are 1400mm, no question asked. If a size has no matching add-on size, that add-on simply says it isn't available for that choice.
- **Colours follow, until overridden.** An option set to *follow, changeable* pre-selects from the main product (frame colour matching the desk's) and keeps following as the shopper changes their mind - until they change *it*, after which their choice sticks. A "Match my choice again" link puts it back.
- **Quantities are suggested, not imposed.** A recommended-count add-on pre-fills the right number (3 screen sets for a 6 Person desk) and shows a gentle "We'd recommend…" note if changed. A free-count add-on (extra shelves) just starts at 1 and lets them pick.
- **Learn more** opens the add-on's full description - pictures, designed description, specification - in a popup, without leaving the page.
- **The showcase** is an extra tab in the product page's own tab strip (right after Description, named with your word - see Settings), with a card per add-on: Learn more, and an Add button that jumps back to the configurator with that add-on opened.

## The basket, checkout and documents

Each add-on becomes its **own basket line** - priced, stocked, taxed and delivered exactly as if bought from its own page - grouped under the main product with an "Accessory for…" caption. The grouping follows through checkout, the order confirmation, order emails, the admin order view and quote documents (PDF included).

Removing the main product asks "Remove its accessories too?" - either answer, with a working Undo that restores the whole set. Quantities stay independently editable; if they drift from the recommendation, the basket line notes what the recommendation would be.

## Admin

- **Per product**: the *Add-ons* section on the product edit screen. Search for a product to link (loops are refused, as is a product with a *required* personalisation field - the panel cannot collect those). For each of the add-on's options choose: matches a main option / follows one but changeable / shopper chooses / always one value. Value translations are automatic (shared attribute, then matching name) with a per-value override table for exceptions. Set the quantity rule, the 3D context key and whether the space planner may place it on its own. Warnings appear for anything that would silently not work - a desk width with no matching screen width, a missing 3D file.
- **Shop → Product add-ons**: an overview of every link in the catalogue, and an **Attach rate** report - for each pairing, how many orders contained the main product, how many had the add-on bought with it, units and revenue, over a date range. Only add-ons genuinely bought *as* attachments count.
- **Settings** (Shop settings → Product add-ons): what add-ons are called sitewide - singular and plural (Deskwell says "Accessory"/"Accessories") - and where the showcase appears: the automatic tab, only where the showcase block is placed, or nowhere.

## 3D combined models (optional)

With Product 3D Views installed, a model file can be **tagged** with the add-on combination it shows. Upload a desk-with-screens file against the same variation as the plain desk and tag it `screens` (the little tag chip beside the model, in the 3D lists); tag quantity-specific files `shelves:1`, `shelves:2` and so on. When the shopper ticks the add-on, the viewer swaps to the tagged file and paints it live - fabric, frame colour, overrides and all. AR uses the same model.

The rule is **exact or base**: a combination without its own tagged file shows the plain product, never a guess. An add-on at a non-recommended quantity drops out of the preview (the panel says "3D preview shows the standard arrangement"). The admin section shows how many variations have files for each tag, so gaps are a choice rather than a surprise.

After uploading combined files, run **Detect + Save** in the fabric panel as usual - a file the config has never measured tiles its fabric wrong, exactly as with any other model.

## Space planner (optional)

A desk bought with its screens arrives in the planner as **one combined model** - not a desk plus loose panels. Add-ons at odd quantities stage as their own placeable items when the link allows it (screens, pedestals - the shopper puts the single screen wherever they like); fit-inside parts like shelves never stage alone. Saved plans and renders keep the combined view.

Putting a plan back into the basket restores the **whole set**: each planner item remembers the basket line it stood for - grouping, personalisation and the invisible companions riding inside its combined model - and replays it, quantities scaled to how many were placed. Two identically-configured desks become one line of two with their screens doubled alongside. Items placed from the planner's own catalogue stay plain products, as they always were.

## For developers

- Tables: `pad_links`, `pad_settings`. Config stores option **names** and value **slugs**, never ids, so sheet re-imports cannot break mappings.
- Seams used: `shop.cart-line-resolver` (+ prefetch, which now receives the whole cart's lines), `shop.product-editor-sections`, `shop.product-detail-tabs` (with the new `labelFor`), `shop.settings-sub-tabs`, shop's generic basket **groups** (`CartLineGroup`, `lib/cart-group.ts`), shop-variations' **purchase companions** (`window.__cactusPurchaseCompanions`) and its variant-selection broadcast, and two window events of its own: `cactus-shop-model-context` (consumed by Product 3D Views) and `cactus-shop-accessory-focus`.
- The Learn more popup iframes shop's chrome-free `/shop/products/<slug>/details` view (noindex). It hides the site chrome by hiding everything in `body` except `main` - if core ever wraps `main`, the chrome reappears inside the popup and that selector is the line to revisit.

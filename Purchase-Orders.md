# Purchase Orders

**Purchase Orders** is the buying side of your business, kept on your own site. It holds the list of who you buy from and the terms you buy on, it raises the orders you send them, it can hold the big ones back until somebody has approved them, and it keeps a record of every change that nobody can quietly rewrite afterwards.

It stands on its own. You do not need the Shop module and you do not need UK Bookkeeping. A builder, a workshop or a consultancy with no online shop and no books on the site still buys things, and the module is a complete purchasing system on such a site rather than a stub. Where those modules *are* installed, it makes use of them - see [What it does with your other modules](#what-it-does-with-your-other-modules).

> **One sidebar link.** Everything lives under **Purchasing → Purchase Orders**, with tabs across the top of the page: Orders, Receiving, Bills, Returns, Suppliers, Reorder and Reports.

---

## What is in this release

This is the module's first release, and it covers the first half of the job:

- **Suppliers** - who you buy from, how to reach them, and the terms.
- **Purchase orders** - raise, edit, approve, send, acknowledge, hold, close, cancel.
- **A history** on every order, saying who did what and when.

Checking deliveries in, sending things back, supplier invoices and the three-way match, automatic reordering, a link suppliers can use to see their own order, and the reports all follow in later releases. Their tabs are already there, each saying what it will do, so you can see the shape of the thing rather than being surprised by it later.

---

## Who can do what

Purchasing is a set of permissions on your core roles, set from **Users → Roles**:

- `purchase-orders.access` - see the Purchasing section at all.
- `purchase-orders.create` - raise and edit orders, and manage the supplier list.
- `purchase-orders.approve` - approve an order that is over your threshold, or send it back.
- `purchase-orders.receive` - book deliveries in (from the next release).
- `purchase-orders.bills` - enter and approve supplier invoices (from a later release).
- `purchase-orders.settings` - change the settings.

Anybody holding any one of the first five can see the section, so somebody whose only job is approving orders is not left staring at a page telling them off.

Administrators hold all six without being given them, as they do everywhere else.

---

## Suppliers

**Purchasing → Suppliers** is your own list, and it is yours whether or not you sell anything online.

For each one you can record the contact details, the account number you buy under, their VAT number, an address, and the terms you actually buy on:

- **Payment terms**, both as words ("Net 30") and as a number of days, so a later release can work out when a bill is due.
- **Lead time**, in days.
- **Minimum order value** - the order screen tells you when you are under it.
- **Carriage paid over** and **carriage charge**.

**Status** is Enabled, On hold or Disabled. Disabled keeps the record and every order filed against it, and simply drops the name out of the list you pick from. **On hold** does the same, but says why: it is for a supplier you have stopped buying from for now rather than one you have finished with.

Deleting a supplier is refused while there are orders against them. That is deliberate - the alternative is a purchase order that no longer says who it went to.

### Linking to a catalogue supplier

If you have the Shop module, each purchasing supplier can be **linked** to the supplier name your products are filed under. That is what lets the line editor offer their products first when you are raising an order.

The link stores both the id and a copy of the name. If you later rename or delete that supplier in the shop, this record keeps working and simply says the link is no longer there. Your purchase orders are not the sort of thing that should go blank because somebody tidied the catalogue.

---

## Raising a purchase order

**Purchasing → Orders → New purchase order.**

Pick the supplier, add your lines, and say where the goods should go.

**Lines** can be typed in from scratch, or - with the Shop module installed - searched straight out of your catalogue, in which case the name, your own code and the cost price come across with them. Both work on the same order. Not everything a business buys is something it sells, and a module that insisted otherwise would be no use for buying paper.

Each line carries a quantity, a unit ("each", "box", "metre" - it is your word, not ours), a unit cost to four decimal places, an optional discount percentage, and a tax rate.

> **Why four decimal places on the cost.** Supplier costs routinely go below the penny, and the sums are done to the penny only once, at the line. Two hundred and fifty of something at £1.005 is £251.25, and a system that rounded the unit price first would tell you £250 or £252.50 and then disagree with the supplier's invoice.

**Deliver to** is one of three things: your own address (which you set once, in the settings), straight to the customer, or somewhere else entirely. Sites that drop-ship should set the default to the customer and stop thinking about it.

**Notes** come in two kinds, and the labels say which is which: notes for the supplier print on the order, notes for us never leave the building.

The **totals** update as you type. They are worked out again on the server when you save, so what is stored is never whatever the browser happened to think.

---

## Approvals

Off by default. Switch **"Big orders need approving before they go out"** on in the settings and set a threshold, and any order whose total reaches that figure has to be approved by somebody holding `purchase-orders.approve` before it can be sent.

Set the threshold to 0 to have every order approved, which is what a business that wants two pairs of eyes on everything is asking for.

An order that is under the threshold - or a site that leaves approvals off - goes straight out. Nobody is made to approve something the settings say does not need it.

An approver can also **send it back**, with a note, which drops it to draft for whoever raised it.

---

## The life of an order

| Status | What it means |
|---|---|
| Draft | Being written. Freely editable, and the only status that can be deleted outright. |
| Awaiting approval | Over your threshold, waiting for somebody who can approve it. |
| Approved | Cleared to go. |
| Sent | Gone to the supplier. |
| Acknowledged | They have confirmed it. |
| Part received | Some of it has turned up. |
| Received | All of it has. |
| Closed | Finished with. |
| Cancelled | Called off. The record and the number stay. |
| On hold | Paused, deliberately. |

Every one of those changes is written to the order's own **history**, with who did it, when, and any note they left.

**Once an order has gone to the supplier it cannot be edited.** For now it can be put on hold or cancelled and a fresh one raised. From the next release, an edit past that point will bump the order to a new revision and keep an exact copy of what the supplier was actually sent - which is the point. What you sent somebody is not a thing that should quietly change afterwards.

Only a draft can be deleted. Anything that has been out into the world gets cancelled instead, so the number and the trail survive.

---

## Settings

**Settings → Purchase Orders.**

- **Numbering** - the prefix on order, goods-received and returns numbers. Changing a prefix only affects what comes next; everything already raised keeps the number it was given.
- **Approvals** - whether, and over what.
- **Checking what arrives** - how much over-delivery you will accept without a flag, and how far a supplier's invoice may drift from your order on price and on quantity before it is queried. These matter from the next two releases onward.
- **Add goods to stock when they arrive** - off by default, and greyed out entirely on a site with nothing keeping stock counts.
- **Where goods normally go** - your own address, filled in once.
- **Money** - the currency you keep your books in. Suppliers may of course bill you in theirs; each order and each bill carries its own currency and its own exchange rate.
- **Wording on the order** - the heading, the opening line, your terms, and a footer note.
- **Chasing and the supplier link** - settings for two features that arrive later. Nothing is sent to anybody in the meantime.

---

## What it does with your other modules

Purchasing works out for itself what else is on the site, and every screen behaves accordingly. Nothing disappears: a tab that cannot do its job says so and names the module that would let it.

**With the Shop module:**
- Order lines can be picked from your catalogue.
- Suppliers can be linked to the supplier names your products are filed under.
- From a later release, goods can be taken into stock as they arrive - if you switch it on.
- Automatic reordering becomes possible at all, since it works out what to buy from what you have left.

**With the UK Bookkeeping module:**
- From a later release, an approved supplier bill goes through to the books on its own, with the supplier's own invoice filed against it as evidence.

**With neither:**
- Everything above is either typed in by hand (lines, suppliers) or honestly switched off (stock, reordering, the books). Suppliers, orders, approvals, deliveries, returns, bills and the reports all work exactly as they do anywhere else. Approved bills simply stop at approved - a purchasing record you can export, rather than a ledger entry.

---

## Emails

Three emails are yours to word, under **Settings → Emails → Purchase Orders**: the order itself, an amended order, and a cancellation. They all go to the supplier, and none of them can be switched off - a supplier who never sees your cancellation is a supplier who delivers it anyway.

Sending them arrives with the next release, along with the printed order they attach. The wording is here now so it is ready when it does.

---

## Installation

Install the module from **Modules** in your admin, then grant whichever of the six permissions each of your roles should have. There is nothing to configure before it will work: the settings all have sensible defaults, and the only one most sites will want to change straight away is the address goods should be delivered to.

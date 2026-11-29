# Case Study: Suki Wholesale

**CSCI 112 - Contemporary Databases**
**Final Exam, First Semester SY 2026-2027**

## Background

Suki is a wholesale ordering app for sari-sari stores. It connects four groups
of users:

- **Store owners** order stock from the app. There are about 180,000 partner
  stores in Luzon, Visayas, and Mindanao. About 110,000 order at least once a
  week.
- **Distributors** (30 regional companies) fill the orders, deliver them, and
  extend credit to stores they trust.
- **Field agents** (about 2,400) visit stores, take orders in person, and sign up
  new stores. Each agent visits about 15 stores a day.
- **Suki staff** run promos, investigate fraud, and answer distributor questions.

The catalog has about 25,000 SKUs (stock-keeping units): canned goods, instant
noodles, 3-in-1 coffee sachets, shampoo sachets, load cards, cooking oil, and so
on. Each distributor carries 3,000 to 8,000 of them. The same SKU is often sold
by several distributors at different prices.

Suki handles about 95,000 orders a day. Most stores order before opening, so
traffic peaks from 6:00 to 9:00 AM, at about 40 orders per second.

Today the whole app runs on a single MongoDB replica set. It worked when Suki
served 8,000 stores in Metro Manila. It is now slow at the morning peak, its
search cannot handle misspellings, its agents work from spreadsheets when there
is no signal, and it has paid fake stores ₱1.4 million in sign-up incentives in
the last quarter. Suki has approved a redesign, and it is willing to run more
than one database.

## How the Business Works

**Search and browsing.** Store owners search the catalog the way they talk:
"sardinas," "sardines 155g," "kape 3in1," "nescafe orignal" (misspelled), or
"Lucky Me pancit canton kalamansi." They filter by brand, category, price, and
whether the item is in stock at their distributor. A search must still find
products when the owner misspells a word or types only part of one.

**Ask Suki.** Many owners do not know a product's name. They type or dictate a
description, such as "yung pang-ubo na syrup pambata" or "something cheap for
merienda that kids like." Ask Suki returns the products and product notes that
best match the meaning. The results are suggestions, so a good match that is
missed now and then is acceptable.

**Cart.** An owner fills a cart over the course of a day, often from two phones
(the owner's and a family member's). Two people adding the same item at the
same moment must both be counted. A cart that is not touched for 3 days is
discarded. Losing a cart annoys the owner but costs Suki nothing.

**Ordering and credit.** At checkout the order records each item, its price at
that moment, any promo applied, the distributor, and the delivery address.
**A placed order must never be lost, and its receipt must always show exactly
what was charged.** Distributors extend a credit line to each store they trust
(for example, ₱15,000). An order on credit must be refused if it would push the
store's balance with that distributor above its limit. Payments arrive by
GCash, bank transfer, or cash to the delivery driver, and reduce the balance.
Distributors settle disputes from the receipt and the credit ledger, so both
must be exact.

**Suki Hour.** Every Monday at 9:00 AM, Suki runs a flash promo on a few
products, for example 4,000 cases of 3-in-1 coffee at 30% off, at most 2 cases
per store. About 30,000 stores try to buy in the first two minutes. **Suki must
never sell more promo cases than it has, and never more than 2 to one store.**
The app must show "sold out" within 5 seconds of the last case going.

**Field agents.** About 35% of store visits happen where mobile signal is weak
or absent: mountain barangays, islands, and some public markets. Agents must be
able to browse the catalog, see the store's last orders, and take new orders
with no signal, and sync when they reconnect, sometimes hours later. An order
taken offline is a *request* until it syncs. It can still be refused, for
example if it uses a Suki Hour promo that has sold out or exceeds the store's
credit. The store and the agent must be told why, and the agent must be able to
fix and resubmit it.

**Store sign-up and fraud.** Agents earn ₱500 for each new store they sign up.
Some agents have signed up fake stores that share phone numbers, GCash
accounts, devices, and GPS locations with real or banned stores. At sign-up,
Suki must check within 2 seconds whether the new store shares any identifier
with a banned store, directly or through up to 3 links (store → phone → store →
device → store). Fraud staff also explore suspected rings to see every store,
agent, and identifier connected to them. A few identifiers are shared
legitimately by many stores: for example, a public market's Wi-Fi, or a
cooperative's single GCash account used by 400 member stores.

**Chat.** Each store has one conversation with its agent and one with each
distributor it orders from. Owners send about 1.8 million messages a day:
order questions, delivery updates, photos of damaged goods. Opening a
conversation shows the 50 newest messages. Scrolling up loads 50 older ones
at a time. Some conversations are years long and have more than 20,000
messages.

**Distributor dashboard.** Each distributor sees its sales per SKU per province
per day, for the last 90 days. The dashboard may be up to 15 minutes behind.

## Access Patterns

| # | Access pattern | Who | Volume / frequency | How current / exact |
|---|---|---|---|---|
| AP1 | Search the catalog by keyword, tolerating misspellings and partial words; filter by brand, category, price range, and in stock at my distributor; rank by relevance | Store owner, agent | ~2.2M searches/day; ~300/sec at peak | New products and price changes may take up to 2 minutes to appear. Stock flags may be up to 2 minutes behind |
| AP2 | Ask Suki: find products and product notes by meaning from a free-text description, optionally limited to my distributor's catalog | Store owner | ~150,000/day; ~25/sec at peak | Approximate; a missed good match now and then is acceptable. New products may take up to 1 hour |
| AP3 | Add to cart, change a quantity, remove an item, view the cart with current prices and total | Store owner | ~1.1M cart operations/day; ~120,000 active carts | Concurrent adds must not be lost. Prices shown must be current. Carts expire 3 days after last change |
| AP4 | Place an order (on credit or prepaid) | Store owner, agent | 95,000/day; ~40/sec at peak | **Exact.** Never lost. Charged prices match the price at checkout. Credit orders never exceed the store's limit |
| AP5 | Buy a Suki Hour promo item | Store owner | ~30,000 stores in 2 minutes; ~500 attempts/sec | **Exact.** Never oversell; at most 2 per store. "Sold out" shown within 5 seconds |
| AP6 | Open a receipt; view a store's credit balance and ledger with a distributor | Store owner, distributor, support | ~40,000/day | **Exact.** Receipt as it was at checkout; balance reflects every posted order and payment |
| AP7 | Open a store's order history, 20 at a time, newest first | Store owner, agent | ~60,000/day; busy stores have 2,000+ orders | Must include an order placed a minute ago |
| AP8 | Agent works offline: browse the catalog, see the store's last 10 orders, take orders; sync on reconnect | Field agent | ~12,000 offline visits/day; ~14,000 offline orders/day | Catalog may be up to 1 day old while offline. Each offline order is accepted or refused at sync, with a reason |
| AP9 | Sign-up fraud check: does the new store share any identifier with a banned store within 3 links? | System, at sign-up | ~600 sign-ups/day | Must answer within 2 seconds. Must see bans placed in the last minute |
| AP10 | Explore a suspected fraud ring: all stores, agents, and identifiers connected to a store within 4 links | Fraud staff | ~300/day | May be up to 1 hour behind |
| AP11 | Send a chat message; open a conversation (50 newest); scroll to 50 older | Store owner, agent, distributor | ~1.8M messages/day; ~8M conversation opens/day | A sent message must appear immediately to the sender and within a few seconds to the other side |
| AP12 | Distributor dashboard: sales per SKU per province per day, last 90 days | Distributor | ~5,000 loads/day | May be up to 15 minutes behind |
| AP13 | Distributor updates prices and stock; staff add or remove products | Distributor, staff | ~80,000 price/stock updates/day; ~200 new SKUs/week | Checkout (AP4, AP5) must use the new price immediately. Other access patterns follow their own staleness limits above |

## Change Request

Three months after launch, two requirements arrive:

1. **Product recall.** The Food and Drug Administration orders a recall of one
   batch of a product, for example a brand of canned tuna. Within 5 minutes,
   the product must disappear from search (AP1) and Ask Suki (AP2), and it must
   be blocked at checkout (AP4) immediately. Carts that contain it must show it
   as unavailable. Agents who are offline must be told the next time they sync,
   and any offline order containing it must be refused at sync. Past receipts
   must still show the product as it was sold.
2. **Area pricing.** Distributors can set a different price for the same SKU in
   each province they serve (for example, cooking oil is ₱8 more in island
   provinces). Search filters (AP1), carts (AP3), checkout (AP4), and the
   offline catalog (AP8) must all use the price for the store's province. No
   existing product, cart, or order has province pricing.

## Implementation Task

Run your design on your own machine (Docker Compose is recommended). The
implementation must use **at least two of the databases in your design**,
including the one that is the system of record for orders.

1. **Insert mock data** into every database you implement: about 3
   distributors, 40 SKUs (including a few with similar names and a few you can
   misspell), 20 stores (3 of them in a planted fraud ring that shares
   identifiers with 1 banned store), 2 agents, 1 Suki Hour promo with 5 cases
   left, credit lines, and some order history and chat, as far as your
   implemented databases hold them.
2. **Place orders exactly (AP4, AP5).** Show one credit order that is accepted
   and one that is refused for exceeding the limit, with the balance before and
   after. Then fire at least 20 concurrent purchase attempts at the promo with
   5 cases left, and show that exactly 5 cases were sold and no store got
   more than 2.
3. **Propagate a change (AP13).** Change a product's price in its system of
   record. Show every other database that holds a copy of that price, before
   and after the change, with timestamps. Then place an order and show that
   checkout charged the new price.
4. **Run your top-ranked access patterns.** Run at least five, including at
   least one from each database you implemented and at least one write. For
   writes, show the relevant state before and after. Show the index or query
   plan used for each read, where your database provides one.

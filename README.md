# Best Buy Store-Pickup Redesign — CSE 463 Prototype

An interactive prototype that redesigns Best Buy's **headphone purchase with store pickup**, built for moderated usability testing.

**Live prototype:** https://cnawale.github.io/CSE463-HCI-BestBuy-Prototype/

## Why this redesign

A Codex-based heuristic evaluation of bestbuy.com (Nov 2026) found that whether a product can be picked up in time depends on the **selected color and store**, but the site:

- shows availability for only one color at a time (*Memory scaffolds*)
- places pickup status far from the color choice, below promotions (*Salience balance*)
- interrupts Add to Cart with protection and accessory upsells (*Attentional corridors*)
- offers no way to change a selection when pickup fails (*Recovery defaults*)
- makes the real total hard to verify (*Load thresholds*)

The prototype addresses three priorities:

1. **Show availability at the point of choice.** Every color shows its pickup status, and the estimated total is always visible.
2. **Recover and correct in place.** Options can be edited from the cart and the review page, and a mid-checkout stock change offers alternatives without losing anything already entered.
3. **Keep the purchase path clear and confirm every action.** Optional add-ons are inline choices, adds are confirmed, the review page is explicit, and the confirmation shows the order status.

## Test scenario

> Your flight home for winter break leaves early Saturday morning, and you want noise-cancelling over-ear headphones for the trip. You can spend up to $300, including tax. You'd prefer a dark color, and the headphones need to be in your hands by Friday evening. You're in Tempe, so picking them up at a nearby store or having them delivered both work, as long as they arrive in time. Choose a pair and complete the simulated purchase. Before you confirm, make sure the color, how and when you'll get them, and the total are what you want.

## Screens and states

| ID | State | Purpose |
|----|-------|---------|
| S1 | Search results | Compare headphones by price, noise cancelling, battery, colors and pickup coverage |
| S2 | Product details | Choose color, pickup or shipping, and an optional protection plan, with a live total |
| S3 | Cart (item added) | Confirm what was added and check the total |
| S4 | Cart – editing options | Change color, store, shipping or plan in place; Save or Cancel |
| S5 | Checkout – contact & payment | Fictional contact details and test card; inline validation |
| S6 | Review order | Verify every selection, with Edit links, before placing the order |
| S7 | Review – item became unavailable | **Recovery:** the selected color sells out during checkout; choose another store, another color, or shipping |
| S8 | Order confirmation | Order number, status timeline and pickup details |

**Recovery condition:** the first *Place order* attempt in every session triggers a simulated stock check that fails, which leads to S7. After the participant chooses an alternative and reviews again, the order succeeds.

## Using the prototype

- **Open:** visit the live link in a desktop browser (1280 px wide or more). No sign-in or install is needed.
- **State IDs:** the tag in the top bar shows the current state (S1–S8). Untick *Show state IDs* to hide it during test sessions.
- **Reset:** click **↺ Reset prototype** in the top bar, or *Start a new session* on S8. Reset empties the cart, restores inventory and re-arms the recovery condition for the next participant.
- **Theme:** the prototype opens in dark mode. Use the *Light mode* button in the header to switch.
- **Search:** the prototype only carries headphones. Searches such as "headphones", "noise cancelling", "Sony" or "Bose" return results; anything else shows a message with a way back.

## Run locally

No build step is needed. Clone the repo and open `index.html` in a browser:

```bash
git clone https://github.com/cnawale/CSE463-HCI-BestBuy-Prototype.git
cd CSE463-HCI-BestBuy-Prototype
open index.html        # macOS. On Windows: start index.html
```

Product photos load from the `images/` folder. If an image is missing, the page falls back to a drawn illustration.

## Project structure

```
.
├── index.html     # the entire prototype: HTML, CSS and JavaScript (simulated data)
├── images/        # product photos, named <product>-<color>.jpg (Black uses <product>.jpg)
└── README.md
```

## What is simulated

- Four headphones with fixed, simulated prices, ratings and protection-plan prices (not Best Buy's)
- Inventory for three Phoenix-area stores
- Fixed local tax rates per store
- Fictional customer and a test card (•••• 4242); no real payment fields
- Not built: sign-in, other product categories, quantity changes, order cancellation and notifications

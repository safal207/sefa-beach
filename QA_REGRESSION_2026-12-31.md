# Sefa Beach independent demo — bounded regression (2026-12-31)

## Scope
Public GitHub Pages implementation already present in this repository. Demo only; no order is submitted, no payment or POS integration. The catalog/prices are unconfirmed and must not be presented as live restaurant data. No original private Site source or assets are included in this branch.

## Changes
- Turkish dotless-i and accent-insensitive search.
- Local-storage cart/favourites sanitation (only known item IDs, valid quantities; unknown-price items cannot be restored as orderable).
- Localized accessible names for search, clear, cart quantity controls, language/theme and layout etc.; announced result counts instead of verbose menu updates.
- Closed dialogs inert; open dialogs isolate underlying content, preserve keyboard focus on quantity changes, trap Tab and restore focus on close.
- Visible independent-demonstration notice, visible keyboard focus, stronger category text contrast and 44px cart quantity buttons.
- 123 menu item IDs and baseline prices unchanged; five unknown prices remain disabled.

## Evidence
- `node scripts/qa-regression.cjs` PASS: both scripts syntax, 123 unique IDs and baseline prices, Turkish normalization, corrupted persisted input and modal/demo contracts.
- Public updated copy loaded in local managed Chrome preview inside 320, 390, 1280 px frames. Each returned 123 items and no horizontal document overflow (client/scroll widths 305/305, 375/375, 1265/1265, scrollbar excluded).
- The public updated copy at 320px: search 'Kahvalti' → two results; clear → 123; opened cart, added a priced product, increment/decrement adjusted total by exactly 1200 TRY; closed with Escape; favourites filter returned retained favourites. No order transmitted.
- Current public URL https://safal207.github.io/sefa-beach/ separately opened and returned 123 items and a demo disclaimer. That remains the **old deployed version**; this change is isolated, not merged/deployed.
- Private original image-rich version has different data and is tested/packaged separately (not committed here).

Not verified: external image load (lazy-loaded remote images were still pending), physical mobile devices, Firefox/WebKit, full WCAG/axe scan, Lighthouse/mobile network lab, payment/POS. This was bounded UI regression, not load or stress testing; no restaurant was contacted.

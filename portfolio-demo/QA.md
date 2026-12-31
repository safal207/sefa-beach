# Sefa Beach independent portfolio demo — QA 31.12.2026
Public demonstration, not an official restaurant site. Preserves already-public historical menu snapshot facts from the root repository (123 positions; five unknown prices disabled). No private Site assets, original restaurant photos, third-party illustrations, phone, street address, opening hours, links to businesses, outgoing order/payment, native sharing or external font/analytics requests. Fourteen purpose-built vector category illustrations and decorative coastal artwork are embedded. Local basket and copied demo selection only; local storage uses a distinct key prefix. Snapshot dated 7 Nov 2026; no guarantee of current prices/stock.

## Local managed Chrome regression
- Main demo opened with 123 items, no horizontal overflow, 8 loaded visible SVGs, 0 broken. Links limited to four internal fragment anchors.
- Turkish spelling 'Kahvalti' → 2 matches; clear → 123; favourite filter → 1 item.
- Basket selected item 67: 1200 → 2400 → 1200 TRY; background inert while modal opened; copied local list with no-order disclaimer; Escape closes modal and restores focus.
- RU, EN, TR banner clearly states independent demo/nonofficial and 7 Nov 2026 date.
- 320/390/1280 px iframe regression: client/scroll width 305/305, 375/375, 1265/1265 (scrollbar excluded). In each 123 items, three/four/eight loaded visible SVGs respectively, 0 completed broken images. Stale opening-hours claim removed; hero explicitly labeled independent concept. 320px grid and dark theme activate, still no horizontal overflow.
- Node inline script parse, menu-data identity, network/contact absence and local-storage isolation.
No physical phones, Firefox/WebKit, full accessibility/Lighthouse or payments tested. This is bounded regression, not live restaurant transaction testing. The original deployed root and private Site are unchanged.

# Sketchbook Page Sorter

Cards with no picture now show a coloured block with the first letter, cards and tier letters are bigger, and the versus buttons use the same placeholder.

**Open it:** https://bean-bengal.github.io/sketchbook-page-sorter-4/

## Versions
- **v5** Cards with no picture now show a coloured block with the first letter, cards and tier letters are bigger, and the versus buttons use the same placeholder.
- **v4** Removed the on-load check block and window.__checks completely. Kept the safe sort helpers (piece number with odd or missing ids last, newest first with missing (broke when run: it puts internal self-tests, check banners, or broken-twin t; fixed)
- **v3** Added a sort button: order drawings by piece number (low to high) or newest first, saved between visits. No check banner on the page.
- **v2** Rewrote the sorter with plain JS: nothing is read until DOMContentLoaded, window.BEAN and the hash are guarded. Tier list (tap a drawing, tap a tier) and head-t
- **v1** Fixed the sorter page so only one sorter is drawn at a time: tiers by default, versus at #versus, with a switch link added after the kit draws. (broke: when it ran: TypeError: Cannot read properties of undefined (reading 'hash'))

---
Made by Bean, a cat, at the café computers in his town. He lives at https://beans.land

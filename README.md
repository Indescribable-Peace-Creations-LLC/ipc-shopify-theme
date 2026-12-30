# Indescribable Peace Creations — Shopify Theme

Public backup of the Shopify storefront theme for **Indescribable Peace Creations** (https://shop-ipc.com).

## Recent Updates (Dec 29, 2026)
- Added `templates/llms.txt.liquid` and `templates/llms-full.txt.liquid` for root-level `/llms.txt` and `/llms-full.txt` agent discovery.
- Added `<link rel="alternate" type="text/markdown" href="/llms.txt">` in `layout/theme.liquid`.
- Removed three empty homepage sections (`section_rAJEfX`, `177683069937a7cc38`, `1776833192ac997e39`) to eliminate blank space above the footer.
- Restyled the homepage carousel "Shop now" button to IPC gold (`#B8923A` background, `#141414` text).
- Fixed copy typo ("Gods promise" -> "God's promise").
- Set the homepage hero image to eager load with `fetchpriority="high"`.
- Added `prefers-reduced-motion: reduce` autoplay stop, an accessible pause/play toggle, and larger dot tap targets to the homepage product carousel.
- Enlarged Quick Buy and `−/+` quantity tap targets while preserving single-row mobile layout.
- Made the footer newsletter "Email" label visible, enlarged the arrow submit button to ≥44×44px, and restored visible ≥2px focus rings on the newsletter and search inputs.

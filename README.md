# Tokolokal — scroll-driven 3D hero for a marketplace UI

A fictional Indonesian marketplace landing page. The hero is a cardboard parcel
built at runtime in Three.js, and the whole packing-to-delivery sequence is
scrubbed by scroll position rather than played on a timer.

**[Live demo →](https://bactiar291.github.io/tokolokal-3d/)**

![Hero](preview/final_hero.jpg)

## Why it might be interesting

One file. No build step, no framework, no bundler, no `node_modules`.
`index.html` is 49 KB and contains the markup, the CSS and the WebGL scene.
Open it with a file server and it runs.

The parcel is not a downloaded model. It is assembled from `BoxGeometry` and
`PlaneGeometry`: four walls plus a floor, so the box is genuinely hollow, and
four flaps hinged at their top edges via pivot groups — which is what makes them
fold like cardboard instead of spinning like blades. The corrugated texture is
generated into a `<canvas>` at load time (per-pixel noise plus flute lines), so
there are no image assets for the 3D at all.

## The scroll timeline

`scrollY` maps to a single normalised progress value `p`, and every stage reads
from it. Nothing is animated on a clock, so scrubbing backwards works and
the animation cannot desync from the scroll position.

| `p` | Stage |
|---|---|
| 0.00 – 0.26 | Parcel rises and assembles, flaps wide open |
| 0.26 – 0.45 | Flaps fold shut one at a time |
| 0.42 – 0.58 | Tape appears along the seam; shipping label and barcode fade in |
| 0.58 – 0.85 | Parcel travels across the viewport |
| 0.85 – 1.00 | Flaps reopen, three product cubes rise out |

A four-step tracker (Dipesan → Dikemas → Dikirim → Sampai) lights up from the
same value, so the caption always matches what the box is doing. The hero copy
fades out before the parcel crosses its column, so text and geometry never
collide.

## Implementation notes

- Easing is a single `smoothstep`-style function plus a `seg(p, a, b)` helper
  that remaps a sub-range to 0–1. Every stage is one line of that.
- Lighting is a `RoomEnvironment` PMREM probe for indirect bounce, one shadow-
  casting key light, and a cool fill so the kraft brown does not go yellow next
  to the blue brand colour.
- `MeshPhysicalMaterial` with a low clearcoat gives the paper a slight sheen
  without looking plastic.
- The renderer is capped at `devicePixelRatio` 2, and an `IntersectionObserver`
  halts simulation and drawing when the hero leaves the viewport — measured at
  172 draw calls/sec over the hero versus 0 further down the page.
- `prefers-reduced-motion: reduce` is honoured: the scene renders a static
  sealed parcel and the CSS reveals resolve immediately.

## The rest of the page

Standard marketplace furniture, built to look like something that ships:
sticky header with search, an eight-item category strip, a Flash Sale block with
a live countdown and per-item stock bars, 6- and 5-column product grids, seller
cards, a trust band, a footer, and a mobile tab bar under 720px.

Prices, cities and rating conventions are Indonesian (`Rp189.000`,
`1,2rb terjual`, COD, Cibaduyut / Sidoarjo / Klaten).

## Verified

Checked with Playwright at 390 / 768 / 1440 / 1920 px:

- no `pageerror`, no broken images
- no horizontal overflow at any of the four widths
- computed styles confirm a single accent token across ~40 usages

![Mobile](preview/final_mobile.jpg)

## Run it

```bash
python3 -m http.server 8000
# then open http://127.0.0.1:8000
```

A plain file server is enough — but `file://` will not work, because the ES
module import map needs an HTTP origin.

## Caveat

This is a UI prototype. Products, prices and shop names are invented, the
buttons do not process anything, and product photos come from Unsplash, so some
images do not match their titles.

Three.js is loaded from a CDN via import map. Everything else is hand-written.

## Licence

MIT — see [LICENSE](LICENSE).

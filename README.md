# Junkheap — experimental pile-interaction prototype

This package contains the **unaltered v0.2 design wiki**, canonical `data/*.json`, and `tools/economy_check.py`, plus a standalone **touch-first browser demo** in `index.html`.

## What it demonstrates
- 80 separately rendered, selectable pieces of placeholder junk
- Layered occlusion and top-first tap hit testing
- Exposed versus covered items; clearing top objects reveals others
- Drag-to-extract **or** button-based extraction
- List view as accessible alternative to the canvas
- Test-only single payout per item; abstract specialist route for hazardous types
- Fixed random seed for repeatable layout

## What it does not demonstrate
- Not connected to canonical `data/items.json` yet: demo objects and payouts are placeholder values, **not** production economic values.
- No IndexedDB saving, import/export, final heap generator, repairs, cleaning, parts, upgrades, real artwork, or completed release gate.
- No device testing or performance measurement has been performed. **Do not call this a playable release.**
- No repository has been created or deployed by this package.

## Try it on GitHub Pages
1. Create a new public GitHub repository such as `junkheap`.
2. Upload `index.html` (and optionally `docs/`, `data/`, `tools/`) to its root.
3. Open **Settings → Pages**, choose **Deploy from a branch**, `main`, root `/`, and save.
4. After GitHub provides the link, open it on your physical iPhone in Safari. Test tapping, dragging, switching to List view, screen rotation and touch responsiveness.

## Next development step
Follow `docs/06-roadmap.md` T1.1–T1.8. The formal project will use **Vite + TypeScript + Vitest + Pages Actions**, load `data/*.json` directly, and include persistent state and tests. This page is only a low-dependency interaction spike, not a substitute for T1.1 or T1.2 acceptance testing.

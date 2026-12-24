---
name: dashx-site-change
description: "Edits the public DASHX brand website. Use for changes to the home page, 3D page, DASHX World, shop links, dealer form or SEO of this site."
---

# DASHX website change

## Steps
1. Before: `python3 .claude/skills/dashx-site-change/scripts/check_site.py` from the repo root. Note what already fails.
2. Make the change. Keep the single-file style; add no framework or build step.
3. Run the check again. Then open the page at 390 px and 1280 px wide and look at it. Test every button you touched, including WhatsApp and call links.
4. Confirm there is no sideways scrolling and no console error.

## Rules for this project
- Never invent years, awards, reviews, prices, customer counts or certificates. Use only what the owner confirmed.
- Pushing `main` publishes the site. `CNAME` holds the domain; do not touch it.
- This is a copy of pages in the `dashx` repo. Tell the owner when the same change is needed there.
- Check `3d/index.html` and `world/index.html` too: pass them to the check script.
- Keep the hits.sh counter names as they are, or the history is lost. A click is not an order.
- Shop links must open the right product on each marketplace.

## Finish
- Work on a new branch, never straight on the default branch. Show the owner the diff in plain words.
- Say honestly what was tested and what was not. Never print or commit secrets.

# Civic Service History (NFC page)

Public, mobile-first maintenance history for Ivan Ortiz's **2017 Honda Civic Hatchback LX**. Designed to open from an NFC tag tap on the car. Data is baked into `index.html` for a simple MVP (not live-synced).

## Public URL

Once published on GitHub Pages:

**https://ivanortizrdg-cell.github.io/household-refill/civic/**

## What's on the page

Top to bottom:

- **Next service** card: next oil change with a live countdown (days, and miles left), oil life bar, odometer, oil spec, and a link to items that need a look
- **Vehicle info** (collapsed): engine, plate, VIN with a copy button
- **What's next**: inspection items first, then scheduled items by date
- **Spare Parts and Fluids**: confirmed specs, with unconfirmed ones collapsed under "specs still to confirm"
- **Service timeline** (newest first; approximate dates shown with `~` in grey italics)

Light and dark mode follow the phone's setting. No insurance, registration, costs, DIY essays, or other vehicles.

## Update the data

1. Update Torque's Home & Vehicle Maintenance Tracker (Google Sheet).
2. Re-export the Civic rows into `index.html`:
   - **Next service card**: title, the `data-days-until` date, `data-odometer` / `data-due-miles` on the miles figure, the fallback text inside both, the sub-line, the oil life % (both the number and `--pct`), and the odometer / oil spec tiles.
   - **What's next**: one `<li class="row">` per item. Use `dot warn` + an `Inspect` pill for inspection items; `dot` (blue) for the next scheduled item and `dot later` for the rest. Each dated item has a `<small data-days-until="YYYY-MM-DD">` for its countdown. Update the item count and the "N items need a look" link text in the card.
   - **Spare Parts and Fluids**: confirmed specs go in the top list; anything not confirmed goes in the collapsed list. Update the "N specs still to confirm" count.
   - **Service timeline**: add new rows at the top; use `class="row hist est"` for approximate dates.
3. Bump the footer snapshot date and the `data-updated` date (drives "Updated N days ago").
4. Commit and push to `main` of `household-refill`; GitHub Pages republishes `civic/` automatically.

No build step. Plain HTML + CSS, plus a small inline script for the countdowns, "updated" label and VIN copy. Without JavaScript every date and value still shows.

## NFC tag setup

1. Buy a cheap NTAG213/215 sticker (or two, for spare).
2. Stick one somewhere clean and dry on the Civic (door jamb sticker area, under the hood near the oil cap note, or a discrete interior spot).
3. Write the public URL with:
   - **iPhone:** Shortcuts → Automation / NFC, or **NFC Tools** → Write → URL / URI → paste `https://ivanortizrdg-cell.github.io/household-refill/civic/`
   - **Android:** **NFC Tools** → Write → URL / URI → same link
4. Lock the tag (optional) so it can't be overwritten casually.
5. Test: phone tap should open the page in the browser. QR / share the same URL as a fallback.

## Local preview

Open `index.html` in a browser, or from this folder:

```bash
python3 -m http.server 8765
```

Then visit `http://localhost:8765/`.

## Files

- `index.html` — the whole site
- `.nojekyll` — tells GitHub Pages not to run Jekyll
- `README.md` — this file

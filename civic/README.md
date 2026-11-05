# Civic Service History (NFC page)

Public, mobile-first maintenance history for Ivan Ortiz's **2017 Honda Civic Hatchback LX**. Designed to open from an NFC tag tap on the car. Data is baked into `index.html` for a simple MVP (not live-synced).

## Public URL

Once published on GitHub Pages:

**https://ivanortizrdg-cell.github.io/household-refill/civic/**

## What's on the page

- Car name, VIN, plate, engine
- Current odometer + oil life
- Next oil change + upcoming schedule
- "Needs a look" inspection items
- Completed service timeline (newest first)

No insurance, registration, costs, DIY essays, or other vehicles.

## Update the data

1. Update Torque's Home & Vehicle Maintenance Tracker (Google Sheet).
2. Re-export the Civic completed / upcoming rows into `index.html` (status cards, timeline, needs-a-look).
3. Bump the footer snapshot date.
4. Commit and push to the `civic-service` GitHub Pages repo (or `gh-pages` / docs branch, whichever hosts this folder).

No build step. Plain HTML + CSS.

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

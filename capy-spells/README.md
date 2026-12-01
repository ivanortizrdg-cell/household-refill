# Giraffe Spells

A spelling game for the 2026-2027 One Bee third-grade study list, starring Bely the Giraffe.

Live: https://giraffe-spells.ivanortizrdg.workers.dev

## Deploy

The game files in `public/` are bundled into the Worker (`worker.js`), so a deploy is one upload:

    python3 build-worker.py   # regenerate worker.js after adding/removing files in public/
    npx wrangler deploy

`worker.js` imports every file in `public/` as a module and serves it by path.

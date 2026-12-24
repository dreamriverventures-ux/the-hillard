# thehillard.com

One page, `index.html`. No build step: what is on `main` is what Cloudflare Pages serves.

## Change something

- **Settings** are at the top of the script in `index.html`, in `HOUSE`: shortest stay, prices on or off, email on or off, phone, extra booked nights.
- **Prices** stay off (`showPrices: false`) until Eliau confirms the numbers. Turning them on also needs a `rates.json` next to `index.html`:
  `{ "sunThu": 0, "friSat": 0, "cleaning": 0, "askUs": [{ "name": "Pesach", "from": "2027-04-19", "to": "2027-05-02" }] }`
- **Email** stays off (`showEmail: false`) until the info@thehillard.com mailbox is ready.
- **Main photo**: the three `hero-v3` file names in the first `<img>` of the page.
- **Room photos** are in `photos/house/`: `<room>-<number>.webp` (1600 px) and `<room>-<number>-s.webp` (800 px), made from the camera originals. `garden-1` is a still from the May walkthrough video.
- **Share picture**: `photos/share-1200x630.jpg`.

## Older photos

The files directly in `photos/` named `spaces-*`, `gal-library`, `gal-dining-set` and `events-exterior` are older edited copies. The page no longer uses them (only the swim spa picture was re-made from `spaces-pool.jpg`). Use the camera originals in `photos/house/` instead. The old files stay only so nothing is lost.

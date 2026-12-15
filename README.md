# Bambu Lab Material Settings Guide

A static website with print settings for Bambu Lab printers and Bambu filament.

- Pick your printer on the home page (A1, X2D, X1C, X1E, P1S, P2S, H2S, H2D, H2D Pro, H2C, H3C).
- Each material has its own page: Filament, Process and Baby step settings.
- `compare.html` compares two printer and material pairs side by side.
- `filament-chart.html` shows which filament to use, from basic to engineering.
- Every printer also has a "Compare All Materials" page.

The settings come from the Bambu Studio presets. They have not all been test-printed, so check a new material with a small print first.

## Disclaimer

- **Not affiliated with Bambu Lab.** This is an independent, unofficial guide. "Bambu Lab", "Bambu Studio" and printer names belong to their owners.
- **Use at your own risk.** The settings are provided as is, with no warranty. The authors are not liable for failed prints, wasted filament, damaged printers or parts, injury, or any other loss from using this guide. Always check with a small test print and follow the instructions from Bambu Lab and your filament maker, especially for high-temperature materials.

## License

MIT. See [LICENSE](LICENSE).

## Files

| Path | What it is |
|---|---|
| `index.html` | Home page with the printer picker |
| `printers/` | Generated pages for each printer and material, plus `materials.js` and `compare.js` |
| `*.html` in the root | Hand-written A1 pages, compare page and filament chart |

There is no build step on the host. It is plain HTML, CSS and JavaScript.

## Preview locally

    python3 -m http.server 8000 --bind 127.0.0.1

Then open http://127.0.0.1:8000

## Hosting

Deployed on Cloudflare Pages from this repo. Build command: none. Output directory: `/`.
Every push to `main` redeploys the site.

## Updating

The `printers/` pages are generated from Bambu Studio presets by a script kept outside this repo.
After regenerating, copy the files into this folder, commit and push.

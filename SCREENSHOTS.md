# Screenshots

Real screenshots of the built dashboard, taken 2026-12-02 with
Google Chrome for Testing 159.0.8154.6 (headless, 1440x900 viewport)
against a local server of `out/`:

- `1-board.png` — full board: Top 10 spotlight, filters, ranked table.
  148 KB, 1440x900.
- `2-detail.png` — protocol detail dialog for rank #1 Steakhouse
  Financial (`#p=steakhouse-financial`): model breakdown recomputed
  on the page, 6-step farm plan with cost and time. 201 KB, 1440x900.
- `3-filtered.png` — filtered view, Category = Risk Curators
  (`#category=Risk%20Curators`): 29 rows shown. 149 KB, 1440x900.

All three are within the gate: each <=512 KiB, long side <=1440,
short side >=800.

## How to retake them

1. Serve the generated output: `cd out && python3 -m http.server 8123`
2. With headless Chrome (Chrome for Testing works; Playwright's
   `cdn.playwright.dev` download failed repeatedly on this VM, while
   `storage.googleapis.com/chrome-for-testing-public` worked):
   - Board: `chrome --headless=new --window-size=1440,900
     --virtual-time-budget=8000 --screenshot=1-board.png
     http://127.0.0.1:8123/dashboard/`
   - Detail: same with `#p=steakhouse-financial`
   - Filtered: same with `#category=Risk%20Curators`
3. Copy the PNGs here and re-run
   `MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json`
   so `out/screenshots/` picks them up.

# Token Radar — Build the best token launch radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/Chen-1023-gd/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/Chen-1023-gd/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

The three badges above are live make.fun badges for this repository and this competition: the competition badge, the live rank badge, and the live reward badge.
They are served by make.fun itself, so the rank and reward shown here update as the entry is graded and the leaderboard moves.

Entry for the make.fun bounty
[Build the best token launch radar](https://make.fun/bounty/token-radar-01)
($1,325 total: 1st $1,000, 2nd–5th $50 each, 6th–10th $25 each;
ends Mon Dec 14, 2026, 10:00 AM UTC / 18:00 CST;
$1,325 USDC locked in escrow on Solana).

**Prize account:** make.fun `@lucky-sparrow-70-3080`
**Payout wallet (public address only):** `ENd8...1cCj` (Phantom `@gdclay`,
dedicated wallet for make.fun). No seed phrase or private key is in this
repository, and none ever should be.

## What it is

A web dashboard that ranks pre-token DeFi protocols by an implied launch
value, from a sealed DefiLlama snapshot dated **2026-11-14**
(`input/snapshot.json`, sha256
`42a71213519479f3a180cc5010cbbf6bd18a2447fa0ad29e4c5122b6c9184393`,
758 protocols, watchlist floor $50,000,000).

- **Watchlist (40):** every protocol in the snapshot with TVL ≥ $50M and
  no token on record (no market cap, no CoinGecko id, no symbol), excluding
  wrapped / staked / bridged products of a token that already trades,
  versioned pools, CEXes and exchanges. The watchlist is the floor, never
  the ceiling.
- **Early radar (+160):** pre-token protocols below the $50M floor, by TVL.
- **Board (200 rows):** watchlist + early radar, ranked by implied value.
- **Live token (24):** protocols whose token already trades, set aside with
  their market caps shown — the market's own value, not a model.

## How implied value is computed (model `radar-1`)

One function scores every protocol; no name is special-cased.

```
implied = round( tvl_usd × 0.25
               × (1 + clamp(change_7d, -60, 120) / 100 × 0.5)
               × (0.6 + min(age_days, 1095) / 1095 × 0.4) )
```

- `tvl_usd` — the protocol's TVL in the snapshot.
- `change_7d` — its TVL change over 7 days, clamped to [-60, +120]%.
- `age_days` — days since DefiLlama first listed it; the best record of
  how long it has run with no token. Unknown age uses 365 days.
- Every row also carries a one-line `why` derived from those same three
  figures (TVL, 7-day growth, age with no token).

A row says a protocol **records no token** in the snapshot, never that it
has none: a protocol on the list may still have a token its DefiLlama
record does not carry. Implied value is an estimate, not a price, a
prediction, or a promise that any protocol will issue a token.

## Farm plans

Each row carries 6 farm steps, each with a cost and a time, derived from
the protocol's own category, chains, TVL and age — never from a hand-written
list of names. Capital is $50–$250 depending on TVL; hold time is 30–60
days depending on age. The dashboard shows the same plan the board carries,
and the page recomputes each row's implied value in the browser and checks
it against `board.json`.

Safety notes in every plan: use a fresh wallet, keep its seed phrase
offline, claim only from the protocol's own published link, and never pay
to claim a reward.

## How to run

Requires Node.js 22.18 or later (this build was verified on Node v24.22.1)
and a browser for the screenshots. No dependencies, no install step:
`main.ts` and the dashboard use the Node standard library only.

```sh
# Regenerate board.json, data.js, dashboard/ and dossier.json into out/
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts --input input/snapshot.json
```

That writes:

- `out/board.json` — `{ rows: [...] }`, 200 rows, watchlist fully covered
- `out/data.js` — the same board as `window.RADAR` for the dashboard
- `out/dashboard/` — `index.html`, `app.css`, `app.js` (offline, no network)
- `out/screenshots/` — 3 screenshots: board, protocol detail, filtered view
- `out/dossier.json` — built with `vendor/makefun-board.ts`
  (`buildDossier`, text cap 65,536 bytes)

Open the dashboard offline:

```sh
# from out/, serve the folder or open dashboard/index.html in a browser
# (data.js must sit beside dashboard/, as main.ts writes it)
python3 -m http.server -d out 8000
# then open http://localhost:8000/dashboard/
```

## Files

| Path | What it is |
| --- | --- |
| `main.ts` | Entry program: snapshot in, board + dashboard + dossier out |
| `lib/model.ts` | The model: parsing, scoring, farm plans, board gate |
| `vendor/makefun-board.ts` | make.fun's dossier library, copied verbatim from the kit (see below) |
| `dashboard/index.html`, `dashboard/app.css`, `dashboard/app.js` | Offline dashboard: Top 10, search, category + chain filters, sort, pre-token / live-token tabs, per-protocol detail dialog |
| `input/snapshot.json` | Sealed snapshot from the kit (read-only, do not edit) |
| `board.json`, `dossier.json` | Generated copies of the latest run, for inspection (the grader regenerates them from `main.ts`) |
| `screenshots/` | 1-board.png, 2-detail.png, 3-filtered.png (1440×900) |

`vendor/makefun-board.ts` is make.fun's own dossier library, copied
verbatim from the official kit
(`https://make.fun/c/token-radar-01/kit`, kit sha256
`850502cba7923c0ec8ff961fe35c94524edc266c568680ab7bb57bdd296a154d`).
The scorer runs that same file byte for byte; do not edit it.

## Status (v1)

- [x] Board: 200 rows, watchlist 40/40 covered, ranked by implied value
- [x] Dashboard: offline, searchable, filterable, sortable, detail view
- [x] Screenshots: 3, board / detail / filtered
- [x] Dossier: generated by `buildDossier`, text under the 65,536-byte cap
- [ ] **Not submitted.** Still needed for a real submission: a public
  GitHub repository created after the competition opened (with this
  README's badges and About set as the requirements describe), the kit
  CLI check (`node cli/makefun.mjs check`), and a transcript bundle
  (`node cli/makefun.mjs bundle`) from the agent sessions that built the
  entry — none of which are in this v1 workspace.

## License

MIT — see `LICENSE` (make.fun starter license, MIT).

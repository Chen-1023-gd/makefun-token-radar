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

## How implied value is computed (model `radar-2`)

One function scores every protocol; no name is special-cased. Every term
is fitted on the snapshot's own live-token protocols at build time — the
model reads the sealed snapshot, fits, and only then scores the board.

```
peer multiple = median market-cap / TVL of the protocol's own category
                among protocols that already trade, shrunk toward the
                global median 0.21x in log space (k = 5 protocols)
residual      = 10^(-0.30 - 1.87 x growth - 0.05 x log10(age + 1))
                (least squares on log10(market cap / peer value))
implied       = round( tvl_usd x peer multiple x residual ),
                peer multiple clamped to [0.02, 3],
                residual multiplier clamped to [0.5, 2]
```

- `tvl_usd` — the protocol's TVL in the snapshot.
- The peer fit uses the 128 live-token protocols with a positive market
  cap (16 record a token with a -1 market cap and carry no usable value).
  A category with few live protocols is pulled toward the global median,
  so one outlying protocol cannot define its whole category.
- Growth enters as the 7-day TVL change, clamped to [-60, +120]%; age is
  the time since the protocol was first listed, the best record of how
  long it has run with no token. Unknown age uses 365 days.
- Every row also carries a one-line `why` derived from those same figures
  (peer multiple, 7-day growth, age with no token) plus its token odds.

### Token odds

A logistic fit of P(a protocol records a token) on log TVL, 7-day growth,
log age and log chain count, standardised on the snapshot's own means.
Coefficients [-1.57, -0.17, -0.38, 0.37, 0.27]; base rate 0.19. It is the
probability a protocol of this profile records a token in this snapshot —
a lower bound on having one, since the snapshot misses some tokens.

### Held-out validation, twice, with a placebo control

| Split | Fitted model, median error | Fitted model, R² | Flat 0.25x baseline, median error | Shuffled-label placebo, median error | Placebo R² |
| --- | --- | --- | --- | --- | --- |
| even/odd by slug (64 train / 64 test) | 0.90 | 0.04 | 0.92 | 0.97 | -0.03 |
| first/second half by slug (64 train / 64 test) | 0.89 | -0.20 | 0.86 | 0.82 | -0.25 |

Token odds: held-out AUC 0.63 / 0.63 against a 0.53 placebo.

Honest limit: market caps are noisy next to TVL. Held out, the fitted
model roughly ties the flat multiple on median error but beats the
shuffled-label control on R-squared in both splits. The board's edge is
ranking by peer-relative multiples plus odds, not point prediction.

### Farm verdicts

Gas is the only sunk cost (capital comes back). The expected share assumes
farmers receive 5% of the implied value, split among an estimated farmer
count (TVL over a $5,000 average deposit — far above the $50–$250 the plan
tells one reader to deposit, because TVL is dominated by large
depositors). FARM breaks even at 5% of implied value or less, WATCH at
15% or less, otherwise SKIP. Every row shows its breakeven share, so the
verdict can be re-derived under any other assumption. The board carries
35 FARM, 83 WATCH and 82 SKIP.

### Every protocol accounted for

The snapshot holds 758 protocols and each one is in exactly one bucket:
200 on the board, 24 in the live-token view, 120 live-token below the
live cut, 272 recording a token id but no market cap, 42 CEX, 11
versioned names, 52 wrapped or staked products, 37 pre-token below the
early cut. The dashboard shows the full table.

A row says a protocol **records no token** in the snapshot, never that it
has none: a protocol on the list may still have a token its DefiLlama
record does not carry. Implied value is an estimate, not a price, a
prediction, or a promise that any protocol will issue a token.

## Farm plans

Each row carries 7 farm steps, each with a cost and a time, derived from
the protocol's own category, chains, TVL and age — never from a hand-written
list of names. Capital is $50–$250 depending on TVL; hold time is 30–60
days depending on age. The first step is the verdict: FARM, WATCH or SKIP,
with the token odds, the implied value, the estimated farmer count, the
expected share against the gas cost, and the breakeven allocation share.
The dashboard shows the same plan the board carries,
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

## Status (v2 — `radar-2`)

- [x] Board: 200 rows, watchlist 40/40 covered, ranked by implied value
- [x] Model: every term fitted on the snapshot's live-token protocols,
  held-out validation twice with a placebo control, token-odds logistic,
  costed farm verdicts (35 FARM / 83 WATCH / 82 SKIP)
- [x] Coverage: all 758 protocols accounted for in 8 buckets
- [x] Dashboard: offline, searchable, filterable, sortable, detail view,
  integrity strip, validation table, accounting table
- [x] Screenshots: 3, board / detail / filtered
- [x] Dossier: generated by `buildDossier`, text under the 65,536-byte cap
- [ ] **Not submitted.** Still needed for a real submission: a public
  GitHub repository created after the competition opened (with this
  README's badges and About set as the requirements describe), the kit
  CLI check (`node cli/makefun.mjs check`), and a transcript bundle
  (`node cli/makefun.mjs bundle`) from the agent sessions that built the
  entry — none of which are in this v1 workspace.

v1 ("Patient Nexus", submission 01a23328-074f-73aa-a057-fb2920e12a00)
passed every validity check and is the standing entry. v2 only replaces
it if the parent's check passes and it is genuinely better.

## License

MIT — see `LICENSE` (make.fun starter license, MIT).

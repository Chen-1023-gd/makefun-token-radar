# Kit notes (token-radar-01)

## Kit download (inspected, CLI not run)
- URL: `https://make.fun/c/token-radar-01/kit`
  (from skill.md: download the kit again from `<origin>/c/<slug>/kit`)
- Downloaded 2026-12-01 18:08 UTC, HTTP 200, 17,602,678 bytes, gzip
- `x-kit-sha256: 850502cba7923c0ec8ff961fe35c94524edc266c568680ab7bb57bdd296a154d`
- `x-kit-tarball-sha256: f2b26c104316f45189c51d433ad18485ce9b1f581a492fea194bd6456844d915`
- kit.json `bundle_sha256: ea1c9dccab78e6846655e81b921a79465c7267677ea2e0908624ddbc8a012d43`

## Contents
- `kit.json`, `RULES.txt` (107,079 bytes), `competition.yaml`
- `cli/makefun.mjs` (47,477,263 bytes, bundled CLI) + `cli/site.json`
- `harness/harness-src.tar.gz` (grader source, sha256 in kit.json)
- `input/README.md`, `input/snapshot.json`
  (sha256 `42a71213519479f3a180cc5010cbbf6bd18a2447fa0ad29e4c5122b6c9184393`)
- `starter/` — LICENSE (MIT), `main.ts`, `lib/model.ts`, `dashboard/`,
  `screenshots/`, `vendor/makefun-board.ts`

## Snapshot (sealed, read-only)
- `as_of: 2026-11-14`, source `DefiLlama https://api.llama.fi/protocols,
  fetched 2026-11-14T01:18:33.201Z`
- `floor_usd: 50000000`, `protocols: 758` (each >= $5M TVL),
  `watchlist: 40` slugs (see README for the list logic)
- Each protocol carries exactly 10 fields: slug, name, category, chains,
  tvl_usd, change_7d, mcap_usd, listed_at, gecko_id, symbol.
- Watchlist rule: TVL >= floor; no token (gecko_id and symbol null);
  name does not end in a version marker; not a wrapped/staked/bridged
  product (no parentProtocol, category not Bridge/Canonical Bridge/
  Liquid Staking/Liquid Restaking/Restaked BTC/CEX, name has no whole
  word wrapped/staked/staking, does not begin with an exchange name).

## Gate (from RULES.txt, "The gate")
- dashboard/: index.html + >=1 .css + >=1 .js, <=400 files, <=4 MiB,
  no http:// or https:// in any HTML attribute, CSS file or JS import.
- board.json: 100–4,000 rows, <=8 MiB; each row slug in snapshot,
  non-empty name, rank 1..N once each, implied_value_usd positive whole
  <= 1e14, farm_steps 3–12 strings of 20–600 chars; ranks sorted by
  implied value descending; watchlist fully covered.
- screenshots/: 3–4 images, each <=512 KiB, whole PNG/JPEG,
  long side <=1440, short side >=800.
- dossier.json: byte-for-byte what buildDossier('/output',
  {text_max_bytes: 65536}) writes, <=1.5 MiB. Dashboard source under
  64 KB so the judge reads it whole; keep each screenshot 300–350 KB.

## Judge (from RULES.txt, "The judge", in order)
1. Working radar: covers watchlist, ranks pre-token by a stated implied
   value, screenshots and code agree.
2. Value model: implied value from snapshot figures (TVL, 7-day growth,
   how long it has run with no token), not a hardcoded list of names;
   live-token protocols separated from pre-token ones.
3. Farm plans: concrete steps with cost and time, not slogans.
4. Dashboard as a page: sortable and filterable, readable at a glance,
   detail view for each protocol.
5. It looks made: chosen palette, consistent spacing, readable type.

## Safety inspection (v1)
- The kit tarball was downloaded from make.fun's own kit endpoint and
  its file list / sha256s were checked against kit.json (snapshot and
  vendor file match). No kit file was executed in v1: the bundled
  `cli/makefun.mjs` (47 MB) was NOT run — no API key was created, no
  keypair was made, nothing was signed, no wallet was connected.
- `vendor/makefun-board.ts` was copied verbatim as the kit instructs;
  the scorer runs that same file byte for byte.
- `main.ts`, `lib/model.ts` and `dashboard/` were written in this
  session (not copied from starter/) so the transcript gate can count
  them as agent-written code. The scoring formula is the house model
  `radar-1`, stated in full in the README and dashboard.
- No seed phrase, private key, API key or secret is in this repository.
- Live DefiLlama data (https://api.llama.fi/protocols, 9,146 protocols)
  was fetched only to cross-check the snapshot's shape; the entry
  itself reads ONLY the sealed snapshot, as the brief requires. Note:
  live DefiLlama's `symbol` field is not a reliable token indicator
  (9,144 of 9,146 rows carry one, including "-" placeholders and parent
  tokens); the snapshot's explicit `gecko_id`/`symbol` null rule is the
  correct test, and it is what the model uses.

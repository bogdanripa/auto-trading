# Positions — engine metadata

The broker is the source of truth for quantities and prices (ENGINE.md §2.4);
this file carries what the broker cannot: the thesis link, entry context, and
kill criteria for each engine-managed position. Updated by any run that opens,
adds to, trims, or closes a position.

Format per position:

```
## TICKER — Company name
- Opened: YYYY-MM-DD (journal: journal/YYYY-MM.md entry of that date)
- Tranches: filled / planned, avg cost, total cost basis
- Thesis (one line) + link to full thesis in journal
- Fair-value band: X–Y RON   Kill criteria: ...
- Expected holding: ...
```

**Weekly review 2026-08-24** (first weekly run since inception): both positions
reviewed against thesis, kill criteria and fair-value band — **both HOLD**,
neither kill criterion approached, no trims warranted. Sizing: IARV 5.31% and
TLV 6.49% of portfolio, both far under the 20% single-name cap; defense 5.31%
and financials 6.49%, far under the 40% sector cap. Portfolio 11.8% invested.
Detail: journal/2026-08.md 2026-08-24 weekly entry.

**2026-08-31 (intraday dislocation run)**: BET fell ~7% intraday off its
corrected ATH, triggering both IARV's already-armed H1-based T2 and TLV's
dislocation-linked T2 leg. TLV filled in full (81 sh); IARV partially filled
(18 of 70 sh, thin book) with 52 sh left resting. Post-fill: IARV ~6.8% of
portfolio at cost, TLV ~12.8%, combined ~18.7% invested (mark) — both still
far under the 20% single-name / 40% sector caps. Detail:
journal/2026-08.md 2026-08-31 (intraday) entry.

**Weekly review 2026-09-05** (second weekly run): both positions reviewed
against thesis, kill criteria and fair-value band — **both HOLD, no
changes.** IARV: no thesis-changing news since the Aug 28 H1; T2 complete,
392 RON of room left under the ≤5,500 satellite cap (the cap, not price, is
now the binding constraint on adding more). TLV: no thesis-changing news;
price (35.98/36.08 live) sits above both the standing T2 band (33.00–34.50)
and the already-filled dislocation band (≤35.50) — no add. Neither kill
criterion approached. No trades this week. Portfolio ~23.4% invested at
cost, cash reserve ~76.6% — comfortably above the ≥25–30% STRATEGY §2
floor. Detail: journal/2026-09.md 2026-09-05 weekly entry.

**2026-09-15 (daily run)**: AROBS T1 order (placed 2026-09-14) broker-confirmed
filled in full: 3,850 sh @ avg cost 0.7623 (incl. fees), cost basis 2,934.78
RON — first fill at better than the 0.77 limit (day order captured intraday
liquidity below the limit). Portfolio value (cash + holdings, market)
45,554.56 RON: cash 30,426.00 (66.8%), AROBS mkt 2,849.00 (6.3%), IARV mkt
4,542.60 (10.0%), TLV mkt 7,736.96 (17.0%) — ~33.2% invested at market
(~34.9% at cost), all single-name and sector positions well under the
20%/40% caps, cash reserve comfortably above the ≥25–30% floor. No trades
today beyond confirming this fill — no other watchlist trigger in range.
Detail: journal/2026-09.md 2026-09-15 daily entry.

**2026-09-17 (daily run)**: No trades. Portfolio value (cash + holdings,
market) 45,017.80 RON: cash 30,426.00 (67.6%), AROBS mkt 2,849.00 (6.3%),
IARV mkt 4,261.20 (9.5%), TLV mkt 7,481.60 (16.6%) — ~32.4% invested at
market, all single-name/sector positions well under caps. BET closed Sep
16 at 31,693.28 (−13.35% off ATH), ~1.9% above the −15% dislocation tier
— the closest approach yet. Portfolio down 4.13% since inception vs BET
down 12.34% — losing 8.2pp less than BET, consistent with the
falling-market mandate. No thesis changes. Detail: journal/2026-09.md
2026-09-17 daily entry.

**2026-09-18 (daily run)**: No trades. Portfolio value (cash + holdings,
market) 45,000.50 RON: cash 30,426.00 (67.6%), AROBS mkt 2,764.30 (6.1%),
IARV mkt 4,194.20 (9.3%), TLV mkt 7,616.00 (16.9%) — ~32.3% invested at
market, all single-name/sector positions well under caps. BET closed Sep
17 at 32,053.91 (+1.14% day) after a PM (Siegfried Mureșan) was finally
named, reversing an intraday decline — −12.37% off ATH, pulled back from
the −15% tier. Portfolio down 4.16% since inception vs BET down 11.34% —
losing 7.2pp less than BET. No thesis changes; SNN made its closest-yet
approach to its entry band but the restart leg remains unconfirmed.

**Weekly review 2026-09-19** (fourth weekly run): all three positions
reviewed against thesis, kill criteria and fair-value band — **all HOLD,
no changes.** TLV and IARV remain fully capped (no room to add at any
price); AROBS holds T1 only, no second tranche defined. Reporting dates
re-verified clean for all three against each issuer's own BVB financial
calendar (TLV Nov 20 Q3 / Oct 1 Investor Day; IARV Nov 13 Q3; AROBS Nov
19 Q3, newly confirmed). Assumption A14 (AROBS/Cabrio ownership) graded
held on strengthened indirect evidence. Portfolio value (cash +
holdings, market) 45,472.80 RON: cash 30,426.00 (66.9%), AROBS mkt
2,833.60 (6.2%), IARV mkt 4,261.20 (9.4%), TLV mkt 7,952.00 (17.5%) —
~33.1% invested at market, all single-name/sector positions well under
caps (TLV closest at 17.5%, still 2.5pp under the 20% cap). BET closed
Sep 18 at 32,757.81 (+2.20% day, second straight rally on the PM
nomination) — −10.44% off ATH. Portfolio down 3.16% since inception vs
BET down 9.40% — losing about a third of what BET lost (+6.24pp gap,
essentially flat vs last week's +6.00pp; the week-over-week arithmetic
shows both portfolio and index are lower than 7 days ago, so this gap
held mechanically rather than widening on stock selection — see journal
self-check). No trades this week. Detail: journal/2026-09.md 2026-09-19
weekly entry.
Detail: journal/2026-09.md 2026-09-18 daily entry.

**2026-09-21 (daily run)**: No trades. All three positions unchanged and
broker-confirmed (AROBS 3,850 sh, IARV 134 sh, TLV 224 sh), no open
orders. Portfolio value (cash + holdings, market) 45,472.80 RON —
identical to Friday's/the weekly mark since no session has closed over
the weekend: cash 30,426.00 (66.9%), AROBS mkt 2,833.60 (6.2%), IARV mkt
4,261.20 (9.4%), TLV mkt 7,952.00 (17.5%). BET's last close remains Sep
18 (32,757.81, −10.44% off ATH); no new benchmark row today. PSD's
decision on whether to back the Mureșan investiture is being decided
today (BPN meeting), not already resolved as STRATEGY.md's plan assumed
— tracked for the next run. No thesis changes. Detail: journal/2026-09.md
2026-09-21 daily entry.

**2026-09-22 (daily run)**: No trades — and no live broker state this
run. The BT-Trade MCP returned a 502 on every attempt (three retries
across ~20 minutes of other run work); `get_cash`/`get_holdings`/
`list_orders` were never fetched, so nothing here is broker-verified
today. Public-quote estimate only (bvb.ro closes, Sep 21): cash
30,426.00 (last confirmed, unchanged since no order has been placed
since), AROBS mkt ≈2,810.50 (3,850 sh @ 0.7300), IARV mkt ≈4,328.20 (134
sh @ 32.3000), TLV mkt ≈7,884.80 (224 sh @ 35.2000) — **≈45,449.50 RON
total, not authoritative.** The day's dominant development was PSD
formally refusing to back the Mureșan investiture, driving a broad,
−2.59% BET session (−12.76% off ATH) — no company-specific news on any
held name, no kill criterion approached. The next run with working
broker access must reconcile this estimate against a fresh
`get_holdings`/`get_cash` call before treating it as fact. Detail:
journal/2026-09.md 2026-09-22 daily entry.

**2026-09-23 (same-day correction, ~16:40 Bucharest)**: broker access
restored mid-session (`get_cash`/`get_holdings` succeeded; `list_orders`
still 502'd). Reconciled against the pre-open entry below — **exact match,
no discrepancy**: cash 30,426.00 RON, AROBS 3,850 sh @ avg 0.7623, IARV 134
sh @ avg 37.0078, TLV 224 sh @ avg 35.7005. No unexplained activity. Full
detail: journal/2026-09.md 2026-09-23 same-day correction entry.

**2026-09-23 (daily run)**: No trades — and no live broker state this run
either, a second consecutive day (BT-Trade MCP failed to connect at
session start, 502). Public-quote estimate only (bvb.ro closes, Sep 22):
cash 30,426.00 (last confirmed, unchanged), AROBS mkt 2,833.60 (3,850 sh @
0.7360), IARV mkt 4,247.80 (134 sh @ 31.7000), TLV mkt 7,844.48 (224 sh @
35.0200) — **≈45,351.88 RON total, not authoritative.** BET closed Sep 22
at 32,140.01 (+0.72% day, −12.13% off ATH), a one-day relief bounce off
Sep 21's −12.76%. SNN's price leg held below its ≤56.00 band for a second
consecutive session; restart leg remains the sole blocker. ARS's overdue
fresh-news pass completed (a hangar contract, already priced in — see
WATCHLIST.md); no band change. No kill criterion approached on any held
name. If a third consecutive run also lacks broker access, escalate it as
a likely infrastructure issue (LESSONS.md P-4 precedent), not just
re-note it. Detail: journal/2026-09.md 2026-09-23 entry.

**2026-09-24 (daily run)**: No trades. Full broker access, holdings exactly
match this file (AROBS 3,850 sh, IARV 134 sh, TLV 224 sh), no open orders;
the small 22.13 RON "Sold blocat" first seen 2026-09-23 is unchanged for a
third check running — treated as confirmed immaterial. Portfolio value
(market) 45,202.20 RON: cash 30,426.00 (67.3%), AROBS mkt 2,818.20 (6.2%),
IARV mkt 4,207.60 (9.3%), TLV mkt 7,750.40 (17.1%) — ~33.3% invested,
all well under caps. BET closed Sep 23 at 31,683.03 (−1.42% day, broad-based),
−13.38% off ATH — ~1.6% from the −15% dislocation tier, the closest
approach yet. SNN's price leg now clears ≤56.00 solidly (54.10/55.30);
restart leg still unconfirmed, no order. PM investiture vote now dated:
Sep 29 plenary vote, Sep 28 committee hearings — the week's live watch
item. AROBS's Cabrio ownership question closed favorably on a fresh
primary-source filing (dilution, not concentration — see WATCHLIST.md).
No kill criterion approached on any held name. Detail: journal/2026-09.md
2026-09-24 entry.

**Weekly review 2026-09-12** (third weekly run): TLV's standard T2 band
fired 2026-09-11 (broker-confirmed this run: 224 sh @ avg 35.7005, cost
basis 7,996.92 RON) — TLV is now **at its full-position cap** (≤8,000).
Both positions reviewed against thesis/kill criteria/fair-value band —
**both HOLD, no further changes.** IARV: no thesis-changing news; T2
complete, 392 RON of satellite-cap room unchanged. TLV: thesis intact, no
kill criterion approached; the position is now capped, so no further add is
possible regardless of price. Portfolio ~27.0% invested at market, cash
reserve ~73.0% — still comfortably above the ≥25–30% floor. Detail:
journal/2026-09.md 2026-09-12 weekly entry.

**2026-09-25 (daily run)**: No trades. Full broker access, holdings exactly
match this file (AROBS 3,850 sh, IARV 134 sh, TLV 224 sh), no open orders;
the 22.13 RON "Sold blocat" unchanged for a fourth check running. Portfolio
value (market, using Sep 24 closes — pre-open) 44,890.98 RON: cash 30,426.00
(67.8%), AROBS mkt 2,779.70 (6.2%), IARV mkt 4,020.00 (9.0%), TLV mkt
7,665.28 (17.1%) — ~32.2% invested at market, all well under caps. BET
closed Sep 24 at **31,314.93 (−1.16% day), −14.39% off ATH** — only **~0.6%
above the −15% dislocation tier (≈31,090)**, the closest approach yet by a
wide margin (prior closest was Sep 23's ~1.6%). SNN's price leg now clears
≤56.00 very solidly (52.20/52.60) but the restart leg deteriorated
materially: Ministry of Energy (Bușoi, Sep 23) says restart will not happen
in September, more plausibly mid-October — a real setback, not a
restatement of existing guidance. No order (price-only clearing doesn't
satisfy the AND condition). TLV placed a €500m subordinated bond (Sep 24,
~2bn EUR book, tight spread) — informational, thesis unaffected. No kill
criterion approached on any held name. Detail: journal/2026-09.md
2026-09-25 entry.

**Weekly review 2026-09-26** (fifth weekly run): all three positions
reviewed against thesis, kill criteria and fair-value band — **all HOLD,
no changes.** TLV and IARV remain fully capped (TLV 3.08 RON of room,
immaterial; IARV no room); AROBS holds T1 only, no second tranche defined.
Reporting dates re-verified clean for all three (TLV Nov 20 Q3/Oct 1
Investor Day; IARV Nov 13 Q3/Oct 6-7 AGOA; AROBS Nov 19 Q3) — fourth
consecutive clean pass. Two standing-fact updates: TLV's new 550,000-share
buyback burned 74.8% of its allocation in week one alone (immaterial —
TLV capped regardless); AROBS was found to be running a previously-
untracked ongoing buyback program (management buying near T1's own cost
basis, a mild positive signal, no T2 implication). Broker-verified
holdings exactly match this file (AROBS 3,850 sh, IARV 134 sh, TLV 224
sh), no open orders. Portfolio value (market, Sep 25 closes) 44,957.66
RON: cash 30,426.00 (67.7%), AROBS mkt 2,810.50 (6.3%), IARV mkt 4,006.60
(8.9%), TLV mkt 7,714.56 (17.2%) — ~32.3% invested at market, all well
under caps. BET closed Sep 25 at 31,720.62 (+1.29% day, a bounce after
four down sessions) — −13.28% off ATH, ~2.03% from the −15% dislocation
tier. Portfolio down 4.26% since inception vs BET down 12.27% — losing
about a third of what BET lost (+8.01pp gap, the widest yet), but this
week's own arithmetic shows the gap is still almost entirely mechanical
(low deployment), not stock selection — IARV was actually the week's
laggard (−6.0%), worse than BET itself. No trades this week; the priority
research item (IMP's unit-sales decline) resolved unfavorably — see
WATCHLIST.md and journal/2026-09.md 2026-09-26 weekly entry for full
detail.

**2026-09-28 (daily run)**: No trades. Full broker access, holdings exactly
match this file (AROBS 3,850 sh, IARV 134 sh, TLV 224 sh), no open orders;
the 22.13 RON "Sold blocat" unchanged for a sixth check running. Portfolio
value (market, Sep 25 closes — pre-open Monday) 44,957.66 RON: cash
30,426.00 (67.7%), AROBS mkt 2,810.50 (6.3%), IARV mkt 4,006.60 (8.9%), TLV
mkt 7,714.56 (17.2%) — ~32.3% invested at market, all well under caps,
identical to Saturday's weekly mark (no session closed over the weekend).
No name's entry band is in range (SNN clears price but not restart;
ARS/TTS above their bands; TLV/IARV capped; AROBS T1-only). The week's
dominant development: the PM investiture vote's exact day (previously
ambiguous Sep 29/30) is now confirmed for Wednesday Sep 30, 13:00 — vote
math remains short (~170/233), PSD and AUR both refusing. No kill
criterion approached on any held name. Detail: journal/2026-09.md
2026-09-28 entry.

**Weekly review 2026-11-14** (tenth weekly run): all three positions **HOLD, no changes**. Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, cash 29,738.02, no open orders. Portfolio (Nov 13 closes) 45,107.72 RON (cash 65.9%): −3.94% since inception vs BET −4.53% (+0.59pp). IARV Q3 passed its kill gate (A31 held), but the thesis is impaired; FV cut to 30–50 with new dated kill criteria (below). AROBS buyback re-verified live (~1.76m RON Oct 5–Nov 6 at ~0.750). Detail: journal/2026-11.md 2026-11-14.

## IARV — IAR SA Brasov
- Opened: 2026-08-04 (fill; order placed 2026-08-03) (journal: journal/2026-08.md entries of 2026-08-03 and 2026-08-04)
- Tranches: T1 64 sh @ avg 38.8161 (incl. fees). **T2 filled in full — completed 2026-08-31 close (confirmed 2026-09-01 daily run)**: the 52 sh remainder of the day order (limit 35.30) filled by end of day Aug 31 (blocked cash matched exactly). Combined with the 18 sh filled intraday, the full 70 sh T2 tranche is done. Broker-verified position as of 2026-09-01 pre-open: **134 sh @ avg cost 37.0078, total cost basis 4,959.04 RON** — 10.8% of portfolio at cost, just under the ≤5,500 satellite cap. Journal: journal/2026-08.md 2026-08-31 (intraday) entry; journal/2026-09.md 2026-09-01 entry.
- 2026-08-24 review: **HOLD.** Thesis intact and progressing — H225M 12-unit contract signed 2026-07-17 at €757m (correction: €852m was the SAFE allocation ceiling, not the price); the 30-unit follow-on carrying the local-production thesis remains unsigned and conditional. Mgmt reconfirmed 2026-08-19 (routine).
- 2026-08-28: H1 2026 condition MET (net profit 3.98x YoY) — T2 armed, order blocked that day by a BT Trade outage; executed (partially) 2026-08-31 once broker access returned, per a market-wide dislocation (BET -7% off ATH) that also brought the price well under the ≤41.00 band. See the 2026-08-28 and 2026-08-31 journal entries.
- Thesis (one line): near-monopoly helicopter MRO for a SAFE-funded (€16.68bn) defense demand step-up, 15x for doubled earnings power. Full thesis: WATCHLIST.md.
- Fair-value band: ~~48–60~~ **30–50 RON (cut 2026-11-14)**.  Kill criteria: profit flat-or-down YoY at a print; SAFE awards bypassing IAR; governance action hostile to minorities; **(added 2026-11-14)** a collective layoff/strike announced → exit next run; no IAR H225M production contract by the FY26 prelims (~Feb 2027) AND the 2027 budget/KPIs show revenue down → exit.
- Expected holding: 1–3 years (theme duration), reviewed each earnings.

## TLV — Banca Transilvania
- Opened: 2026-08-06 (fill; order first placed 2026-08-03, re-placed daily until filled) (journal: journal/2026-08.md entries of 2026-08-03 through 2026-08-06). Note: this position was missing from this file until the 2026-08-14 daily run caught the gap during account reconciliation — a process miss, not a broker discrepancy; broker holdings matched the journal throughout.
- Tranches: T1 81 sh @ avg 37.0107 (incl. fees). **T2 dislocation-linked leg FILLED IN FULL 2026-08-31** (intraday): BET fell ≥5% from ATH (−7.08%, to 33,989.44) and TLV traded ≤35.50 (bid/ask 35.08/35.10) with thesis intact — both legs of the pre-written condition (STRATEGY §6 / this file's prior entry) fired. 81 sh @ effective avg 35.245 (incl. fees). New broker-verified position: **162 sh @ avg cost 36.1281, total cost basis 5,852.75 RON** (well under the ≤8,000 full-position cap). Journal: journal/2026-08.md 2026-08-31 (intraday) entry. The standard 33.00–34.50 T2 band was not used (price never traded there); assumption A10 (whether the standard band ever fills) stays open, tracked separately from this dislocation fill.
- **2026-09-11: standard 33.00–34.50 T2 band fired and FILLED — broker-confirmed 2026-09-12.** Live quote 34.48/34.50 (BET −9.18% off ATH on a broad market-wide selloff, closest approach yet to the −10% tier). Order placed 62 sh @ limit 34.50, day order; `get_holdings` (2026-09-12 weekly run) confirms **224 sh @ avg cost 35.7005, total cost basis 7,996.92 RON** — 1.83 RON under the ≤8,000 full-position cap, effectively completing the TLV position at cap. Assumption A10 graded **held** (see journal/2026-09.md 2026-09-12 weekly entry): the standard band was deliberately never re-banded upward through a confirmed-good H1 and three-plus weeks of trading above it, and the market eventually came to it via a broad selloff rather than the engine chasing price — the discipline of "waiting for price, not re-banding to meet it" was vindicated, not merely un-falsified. TLV is now at its full-position cap; no further add possible without a cap increase (not contemplated) or a trim elsewhere. Journal: journal/2026-09.md 2026-09-11 and 2026-09-12 entries.
- 2026-08-24 review: **HOLD, no add at 37.56.** H1 confirmed the thesis outright — group net profit 2.5bn RON (+26.8% YoY), cost of risk 0.63% (−20bp), NPL 2.41% (−0.24pp), solvency 21.96%, ROE 21.98%, no guidance cut. No kill criterion hit; credit quality moved the *right* way. Not adding because every visible external valuation anchor (targets 29.9–33.88) sits 10–20% below spot, and ⚠ **the issuer buyback previously recorded as live price support closed 2026-05-22** (BVB report TLV_20260522160244) — there is no issuer bid under this price. See LESSONS.md M-2.
- Thesis (one line): dominant retail/SME bank compounding ~25–30%, 9.9x for the market's quality compounder while rates stay high. Full thesis: WATCHLIST.md.
- Fair-value band: 38–44 RON.  Kill criteria: guidance cut below 4bn; bank tax extended AND raised for 2027; NPL inflection in H1/Q3.
- Expected holding: 1–3+ years.

## AROBS — AROBS Transilvania Software
- Opened: 2026-09-14 (order placed pre-open; broker-confirmed filled 2026-09-15) (journal: journal/2026-09.md entries of 2026-09-14 and 2026-09-15)
- Tranches: T1 3,850 sh @ avg 0.7623 (incl. fees), cost basis 2,934.78 RON — filled in full as a day order at better than the 0.77 limit. ~6.4% of portfolio at cost, well under the 20% single-name cap (no AeRO cap — AROBS is Premium Tier main market).
- Entry gated on a same-day ownership pre-check (Cabrio Investment SRL's stake vs a possible undisclosed step-up toward majority-with-affiliates control): passed on indirect evidence (no BVB threshold-crossing notification since Oct 2024's crossing above 10%), not a freshly reconfirmed exact percentage — see assumption A14 (journal/2026-09.md 2026-09-14). **A14 graded held 2026-09-19** on strengthened indirect evidence (a primary-source H1 2026 read plus a fully-documented, Cabrio-unrelated cause for the ownership-bucket's growth) — no fresh exact Cabrio percentage exists, but nothing found disconfirms the ≤~15% bound. See journal/2026-09.md 2026-09-19 weekly entry.
- Thesis (one line): Romania's largest BVB-listed IT/software company, real ~66% adjusted / ~21% organic profit growth (not the flattered +121% headline), small/mid-cap access edge. Full thesis: WATCHLIST.md.
- Fair-value band: entry band ≤0.78 (see WATCHLIST.md for the full valuation derivation). Kill criteria: a Cabrio/Oprean-side threshold crossing confirming a material step-up in control concentration; organic growth reverting sharply toward the FX-inflated headline pace once diligenced; governance action hostile to minorities.
- Expected holding: 1–3 years, reviewed each earnings.

**2026-09-29 (daily run)**: No trades. Portfolio (Sep 28 marks) 44,454.00 RON, cash 30,426.00 (68.4%); AROBS 2,772.00, IARV 3,752.00, TLV 7,504.00. BET closed 31,018.23 (−15.20% off ATH), crossing the −15% dislocation tier; no candidate in band, decision NO ACTION pending Sep 30 vote / Oct 2 S&P. Detail: journal/2026-09.md 2026-09-29.

**2026-09-30 (daily run)**: No trades. Holdings unchanged (AROBS 3,850, IARV 134, TLV 224), no open orders. Cash 30,403.87 (the 22.13 "blocked" settled out as a charge). Portfolio (Sep 29 closes) 44,434.27 RON, −5.37% vs BET −14.73%. A9 broke, A11 held, A4 unclear. Detail: journal/2026-09.md 2026-09-30.

**Weekly review 2026-10-03** (sixth weekly run): all three positions **HOLD, no changes.** Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, cash 30,403.87, no open orders. Portfolio (Oct 2 closes) 45,066.47 RON (cash 67.5%): −4.02% since inception vs BET −10.58%. AROBS: Cabrio fell below 10% (9.48%) by passive dilution — kill criterion not approached. IARV: Aug 19 management change routine (DG confirmed); AGOA Oct 6–7 agenda still to read (A16). TLV: €500m Tier-2 Sep 24, new buyback Oct 1–19; Investor Day figures not verified. Detail: journal/2026-10.md 2026-10-03.

**Weekly review 2026-10-10** (seventh weekly run): all three positions **HOLD, no changes.** Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, cash 30,403.87, no open orders. Portfolio (Oct 9 closes) 45,337.25 RON (cash 67.1%): −3.45% since inception vs BET −7.62%. Detail: journal/2026-10.md 2026-10-10.

**Weekly review 2026-10-17** (eighth weekly run): all three positions **HOLD, no changes.** Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, cash 30,403.87, no open orders. Portfolio (Oct 16 closes) 45,223.19 RON (cash 67.2%): −3.69% since inception vs BET −4.00% — lead only +0.31pp (was +4.17pp a week ago), earned by low deployment not selection. IARV −20.8% on cost (unexplained idiosyncratic slide, no filing; new AGOA Nov 16–17 convening notice unread); investiture vote confirmed Tue Oct 20. Detail: journal/2026-10.md 2026-10-17.

**Weekly review 2026-11-01** (ninth weekly run, catch-up after the Oct 24/31 aborts): all three positions **HOLD, no changes.** Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, cash 29,738.02 (665.85 RON "blocked" cash left the account unexplained between Oct 20 and Nov 1; no order), no open orders. Portfolio (Oct 30 closes) 44,489.02 RON (cash 66.8%): -5.25% since inception vs BET -2.83% (-2.42pp, behind). IARV -24.6% vs cost; Q3 Nov 13 is the kill-criterion gate (A31). Detail: journal/2026-11.md 2026-11-01 weekly entry.

**2026-11-12 (daily run)**: No trades. Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, cash 29,738.02, no open orders. Portfolio (Nov 11 closes) 44,588.96 RON (cash 66.7%): −5.04% since inception vs BET −5.17%. IARV Q3 Nov 13 is the kill gate (A31). Detail: journal/2026-11.md 2026-11-12.

**2026-11-16 (daily run)**: No trades. Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, cash 29,738.02, no open orders. Portfolio (Nov 13 closes) 45,107.72 RON: −3.94% since inception vs BET −4.53%. TRIP Q3 read: 9M NP +13% but FY guidance not restated → Plan T carried to the Nov 21 weekly. Detail: journal/2026-11.md 2026-11-16.

**2026-11-17 (daily run)**: No trades. Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, cash 29,738.02, no open orders. Portfolio (Nov 16 closes) 45,270.02 RON: −3.59% since inception vs BET −3.90%. IARV OGMS postponed KPI approval. TRIP +5.2% to 1.418 (above the Plan T cap of 1.40). Detail: journal/2026-11.md 2026-11-17.

**2026-11-18 (daily run)**: No trades. Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, Sold numerar 29,738.02 (Sold blocat 668.44 with no orders; probably a quarterly fee, per the Aug 17–25 precedent, A54), no open orders. Portfolio (Nov 17 closes) 45,139.24 RON: −3.87% since inception vs BET −4.17%. Detail: journal/2026-11.md 2026-11-18.

**2026-11-19 (daily run)**: No trades. Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, Sold numerar 29,738.02 (Sold blocat 668.44 unchanged, A54), no open orders. Portfolio (Nov 18 closes) 44,952.20 RON: −4.27% since inception vs BET −5.17%. AROBS 0.734 ahead of tonight's Q3. Detail: journal/2026-11.md 2026-11-19.

**2026-11-20 (daily run)**: No trades. Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, Sold numerar 29,738.02 (Sold blocat 668.44 unchanged, A54), no open orders. Portfolio (Nov 19 closes) 45,043.20 RON: −4.07% since inception vs BET −4.62%. AROBS Q3 strong (NP above FY budget); TLV Q3 mixed (credit metrics drifting up). Detail: journal/2026-11.md 2026-11-20.

**Weekly review 2026-11-21** (eleventh weekly run): all three positions **HOLD**; **AROBS T2 armed** (~2,500 RON at ≤0.76, re-underwritten on Q3: adjusted NP +40% 9M, net cash 162m, FV 0.85–1.00, added kill: EBITDA margin <13% for two consecutive quarters, full-position cap ≤5,500 at cost). Broker-verified: AROBS 3,850 sh, IARV 134 sh, TLV 224 sh, Sold numerar 29,738.02 (Sold blocat 668.44, A54), no open orders. Portfolio (Nov 20 closes) 44,934.22 RON (cash 66.2%): −4.31% since inception vs BET −5.68% (+1.37pp). IARV 30.00, at the bottom of its 30–50 band; no kill triggered, no averaging down. TLV: bank tax reportedly kept in 2027 (rate unknown; the kill needs a raise, A62). Detail: journal/2026-11.md 2026-11-21.

**2026-11-23 (daily run)**: **AROBS Plan B (T2) order placed**: BUY 3,289 sh @ limit 0.76, day order, net 2,507.14 RON (fee 7.50), order `0f135f21…082b00`. It rests pre-open and is **not yet filled**. Confirmed by Sold blocat 668.44 → 3,175.58. If it fills in full: AROBS 7,139 sh, cost ≈5,441.92 (cap 5,500). Thesis/kills: journal/2026-11.md 2026-11-21 §5a. Detail: journal/2026-11.md 2026-11-23.

**2026-11-24 (daily run)**: **AROBS T2 broker-confirmed filled in full (Nov 23)**: 3,289 sh @0.76 (fee 7.50, net 2,507.14). AROBS now **7,139 sh @ avg 0.7623, cost basis 5,441.91 RON**, at the ≤5,500 full-position cap (Plan B complete; no further AROBS legs without a weekly cap change). The 668.43 RON Sold blocat was debited as a broker charge (A54 held). Broker-verified: IARV 134, TLV 224, Sold numerar 26,562.45, no open orders. Portfolio (Nov 23 closes) 44,103.65 RON (cash 60.2%): −6.07% since inception vs BET −6.05%. Weights: TLV 18.5%, AROBS 12.3%, IARV 9.0% (IARV 29.50, just under its 30–50 band; no kill, no averaging down). Detail: journal/2026-11.md 2026-11-24.

**2026-11-25 (daily run)**: `get_holdings` returned HTTP 502 (3 tries), so holdings are **unverified** this run. They are assumed unchanged (AROBS 7,139, TLV 224, IARV 134) because cash 26,562.45 is unchanged, there is no cash block and there are no orders. Portfolio at Nov 24 bvb.ro closes: 44,179.94 RON, −5.91% vs BET −6.21%. No action. AROBS CR 70 is only the call-recording notice (A59 held). Detail: journal/2026-11.md 2026-11-25.

**2026-11-26 (daily run)**: `get_holdings` is back (A69 held). Broker-verified: AROBS 7,139, TLV 224, IARV 134, cash 26,562.45, no open orders. Portfolio at Nov 25 closes is 44,074.26 RON: −6.14% since inception vs BET −7.14%, so +1.00pp ahead. No action. SNN ask 57.3 is the closest yet to its ≤56 band, but its restart and A63 gates are unread. Detail: journal/2026-11.md 2026-11-26.

**Weekly review 2026-11-28** (twelfth weekly run): all three positions **HOLD**. Broker-verified: AROBS 7,139 @0.7623 (5,441.91), TLV 224 @35.7005 (7,996.92), IARV 134 @37.0078 (4,959.04), cash 26,562.45, no open orders. Portfolio (Nov 27 closes) 43,909.95 RON (cash 60.5%): −6.49% since inception vs BET −6.77% (+0.28pp). **AROBS**: at the 5,500 cap; cap raised to 7,000 at cost usable only via a T-10 leg (~1,500 at ≤0.72). **IARV**: band restated as two scenarios — no-contract 24–30 / contract 46–50; 29.40 prices the no-contract case; kills unchanged; no averaging down. **TLV**: new watch — ROBOR fine ~¼ of 9M NP (~0.96bn), unprovisioned, litigated for years (A73); kill criteria unchanged and not hit. ⚠ Three unexplained cash debits (639.39 Aug, 665.85 Oct, 668.43 Nov = 1,973.67) escalated to the owner; A54 re-graded unclear. Detail: journal/2026-11.md 2026-11-28.

**Monthly review 2026-12-01** (fourth retrospective): no trades (guardrail; BVB holiday). Broker-verified: AROBS 7,139 @0.7623 (5,441.91), TLV 224 @35.7005 (7,996.92), IARV 134 @37.0078 (4,959.04), cash 26,562.45, nothing open. Portfolio (Nov 27 closes) 43,909.95 RON, cash 60.5%. November −1.30% vs BET −4.05% (+2.75pp). Since inception −6.49% vs BET −6.77% (+0.28pp as booked; −2.28% / +4.48pp ex 1,973.67 RON unexplained debits, still awaiting the owner). From the Dec 5 weekly every holding gets the fresh-money test (STRATEGY v1.14 §3); IARV is the expected "no". Detail: journal/2026-12.md 2026-12-01.

**2026-12-02 (daily run)**: Broker-verified: AROBS 7,139, TLV 224, IARV 134, cash 26,562.45, Sold blocat 0, no new debit, no open orders. Portfolio 43,909.95 (Nov 27 marks), +0.28pp vs BET since inception. No trigger in range. NO ACTION. Detail: journal/2026-12.md.

**2026-12-03 (daily run)**: Broker-verified: AROBS 7,139, TLV 224, IARV 134, cash 26,562.45, Sold blocat 0, no new debit, no open orders. Portfolio 44,002.31 (Dec 2 marks): −6.29% vs BET −5.05% since inception (−1.24pp as booked; BET +1.84% on Dec 2 vs book +0.21%). IARV 28.80, nearing the v1.14 drift threshold (A84). No trigger in range. NO ACTION. Detail: journal/2026-12.md.

**2026-12-04 (daily run)**: Broker-verified: AROBS 7,139, TLV 224, IARV 134, cash 26,562.45, Sold blocat 0, no new debit, no open orders. Portfolio 44,024.63 (Dec 3 marks), −1.29pp vs BET since inception. NO ACTION. Detail: journal/2026-12.md.

**Weekly review 2026-12-05** (thirteenth weekly run): no trades. Broker-verified: AROBS 7,139 @0.7623 (5,441.91; 0.740), TLV 224 @35.7005 (7,996.92; 36.80), IARV 134 @37.0078 (4,959.04; 29.00), cash 26,562.45, Sold blocat 0, nothing open. Portfolio (Dec 4 closes) **43,974.51 RON** (cash 60.4%): −6.35% since inception vs BET −4.71% (**−1.64pp as booked**; −2.15% / +2.56pp ex the 1,973.67 RON unexplained debits). Fresh-money test: **TLV YES** (hold, at cap); **AROBS YES** (hold, at cap; T-10 extension armed; issuer buyback avg ~0.7525 Nov 23–27); **IARV NO → held as a dated option** (134 sh, no adds, end = FY26 prelim ~late Feb 2027; armed exit on a filed strike/layoff notice or 2027 budget showing revenue down without a contract). Detail: journal/2026-12.md 2026-12-05.

**2026-12-08 (daily run)**: Broker-verified: AROBS 7,139, TLV 224, IARV 134, cash 26,562.45, Sold blocat 0, no new debit, no open orders. Portfolio 43,880.43 (Dec 7 marks), −1.44pp vs BET since inception (+2.76pp ex debits). AROBS CR 73 buyback avg ~0.7426 (A91 held). NO ACTION. Detail: journal/2026-12.md.

**2026-12-10 (daily run)**: Broker-verified: AROBS 7,139, TLV 224, IARV 134, cash 26,562.45, Sold blocat 0, no new debit, no open orders. Portfolio 43,856.67 (Dec 9 marks), −1.85pp vs BET since inception (+2.35pp ex debits). IARV drift −9.67pp (no filing). NO ACTION. Detail: journal/2026-12.md.

**2026-12-11 (daily run)**: Broker-verified: AROBS 7,139, TLV 224, IARV 134 (unchanged), **cash 62.45 (was 26,562.45) — −26,500.00 RON debit with no order behind it**, Sold blocat 0, no open orders. Treated as unexplained (4th debit) → STOP on buys; owner alerted. Portfolio as booked 17,379.07 (Dec 10 marks); ex this debit 43,879.07, −2.03pp vs BET. NO ACTION. Detail: journal/2026-12.md.

**Weekly review 2026-12-12** (fourteenth weekly run): no trades. Broker-verified: AROBS 7,139 @0.7623 (5,441.91; 0.732), TLV 224 @35.7005 (7,996.92; 36.60), IARV 134 @37.0078 (4,959.04; 28.10), **Sold numerar 62.45, Sold blocat 674.35 (no order), Disponibil −611.90**, nothing open. Portfolio as booked (Dec 11 closes) 17,252.00 RON; ex the −26,500 debit 43,752.00: −6.82% since inception vs BET −5.33% (−1.49pp); ex all debits +2.71pp. All three **HOLD**; fresh-money TLV YES, AROBS YES, IARV NO (dated option, exit rule armed). As-booked weights TLV 47.5% / AROBS 30.3% / IARV 21.8% breach rule-6 caps **by withdrawal, not engine action** — no trim until the owner confirms the capital base (STRATEGY v1.16 §2.7). Overdraft (~612 RON) must be covered by Jan 31 (annex §10); Jan 2 monthly pre-commits a minimal sale if no top-up. Detail: journal/2026-12.md 2026-12-12.

**2026-12-17 (daily run)**: No trades. Broker-verified: AROBS 7,139, TLV 224, IARV 134 (unchanged); Sold numerar 0.00, Sold blocat 611.90, Disponibil −611.90 (unchanged); no open orders. Portfolio 17,165.35 (Dec 16 marks); ex the −26,500 debit −1.34pp vs BET (+2.86pp ex all debits). AROBS CR 75: ~€8.8m cash acquisition of ZEISS Digital Innovation (>€34m revenue, closing early 2027) — thesis-consistent, no kill touched; FV re-underwrite at the Dec 19 weekly. NO ACTION. Detail: journal/2026-12.md.

**2026-12-18 (daily run)**: No trades. Broker-verified: AROBS 7,139, TLV 224, IARV 134 (unchanged); Sold numerar 0.00, Sold blocat 611.90, Disponibil −611.90 (unchanged); no open orders. Portfolio 17,196.63 (Dec 17 marks; +0.18% vs BET +1.30%); ex the −26,500 debit −2.50pp vs BET (+1.70pp ex all debits). IARV EGMS Dec 17: governance-only articles approved (OUG 109) — exit rule not met. NO ACTION. Detail: journal/2026-12.md.

**Weekly review 2026-12-19** (fifteenth weekly run): no trades. Broker-verified: AROBS 7,139 @0.7623 (5,441.91; 0.728), TLV 224 @35.7005 (7,996.92; 36.46), IARV 134 @37.0078 (4,959.04; 28.90); Sold numerar 0.00, Sold blocat 611.90, Disponibil −611.90; nothing open. Book (Dec 18 closes) 17,236.83 RON; ex the −26,500 debit −6.86% since inception vs BET −3.27% (−3.59pp); ex all debits/fees +0.75pp. Fresh-money: **TLV YES** (bank tax kept at 4% through 2028 — kill not hit); **AROBS YES** (ZDI deal re-underwritten, FV 0.85–1.00 kept; margin kill now organic/ex-acquisitions); **IARV NO** (dated option, end = FY26 prelim **Feb 26 2027**, exit rule armed). Owner silent → the Jan 2 monthly confirms/cancels a ~70-sh IARV sale (Jan 4–8) to cover the broker debt (due Jan 31) and January's fee. Caps breached by withdrawal only; no cap trims until the owner confirms the base (STRATEGY §2.7). Detail: journal/2026-12.md 2026-12-19.

**2026-12-25 (daily run, BVB closed)**: No trades. Broker-verified: AROBS 7,139, TLV 224, IARV 134 (unchanged); **Sold numerar 0.04, Sold blocat 0.00, Disponibil +0.04 (was −611.90)**, source of the ~611.94 credit unknown, owner alerted; no open orders. Portfolio 17,370.41 (Dec 23 marks); ex the −26,500 debit −3.14pp vs BET. The Jan 4–8 IARV sale is to be re-decided at the Jan 2 monthly. Detail: journal/2026-12.md.

**Weekly review 2026-12-26** (sixteenth weekly run, BVB closed): no trades. Broker-verified: AROBS 7,139 @0.7623 (0.748), TLV 224 @35.7005 (36.00), IARV 134 @37.0078 (29.60); cash 0.04, nothing blocked, nothing open. Book (Dec 23 closes) 17,370.41 RON; ex the −26,500 debit −6.57% since inception vs BET −3.43% (−3.14pp). All **HOLD**; fresh-money **TLV YES, AROBS YES, IARV NO** (dated option to Feb 26 2027, exit rule armed). Recommendation to the Jan 2 monthly: no IARV cash sale unless a new charge is blocked. Detail: journal/2026-12.md 2026-12-26.

**2026-12-28 (daily run)**: No trades. Broker-verified pre-open: AROBS 7,139, TLV 224, IARV 134 (unchanged); cash 0.04, nothing blocked, no open orders. Portfolio 17,370.41 (Dec 23 marks). IARV exit rule not met. NO ACTION. Detail: journal/2026-12.md.

**2026-12-29 (daily run)**: No trades. Broker-verified pre-open: AROBS 7,139, TLV 224, IARV 134 (unchanged); cash 0.04, nothing blocked, no open orders. Portfolio 17,680.92 (Dec 28 marks). IARV exit rule not met. NO ACTION. Detail: journal/2026-12.md.

**2026-12-30 (daily run)**: No trades. Broker-verified pre-open: AROBS 7,139, TLV 224, IARV 134 (unchanged); cash 0.04, nothing blocked, no open orders. Portfolio 17,714.75 (Dec 29 marks). IARV exit rule not met. NO ACTION. Detail: journal/2026-12.md.

**2026-12-31 (daily run, BVB closed)**: No trades. Broker-verified: AROBS 7,139, TLV 224, IARV 134 (unchanged); cash 0.04, nothing blocked, no open orders. Year-end portfolio 17,701.39 (Dec 30 marks). IARV exit rule not met (OGMS materials: auditor only). NO ACTION. Detail: journal/2026-12.md.

**Monthly review 2027-01-01** (fifth retrospective, BVB closed): no trades. Broker-verified: AROBS 7,139 @0.7623 (0.768), TLV 224 @35.7005 (36.90), IARV 134 @37.0078 (29.50); cash 0.04, nothing blocked, nothing open. Book 17,701.39 RON. December +1.78% vs BET +5.87%; since inception −4.82% vs −1.29% (time-weighted, −26,500 treated as a withdrawal, unconfirmed). All **HOLD**. The Jan 4–8 IARV sale is **cancelled**; a sale happens only if a new charge is blocked (STRATEGY §2.7). IARV exit rule and Feb 26 end date unchanged. Cap breach to be decided at the Feb 1 monthly at the latest. Detail: journal/2027-01.md.

**Weekly review 2027-01-02** (seventeenth weekly run): all three **HOLD, no changes.** Broker-verified: AROBS 7,139 sh (0.768), IARV 134 sh (29.50), TLV 224 sh (36.90), cash 0.04, no open orders. Book (Dec 30 closes) 17,701.39 RON; −4.82% since inception time-weighted vs BET −1.29%. Fresh-money: TLV yes, AROBS yes, **IARV no** (dated option; end-date table in WATCHLIST, decided Feb 27, sale from Mar 1 if neither a contract nor a 2027 budget is filed). Detail: journal/2027-01.md 2027-01-02 weekly.

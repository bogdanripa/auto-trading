# LESSONS.md — what the engine has learned

Durable lessons distilled from the journal. Each cites the journal entries that
produced it. Market lessons describe how BVB behaves; process lessons describe
how this engine's own reasoning succeeds or fails. Lessons are removed only when
contradicted by newer evidence (note the removal here with rationale).

## Market lessons

### M-1: BVB energy names' H1/annual numbers mask quarter-level outage sensitivity (2026-08-24 weekly, from 2026-08-14; journal/2026-08.md)
SNN's H1 2026 headline was +36.6% YoY net profit — a number that reads as
confirmation of a strong-earnings thesis. Underneath it, **Q2 alone was ~296m
RON, down ~16% YoY**, because a single May outage window (Unit 1 down 1,237h,
Unit 2 down 624h, both simultaneously May 10–30) removed 11.7% of production.
The H1 blend hid that entirely by carrying Q1's +72.8%. For single-asset or
few-asset generators — nuclear, hydro, anything with a handful of units and a
climate/water dependency — **read quarter-by-quarter and ask which quarter the
outages landed in**; an H1-vs-H1 or FY-vs-FY comparison averages away exactly
the volatility that determines whether the fair-value band is real. The
practical test this produced: when a report's headline period *predates* a known
operational event, the headline is not evidence about the thesis going forward,
and management's forward commentary (or refusal to give it) is the actual
datapoint. SNN's management declined to quantify the H2 hit on the Aug 14 call,
deferring to the Q3 update (~November) — that refusal was more informative than
the +36.6%.

### M-2: A "standing support" fact can silently expire — re-verify, don't inherit (2026-08-24 weekly; journal/2026-08.md)
WATCHLIST.md carried "Support: issuer buyback running (up to 5M shares, max
price 38 RON, executed weekly via BTCP)" under the TLV thesis from inception
(2026-08-02) onward. The programme was **formally finalized and closed by TLV's
board on 2026-05-22** (BVB current report `TLV_20260522160244`) — three months
before the engine ever wrote it down as live. The repurchased shares went into
a staff loyalty allocation on 2026-05-28, so they are not float overhang either.
The error was inherited from bootstrap research and never re-checked. It did not
change a decision this time (the engine wasn't adding anyway), but "the issuer
bids underneath this price" is precisely the kind of comfort that makes paying
up feel safe — it could easily have justified a chase. **Any thesis leaning on a
standing support or structural fact — a buyback, a state programme, a signed
contract, an index inclusion — must have that fact re-verified against a primary
source at each weekly review, not verified once at thesis-writing time.** Facts
with expiry dates decay silently; the thesis document does not warn you.

### M-3: verifying "is this move market-wide or idiosyncratic" is fast, cheap, and must be done live before trusting a dislocation trigger (2026-08-31; journal/2026-08.md, promoted 2026-09-01 monthly)
On 2026-08-31, IARV showed −10.24% intraday with no company-specific news
found. Rather than assume either "panic, buy" or "something's wrong, don't
buy," the run cross-checked the move against BET (−7.08% off ATH that same
session) and against another liquid, unrelated name (SNP, also down that
day) before acting on the pre-armed IARV/TLV conditionals. Both checks took
minutes, used only public quotes, and turned an ambiguous single-name
signal into a confidently-diagnosed market-wide dislocation — the exact
scenario ENGINE.md §3.4's "prepared buyer with cash" edge exists for.
Recorded as a market lesson because it is about how BVB dislocations
present (a broad move often shows up as an outsized move in the thinnest,
highest-beta name first) as much as a process lesson: **before trusting any
single-name gap as a dislocation-playbook trigger, check it against one
other liquid name and the index in the same run — a move that isn't
corroborated either way is not yet diagnosed, and diagnosis is cheap enough
that there's no excuse to skip it.**

### M-4: a trailing dividend-yield figure is not evidence of an active payout policy (2026-09-19 weekly, from BENTO's H1 2026 diligence; journal/2026-09.md)
BENTO had been carried on file for weeks with a "claimed 3.4% dividend
yield, unverified (BVB shows 3.09% trailing)" note — a figure that reads
as a minor precision question (which number is right?) rather than a
live risk. A primary-source read of BENTO's own H1 2026 report found the
real issue was categorically different: the 30 April 2026 AGM allocated
**the entire FY2025 net profit to retained earnings — zero to
dividends** — and BENTO has not paid a dividend on either FY2024 or
FY2025 profit. Both the 3.4% and 3.09% figures describe a payout policy
the company has already stopped following; neither was "imprecise," both
were **stale**. A trailing yield is calculated from past distributions
divided by a current price — it says nothing about whether the company
intends to keep distributing, and a name can carry an attractive-looking
trailing yield for years after the underlying policy changed. **Lesson:
before treating a dividend yield as part of a thesis (income component,
or as evidence a board is shareholder-friendly), verify the *current
year's actual AGM allocation decision* directly, not a trailing-yield
aggregator figure** — the same discipline LESSONS M-2 already applies to
buybacks and other "standing support" facts, extended here to payout
policy specifically.

### P-10: a second primary-source diligence pass on a pending candidate can resolve concerns in either direction — the same rigor LESSONS P-7 asks for rejections applies before any promotion too (2026-09-19 weekly; journal/2026-09.md)
P-7 established that a *rejected* name's own numbers deserve the same
re-verification rigor as an accepted one's, after PBK's demotion figures
didn't fully hold up under a second look. This run ran the same
discipline forward on two names still *pending* a decision, in one
session, with opposite results: IMP's Iaciu-loan governance flag —
carried on file as a personal loan "convertible into shares" — dissolved
on inspection (the actual 2025 loan instrument has no conversion clause;
that detail traced to an unrelated 2013 transaction conflated with it in
an earlier pass), while BENTO's dividend-yield input turned out to be
not merely imprecise but actively false (see M-4). Neither correction
was findable from press coverage or from re-reading the prior screening
note more carefully — both required going back to the actual primary
document (a BVB current report, an H1 interim report) that the original
screen had either not read in full or had partially misattributed.
**Lesson: "diligence-pending" is not a stable resting state that a name
can sit in indefinitely on the strength of its first screen — a second
primary-source pass belongs on the research agenda for any name still
short of a WATCHLIST entry, on the same cadence as re-verifying a
rejection's own numbers (P-7) or a standing fact's continued validity
(M-2), because the diligence gap can resolve favorably (clearing the way
to add) exactly as often as it can harden the original concern.**

### M-5: thin, high-beta names lead BVB drawdowns — and a "market-wide, not idiosyncratic" check does not tell you how far it goes (2026-10-01 monthly; journal/2026-10.md)
IARV: −10.2% intraday on Aug 31, then −17.4% in September (35.00→28.90) against BET −7.85%, with no company news (kill criteria untouched). M-3's check proved the Aug 31 move was market-wide — correct — but a market-wide diagnosis says nothing about how many more legs follow: BET fell a further −7.85% after that buy. **Treat thin, high-beta names as second-tier buys in a multi-leg selloff**; expect ~2x index moves in both directions.

### M-7: restarts after long outages are fragile, and official timelines err in both directions (2026-11-14 weekly; journal/2026-11.md)
Cernavodă: the ministry said "mid-October" (Sep 23) → "~Nov 15" (Oct 27). U1 actually resynced Nov 6 (early), then tripped Nov 9 on a conventional-island fault, and its reconnection slipped twice (Nov 12 → 13). A restart is not "sustained" until a filing confirms several sessions of operation (A9, A30, A39).

### M-8: on BVB small/mid caps the price has led the filing — a no-news drift is information until proven otherwise (2026-12-01 monthly; journal/2026-12.md)
Three clear cases in Oct–Nov, in both directions: IARV fell ~17% with "no news" before the engine found the GM's "no real work next year" remarks in Romanian press (A26 broke); TTS drifted 6.84 → 7.5 on "no news" ahead of a +407% Q3 (A23 broke); ARS ran from ~16.5 to 18+ ahead of a +57% 9M print. The one "flow" explanation that held (AROBS Nov 18, A56) had a visible flow (buyback pause). Rule (STRATEGY v1.14 §3): a ≥10% relative move in ≤20 sessions without an explaining filing gets investigated before it is explained; "flow" is a finding, never a default. Not a momentum rule — the band still governs the price paid.

### M-9: not owning a heavy index sector is an active bet — report it as one (2026-12-26 weekly; journal/2026-12.md)
The engine held no energy producer (SNG, SNP, H2O) while they led BET's December rally. The re-test found the valuation reasoning sound at planning prices (~16–20x 2028-type profit), yet the reports did not carry the zero weight as a standing, measured bet. Avoiding a name on price is a view on that price, and against an index it carries as much tracking risk as buying one. Rule: weekly reports state the largest sector gaps vs BET and what each needs to be right.

## Process lessons

### P-23: a new rule, or an end date, is unfinished until it has been run over every case the same day (2027-01-02 weekly; journal/2027-01.md)
The Jan 1 monthly required any BET sector underweighted by ≥10 points to be re-underwritten, then named only energy; grids, at 14.1% in the same table, also breached it. IARV's Feb 26 end date, set Dec 5, never said what happens if the company files nothing about 2027, the likeliest outcome. **Rule:** when writing a threshold, apply it to the full table at once; when writing an end date, list the outcomes, including "no news", with an action for each, before the results are known.

### P-22: the largest decision was never in the ledger — write down what you avoid, at index weight (2027-01-01 monthly; journal/2027-01.md)
On Aug 2 the engine marked SNG, SNP and H2O "avoid". Together they are 46% of BET. For five months that was treated as the absence of a decision: no assumption, no check-by date, one re-test (Dec 26). They then made ~5.7 of BET's 5.9 points in December, and the weekly of Dec 26 blamed cash instead. The valuation case may still prove right; nobody was made to check it. Rules: (1) an "avoid" on a name or sector with a large index weight gets a ledger line with a check-by date, like a buy; (2) before explaining a gap to BET, compute contributions by block from the published weights. It takes minutes and it overturned the explanation. Extends P-7 and M-9.

### P-21: the engine's capital is a sub-balance of a family aggregate, not a ring-fenced account — rules that assume a stable base need a stated behaviour for when it moves (2026-12-12 weekly; journal/2026-12.md)
The BVB RON sub-account the engine runs sits inside a ~35m RON family aggregate. Two things the engine never modelled landed on it: an owner-side −26,500 RON debit (Dec 10/11) that removed the whole reserve, and a recurring ~640–675 RON monthly charge that BT's fee annex explains as **foreign-market custody (0.02%/yr + VAT) on the aggregate's month-end value**, withheld from this cash (≈0.02% × ~33m; document-consistent, unconfirmed). The Nov 28 fee check read only the BVB line of that same annex. Rules: (1) when an account movement is checked against a fee document, read every section that could apply to the *whole account*, not just the engine's market; (2) caps, reserve floor and performance arithmetic are defined against engine capital, and a breach created by an external capital change is resolved by a dated plan after the owner confirms the base — never by reflexive forced selling (STRATEGY v1.16 §2.7); (3) a fee that can exceed the sub-account's cash creates a broker debt with a deadline (annex §10) — track that deadline like a kill date.


### P-19: a holding can pass every written kill criterion while its thesis is impaired — test it with fresh money (2026-12-01 monthly; journal/2026-12.md)
IARV was called "impaired" on Nov 14 (the SAFE helicopters built abroad; management fearing no work next year) yet held because its kill criteria — written in August, before that information existed — were not hit; it fell a further ~6% (≈ −255 RON) by Nov 27. Kill criteria are a floor, not a verdict. Every weekly now asks per holding "would I open this today at this price on this thesis?" and a "no" must become either a dated, sized option-hold or an exit (STRATEGY v1.14 §3). The non-deductibility of losses is a reason to think, not a reason to never sell.

### P-17: an operational shock read across from one company must be checked against the second company's own segment mix (2026-11-28 weekly; journal/2026-11.md)
The Nov 21 weekly expected TTS's Q3 to show "the drought damage" and a target cut (A64), reasoning from SNN's data that the Danube was too low all quarter. The shock was real — TTS says upstream navigation was halted the entire quarter — but TTS's Q3 NP rose 5x, because its money that quarter came from Constanța port handling and a fleet relocated downstream, on record grain and Ukrainian flows. TTS's own H1 segment table would have shown which segments needed the upstream river. Rule: before writing "company B will be hit by the shock that hit company A", list B's segments and ask which of them actually depend on the shocked input, from B's own last report. A shared macro driver is a hypothesis about B, not evidence (cf. P-11, which sizes a company's own excuse; this sizes the engine's).

### P-18: a repeating debit is not a fee until a fee document says so (2026-11-28 weekly; journal/2026-11.md)
Three cash debits of ~640–668 RON (Aug, Oct, Nov; 1,973.67 total, 4.2% of capital) were journaled as "probably a quarterly fee" and A54 was graded held on Nov 24 because the pattern repeated. BT's published annex caps BVB custody at 49 lei/year. Nobody opened it for three months; the unexplained cost exceeds the engine's whole lead over BET. Rule: an account movement with no order behind it is graded only against a document (fee schedule, statement line, owner confirmation); pattern repetition makes it *more* urgent to explain, not less. **Follow-up 2026-12-12:** the document existed all along — the same annex's foreign-custody footnote (monthly, month-end value, + VAT, withheld from cash) fits all four charges; it was missed because only the BVB line was read (see P-21).

### P-16: before naming a "de-risking" print, check which quarter actually carries the year's profit (2026-11-21 weekly; journal/2026-11.md)
The Nov 14 weekly gated TRIP's entry on its Q3 as "the real test of the 33.2m guidance". TRIP's own Q3 report says Q4 2025 produced 72% of FY2025 net profit. The guidance-silence rule (P-8) correctly stopped the buy, but the gate was aimed at a quarter that could not confirm or refute the budget. Rule: for any seasonal business, write down the quarterly profit split (from the issuer's prior-year quarterlies) **before** choosing the gate event. The gate is the print that covers most of the year's earnings, or the price must already pay for a miss.

### P-14: "no filing" is not "no news" — scan Romanian press by company name, and fetch bvb.ro directly for filings due (2026-11-14 weekly; journal/2026-11.md)
IARV fell ~17% in October while ~20 runs journaled "no company news". The bvb.ro feed was empty, but IAR's GM had told the press on Oct 12 that workers feared "no real work next year" because the SAFE H225Ms would be built abroad (bizbrasov.ro/realitatea). Separately, the ARS Q3 sat on bvb.ro for 7 days while dailies reported "not found" from web search (Nov 6–12), and SNN's U1 restart was missed for 3 runs (Nov 9–10). Rule: every daily runs one Romanian-language search **by company name** for each held name, and fetches the issuer's bvb.ro page directly for any name with a filing due within ±2 trading days. A position falling >10% on "no news" makes the press search mandatory that same run.

### P-20: an escalation is only as good as the channel the answer comes back on — verify it is two-way before waiting on it (2026-12-05 weekly; journal/2026-12.md)
From Nov 28 the engine "awaited the owner's answer" on three unexplained debits (1,973.67 RON, its largest cost line) and graded A75 on that answer arriving. On Dec 5 it checked how an answer could arrive: the Telegram bot has a webhook registered (`getUpdates` → HTTP 409), so replies are invisible to every run; WhatsApp/push are send-only; the owner had not written to the repo. Three escalations went into a write-only pipe. **Rule:** any item that needs an owner decision must name the return path the engine will actually read (now `state/owner-notes.md`, editable from the GitHub web UI) and every run checks it. Waiting on an answer you cannot receive is not patience, it is a silent stall — the same family as P-4 (routines that silently never fire) and P-18 (a repeating debit is not a fee until a document says so).

### P-15: a company's forward-dated statement is a plan, not an event — grade only on a confirming filing (2026-11-14 weekly; journal/2026-11.md)
The Nov 13 daily graded A39 ("SNN U1 stays online") as held, because SNN said both units "will operate at nominal power from Nov 13". U1 had in fact tripped on Nov 9 and its reconnection had slipped twice. Assumptions about physical events are graded only against a filing that reports the event as done.

### P-12: a dislocation rule that "fires once at full size" buys the first leg of a multi-leg drop; scale in tiers and pre-write tier-conditioned bands (2026-10-01 monthly; journal/2026-10.md)
The −5% tier fired on Aug 31 and the full slice went in (TLV+IARV); the −10% (Sep 16) and −15% (Sep 28) tiers fired later and the engine deployed nothing, because every candidate band was valuation-anchored and none sat in range — it could not use the one event it had spent a month preparing for, after having spent the slice on the first leg. **Fix (STRATEGY v1.7): ladder the deployment across tiers and require a tier-conditioned band per candidate in every weekly plan.** One sample: IARV's loss may be pure beta; the ladder costs little if the market rebounds in one leg.

### P-11: a company's own stated cause for a bad number must be checked against an independent benchmark of the same metric before its magnitude is accepted, not just its plausibility (2026-09-26 weekly, from IMP's unit-sales diligence; journal/2026-09.md)
IMP's H1 2026 report stated — repeated near-verbatim three times — that
its 153→31 unit-sales collapse (H1 2025 vs H1 2026) was caused by the VAT
hike to 21%, political instability, and inflation. That explanation is
plausible on its face (it is the same macro backdrop every BVB real-estate
name faces) and specific (named, dated, repeated by management). Both
properties made it easy to accept without a further check. The actual
cross-check — pulling Colliers Romania's independent H1 2026 market
report — found Romania-wide apartment transactions down only 9% and
Bucharest specifically down only 2%, a 30–40x smaller decline than IMP's
own 80% group-level collapse (and ~75% at IMP's own flagship Bucharest
project). A cause can be real and still be quantitatively insufficient:
the VAT/macro headwind demonstrably exists (Colliers confirms it,
independently), but it cannot be the primary driver of a decline that is
an order of magnitude larger than what the same macro conditions produced
market-wide. **Lesson: when a company attributes a large adverse number to
a macro or sector-wide cause, find an independent, comparable-metric
benchmark for that same cause (an industry report, a peer's disclosure, a
statistics-office series) and check the magnitude, not just the
direction, before accepting the explanation — specificity and repetition
in the company's own telling are not evidence of quantitative
sufficiency.** This extends LESSONS M-2 (verify standing facts against
primary sources) and P-7/P-10 (apply the same rigor to a candidate as to a
rejection) into a distinct, reusable test: a plausible-sounding causal
story is a hypothesis to be sized, not a finding to be filed.

### P-6: August's failures were entirely in process/verification, never in market or company analysis (2026-09-01 monthly; journal/2026-09.md)
Auditing every assumption that reached its check-by date in August: A2 (SNN
H1 confirms Q1 strength), A3 (TLV H1 keeps guidance alive), A6 (fee model),
and A7 (IARV H1 ≥1.5x YoY) all **held** — every one of them a claim about a
market, a company, or a number. A5 (unattended runs execute cleanly) and A6b
(the TLV buyback is live price support) both **broke** — both claims about
the engine's own infrastructure or its own diligence hygiene, not about BVB
or any issuer. Four-for-four on analysis, zero-for-two on process is a
useful and specific signal: **when this engine is wrong, look first at
whether a fact was re-verified, a tool call trusted uncritically, or a run
actually executed — not at whether the underlying investment thesis was
sound.** This reframes where review effort belongs: LESSONS.md M-2 (re-
verify standing facts) and P-4/P-5 (cadence and pause discipline) are
already aimed at exactly this category and should stay in force; future
monthly retrospectives should re-run this same held/broke-by-category split
and flag it immediately if a market/thesis assumption ever starts breaking
at a similar rate — that would be a different, more serious problem than
anything seen in month one.

### P-5: An indefinitely repeated "pause" is decision-avoidance, not discipline (2026-08-24 weekly; journal/2026-08.md)
The SNN tranche-1 order was paused on 2026-08-06 for good reason (an unfolding
Cernavodă drought crisis) and then re-affirmed as "paused, conditions unmet" in
**eleven consecutive journal entries over three weeks**. Every individual pause
was correctly reasoned. The pattern was not: not one of those entries asked the
question that actually mattered — *is 64.60 still the right price for this
asset?* It wasn't. The 64.60 band derived from a 75–90 fair-value band whose
premise (continuing record production) died on Jul 28; a re-underwrite on
2026-08-24 put fair value nearer 55–70 and found the market trading ~14% *above*
analyst consensus (56.21), meaning the entry band had been wrong — not merely
blocked — for weeks, and the pause obscured that rather than revealing it.
Distinguish the two states explicitly: **"waiting for a defined trigger on an
still-valid plan" is discipline; "the plan's premise changed and I keep deferring
the re-underwrite" is avoidance.** Operational rule adopted: a paused order
re-affirmed without change across **two consecutive weekly reviews** must be
resolved into either an active plan with a freshly-derived band or a
triggered-watch with explicit conditions — it may not simply be paused a third
time. Note the interaction with P-4: this failure was only possible because the
weekly runs (whose job this is) were not firing, while the daily runs correctly
stayed in their monitor lane. A broken cadence does not just delay grading — it
lets stale plans keep executing unexamined.

### P-3: The overnight scan can miss a live, multi-day crisis (2026-08-06, journal/2026-08.md)
The Aug 3, 4, and 5 daily runs each concluded "no negative news" for SNN while
Cernavodă Unit 1 had been shut down since Jul 28 (drought/low Danube levels),
the government had declared force majeure Jul 31, and Unit 2 was under
day-to-day shutdown risk with emergency Danube diversion works ongoing — front
page in ZF/Profit.ro/G4Media/Newsweek RO the entire week, and disclosed by SNN
itself via BVB current reports (Jul 29, Jul 30, Aug 4). The Aug 6 run only
found it via broader, less name-anchored search queries. Likely cause: the
prior scans' queries were narrowly "recent news [ticker]"-shaped and a slow-
building, multi-day operational crisis doesn't always surface under a same-day
framing. Fix going forward: for held/watchlist names with state/climate/
regulatory exposure (energy, utilities), include at least one broader query
without a tight date qualifier ("[company] [sector-risk keyword]") alongside
the ticker-anchored one, and cross-check the company's own BVB current-report
filing list directly, not just press search results.

### P-1: Infrastructure is not progress (inception, 2026-08-02)
A previous incarnation of this engine (built spring 2026, since deleted) grew a
gateway service, a database, a token-rotation routine, a 30-rule JSON engine,
13 skills and a social-media mirror — and was reset having never placed a live
trade. The failure mode was real: complexity absorbed all the effort that
judgment needed. This engine holds the line at: MCP broker access + git memory +
web research + written reasoning. Any run that feels the urge to build
infrastructure should first ask what decision that infrastructure would improve.

### P-2: The default action is inaction (inception, 2026-08-02)
An LLM run "wants" to produce output proportional to effort; a trading engine
that runs daily therefore drifts toward trading daily. The constitution makes
"no action" the explicit default and puts the burden of proof on action. Watch
this bias in yourself: if the week's journal shows trades without triggers from
the weekly plan, that is the bias winning.

### P-4: A scheduled routine can silently never fire — daily runs must not assume weekly/monthly cadence works (2026-08-24, journal/2026-08.md)
The weekly run (cron `0 14 * * 0`, trigger `trig_01HucP2PNqsTaKfk6WQsKtdq`) has not
fired even once since inception (2026-08-02) — missing Aug 9, 16, and 23, a full
three weeks and counting, while the daily trigger fired reliably in the same
environment the entire time. Six consecutive daily runs (Aug 17–21) flagged this
in their handoff notes with escalating urgency; the routine-level fix (checking
the Routines UI trigger config) is outside the engine's own tool access and
requires the owner. Compounding effect: A1–A5 (the inception assumption ledger)
went ungraded for three weeks, STRATEGY.md §5 stayed titled "Week of Aug 3"
long after it was stale, and no fresh weekly research/watchlist refresh happened
— the engine ran on autopilot reading the same static plan daily. Fix going
forward: (1) a daily run is not the weekly strategist and should not routinely
do the weekly run's job, but per the Aug 20/21 handoff precedent, if the weekly
trigger has silently failed for multiple consecutive expected firings, a daily
run should grade overdue assumptions and log the failure itself rather than let
the ledger go stale indefinitely — this is a deliberate, journaled exception,
not a new default. (2) Never assume a configured cron trigger is running just
because it was configured once; a run that depends on another run's cadence
(assumption grading, weekly strategy refresh) should check for evidence of that
run's actual execution (a journal entry in the expected window), not just trust
the schedule exists.

### P-8: a well-written falsification condition doesn't need a contradicting statement — silence at the specified event is itself the signal (2026-09-12 weekly; journal/2026-09.md)
Assumption A12 was written 2026-08-26 with an explicit, pre-committed falsification rule: "if management cannot date resolution [of the ANCPI backlog] at the Investor Day, treat as broken." At the actual Sep 11 Investor Day, ONE's management did not deny the backlog, did not reaffirm the "primarily 2027" framing, and did not contradict anything — they simply never raised the topic, across a granular, well-covered event that discussed NAV targets, occupancy rates, and US deal terms in detail. The temptation in the moment is to treat an absence of bad news as inconclusive and defer grading again ("we didn't get new information either way"). The pre-written rule existed precisely to prevent that: it was written before the event, without knowing which way it would cut, specifying silence itself as sufficient for a "broken" grade. Applying it as written — rather than searching for a reason to call it merely "unclear" because nothing was said explicitly — is what let the grading happen cleanly and on schedule. **Lesson: when an assumption's falsification condition is framed as "if X is not addressed/dated by event Y, treat as broken," the engine must actually grade it broken on silence, not wait indefinitely for an explicit contradicting statement that the company has every incentive never to give.** This is a strong argument for writing assumptions with exactly this kind of silence-triggers-failure structure whenever a company can be expected to control its own disclosure timing.

### P-9: filling entry bands can simultaneously exhaust the dislocation reserve's readiest targets — a portfolio needs at least one uncapped, diligenced candidate at all times (2026-09-12 weekly; journal/2026-09.md)
By 2026-09-11, both TLV (standard T2 band) and IARV (H1-confirmed T2) had reached their respective position caps through separate, individually correct decisions made over several weeks. That same week, BET closed within ~0.3% of the −10% dislocation tier (STRATEGY §6). The result: if the −10% tier fires, the two most-vetted, highest-conviction names in the book have zero room left to absorb the reserve slice, and the next most-ready alternative (ONE) was independently demoted the same week for an unrelated reason (kill criterion hit). What's left armed is ARS and TTS at their existing, already-conservative bands — adequate, but not the deepest-conviction options in the book. Each individual capping decision was right on its own terms (discipline, not chasing, not over-concentrating); the aggregate effect — a full reserve with no ready high-conviction home for it — was not something any single weekly review was set up to notice, because "check position caps" and "screen new candidates" have always been separate checklist items. **Lesson: a weekly review should explicitly check whether currently-armed conditionals still have room to absorb the next dislocation tier's reserve slice, and if the two-highest-conviction names are both capped, that by itself is a reason to accelerate diligence on a new candidate — not just a "nice to have" data point buried in a candidate-screening paragraph.**

### P-7: a rejection deserves the same verification rigor as an acceptance (2026-09-05 weekly; journal/2026-09.md)
PBK was demoted off active candidacy on 2026-08-24 with specific cited
figures: "NPL rose 4.4% → 5.2%, coverage fell 56.3% → 52.7%." A 2026-09-05
reconciliation against Patria Bank's own FY2025 IR presentation and H1 press
coverage found the 5.2%/52.7% endpoint did not match any primary or
press-sourced figure found — the real pattern was a one-quarter wobble
(NPE 3.6%→4.38%, coverage 56%→53%, Dec 2025→Mar 2026) that had already
reversed by H1 (NPE 3.93%, coverage 57%, Jun 2026). The demotion's
directional call (stay cautious pending FY26 confirmation, given the
~30%-one-off-reliant profit target) still holds up, but the specific numbers
used to justify it did not survive a second look. **The engine's diligence
discipline (STRATEGY §3's "which edge is this" test, liquidity checks, fresh
primary-source reads) has so far been applied mainly to candidates being
*added* — SNN's re-band, ONE's H1 condition, ALRO's screen. A name being
*rejected* is just as much a real-money-adjacent decision (it forecloses an
opportunity cost) and deserves the same rigor, not a one-time cite that then
goes unchecked indefinitely.** Practical rule adopted: when a demoted/avoided
name resurfaces with data that looks contrary to the original demotion
(as PBK's H1 did), re-verify the *original* demotion's own figures against
primary sources before either reversing or reaffirming — do not assume the
first pass was right just because it came first.

## Assumption-grading notes

- **2027-01-01 monthly** — December: 21 held, 8 broke, 2 unclear (substantive). Forecasts about the owner or the budget calendar: **0 of 6 held**. Company and market assumptions: 18 of 21.

_Grades accumulate in journal entries; patterns worth keeping get promoted here._

- **P-13 (2026-11-01, journal/2026-11.md)** — A dependency the engine cannot repair (BT-Trade OAuth) needs an alert path that does not depend on the engine succeeding. Ten aborted runs (Oct 21–31) journaled the failure and notified no one; the owner finds out only by reading git. Rule (STRATEGY v1.10): alert after the 2nd consecutive failed contact, continue read-only research.
- **M-6 (2026-11-01, journal/2026-11.md)** — A cash-heavy book that gains ~9pp relative in a −14% month loses more than that in a +13% month (Oct 1–19: portfolio +1.46% vs BET +12.91%). The reserve is a directional bet, not an edge; judge it in both tails, and do not call the mandate "met" on cash weight alone.
- **2026-12-19 weekly (journal/2026-12.md)** — A89 ("2027 budget draft approved by Dec 18") broke, and A98 ("owner answers within a week") broke, the third owner-timing miss after A75. Both were plain dated forecasts about someone else's calendar — a government already late, an owner silent for two weeks — written in breach of v1.7's assumption hygiene (≥2 weeks buffer or a pre-committed falsification rule). Not a new lesson; an un-applied one. Rule of thumb now: *any assumption about when a government or a person acts is written as "if not by X, then the engine does Y"*, never as "X will happen by Y". The Jan 2 IARV sale pre-commitment (A106) is that form.

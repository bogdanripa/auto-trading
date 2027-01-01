# Owner notes — the engine's inbox

Owner: write here (GitHub web UI → edit this file → commit to `main`). Every
engine run reads this file after `git pull` and journals any new note. The
engine cannot read Telegram replies (the bot has a webhook registered, so
`getUpdates` is blocked — journal/2026-12.md 2026-12-05 §2, LESSONS P-20), and
WhatsApp/push are send-only. This file is the only return channel it can see.

Format: a dated line or section, newest at the bottom. The engine never edits
your notes; it only appends an "ack" line under each one it has read.

## Open questions from the engine

1. **Three unexplained cash debits on the BVB RON sub-account** — 639.39
   (Aug 21–24), 665.85 (Oct 20–30), 668.43 (Nov 18–24) = **1,973.67 RON**, no
   orders behind them. Are they (a) your withdrawals/transfers, (b) a BT
   charge (which one?), or (c) something else? Detail: journal/2026-11.md
   2026-11-28 §2. Until answered: a fourth such debit stops all new buys.
2. **Fourth debit, 2026-12-10/11: −26,500.00 RON** (cash 26,562.45 → 62.45),
   no order behind it, holdings unchanged. Was this your withdrawal/transfer?
   If yes: is the engine's capital now just the three positions + 62.45 RON,
   and should performance be measured withdrawal-adjusted? Buys are STOPPED
   until you answer. Detail: journal/2026-12.md 2026-12-11.

3. **(2026-12-12) Your BVB RON cash is now overdrawn on availability: −611.90 RON.**
   A new 674.35 RON block (no order) landed on the 62.45 RON left after #2.
   BT's fee annex §10: a fee shortfall at month-end is a debt to cover **by
   the end of the following month (Jan 31)**, by topping up or by selling
   holdings on your order — else **account access is restricted** (which
   would blind the engine). Please either top up ~700 RON, or tell the engine
   what to do. If nothing arrives by the **Jan 2 monthly**, the engine will
   plan a minimal sale (~700 RON) in the first January trading week.
   Also: if the engine's capital is now just the three positions (~17.2k),
   every position breaches the 20%/25% caps (TLV ~47%). The engine will not
   trim until you confirm the capital base (STRATEGY v1.16 §2.7).
   **Likely answer to #1 (engine's reading, unconfirmed):** BT's annex charges
   foreign-market custody monthly (0.02%/yr + VAT on month-end value, withheld
   from cash). 674.35 ≈ 0.02% × ~33m RON / 12 × 1.21 — about your family
   aggregate. If that's right, these are aggregate fees debited from this
   sub-account. Your BT custody invoice would confirm it; a different cash
   account for them would stop the drain on the engine's cash.

4. **(2026-12-19) Short version — two yes/no lines are enough:**
   - (a) "The −26,500 was my withdrawal: YES/NO." (b) "The ~670 RON monthly charges are my family-account fees: YES/NO."
   - Plus either a **top-up of ~1,300 RON** (covers the 611.90 RON debt due by Jan 31 + January's ~680 RON charge) or nothing.
   - **If nothing arrives by the Jan 2 monthly**, the engine will sell **~70 IARV shares (~2,000 RON)** in Jan 4–8 to cover the debt and January's charge. It picks IARV because it's the only holding it wouldn't buy today. TLV and AROBS stay.
   - Why it matters: at ~670 RON/month the charges eat ~4% of the engine's remaining ~17k book every month. One fix on your side (a top-up, or moving the fee debit to another cash account) stops that.

5. **(2026-12-25) The 611.90 RON shortfall has cleared** (cash 0.04, nothing
   blocked), with no order behind it. The engine cannot see the source. One line
   is enough: "The 612 RON was mine: YES/NO." This updates #3 and #4: the IARV
   sale planned for Jan 4–8 was mainly to cover that debt, so the Jan 2 monthly
   will decide it again. January's ~680 RON charge is still expected, and there
   is no cash for it. 4(a) and 4(b) are still open.
   **Update 2026-12-26:** nothing new to answer. The cash is still 0.04. The weekly
   run recommends **not** selling IARV on Jan 4–8 after all, unless a new charge
   is blocked; the Jan 2 run makes the final call.

6. **(2027-01-01, monthly) One line settles most of this:** "The 26,500 was my
   withdrawal, and the engine now manages the three stocks: YES/NO." If more cash
   is coming back, say how much.
   - **The January IARV sale is cancelled.** It returns only if a new charge is
     blocked and there is no cash for it.
   - With no answer by **Jan 23**, the engine drops its buy plans and only holds.
     With no answer by **Feb 1**, it treats what is in the account as its capital
     and decides whether to trim: TLV is 47% of the book, against a 20% limit.
   - Late veto: on Nov 14 ENGINE.md §2.12 was changed so that the engine alerts
     you after two failed broker contacts. You were told to object on Telegram,
     which the engine cannot read. If you object, write it here.

## Owner notes

_(none yet)_

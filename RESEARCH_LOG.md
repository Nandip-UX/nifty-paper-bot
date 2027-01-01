# Research log: NIFTY paper-trading experiment (intraday, real option prices)

## 2026-10-23

- Session status: ran, paper mode, no entries (0/3 setups taken).
- Trades: no trades. All 3 candidate short-PE setups were rejected by the risk agent before entry:
  - 10:12 SHORT 22550PE: risked ~Rs 2,064 vs Rs 1,500 budget, cost Rs 10,940 vs Rs 75,000 cash limit
  - 11:00 SHORT 22500PE: risked ~Rs 2,117 vs Rs 1,500 budget, cost Rs 12,593 vs Rs 75,000 cash limit
  - 12:45 SHORT 22450PE: risked ~Rs 1,519 vs Rs 1,500 budget, cost Rs 11,138 vs Rs 75,000 cash limit
  - Net P&L Rs 0 (+0.00%).
- journal.csv: does not exist yet (no trades ever filled), so review.py has nothing to show.
- Real-price straddle (lab.py cloud): no options CSV collected for this date (option-price
  collection only started 26 Oct per README), so no straddle result for this day.
- Observation: all three rejections failed the same per-leg risk budget (~Rs 1,500), suggesting
  the risk agent is consistently sizing out single-lot NIFTY short-PE trades near current spot —
  not yet enough days to say if this is a pattern or a one-off vol/strike effect. Sample size: 1 day.

## 2026-10-26

- Session status: ran, paper mode, no entries (0/3 setups taken), no rejection detail logged in
  the day report (report shows only the summary line).
- Trades: no trades, net P&L Rs 0 (+0.00%).
- journal.csv: still does not exist (no trade has ever filled across the 2 sessions so far).
- Real-price straddle (lab.py cloud), ATM straddle 09:20 entry with 30% per-leg stop, real
  5-minute option prices:
  - expiry 2026-10-27 (1 day to expiry), strike 22500: +Rs 4,585/lot (CE leg stopped 09:50, PE held to close)
  - expiry 2026-11-03 (8 days to expiry), strike 22500: +Rs 3,212/lot (CE leg stopped 09:55, PE held to close)
  - Running totals: days-to-expiry 1 → 1 day, net +Rs 4,585/lot, green 1/1; days-to-expiry 8 → 1 day, net +Rs 3,212/lot, green 1/1.
- Observation: first real-price straddle day is a clean win on both expiries — the CE leg got
  stopped early and the PE leg carried the gain, consistent with a down/flat NIFTY move intraday.
  One day each for the 1-day and 8-day buckets is nowhere near meaningful; could easily reverse.
  Sample size: 1 day per bucket — not yet meaningful.

## 2026-10-27

- Session status: ran, paper mode, 2/3 setups taken (first fills since the journal started).
- Trades (review.py --all): net Rs -1,854 on 2 trades, 1 day, win rate 0%, avg -0.75R.
  - 12:00 NIFTY03NOV22750CE LONG: Rs -1,245 (-1.04R), FALSE BREAKOUT — price never moved our
    way (best +0.1R), breakout failed immediately.
  - 13:30 NIFTY03NOV22750PE SHORT: Rs -609 (-0.47R), SCRATCH — reached T1 then stopped back at
    entry; costs/decay turned it red.
  - Rejected: 10:07 LONG (chasing, +12.3pts from signal), 10:55 LONG 22750CE (risk ~Rs 1,609 vs
    Rs 1,500 budget), 13:15 SHORT (against mixed-day chart read).
  - Pattern tables (outcome/side/time/trend/stretch/RSI/VIX/DTE) all 1 trade per bucket — far too
    few (review.py: need 30+ trades before touching any rule).
- Real-price straddle (lab.py cloud), ATM 09:20 entry, 30% per-leg stop:
  - expiry 2026-10-27 (0 days to expiry), strike 22650: +Rs 3,126/lot (CE stopped 09:20, PE held)
  - expiry 2026-11-03 (7 days to expiry), strike 22700: +Rs 4,422/lot (both legs held to close)
  - Running totals: DTE 0 → 1 day, net +Rs 3,126/lot, green 1/1; DTE 1 → 1 day, net +Rs
    4,585/lot, green 1/1; DTE 7 → 1 day, net +Rs 4,422/lot, green 1/1; DTE 8 → 1 day, net
    +Rs 3,212/lot, green 1/1.
- Observations: (1) the bot's first two live fills both lost, one a clean false breakout and one
  a scratch eaten by costs — exactly the kind of outcome the 4.8-year backtest predicts for this
  entry rule, no new information yet. (2) The straddle-selling side now has a 0-days-to-expiry
  data point (+Rs 3,126/lot) in addition to 1, 7, and 8 days — every bucket is still green, but
  each bucket has only 1 day of data. Sample size: 2 trades / 1 day for the bot, 1 day per DTE
  bucket for the straddle — not yet meaningful.

## 2026-10-28

- Session status: ran, paper mode, 0/3 setups taken. Day report: net P&L Rs 0 (+0.00%).
  Log shows a risk-gate rejection ("outside entry window") at 09:38, then "market closed for
  today" logged twice (10:02, 10:39). This "market closed" message looks like a false reading
  by the bot's own market-hours check, not a real holiday: cloud/options/2026-10-28.csv has full
  5-minute bars from 09:15 to 15:35 for both tracked expiries (2026-11-03, 2026-11-09), i.e. the
  market was open and trading normally all day. Flagging as an anomaly in the bot's own
  logs/market-hours logic (not fixed here — out of scope for this analysis-only review).
- Trades: no trades; journal.csv unchanged (still the 2 trades from 2026-10-27). review.py --all
  output is identical to the 2026-10-27 entry above (net Rs -1,854, 2 trades, 1 day) — nothing
  new to report there.
- Real-price straddle (lab.py cloud), ATM 09:20 entry, 30% per-leg stop:
  - expiry 2026-11-03 (6 days to expiry), strike 22550: +Rs 1,436/lot (CE stopped 12:45, PE held)
  - expiry 2026-11-09 (12 days to expiry), strike 22600: +Rs 170/lot (CE stopped 12:55, PE held)
  - Running totals (all days collected so far): DTE 0 — 1 day, net +Rs 3,126/lot, green 1/1;
    DTE 1 — 1 day, net +Rs 4,585/lot, green 1/1; DTE 6 — 1 day, net +Rs 1,436/lot, green 1/1;
    DTE 7 — 1 day, net +Rs 4,422/lot, green 1/1; DTE 8 — 1 day, net +Rs 3,212/lot, green 1/1;
    DTE 12 — 1 day, net +Rs 170/lot, green 1/1.
- Observations: (1) every straddle day collected so far (6 days now, across 6 different DTE
  buckets) has been green, but each bucket still has only a single day — one bad move
  on any of these buckets would flip it red, so this is not yet evidence of an edge either way.
  (2) The newest, closer-to-expiry day (6 DTE, +Rs 1,436/lot) is the smallest win so far, which
  is also consistent with plain noise given n=1 per bucket. Sample size: 1 day per DTE bucket —
  not yet meaningful.

## 2026-10-29

- Session status: ran normally, paper mode, 2/3 setups taken.
- Trades: net Rs 1,684 on 2 trades — 11:50 NIFTY03NOV22800CE LONG stop loss Rs -1,316 (-1.1R,
  FALSE BREAKOUT, price never moved our way); 13:25 NIFTY03NOV22800CE LONG target 2 Rs +3,000
  (+2.6R, TREND RUN to T2). 3 further LONGs rejected (risk ~Rs 1,561-1,620 vs Rs 1,500 budget).
- review.py --all (now 4 trades/2 days): net Rs -169, win rate 25%, worst day Rs -1,854, best
  day Rs 1,684. Too few trades for the pattern table.
- Real-price straddle: DTE 5 (expiry 11-03) strike 22700: +Rs 4,097/lot (CE stopped 10:05, PE
  held) → bucket now 1 day, net +4,097, green 1/1. DTE 11 (expiry 11-09) strike 22750: +Rs
  3,841/lot (CE stopped 10:25, PE held) → bucket now 1 day, net +3,841, green 1/1.
- Observation: every straddle day is still green (8 days across 8 DTE buckets), while the bot's
  own live trades are flat-to-slightly negative — same story as the 4.8-year backtest. Sample
  size: 1 day per DTE bucket, 2 trading days for the bot — not yet meaningful.

## 2026-10-30

- Session status: the bot never entered its trading loop today — all 4 scheduled checks logged
  "market closed for today" (the same false reading flagged as a one-off anomaly on 2026-10-28,
  which turns out to recur every weekday from here through 2026-11-20 — see later entries). No
  report.md was written, no journal entries, no rejections logged.
- Trades: none (bot loop never ran).
- Real-price straddle (collected independently of bot.py, unaffected by the bug): DTE 4 (expiry
  11-03) strike 22950: +Rs 1,343/lot (CE stopped 09:50, PE held) → bucket 1 day, net +1,343,
  green 1/1. DTE 10 (expiry 11-09) strike 22950: -Rs 1,216/lot (CE stopped 11:50, PE held) →
  bucket 1 day, net -1,216, green 0/1 — first red straddle day in the dataset.
- Observation: option-price collection keeps working even on days the bot's own market-hours
  check misfires, so the straddle research is unaffected. First loss appears at 10 days to
  expiry. Sample size: 1 day per DTE bucket — not yet meaningful.

## 2026-11-02

- Session status: same "market closed for today" bug as 2026-10-30 (4/4 checks). No trades.
- Real-price straddle: DTE 1 (expiry 11-03) strike 23250: -Rs 4,122/lot (CE stopped 09:45, PE
  stopped 13:05 — both legs stopped) → bucket 2 days, net +463, green 1/2. DTE 7 (expiry 11-09)
  strike 23300: +Rs 819/lot (both legs held) → bucket 2 days, net +5,240, green 2/2.
- Observation: the 1-day-to-expiry bucket takes its first loss, both legs stopped the same day —
  consistent with a large intraday swing close to expiry. Sample size: 2 days per bucket.

## 2026-11-03

- Session status: same bug continues (4/4 "market closed"). No trades.
- Real-price straddle: DTE 0, expiry day, strike 23550: +Rs 2,602/lot (CE stopped 09:25, PE
  held) → bucket 2 days, net +5,729, green 2/2. DTE 6 (expiry 11-09) strike 23550: +Rs 66/lot
  (CE stopped 10:30, PE held) → bucket 2 days, net +1,502, green 2/2.
- Observation: the expiry-day (DTE 0) bucket is now 2/2 and has the largest total Rs of any
  bucket so far — still only 2 days of data.

## 2026-11-04

- Session status: same bug continues (12th straight weekday without a bot session). No trades.
- Real-price straddle: DTE 5 (expiry 11-09) strike 23850: -Rs 4,694/lot (CE held, PE stopped
  12:10) → bucket 2 days, net -597/lot, green 1/2 — second red day. DTE 13, new far-expiry
  bucket (expiry 11-17), strike 23850: +Rs 2,376/lot (both legs held) → bucket 1 day, net
  +2,376, green 1/1.
- Observation: the DTE 5 bucket flips net negative; the small handful of losses so far are
  spread across both near- and mid-expiry buckets, not concentrated at expiry.

## 2026-11-05

- Session status: same bug continues. No trades.
- Real-price straddle: DTE 4 (expiry 11-09) strike 24350: +Rs 2,346/lot (CE stopped 09:50, PE
  held) → bucket 2 days, net +3,688, green 2/2. DTE 12 (expiry 11-17) strike 24350: +Rs 51/lot
  (CE stopped 13:00, PE held) → bucket 2 days, net +221, green 2/2.
- Observation: no new information — still far too few days per bucket to read anything into it.

## 2026-11-06

- Session status: same bug continues. No trades.
- Real-price straddle: DTE 3, new bucket (expiry 11-09), strike 24450: +Rs 5,171/lot (CE
  stopped 09:45, PE held) → bucket 1 day, net +5,171, green 1/1. DTE 11 (expiry 11-17) strike
  24500: +Rs 5,404/lot (CE stopped 09:45, PE held) → bucket 2 days, net +9,245, green 2/2.
- Observation: the CE leg keeps getting stopped early on most days collected so far while the
  PE leg rides — consistent with NIFTY trending up through this stretch rather than a
  directionless straddle edge.

## 2026-11-09

- Session status: same bug continues. No trades. (2026-11-10, the next trading day, is a known
  NSE holiday — Diwali-Balipratipada — so correctly has no session; not counted as missing.)
- Real-price straddle: DTE 0, expiry day, strike 24900: +Rs 3,810/lot (CE stopped 09:25, PE
  held) → bucket 3 days, net +9,539, green 3/3. DTE 8 (expiry 11-17) strike 24900: +Rs 3,056/lot
  (both legs held) → bucket 2 days, net +6,268, green 2/2.
- Observation: the expiry-day bucket is now the largest at 3/3 green — still nowhere near
  enough to call it an edge.

## 2026-11-11

- Session status: same "market closed for today" bug continues. No trades.
- Real-price straddle: DTE 6 (expiry 11-17) strike 25400: +Rs 1,865/lot (CE held, PE stopped
  13:10) → bucket 3 days, net +3,367, green 3/3. DTE 12, new far-expiry bucket (expiry 11-23),
  strike 25450: -Rs 398/lot (CE held, PE stopped 13:30) → bucket 3 days, net -177, green 2/3 —
  third red day, and the first where the PE leg (not CE) got stopped.
- Observation: first two-sided evidence (a PE-side stop) rather than every loss coming from the
  same direction — small positive sign the sample isn't just one-way luck, but still n=2-3.

## 2026-11-12

- Session status: same bug continues. No trades.
- Real-price straddle: DTE 5 (expiry 11-17) strike 25300: +Rs 3,913/lot (both legs held) →
  bucket 3 days, net +3,315, green 2/3. DTE 11 (expiry 11-23) strike 25300: +Rs 1,879/lot (both
  legs held) → bucket 3 days, net +11,124, green 3/3.
- Observation: nothing new; buckets still sit at 2-3 days each.

## 2026-11-13

- Session status: same bug continues. No trades.
- Real-price straddle: DTE 4 (expiry 11-17) strike 25100: -Rs 402/lot (CE stopped 09:45, PE
  held) → bucket 3 days, net +3,286, green 2/3. DTE 10 (expiry 11-23) strike 25150: +Rs 3,636/lot
  (both legs held) → bucket 2 days, net +2,420, green 1/2.
- Observation: no new information.

## 2026-11-16

- Session status: same bug continues. No trades.
- Real-price straddle: DTE 1 (expiry 11-17) strike 25250: -Rs 1,421/lot (CE stopped 09:45, PE
  held) → bucket 3 days, net -958, green 1/3 — the 1-day-to-expiry bucket is now net negative.
  DTE 7 (expiry 11-23) strike 25250: +Rs 1,706/lot (both legs held) → bucket 3 days, net +6,946,
  green 3/3.
- Observation: DTE 1 is the only bucket net red after 3 samples — worth watching since
  near-expiry behaviour is the open research question, but n=3 proves nothing yet.

## 2026-11-17

- Session status: same bug continues — the 15th weekday since 2026-10-30 affected (excluding
  the 2026-11-10 holiday). No trades.
- Real-price straddle: DTE 0, expiry day, strike 25350: -Rs 2,594/lot (CE stopped 10:15, PE
  stopped 09:30 — both legs stopped same day) → bucket 4 days, net +6,945, green 3/4, first
  expiry-day loss. DTE 6 (expiry 11-23) strike 25350: -Rs 2,074/lot (CE stopped 11:15, PE held)
  → bucket 4 days, net +1,293, green 3/4.
- Observation: both buckets lost on the same calendar day — a reminder that same-day straddle
  outcomes across different expiries are correlated, not independent draws.

## 2026-11-18

- Session status: same bug continues. No trades.
- Real-price straddle: DTE 5 (expiry 11-23) strike 25350: +Rs 696/lot (CE held, PE stopped
  09:40) → bucket 4 days, net +4,011, green 3/4. DTE 13, new far-expiry bucket (expiry 12-01),
  strike 25400: -Rs 1,854/lot (CE held, PE stopped 12:35) → bucket 2 days, net +522, green 1/2.
- Observation: no new information.

## 2026-11-19

- Session status: same bug continues. No trades.
- Real-price straddle: DTE 4 (expiry 11-23) strike 25200: -Rs 5,853/lot (CE stopped 09:50, PE
  stopped 09:25 — both legs stopped within 25 minutes of the open) → bucket 4 days, net -2,566,
  green 2/4, now net negative. DTE 12 (expiry 12-01) strike 25200: +Rs 4,174/lot (CE stopped
  10:50, PE held) → bucket 4 days, net +3,997, green 3/4.
- Observation: the worst single day in the whole dataset so far — a sharp two-way move stopped
  both legs almost immediately, exactly the scenario a short-straddle-at-the-open strategy is
  supposed to fear. Flagged for the final report.

## 2026-11-20

- Session status: same bug continues (last affected day before today's normal session — see
  2026-11-23 below). No trades.
- Real-price straddle: DTE 3 (expiry 11-23) strike 25450: +Rs 5,132/lot (CE stopped 10:45, PE
  held) → bucket 2 days, net +10,303, green 2/2. DTE 11 (expiry 12-01) strike 25450: +Rs
  3,286/lot (CE stopped 11:55, PE held) → bucket 4 days, net +14,410, green 4/4, the largest
  bucket total so far.
- Observation: no new information; bucket sizes still only 2-5 days.

## 2026-11-23

- Session status: ran normally again today — the first normal bot session since 2026-10-29. The
  "market closed for today" false-closed bug affected every weekday from 2026-10-30 through
  2026-11-20 (15 sessions, holiday on 2026-11-10 excluded); it is flagged here as an anomaly in
  the bot's own logs/market-hours logic, not fixed (out of scope for this analysis-only review).
  Paper mode, 1/3 setups taken.
- Trades: net Rs 485 on 1 trade — 13:15 NIFTY24NOV25500PE SHORT, Rs +485 (+0.3R, WORKED: hit
  T1, rest exited on trend fade, best +1.7R). 4 further SHORTs rejected (risk ~Rs 1,693-2,227 vs
  Rs 1,500 budget).
- review.py --all (now 5 trades/3 days): net Rs 316, win rate 40%, avg +0.07R, green days 2/3,
  worst day Rs -1,854, best day Rs 1,684. Still far short of the 30+ trades review.py says are
  needed before touching any rule.
- Real-price straddle: DTE 0, expiry day, strike 25850: +Rs 4,375/lot (CE held, PE stopped
  09:20) → bucket 5 days, net +11,320, green 4/5. DTE 8 (expiry 12-01) strike 25900: +Rs
  6,037/lot (CE held, PE stopped 09:25) → bucket 3 days, net +12,305, green 3/3.
- Full running totals, all 12 DTE buckets collected since 2026-10-26 (0,1,3,4,5,6,7,8,10,11,12,13
  days), 40 day×expiry samples: net +Rs 64,003/lot, 30/40 green (75%). Worst single day: -Rs
  5,853/lot (2026-11-19, DTE 4). Full write-up in FINAL_REPORT.md, written today since the
  test's nominal end date (20 Nov 2026) has passed.
- Observation: the bot's own breakout-buying trades still show no live edge (5 trades, net
  about flat). The straddle-selling side is broadly positive (11 of 12 DTE buckets net
  positive), but each bucket still has only 2-5 days — not nearly enough to call it an edge
  despite the encouraging aggregate. Sample size: 5 trades/3 days for the bot; 40 day×expiry
  samples, 2-5 per DTE bucket, for the straddle — not yet meaningful at the per-bucket level.

## 2026-11-24

- 2026-11-24: NSE holiday (Guru Nanak Jayanti) — bot correctly logged "no candles today", no options CSV, nothing new to review. FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions.

## 2026-11-25

- 2026-11-25: normal session, 0/3 setups taken (1 SHORT rejected, chart against the day's bullish bias) — journal.csv unchanged at 5 trades/3 days, review.py verdicts unchanged. Two new real-price straddle samples: DTE 6 (expiry 12-01) strike 25750 Rs -1,209/lot (CE stopped 10:35, PE held); DTE 13 (expiry 12-08) strike 25750 Rs -3,665/lot (CE stopped 10:40, PE held) — both red. Running total now 42 day×expiry samples, net +Rs 58,976/lot, 30/42 green (71%); worst day still -Rs 5,853 (2026-11-19, DTE 4). FINAL_REPORT.md already filed on 2026-11-23; these two extra samples don't change its "no reliable edge found" conclusion. Sample size still not meaningful per DTE bucket (2-5 days each).

## 2026-11-26

- 2026-11-26: SESSION MISSING — Thursday, not a known NSE holiday, but zero GitHub Actions runs fired all day (checked at 16:16 IST): none of the 4 scheduled cron triggers nor a push trigger started paper.yml, unlike prior holidays where it still ran and logged "no candles today". No report, options CSV, journal, or log for this date — a pure infrastructure gap (out of scope to fix here); journal/review/lab numbers unchanged from 2026-11-25. FINAL_REPORT.md already filed on 2026-11-23.

## 2026-11-27

- Session status: the "market closed for today" false-closed bug (seen 2026-10-30 to 11-20)
  recurred for this day — 4 log lines, no report, no entries. Note: the bot itself did run on
  2026-11-26 too (options CSV + log for that date exist now that this run pulled the latest
  commits), so the "zero GitHub Actions runs" read in the 2026-11-26 section above was based on
  data not yet pulled at the time; not editing that section, just flagging it here. journal.csv
  unchanged at 5 trades/3 days.
- Real-price straddle: DTE 4 (expiry 12-01) strike 25850: +Rs 3,438/lot (CE held, PE stopped
  10:35). DTE 11 (expiry 12-08) strike 25850: +Rs 2,585/lot (CE held, PE stopped 11:20). Running
  total now 46 day×expiry samples, net +Rs 56,751/lot, 32/46 green (70%); worst day -Rs 8,191
  (2026-11-26, newly visible this run).
- Observation: sample size still not meaningful per DTE bucket (2-5 days each); aggregate
  direction unchanged from prior entries.

## 2026-11-30

- Session status: normal session, 1/3 setups taken. Trade: 10:30 NIFTY01DEC25800CE LONG, entry
  119.44, exit 176.25 (target 2), Rs +3,622 (+2.6R, TREND RUN — broke out and ran to T2, worst
  point -0.5R).
- review.py --all (now 6 trades/4 days): net Rs 3,938, win rate 50%, avg +0.49R, green days 3/4,
  max drawdown Rs 1,854, best day Rs 3,622, worst day Rs -1,854. Still far short of the 30+
  trades review.py says are needed before touching any rule.
- Real-price straddle: DTE 1 (expiry 12-01) strike 25800: +Rs 2,721/lot (CE stopped 12:10, PE
  held). DTE 8 (expiry 12-08) strike 25800: +Rs 479/lot (CE stopped 13:15, PE held). Running
  total now 48 day×expiry samples, net +Rs 59,951/lot, 34/48 green (71%); worst day still -Rs
  8,191 (2026-11-26).
- Observation: both new straddle samples positive; the bot's own trades remain too few (6
  trades/4 days) to say anything about edge. Sample size: not yet meaningful at the per-bucket
  level (2-5 days per DTE bucket). FINAL_REPORT.md already filed on 2026-11-23; no change to its
  conclusions.

## 2026-12-01

- Normal session, 2/3 setups taken, both losers: 11:30 NIFTY08DEC25900PE SHORT -Rs 1,568 (false
  breakout, chased 1.9 ATR past EMA21); 13:50 NIFTY08DEC25950PE SHORT -Rs 1,419 (reversed before
  T1). Day net -Rs 2,987 — new worst single day for the bot. journal.csv now 8 trades/5 days:
  net Rs 951, win rate 38%, avg +0.11R, green days 3/5, max drawdown Rs 2,987, best day Rs
  3,622, worst day Rs -2,987 (today). Still far short of the 30+ trades needed before touching
  any rule. Real-price straddle: DTE 0 (today's own expiry) strike 26000: -Rs 3,141/lot (CE
  stopped 09:25, PE stopped 10:20 — both legs lost); DTE 7 (expiry 12-08) strike 26000: +Rs
  1,252/lot (CE held, PE held). Running total now 50 day×expiry samples, net +Rs 59,260/lot,
  35/50 green (70%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed
  on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE
  bucket (2-5 days each).

## 2026-12-02

- Normal session, 2/3 setups taken, both losers: 11:50 NIFTY08DEC25650PE SHORT -Rs 1,235
  (reversed before T1, entry chased 1.9 ATR past EMA21); 14:10 same contract SHORT -Rs 742 (no
  follow-through, weak trend, afternoon entry). Day net -Rs 1,977. journal.csv now 10 trades/6
  days: net Rs -1,026, win rate 30%, avg -0.08R, green days 3/6, max drawdown Rs 4,964, best day
  Rs 3,622, worst day Rs -2,987 (2026-12-01). Still far short of the 30+ trades needed before
  touching any rule. Real-price straddle: DTE 6 (expiry 12-08) strike 25700: -Rs 1,373/lot (CE
  held, PE stopped 10:45); DTE 13 (expiry 12-15) strike 25750: +Rs 418/lot (CE held, PE held).
  Running total now 52 day×expiry samples, net +Rs 58,304/lot, 36/52 green (69%); worst day
  still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to
  its conclusions. Sample size still not yet meaningful per DTE bucket (2-5 days each).

## 2026-12-03

- Normal session, 1/3 setups taken, 1 loser: 12:10 NIFTY08DEC25600PE SHORT -Rs 1,594 (reversed
  before T1, was +1.2R then stopped, entry chased 2.4 ATR past EMA21). journal.csv now 11
  trades/7 days: net Rs -2,619, win rate 27%, avg -0.17R, green days 3/7, max drawdown Rs 6,557,
  best day Rs 3,622, worst day Rs -2,987 (2026-12-01). Still far short of the 30+ trades needed
  before touching any rule. Real-price straddle: DTE 5 (expiry 12-08) strike 25800: +Rs
  1,350/lot (CE held, PE stopped 09:40); DTE 12 (expiry 12-15) strike 25850: -Rs 801/lot (CE
  held, PE stopped 09:50). Running total now 54 day×expiry samples, net +Rs 58,852/lot, 37/54
  green (69%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on
  2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket
  (2-6 days each).

## 2026-12-04

- Normal session, 0/3 setups taken, all rejected: 10:20 LONG NIFTY08DEC25650CE (risk-budget
  reject: 1 lot risks ~Rs 2,922 vs Rs 1,500 budget, cost vs cash limit); 12:50 and 14:25 SHORT
  signals rejected as against the day's chart bias (mixed/bullish day). No trades. journal.csv
  unchanged at 11 trades/7 days: net Rs -2,619, win rate 27%, avg -0.17R, green days 3/7, max
  drawdown Rs 6,557, best day Rs 3,622, worst day Rs -2,987 (2026-12-01). Real-price straddle:
  DTE 4 (expiry 12-08) strike 25650: -Rs 6,907/lot (CE stopped 09:25, PE stopped 10:00 — both
  legs lost); DTE 11 (expiry 12-15) strike 25650: +Rs 546/lot (CE stopped 10:40, PE held).
  Running total now 56 day×expiry samples, net +Rs 52,494/lot, 38/56 green (68%); worst day
  still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to
  its conclusions. Sample size still not yet meaningful per DTE bucket (2-6 days each).

## 2026-12-07

- 2026-12-07: 1/3 setups taken, 1 loser (12:20 NIFTY08DEC25750PE SHORT -Rs 1,376, reversed
  before T1, 1 day to expiry); journal.csv now 12 trades/8 days, net Rs -3,996, win rate 25%,
  worst day Rs -2,987. Straddle: DTE 1 -Rs 3,427/lot, DTE 8 +Rs 2,630/lot; running total 58
  day×expiry samples, net +Rs 51,697/lot, 39/58 green (67%), worst day still -Rs 8,191
  (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions.

## 2026-12-08

- No-setup day, 0/3 entries (bullish trend all session, price stayed inside the breakout
  band, no risk-agent rejections needed); journal.csv unchanged at 12 trades/8 days, net Rs
  -3,996, win rate 25%, worst day Rs -2,987. Real-price straddle: DTE 0 (own expiry) strike
  25900: +Rs 2,113/lot (CE stopped 09:30, PE held); DTE 7 (expiry 12-15) strike 25950: -Rs
  1,597/lot (CE stopped 10:15, PE held). Running total now 60 day×expiry samples, net +Rs
  50,994/lot, 40/60 green (67%); worst day still -Rs 8,191/lot (2026-11-26). Note: lab.py's
  recalculation with 2026-12-07's now-complete option data moved that day's DTE-1 result from
  -Rs 3,427 to -Rs 4,799/lot vs the prior entry — later full-day data revises earlier same-day
  estimates; cumulative totals above are current. FINAL_REPORT.md already filed on 2026-11-23;
  no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-7 days
  each).

## 2026-12-09

- 2026-12-09: 2/3 setups taken, both lost (12:15 NIFTY15DEC25950PE SHORT -Rs 1,100, false breakout; 12:40 NIFTY15DEC25900CE LONG -Rs 1,289, reversed before T1; 2 further LONGs rejected on risk budget), day net -Rs 2,389; journal.csv now 14 trades/9 days, net Rs -6,385, win rate 21%, green days 3/9, worst day still Rs -2,987. Real-price straddle: DTE 6 (expiry 12-15) strike 26000: -Rs 3,248/lot (CE stopped 09:45, PE held); DTE 13 (expiry 12-22) strike 26050: +Rs 635/lot (CE held, PE held). Running total now 62 day×expiry samples, net +Rs 48,677/lot, 41/62 green (66%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-7 days each).

## 2026-12-10

- 2026-12-10: 2/3 setups taken, both winners (12:50 NIFTY15DEC25900PE SHORT +Rs 2,739, trend run to T2; 14:00 NIFTY15DEC25800PE SHORT +Rs 812, EOD square-off small win), day net +Rs 3,551; journal.csv now 16 trades/10 days, net Rs -2,834, win rate 31%, green days 4/10, worst day still Rs -2,987. Real-price straddle: DTE 5 (expiry 12-15) strike 26000: +Rs 2,040/lot (CE held, PE stopped 13:05); DTE 12 (expiry 12-22) strike 26000: +Rs 1,374/lot (CE held, PE stopped 13:50). Running total now 64 day×expiry samples, net +Rs 51,450/lot, 43/64 green (67%); worst day still -Rs 8,191/lot (2026-11-26) — note lab.py's recalculation with newly-complete option data also revised the 2026-12-09 DTE6/DTE13 figures slightly from the prior entry (now -Rs 3,545 and +Rs 290/lot). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-7 days each).

## 2026-12-11

- 2026-12-11: 1/3 setups taken (2 SHORT setups rejected, against the day's mixed-market bias), 1 winner (12:25 NIFTY15DEC25700CE LONG +Rs 4,072, trend run to T2 — new best day, prior best Rs 3,622); journal.csv now 17 trades/11 days, net Rs 1,238 (first positive running total), win rate 35%, green days 5/11, worst day still Rs -2,987. Real-price straddle: DTE 4 (expiry 12-15) strike 25650: -Rs 431/lot (CE stopped 09:30, PE held); DTE 11 (expiry 12-22) strike 25700: +Rs 1,367/lot (CE held, PE held). Running total now 66 day×expiry samples, net +Rs 52,223/lot, 44/66 green (67%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-7 days each).

## 2026-12-14

- 2026-12-14: 2/3 setups taken, both losers (11:35 NIFTY15DEC25950PE SHORT -Rs 1,314, false breakout; 12:00 NIFTY15DEC25900PE SHORT -Rs 326, scratch stopped at breakeven; 1 further SHORT rejected on risk budget), day net -Rs 1,640; journal.csv now 19 trades/12 days, net Rs -402 (back to negative), win rate 32%, green days 5/12, worst day still Rs -2,987. Real-price straddle: DTE 1 (expiry 12-15) strike 25950: +Rs 1,453/lot (CE held, PE stopped 11:55); DTE 8 (expiry 12-22) strike 26000: -Rs 255/lot (CE held, PE stopped 12:10). Running total now 68 day×expiry samples, net +Rs 53,422/lot, 45/68 green (66%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-7 days each).

## 2026-12-15

- 2026-12-15: no-setup day, 0/3 entries (1 LONG setup at 12:20 rejected, chart setup against the market's mixed bias); journal.csv unchanged at 19 trades/12 days, net Rs -402, win rate 32%, green days 5/12, worst day still Rs -2,987. Real-price straddle: DTE 0 (own expiry) strike 26000: -Rs 2,752/lot (CE stopped 09:20, PE stopped 09:25 — both legs stopped early, a double-stop day); DTE 7 (expiry 12-22) strike 26050: -Rs 1,863/lot (CE held, PE stopped 09:40). Running total now 70 day×expiry samples, net +Rs 48,809/lot, 45/70 green (64%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-8 days each).

## 2026-12-16

- 2026-12-16: 2 trades (11:40 NIFTY22DEC25800PE SHORT +Rs 3,285, trend run to T2; 14:00 NIFTY22DEC25750PE SHORT -Rs 227, scratch stopped at entry), day net +Rs 3,058; journal.csv now 21 trades/13 days, net Rs 2,656 (positive, best since 12-11's Rs 1,238), win rate 33%, green days 6/13, worst day still Rs -2,987. Pipeline note: today's cloud/logs/2026-12-16.log and cloud/options/2026-12-16.csv only cover 09:15-10:22 IST (recorder stopped mid-morning) even though the bot ran the full session and journal.csv committed the complete day's trades, so we can't see from the log whether a 3rd setup was offered/rejected after 10:22. Real-price straddle: DTE 6 (expiry 12-22) strike 25850: -Rs 1,783/lot (CE held, PE stopped 09:45); DTE 13 (expiry 12-29) strike 25900: -Rs 3,456/lot (CE held, PE stopped 09:45) — both from the truncated price file, so "CE held" here means "not stopped by 10:22," not confirmed to EOD. Running total now 72 day×expiry samples, net +Rs 43,570/lot, 45/72 green (62%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-8 days each).

## 2026-12-17

- 2026-12-17: 2 trades, both losers (12:10 NIFTY22DEC25600CE LONG -Rs 1,455, false breakout chasing 2.3 ATR past EMA21; 12:55 NIFTY22DEC25600CE LONG -Rs 1,280, same pattern, 1.7 ATR chase), day net -Rs 2,734; journal.csv now 23 trades/14 days, net Rs -78 (back to negative), win rate 30%, green days 6/14, worst day still Rs -2,987. Note: cloud/options/2026-12-16.csv has since been backfilled to a full day (it was truncated at 10:22 when logged yesterday), so 12-16's straddle numbers in lab.py's cumulative output now differ from what was recorded in yesterday's entry — yesterday's entry stands as written; only today's run reflects the backfilled data. Real-price straddle: DTE 5 (expiry 12-22) strike 25550: +Rs 1,635/lot (CE stopped 10:45, PE held); DTE 12 (expiry 12-29) strike 25600: +Rs 2,241/lot (CE held, PE held). Running total now 74 day×expiry samples, net +Rs 54,067/lot, 48/74 green (65%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-8 days each).

## 2026-12-18

- 2026-12-18: 1/3 setups taken, 1 loser (12:30 NIFTY22DEC25700CE LONG -Rs 1,326, false breakout, price never moved our way, no warning sign at entry; 2 further LONGs on the same contract rejected on risk budget/cash limit; 1 LONG chart setup rejected against the mixed-market bias), day net -Rs 1,326; journal.csv now 24 trades/15 days, net Rs -1,404, win rate 29%, green days 6/15, worst day still Rs -2,987. Real-price straddle: DTE 4 (expiry 12-22) strike 25600: +Rs 3,958/lot (CE stopped 10:40, PE held); DTE 11 (expiry 12-29) strike 25650: +Rs 3,375/lot (CE stopped 10:50, PE held). Running total now 76 day×expiry samples, net +Rs 61,399/lot, 50/76 green (66%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-8 days each).

## 2026-12-21

- Session halted before any trade could be placed: cloud/logs/2026-12-21.log shows only "market closed for today" from the first check onward (10:31, 11:13, 11:58, 12:35 IST) — this is bot.py's own `weekday()>=5 or time()>=SQUARE_OFF` guard firing, not an NSE holiday (it was a normal Monday); no Day object is ever built on that path, so no cloud/reports/2026-12-21.md exists. Likely cause per paper.yml's own comments: GitHub Actions started the scheduled job late, and END_BY = start-time+350min (used as SQUARE_OFF) ends up earlier than market close when the start is delayed. cloud/options/2026-12-21.csv was still collected in full (the fetch_data.py step runs unconditionally), so this is a halted bot session, not a missing one. journal.csv unchanged at 24 trades/15 days, net Rs -1,404, win rate 29%, green days 6/15, worst day still Rs -2,987. Real-price straddle: DTE 1 (expiry 12-22) strike 25650: +Rs 443/lot (CE held, PE stopped 10:15); DTE 8 (expiry 12-29) strike 25650: +Rs 1,800/lot (CE held, PE held). Running total now 78 day×expiry samples, net +Rs 63,643/lot, 52/78 green (67%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions.

## 2026-12-22

- Same halt pattern as 2026-12-21: cloud/logs/2026-12-22.log has a single "market closed for today" line at 10:10 IST and nothing after (today is a normal Tuesday, not a holiday); no report was generated. Two consecutive sessions halted this way is worth a human look at the GitHub Actions schedule/END_BY logic if it keeps recurring, since it means zero paper-trading opportunity on days when the market was genuinely open. cloud/options/2026-12-22.csv again collected a full day of real prices independent of the halt. journal.csv unchanged at 24 trades/15 days, net Rs -1,404, win rate 29%, green days 6/15, worst day still Rs -2,987. Real-price straddle: DTE 0 (own expiry) strike 25500: +Rs 2,744/lot (CE held, PE stopped 09:20); DTE 7 (expiry 12-29) strike 25550: -Rs 1,229/lot (CE held, PE stopped 11:40). Running total now 80 day×expiry samples, net +Rs 65,158/lot, 53/80 green (66%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-9 days each).

## 2026-12-23

- 2026-12-23: normal session (bot ran fine, back from the two-day halt), 1/3 setups taken, 1 winner (14:15 NIFTY29DEC25400CE LONG +Rs 135, hit T1 then trend faded, best +1.9R; 1 SHORT rejected on risk budget vs cash limit); journal.csv now 25 trades/16 days, net Rs -1,269, win rate 32%, green days 7/16, worst day still Rs -2,987. Real-price straddle: DTE 6 (expiry 12-29) strike 25500: -Rs 5,948/lot (CE stopped 14:25, PE stopped 10:15 — both legs stopped); DTE 13 (expiry 01-05) strike 25550: -Rs 4,594/lot (CE held, PE stopped 10:25). Running total now 82 day×expiry samples, net +Rs 54,614/lot, 53/82 green (65%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-9 days each).

## 2026-12-24

- 2026-12-24: normal session, 2/3 setups taken, both losers (12:40 NIFTY29DEC25350PE SHORT -Rs 1,183, REVERSED BEFORE T1 — was up +0.4R then reversed to stop, T1 never reached; 13:35 same contract SHORT -Rs 65, NO FOLLOW-THROUGH, closed at EOD square-off; 2 further SHORTs on NIFTY29DEC25450PE rejected on risk budget/cash limit), day net -Rs 1,248; journal.csv now 27 trades/17 days, net Rs -2,517, win rate 30%, green days 7/17, worst day still Rs -2,987. Real-price straddle: DTE 5 (expiry 12-29) strike 25450: +Rs 1,957/lot (CE held, PE stopped 10:00); DTE 12 (expiry 01-05) strike 25500: +Rs 640/lot (CE held, PE stopped 10:20). Running total now 84 day×expiry samples, net +Rs 57,210/lot, 55/84 green (65%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-9 days each).

## 2026-12-25

- 2026-12-25: NSE holiday (Christmas) — bot correctly logged "no candles today", no options CSV, nothing new to review. journal.csv unchanged at 27 trades/17 days, net Rs -2,517, win rate 30%, green days 7/17, worst day still Rs -2,987. Real-price straddle totals unchanged: 84 day×expiry samples, net +Rs 57,210/lot, 55/84 green (65%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions.

## 2026-12-28

- 2026-12-28: normal session, only 1 setup taken (other two checks fell outside the entry window, one position-already-open gate): 13:10 NIFTY29DEC25250CE LONG -Rs 1,212 (-1.0R), FALSE BREAKOUT — never moved in our favor (best +0.1R), weak trend (EMA9-21 gap 0.04 ATR), afternoon entry, 1 day to expiry. Day net -Rs 1,212; journal.csv now 28 trades/18 days, net Rs -3,729, win rate 29%, green days 7/18, worst day still Rs -2,987. Real-price straddle: DTE 1 (expiry 12-29) strike 25250: +Rs 2,529/lot (CE stopped 10:15, PE held); DTE 8 (expiry 01-05) strike 25250: +Rs 1,051/lot (CE stopped 10:40, PE held). Running total now 86 day×expiry samples, net +Rs 60,790/lot, 57/86 green (66%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-9 days each).

## 2026-12-29

- 2026-12-29: normal session, 3/3 setups taken, 2 winners (10:35 NIFTY05JAN25350PE SHORT +Rs 3,028, trend run to T2, worst point -0.6R; 12:20 NIFTY05JAN25300PE SHORT +Rs 694, hit T1 then trend faded) and 1 loser (09:50 NIFTY05JAN25350CE LONG -Rs 1,616, false breakout chasing 2.5 ATR past EMA21), day net +Rs 2,107; journal.csv now 31 trades/19 days, net Rs -1,623, win rate 32%, green days 8/19, worst day still Rs -2,987. Real-price straddle: DTE 0 (own expiry) strike 25350: -Rs 2,339/lot (CE stopped 09:30, PE stopped 09:25 — both legs stopped); DTE 7 (expiry 01-05) strike 25400: +Rs 729/lot (CE held, PE stopped 12:10). Running total now 88 day×expiry samples, net +Rs 59,565/lot, 58/88 green (66%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-10 days each).

## 2026-12-30

- 2026-12-30: normal session, 1/3 setups taken, 1 winner (12:20 NIFTY05JAN25250PE SHORT +Rs 3,742, broke out and ran to T2, worst point -0.0R; 1 SHORT chart setup rejected against bullish bias), day net +Rs 3,742; journal.csv now 32 trades/20 days, net Rs 2,119, win rate 34%, green days 9/20, worst day still Rs -2,987. Real-price straddle: DTE 6 (expiry 01-05) strike 25450: -Rs 5,980/lot (CE stopped 09:30, PE stopped 10:55 — both legs stopped); DTE 13 (expiry 01-12) strike 25500: +Rs 4,294/lot (CE held, PE stopped 11:05). Running total now 90 day×expiry samples, net +Rs 57,821/lot, 59/90 green (66%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-10 days each).

## 2026-12-31

- 2026-12-31: normal session, 1/3 setups taken, 1 winner (14:15 NIFTY05JAN25100CE LONG +Rs 2,266, EOD square-off, best +1.8R); journal.csv now 33 trades/21 days, net Rs 4,385, win rate 36%, green days 10/21, worst day still Rs -2,987. Real-price straddle: DTE 5 (expiry 01-05) strike 25100: +Rs 2,784/lot (CE stopped 09:20, PE held); DTE 12 (expiry 01-12) strike 25150: +Rs 1,387/lot (CE stopped 13:00, PE held). Running total now 92 day×expiry samples, net +Rs 61,741/lot, 61/92 green (66%); worst day still -Rs 8,191/lot (2026-11-26). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions. Sample size still not yet meaningful per DTE bucket (2-10 days each).

## 2027-01-01

- 2027-01-01: normal session, 1/3 setups taken, 1 loser (12:55 NIFTY05JAN25300CE LONG -Rs 1,020, false breakout, entry stretched 1.7 ATR past EMA21); journal.csv now 34 trades/22 days, net Rs 3,365, win rate 35%, green days 10/22. Real-price straddle: DTE 4 (expiry 01-05) strike 25200: +Rs 1,223/lot; DTE 11 (expiry 01-12) strike 25250: -Rs 267/lot. Running total now 94 day×expiry samples, net +Rs 62,740/lot, 62/94 green (66%). FINAL_REPORT.md already filed on 2026-11-23; no change to its conclusions.

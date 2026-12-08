# BTC Ledger — Strategy

## Goal
Maximise **final BTC × (1 − worst drawdown)** over 288 fifteen-minute
candles of ETH, SOL and RAY quoted in BTC. The score punishes drawdown as
hard as it rewards profit, so this bot is built to lose little first and
win second: it trades rarely, only on a confirmed trend, and it never
chases a move that is already fading.

## Signals (per asset, independent)
- **Trend:** fast EMA (12 candles) above slow EMA (96 candles), close
  above the fast EMA, and the EMA gap at least 0.3% of the slow EMA.
  The 0.3% strength gate is what kills whipsaw: without it the bot
  traded 70–100 times on practice data and scored 0.82–0.88; with it,
  3 trades and a score of 1.0595.
- **Entry:** buy 33% of total holdings. 33% lets all three assets be
  bought in the same step (33 + 33 + 33 = 99%); 30% scored 1.0522 and
  40% could only fund two assets in one step.
- **No cross-down exit.** Exiting on every fast/slow cross-down threw
  the bot out on noise and cost 0.01–0.03 of score in the sweep. Exits
  are only through the stops below.
- **Trailing stop:** sell everything if the close falls 6% below the
  position's peak. **Stop-loss:** sell everything if the close falls
  6% below the entry price. In practice neither fired except the
  trailing stop on one dip; they exist to cap a loss in a falling
  final window.
- **Portfolio drawdown guard:** if total equity falls 3% below its own
  peak, sell every position as its line arrives. This guards the
  (1 − D) factor directly. The peak is **re-anchored while the
  portfolio is fully flat** (no position, no pending order): the guard
  must measure the drawdown of the exposure held now, not a peak
  banked by a trade that already exited. With an all-time peak, any
  re-entry after a good trade was sold one candle later by the stale
  peak — on a year of BTC 15-minute candles that was a death spiral of
  1,624 one-candle round trips and a score of 0.0016. With the peak
  re-anchored while flat the same year scores 0.6342, and the practice
  score is unchanged (the guard never fires there).
- **Warm-up and tail:** no buys in the first 48 candles (half the slow
  EMA's period — with only 24 the slow EMA is still anchored to its
  seed price and the bot bought into early chop that then pulled back;
  warm-up 36–72 all score the same 1.0595) or in the last 12 steps (an
  order there cannot fill and be exited cleanly). A 4-step cooldown
  after any exit stops immediate re-entry on a whipsaw.

## Ledger (how the bot knows what it owns)
The harness never tells the bot its balance, so the bot keeps its own
integer ledger that mirrors the grader exactly: cash in pBTC, positions
in 1e-12 units, fills at the next candle's open with the 0.3% fee, buy
spend = floor(E × pct / 100) where E is cash plus positions at latest
close. A pending order is applied when that asset's next candle
arrives, using that candle's open. The bot never asks for a buy it
cannot fund, so its orders are never rejected for insufficient cash.

## Parameters (defaults in main.py)
| Parameter | Value | Why |
|---|---|---|
| Fast EMA | 12 | reacts to a real move within ~3h, ignores 15-min noise |
| Slow EMA | 96 | a full day of trend; crossovers are rare and meaningful |
| Min strength | 0.003 | the whipsaw killer (see above) |
| Buy pct | 33 | all three assets fit in one step |
| Trailing stop / stop-loss | 6% / 6% | caps a losing position, never fired on noise in practice |
| Drawdown guard | 3% of equity peak | protects the score's (1 − D) factor |
| Cooldown | 4 steps | no instant re-entry after an exit |
| Warm-up / no-buy tail | 48 / 12 steps | slow EMA settled / orders cannot complete |

## Tuning (practice window, Dec 1–4, 288 steps)
Real parameter sweep on the practice data with a local replay harness
that implements RULES.txt exactly (fills at next open, 0.3% fee,
integer pBTC math, score = F × (1 − D)):

| Variant | Practice score | Final BTC | Worst DD | Trades |
|---|---|---|---|---|
| EMA-only, fast EMAs (6–12 / 24–48) | 0.82–0.88 | 0.90–0.94 | 6–10% | 70–100 |
| EMA + cross-down exit, MS 0.003 | 1.020–1.032 | 1.040–1.051 | 1.8–2.1% | 7–9 |
| EMA + stops, no cross exit (chosen, warm-up 48) | **1.0595** | **1.0807** | **1.96%** | **3** |
| Chosen, first half only (flat market) | 0.9912 | 1.0016 | 1.05% | 1 |
| Chosen, second half only (rally) | 1.0443 | 1.0651 | 1.95% | 3 |
| Chosen, time-reversed window (down −7 to −9%) | 0.9882 | 0.9944 | 0.63% | 2 |
| Chosen, synthetic −15% crash in last 24h | 0.9440 | 0.9757 | 3.24% | 4 |
| Chosen, synthetic −12% bleed over whole window | 0.9993 | 1.0198 | 2.01% | 3 |

Second-round search (all rejected — none beat the chosen bot robustly):
buy 50% per asset scored 1.0686 on practice but collapsed to 0.8660 on
the reversed window (32 whipsaw trades) and 0.7973 on the second half
alone; tighter stops (2–4%) cost 0.02–0.04 on practice with no reversed
benefit; a cross-asset regime filter never fired on any window; pyramid
add-ons never had cash left (3 × 33% = 99% invested) or scored worse
(1.0522); partial take-profit at +5% scored 1.0439. The chosen point's
±20% neighbours (strength 0.0024–0.0036, fast 10–14, slow 80–115, stops
5–8%) all score 1.0515–1.0595, so it sits in a flat region.

Reference: buy-and-hold all three assets equally scores 1.0620 on
practice (but it needs a trade to rank, and it loses ~8% on the
reversed window, where this bot loses 1.2%). Neighbouring parameter
choices (fast 8–24, slow 64–128) all score 1.045–1.059, so the chosen
point sits in a flat, robust region, not a sharp overfit peak.

## Third round: a year of BTC data (Dec 8, 2026)
Mamad supplied a year of BTC/USDT 15-minute candles (35,040 rows,
3 Jul 2025 – 3 Jul 2026, no gaps, $109,505 → $62,204, −43.2%, with up
and down months mixed). Strategies were backtested on it with BTC
Ledger mechanics (one asset vs cash, next-open fills, 0.3% fee,
score = final × (1 − DD)):

| Strategy (BTC year) | Score | Final | Worst DD | Trades |
|---|---|---|---|---|
| Buy & hold | 0.2606 | 0.5646 | 53.85% | 1 |
| Current bot, stale-peak guard (as submitted) | 0.0016 | 0.0413 | 96.03% | 3,248 |
| Current bot, guard peak re-anchored while flat | **0.6342** | **0.8184** | **22.51%** | **69** |
| Best selective combo (EMA 12/48, gate 0.02, buy 20%) | 0.9421 | 0.9835 | 4.21% | 10 |
| Mean reversion, buy 5% dips below EMA 96, buy 20% | 0.9525 | 0.9902 | 3.81% | 16 |
| ATR-scaled trailing stops | 0.017–0.062 | 0.13–0.25 | 75–87% | 1,326–2,012 |

The stale-peak guard was the find of this round: after one good trade
peaked equity, the guard sold every later re-entry one candle after
entry (median hold 1 candle, 1,623 guard sells), bleeding 0.6% in fees
per round trip until the account was nearly empty. The fix — re-anchor
the peak while flat — is the only change adopted: it is neutral on
every practice window (full 1.0595, reversed 0.9878, bleed 0.9994,
first half 0.9912, second half 1.0443) and slightly worse only on the
synthetic −15% crash (0.8976 vs 0.9291, where the stale guard's instant
sell happens to help). A grace period on the stale guard was tried and
failed (even 48 steps only reached 0.2350 on the year); only the
re-anchor fixes it.

Ideas from the BTC year that were REJECTED for the ledger (they win a
−43% year but lose the 3-day rally that the practice window is):
- Stronger gate (0.01–0.02) + buy 20% + slower EMAs: 0.78–0.94 on the
  year, but 1.003–1.028 on practice (vs 1.0595) — they sit out the
  rally. Per-quarter they beat the current bot every quarter of the
  down year, which is exactly why they are wrong for a 3-day final
  that may rally: selectivity is the right answer to a down year, not
  to an unknown 3 days.
- Cross-up-only entry (buy only on a fresh fast-over-slow cross): 0
  trades on the practice window (score 1.0000) — the practice entries
  are established trends, not fresh crosses.
- Dip-buying (buy 2–5% below the slow EMA, exit on recovery): no
  extra entries on practice (1.0595 unchanged) and worse on reversed
  (0.947–0.980 vs 0.9878) and crash (0.884–0.906) — it catches falling
  knives in a down market.
- ATR stops: far too tight on 15-minute noise, 1,300+ whipsaw trades.

## What the bot does in each regime
- **Uptrend:** buys each asset once when its trend confirms and holds
  it through the dips, trailing stop only if a real 6% reversal hits.
- **Flat market:** the strength gate keeps it mostly in cash; worst
  practice cost was 0.9% (one noise entry in the first half).
- **Downtrend:** the trend gate rarely fires at all; in the reversed
  practice window it traded twice and finished at 0.9944 BTC with a
  0.63% drawdown, versus −8% for buy-and-hold.

## Determinism
No randomness, no time, no network, stdlib only. Two runs on the
practice data produce byte-identical action logs. Runtime is ~0.15 s
for 864 lines, far inside the 300 s wall budget.

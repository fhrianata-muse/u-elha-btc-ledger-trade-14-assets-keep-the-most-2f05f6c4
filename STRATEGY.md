# STRATEGY.md — BTC Ledger bot (run254)

## How the bot decides

The bot starts with 1 BTC and trades ETH, SOL and RAY against BTC on
15-minute candles. Score = final BTC × (1 − worst drawdown). Every trade
pays 0.3% and fills at the next candle's open, so a signal only counts if
it still pays after that one-candle lag.

**Measured fact that shapes everything:** on the practice window (1–4 Dec
2026, 288 candles) there is no usable 15-minute momentum edge once fee and
lag are counted. After an up candle, the next buyable candle averages about
+0.8bp for ETH/SOL — noise against a 30bp fee. Almost all of the practice
window's +7–10% alt/BTC rise happened in its second half, so any strategy
that was simply long in the second half looks good. That is beta, not edge,
and it cannot be trusted to repeat in the final window (11–14 Dec), which
does not exist yet.

So the bot is deliberately selective. It holds at most one position at a
time and only buys when three conditions line up on the same candle:

1. **Trend (macro):** EMA16 above EMA48 × 1.004, and EMA48 itself rising
   versus 4 bars ago.
2. **Clean trend:** efficiency ratio over 24 bars ≥ 0.30, price > +1.2%
   above its close 24 bars ago, realised 24-bar volatility between 0.3%
   and 1.8%.
3. **Pullback entry:** the candle is a small red bar (−1.2% to −0.15%)
   while price stays above EMA48 × 1.002 — buying the dip inside the trend,
   not chasing the green candle.

**Sizing:** every buy is 20% of total holdings. The sizing rule in the
spec — clamp(round(1.25 / (100 × (S + 0.006))), 20, 65) with
S = max(1.4%, 2.5 × RV24) — rounds to 0 or 1 for every volatility the
clean filter allows, so the clamp always lands on 20%. That is the sizing
that was actually measured; larger fixed sizes scored higher on the rising
half of practice but worse on the flat half with 2–5× the drawdown, so the
formula is kept literally and not "fixed".

**Exits** (checked in this order, only on steps 48–276): hard stop at
entry × (1 − S); chandelier trailing stop once +1.8% in profit (sell if
price falls back max(1.0%, 2 × RV24) below the peak since entry); trend
break (EMA16 < 0.998 × EMA48); 32-bar time stop if the trade is up less
than +0.8%. All sells are 100% of the position.

**Other rules:** entries only on steps 48–276 (48 bars are needed for the
indicators); the last steps are always holds because an order there never
fills. A pending order is only treated as filled when the next line for
that asset arrives exactly one step later; a gap means it was rejected,
and a rejected buy releases the single-position slot. No randomness, no
clock, no network — two runs give byte-identical decisions.

**Safety net [UNMEASURED]:** if no trade has filled by step 276, the bot
buys 20% of ETH once so the entry clears the 1-filled-trade bar. In the
practice window the bot traded 9 times before step 276, so this never
fired there; it is insurance for a quiet final window, not a source of
edge.

## Measured practice numbers (exact engine replica, validated byte-for-byte
## against `grade-local` on the hold and momentum baselines)

| Strategy | Practice score | Final BTC | Worst drawdown | Trades |
|---|---|---|---|---|
| Hold (1 BTC, ineligible) | 1.0000 | 1.0000 | 0% | 0 |
| House momentum baseline | 0.6209 | 0.7880 | 21.20% | 440 |
| Buy-and-hold ETH 100% step 0 | 1.0689 | 1.0886 | 1.81% | 1 |
| **This bot (S1 Trend+Pullback)** | **1.0073** | **1.0137** | **0.64%** | **9** |

Split halves: 0.9934 (first half) / 1.0044 (second half). Perfect-foresight
upper bound on the same window is 1.1928. The bot was chosen for
consistency across both halves with the smallest drawdown, not for the
highest practice score — in a strongly rising final window it will likely
trail a plain buy-and-hold; in a flat or falling window it is the stronger
candidate. No final score or position can be claimed: the final window
does not exist yet, and the honest win chance stays around 1%.

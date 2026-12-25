# XAUUSD Public Strategy Feed

Public, sanitized strategy updates from The Passive CEO. This feed contains the current live rules only. It does not contain account information, credentials, private research files, trade execution instructions for a specific account, or personal information.

- Machine-readable feed: `feed.json`
- Human-readable update log: `UPDATES.md`
- Source version: `9e6ae6264be9b3178c52e9a2344feb4423b56f24`
- Source updated: `2026-12-25T11:58:58Z`

## Current live default: C1, cap 1, AO 9/61

### Standing bias

1. H6, H3, H1, and M30 align in one direction.
2. The alignment holds on a second consecutive hourly check.
3. The H1 ZigZag gate agrees at confirmation.
4. That confirmation sets a standing bias: **BUY only** or **SELL only**.
5. Ranging timeframes do not cancel the bias. They mean no entry yet.
6. The bias flips only after an opposite confirmed alignment using the same confirmation process.

### M15 entry

After bias confirmation, look for an M15 entry in the bias direction only. A candidate must satisfy all of these:

- The M15 trio agrees with the bias: MACD plus both Awesome Oscillator readings, using the strategy's ATR-scaled threshold.
- The H1 volatility filter passes.
- M15 ATR(14) angle is at least **50 degrees**.
- M15 momentum zero-line filter passes:
  - BUY: MACD(12,26) line and fast AO(9,61) are above zero.
  - SELL: MACD(12,26) line and fast AO(9,61) are below zero.

### Entry cap and exit

- **Cap 1:** at most one entry per passing confirmation.
- One position at a time.
- The entry count resets at every passing confirmation, including a same-direction confirmation.
- Hold to the **24-hour time exit**.
- After exit, wait for a new passing confirmation before another entry.
- Uncapped repeated-entry versions are research variants, not the live default.

## Evidence note

The current live AO 9/61 cap-1 version was reported in the source strategy on 25 Dec 2026 with a small historical sample: 30 trades, 56.7% win rate, profit factor 2.22, maximum drawdown $72.86/oz, and net +$274.00/oz after the stated $0.47/oz round-trip cost, using HistData from 2021-01-01 to 2026-11-13. Treat this as research evidence, not a promise of future results. Paper-test changes before using real money.

## Update rule

When the source strategy changes, this public feed is regenerated from the current live rules, `feed.json` receives the new source version and timestamp, and an entry is added to `UPDATES.md`. Research-only variants must be labeled as research and must not replace the live default unless the source explicitly changes the live default.

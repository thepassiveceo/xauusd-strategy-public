# XAUUSD Strategy Updates

## 2026-12-28 — Source updated; live rules unchanged

- Published the sanitized public feed from source version `7293196befd82ea65e294c5082d6734e9a6b6662`.
- Current live default remains: **C1, cap 1, AO 5/34**.
- No XAUUSD live rule changed in this source update. The source only moved the Awesome Oscillator in the separate manual Pocket Options strategy document from 112/192 to 21/55, with the source README noting the live setup stays on AO 5/34.
- Live entry filters remain: M15 trio agreement, H1 volatility filter, M15 ATR(14) angle at least 50 degrees, and MACD(12,26) plus fast AO(5,34) momentum zero-line confirmation.
- One entry per passing confirmation, one position at a time, 24-hour time exit.

## 2026-12-28 — Source updated; live rules unchanged

- Published the sanitized public feed from source version `f648974e600077015ad836d73c96f2760cea4155`.
- Current live default remains: **C1, cap 1, AO 5/34**.
- No XAUUSD live rule changed in this source update. The source only moved the Awesome Oscillator in the separate manual Pocket Options strategy document from 5/34 to 112/192, with the source README noting the live setup stays on AO 5/34.
- Live entry filters remain: M15 trio agreement, H1 volatility filter, M15 ATR(14) angle at least 50 degrees, and MACD(12,26) plus fast AO(5,34) momentum zero-line confirmation.
- One entry per passing confirmation, one position at a time, 24-hour time exit.

## 2026-12-28 — Source updated; live rules unchanged

- Published the sanitized public feed from source version `dfcda12f2ac4b399473bc28c16b7e48e65075284`.
- Current live default remains: **C1, cap 1, AO 5/34**.
- No XAUUSD live rule changed in this source update. The source only edited the separate manual Pocket Options strategy document: Stochastic was removed because the platform does not offer it, and the stretched-leg check was clarified (compare how far the ZigZag leg has moved from its start with the middle-to-outer Bollinger Band distance at the band touch; skip if the leg has moved much more than that distance; no numeric cut-off given).
- Live entry filters remain: M15 trio agreement, H1 volatility filter, M15 ATR(14) angle at least 50 degrees, and MACD(12,26) plus fast AO(5,34) momentum zero-line confirmation.
- One entry per passing confirmation, one position at a time, 24-hour time exit.

## 2026-12-28 — Source updated; live rules unchanged

- Published the sanitized public feed from source version `80970e7703a68aab282d72dde69124e7ca407267`.
- Current live default remains: **C1, cap 1, AO 5/34**.
- No live rule changed in this source update. The source added a separate manual-strategy document and linked it from the source README; that document states it does not change the XAUUSD strategy.
- Live entry filters remain: M15 trio agreement, H1 volatility filter, M15 ATR(14) angle at least 50 degrees, and MACD(12,26) plus fast AO(5,34) momentum zero-line confirmation.
- One entry per passing confirmation, one position at a time, 24-hour time exit.

## 2026-12-26 — Source updated; live rules unchanged

- Published the sanitized public feed from source version `971d635633b3534be43c5d61f689627cc47c06a3`.
- Current live default remains: **C1, cap 1, AO 5/34**.
- No live rule changed in this source update. The source added an agent skill file; that does not change the strategy.
- Live entry filters remain: M15 trio agreement, H1 volatility filter, M15 ATR(14) angle at least 50 degrees, and MACD(12,26) plus fast AO(5,34) momentum zero-line confirmation.
- One entry per passing confirmation, one position at a time, 24-hour time exit.

## 2026-12-25 — Source housekeeping; live rules unchanged

- Published the sanitized public feed from source version `4e42925737fe3c5cf8da0e18635764a082a00adc`.
- Current live default remains: **C1, cap 1, AO 5/34**.
- No live rule changed in this source update. The source removed a GitHub Actions workflow file; that housekeeping does not change the strategy.
- Live entry filters remain: M15 trio agreement, H1 volatility filter, M15 ATR(14) angle at least 50 degrees, and MACD(12,26) plus fast AO(5,34) momentum zero-line confirmation.
- One entry per passing confirmation, one position at a time, 24-hour time exit.

## 2026-12-25 — Source updated; live rules unchanged

- Published the sanitized public feed from source version `a98d6546a7186edbcc2efbc8e11b6fc4367f1854`.
- Current live default remains: **C1, cap 1, AO 5/34**.
- No live rule changed in this source update. The source added documentation of the AO 5/34 decision, a 24-hour bias-risk results file, and a read-only paper signal checker for a research variant; those do not replace the live default.
- Live entry filters remain: M15 trio agreement, H1 volatility filter, M15 ATR(14) angle at least 50 degrees, and MACD(12,26) plus fast AO(5,34) momentum zero-line confirmation.
- One entry per passing confirmation, one position at a time, 24-hour time exit.

## 2026-12-25 — Live AO returned to 5/34

- Published the sanitized public feed from source version `dc5bbf3f2dbe49c0a17bf88b13897195cfe83ce2`.
- Current live default: **C1, cap 1, AO 5/34**.
- AO 9/61 was tested on 25 Dec 2026 and rejected for live; it remains a dated test record only.
- Live entry filters: M15 trio agreement, H1 volatility filter, M15 ATR(14) angle at least 50 degrees, and MACD(12,26) plus fast AO(5,34) momentum zero-line confirmation.
- One entry per passing confirmation, one position at a time, 24-hour time exit.

## 2026-12-25 — Public feed started

- Published the sanitized public feed from source version `9e6ae6264be9b3178c52e9a2344feb4423b56f24`.
- Current live default at that time: **C1, cap 1, AO 9/61**.
- Live entry filters at that time: M15 trio agreement, H1 volatility filter, M15 ATR(14) angle at least 50 degrees, and MACD(12,26) plus fast AO(9,61) momentum zero-line confirmation.
- One entry per passing confirmation, one position at a time, 24-hour time exit.

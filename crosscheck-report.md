# Cross-check metoda B — v110

Rulat: 2026-12-05 03:02 UTC · fișier: `ai-stack-map-mobile-110.html` · tickeri: 162

**2915 verificări · 2878 OK · 2 erori · 35 diferențe**

Surse: TradingView scanner (160/162 tickeri cotați) · Yahoo Finance financiare (139 companii verificate; fără comparație: 0 — fără q în fișier sau trimestre lipsă la Yahoo)

## Erori (2)

| Ticker | Câmp | Fișier | Control | Sursă | Notă |
|---|---|---|---|---|---|
| MU | market cap | 8.252e+11 | 9.313e+11 | TradingView scanner | 11.40% |
| XE | venituri 2026-09-30 [SEC] | 66.34 | 51.56 | Yahoo (2026-09-30) | 28.65% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |

## Diferențe (35)

| Ticker | Câmp | Fișier | Control | Sursă | Notă |
|---|---|---|---|---|---|
| CBRS | FIN trimestru lipsă | 2025-09-30 → 2026-03-31 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (IPO recent: poate fi legitim) |
| SPCX | FIN trimestru lipsă | 2025-09-30 → 2026-06-30 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (IPO recent: poate fi legitim) |
| OKLO | FIN trimestru lipsă | 2025-09-30 → 2026-06-30 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (nu e IPO recent: verifică sursa) |
| APP | FIN trimestru lipsă | 2025-09-30 → 2026-03-31 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (nu e IPO recent: verifică sursa) |
| XE | FIN trimestru lipsă | 2025-09-30 → 2026-03-31 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (IPO recent: poate fi legitim) |
| CBRS | market cap | 2.56e+10 | 2.416e+10 | TradingView scanner | 5.97% |
| ARM | market cap | 1.727e+11 | 192204105225 | TradingView scanner | 10.15% (TradingView: calculat cu o închidere din ultimele 3 zile) |
| SKHY | market cap | 9.331e+11 | 7.118e+11 | TradingView scanner | 31.08% (ADR: prima față de bursa locală) |
| EQIX | volum | 3.7e+05 | 453663 | TradingView scanner | 18.44% (metode de agregare diferite) |
| DELL | P/E | 20.65 | 14.94 | TradingView scanner | 38.20% (TTM calculat diferit) |
| PATH | P/E | 15.58 | 21.4 | TradingView scanner | 27.19% (TTM calculat diferit) |
| CRWD | P/E | 2,228 | 2,871 | TradingView scanner | 22.42% (TTM calculat diferit) |
| OKTA | P/E | 137.6 | 109.7 | TradingView scanner | 25.43% (TTM calculat diferit) |
| SMR | market cap | 1.46e+09 | 1.53e+09 | TradingView scanner | 4.60% |
| XAUUSD | % zi | 1.3 | 0.3288 | TradingView scanner | 0.97pp (se tranzacționează ~24h; momentul citirii diferă) |
| SFTBY | preț | 9.55 | 9.61 | TradingView scanner | 0.62% |
| SFTBY | % zi | -10.08 | -9.51 | TradingView scanner | 0.57pp OTC: agregare volum / închidere de referință diferită între Yahoo și TradingView |
| SFTBY | market cap | 1.089e+11 | 1.209e+11 | TradingView scanner | 9.98% (ADR: prima față de bursa locală) |
| SFTBY | volum | 4.7e+06 | 23751947 | TradingView scanner | 80.21% OTC: agregare volum / închidere de referință diferită între Yahoo și TradingView |
| BAC | % zi | -0.78 | -1.453 | TradingView scanner | 0.67pp ex-dividend: Yahoo scade ~0.32 din închiderea anterioară; preț(N)/preț(N−1) = TradingView |
| WDC | profit net 2026-07-03 [SEC] | 3,195 | 3,069 | Yahoo (2026-06-30) | 4.11% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| SAP | profit net 2025-12-31 [C] | 1846 | 1,680 | Yahoo (2025-12-31) | 9.88% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| CVX | venituri 2026-06-30 [SEC] | 7.006e+04 | 6.72e+04 | Yahoo (2026-06-30) | 4.25% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| CVX | venituri 2026-09-30 [SEC] | 6.78e+04 | 6.524e+04 | Yahoo (2026-09-30) | 3.93% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| EQT | venituri 2026-03-31 [SEC] | 3,379 | 3,617 | Yahoo (2026-03-31) | 6.59% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| EQT | venituri 2026-09-30 [SEC] | 1,770 | 1,670 | Yahoo (2026-09-30) | 6.00% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| TLN | venituri 2026-03-31 [SEC] | 1,129 | 1,241 | Yahoo (2026-03-31) | 9.02% venitul raportat include derivatele nerealizate: https://www.sec.gov/Archives/edgar/data/0001622536/000162253626000065/a20260805q22026earningsrel.htm |
| TLN | venituri 2026-06-30 [SEC] | 747 | 959 | Yahoo (2026-06-30) | 22.11% venitul raportat include derivatele nerealizate: https://www.sec.gov/Archives/edgar/data/0001622536/000162253626000065/a20260805q22026earningsrel.htm |
| TLN | venituri 2026-09-30 [SEC] | 1,327 | 1,510 | Yahoo (2026-09-30) | 12.12% venitul raportat include derivatele nerealizate: https://www.sec.gov/Archives/edgar/data/0001622536/000162253626000065/a20260805q22026earningsrel.htm |
| XE | venituri 2026-03-31 [SEC] | 43.42 | 39.91 | Yahoo (2026-03-31) | 8.81% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| XE | venituri 2026-06-30 [SEC] | 54.6 | 50.12 | Yahoo (2026-06-30) | 8.94% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| JPM | venituri 2026-06-30 [SEC] | 5.735e+04 | 5.285e+04 | Yahoo (2026-06-30) | 8.50% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| MS | venituri 2026-03-31 [SEC] | 2.058e+04 | 1.932e+04 | Yahoo (2026-03-31) | 6.50% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| MS | venituri 2026-06-30 [SEC] | 2.135e+04 | 1.988e+04 | Yahoo (2026-06-30) | 7.36% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| MS | venituri 2026-09-30 [SEC] | 2.034e+04 | 1.887e+04 | Yahoo (2026-09-30) | 7.77% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |

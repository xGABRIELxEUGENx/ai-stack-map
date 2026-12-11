# Cross-check metoda B — v114

Rulat: 2026-12-11 11:05 UTC · fișier: `ai-stack-map-mobile-114.html` · tickeri: 162

**2529 verificări · 2506 OK · 4 erori · 19 diferențe**

Surse: TradingView scanner (160/162 tickeri cotați) · Yahoo Finance financiare (139 companii verificate; fără comparație: 0 — fără q în fișier sau trimestre lipsă la Yahoo)

## Erori (4)

| Ticker | Câmp | Fișier | Control | Sursă | Notă |
|---|---|---|---|---|---|
| DELL | acțiuni (mcap/preț) | 7.275e+08 | 6.358e+08 | v113 | 14.42% număr de acțiuni schimbat brusc |
| MU | market cap | 8.055e+11 | 909168781705 | TradingView scanner | 11.40% |
| DELL | market cap | 2.401e+11 | 206559056015 | TradingView scanner | 16.22% |
| CIBR | % zi | -3.08 | -0.05837 | TradingView scanner | 3.02pp |

## Diferențe (19)

| Ticker | Câmp | Fișier | Control | Sursă | Notă |
|---|---|---|---|---|---|
| CBRS | FIN trimestru lipsă | 2025-09-30 → 2026-03-31 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (IPO recent: poate fi legitim) |
| SPCX | FIN trimestru lipsă | 2025-09-30 → 2026-06-30 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (IPO recent: poate fi legitim) |
| OKLO | FIN trimestru lipsă | 2025-09-30 → 2026-06-30 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (nu e IPO recent: verifică sursa) |
| APP | FIN trimestru lipsă | 2025-09-30 → 2026-03-31 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (nu e IPO recent: verifică sursa) |
| XE | FIN trimestru lipsă | 2025-09-30 → 2026-03-31 | ≤ 100 zile | intern | lipsește în SEC și în FIN_PR (IPO recent: poate fi legitim) |
| AVGO | P/E | 40.95 | 34.65 | TradingView scanner | 18.17% (TTM calculat diferit) |
| MRVL | P/E | 45.08 | 91.47 | TradingView scanner | 50.72% (TTM calculat diferit) |
| TSM | % zi | -4.73 | -5.029 | TradingView scanner | 0.30pp ex-dividend: Yahoo scade ~1.07 din închiderea anterioară; preț(N)/preț(N−1) = TradingView |
| CBRS | market cap | 2.447e+10 | 2.309e+10 | TradingView scanner | 5.99% |
| SKHY | market cap | 8.788e+11 | 6.697e+11 | TradingView scanner | 31.22% (ADR: prima față de bursa locală) |
| CIEN | P/E | 53.57 | 40.15 | TradingView scanner | 33.42% (TTM calculat diferit) |
| CRM | market cap | 1.394e+11 | 134858318542 | TradingView scanner | 3.39% (mai multe clase de acțiuni: fișierul toate clasele, TradingView doar clasa cotată) |
| CRWD | P/E | 1,955 | 2,520 | TradingView scanner | 22.42% (TTM calculat diferit) |
| BRENT | preț | 83.1 | 84.88 | TradingView scanner | 2.10% (se tranzacționează ~24h; momentul citirii diferă) |
| SMR | market cap | 1.14e+09 | 1195122613 | TradingView scanner | 4.61% |
| SFTBY | market cap | 1.163e+11 | 1.221e+11 | TradingView scanner | 4.75% (ADR: prima față de bursa locală) |
| SFTBY | volum | 9.72e+05 | 5747487 | TradingView scanner | 83.09% OTC: agregare volum / închidere de referință diferită între Yahoo și TradingView |
| WDC | profit net 2026-07-03 [SEC] | 3,195 | 3,069 | Yahoo (2026-06-30) | 4.11% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |
| SAP | profit net 2025-12-31 [C] | 1846 | 1,680 | Yahoo (2025-12-31) | 9.88% Yahoo definește unele cifre diferit (bănci, derivate la energie, ajustări) |

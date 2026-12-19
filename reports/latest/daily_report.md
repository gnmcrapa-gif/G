# BTC Quant Desk — report giornaliero

- Protocollo: **V5.6**
- Stato: **COMPLETE_NOT_PROMOTED**
- Avvio UTC: 2026-12-19T19:34:02.747893+00:00
- Fine UTC: 2026-12-19T19:39:05.438093+00:00
- Commit: `ddd1aa897745335c59edfce6ee47f0a61b0663b6`
- Workflow run: 50530382138

> I valori di mercato sono distinti tra osservazioni live, snapshot e candele chiuse. USD e USDT non sono convertiti né uniti.

## 1. Acquisizione e qualità dati

| Feed | Stato | Evidenza / dettaglio |
|---|---|---|
| binance_acquisition_and_qa | PASS | righe=3411, gap=0, duplicati=0, ultima candela=2026-12-18T00:00:00+00:00 |
| bitstamp_acquisition_and_qa | PASS | righe=3650, gap=0, duplicati=0, ultima candela=2026-12-18T00:00:00+00:00 |
| coinbase_recent_cross_check | PASS | righe=300, gap=0, duplicati=0, ultima candela=2026-12-18T00:00:00+00:00 |
| kraken_recent_cross_check | PASS | righe=720, gap=0, duplicati=0, ultima candela=2026-12-18T00:00:00+00:00 |
| supplemental_market_context | PASS | PASS |
| walk_forward | SCORED_NOT_PROMOTED | SCORED_NOT_PROMOTED |

## 2. Prezzi spot — ultime candele giornaliere chiuse

| Venue | Strumento | Candela UTC | Close | 1D | 7D | 30D | Range intraday | Vol 1D BTC | Vol 7D BTC | Vol 30D BTC |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Binance | BTCUSDT (USDT) | 2026-12-18T00:00:00+00:00 | 45,741.63 | 2.003% | -2.600% | -27.473% | 5.361% | 27,390.28 | 189,894.25 | 1,123,824.34 |
| Bitstamp | BTC/USD (USD) | 2026-12-18T00:00:00+00:00 | 45,700.00 | 2.075% | -2.628% | -27.433% | 5.325% | 2,481.32 | 16,478.60 | 76,527.74 |

### Quotazioni spot — ultimo scambio osservato

| Venue | Stato | Prezzo | Variazione 24h | Volume base 24h | Timestamp ultimo scambio UTC | Età sec |
|---|---|---:|---:|---:|---|---:|
| Bitstamp_BTCUSD_USD | PASS | 47,007.95 | 2.862% | 1,344.99 BTC | 2026-12-19T19:34:44+00:00 | 1.5 |

### Livelli tecnici descrittivi — non segnali

| Venue | SMA20 | SMA50 | SMA200 | Massimo 20D | Minimo 20D | ATR14 |
|---|---:|---:|---:|---:|---:|---:|
| Binance | 49,254.30 | 60,900.57 | 69,054.62 | 61,500.00 | 40,832.87 | 3,093.07 |
| Bitstamp | 49,203.43 | 60,823.10 | 68,996.41 | 61,428.20 | 40,782.16 | 3,095.29 |

## 3. Copertura dei dati supplementari

| Categoria | Stato | Nota / limite |
|---|---|---|
| spot_ohlcv | PASS | Primary Binance/Bitstamp acquisition is reported separately. |
| spot_live_quotes | PARTIAL |  |
| per_exchange_derivatives | PARTIAL |  |
| options | PARTIAL |  |
| us_spot_etf_flows | PASS |  |
| global_etp_flows | UNAVAILABLE | This dataset covers US spot ETFs only; global ETPs require a separate source. |
| exchange_flows_and_reserves | UNAVAILABLE | No verifiable exchange-wallet-label dataset is configured; raw blockchain transfers are not exchange netflows. |
| liquidations | UNAVAILABLE | No public, complete cross-exchange liquidation history source is configured. |
| macro_and_indices | PARTIAL |  |
| spot_futures_cvd | PARTIAL | Hourly Binance kline taker-buy base volume minus inferred taker-sell base volume for rolling 24h/7d/30d windows; not tick-level order-book delta. |
| geopolitical_regulatory_news | PARTIAL | Headlines and keyword tags are descriptive only; no sentiment, event-impact score or trading signal is inferred. |

### Binance Futures

- Stato: FAIL
- Funding corrente/ultimo: n/d (fraction per funding interval)
- Open interest: n/d BTC
- Variazione OI 1D: n/d%
- Variazione OI 7D: n/d%
- Variazione OI 30D: n/d%
- Long/short account ratio: n/d (long n/d% / short n/d%)
- Taker buy/sell ratio (Binance proxy): n/d
- Volume futures ultima candela chiusa 1D (Binance): n/d BTC
- Volume futures 24h (Bybit): n/d BTC
- Errori feed: {'premium_index': 'HTTPError: 451 Client Error:  for url: https://fapi.binance.com/fapi/v1/premiumIndex?symbol=BTCUSDT', 'open_interest': 'HTTPError: 451 Client Error:  for url: https://fapi.binance.com/fapi/v1/openInterest?symbol=BTCUSDT', 'open_interest_daily_30d': 'HTTPError: 451 Client Error:  for url: https://fapi.binance.com/futures/data/openInterestHist?symbol=BTCUSDT&period=1d&limit=30', 'taker_buy_sell_daily_30d': 'HTTPError: 451 Client Error:  for url: https://fapi.binance.com/futures/data/takerlongshortRatio?symbol=BTCUSDT&period=1d&limit=30', 'global_long_short_account_ratio_daily_30d': 'HTTPError: 451 Client Error:  for url: https://fapi.binance.com/futures/data/globalLongShortAccountRatio?symbol=BTCUSDT&period=1d&limit=30', 'funding_history': 'HTTPError: 451 Client Error:  for url: https://fapi.binance.com/fapi/v1/fundingRate?symbol=BTCUSDT&limit=1000', 'daily_futures_klines': 'HTTPError: 451 Client Error:  for url: https://fapi.binance.com/fapi/v1/klines?symbol=BTCUSDT&interval=1d&limit=31'}

### Bybit Linear

- Stato: FAIL
- Funding corrente/ultimo: n/d (fraction per funding interval)
- Open interest: n/d BTC
- Variazione OI 1D: n/d%
- Variazione OI 7D: n/d%
- Variazione OI 30D: n/d%
- Long/short account ratio: n/d (long n/d% / short n/d%)
- Taker buy/sell ratio (Binance proxy): n/d
- Volume futures ultima candela chiusa 1D (Binance): n/d BTC
- Volume futures 24h (Bybit): n/d BTC
- Errori feed: {'ticker': 'HTTPError: 403 Client Error: Forbidden for url: https://api.bybit.com/v5/market/tickers?category=linear&symbol=BTCUSDT', 'open_interest_daily_200d': 'HTTPError: 403 Client Error: Forbidden for url: https://api.bybit.com/v5/market/open-interest?category=linear&symbol=BTCUSDT&intervalTime=1d&limit=200', 'global_account_ratio_daily_30d': 'HTTPError: 403 Client Error: Forbidden for url: https://api.bybit.com/v5/market/account-ratio?category=linear&symbol=BTCUSDT&period=1d&limit=30', 'funding_history': 'HTTPError: 403 Client Error: Forbidden for url: https://api.bybit.com/v5/market/funding/history?category=linear&symbol=BTCUSDT&limit=200'}

### OKX BTC-USDT Perpetual

- Stato: PASS; strumento BTC-USDT-SWAP.
- Snapshot acquisito UTC: 2026-12-19T19:35:00.119412+00:00.
- Ultimo prezzo: 47,032.70 USDT (ticker 2026-12-19T19:34:59.269000+00:00).
- Volume 24h: 118,345.15 BTC (11,834,515.34 contratti).
- Open interest snapshot: 32,309.03 BTC (1,519,331,971 USD; snapshot 2026-12-19T19:34:59.527000+00:00).
- OI storico giornaliero UTC: 1D 4.77%; 7D -0.75%; 30D -3.12% (ultimo punto 2026-12-19T00:00:00+00:00).
- Funding previsto per il prossimo settlement (2026-12-20T00:00:00+00:00): 0.00007089 (frazione per intervallo).
- Ultimo funding effettivamente settled: 0.00004060 al 2026-12-19T16:00:00+00:00 (stato settled).
- Settlement successivo dopo il periodo corrente: 2026-12-20T08:00:00+00:00.
- Storico funding: 100 settlement acquisiti.
- Delta taker futures BTC (buy − sell, barre UTC chiuse): 1D 3,250.63 BTC; 7D -1,637.18 BTC; 30D n/d BTC.
- Copertura delta taker: 29 barre UTC complete su 30 scaricate.
- Nota CVD: OKX BTC-USDT perpetual contract taker volume in BTC; buy minus sell. Completed UTC daily bars only; exchange-specific derivatives delta proxy, not spot CVD or total-market CVD.
- Liquidazioni: NOT_ACQUIRED; nessuna stima ricavata da endpoint non pertinenti.
- Copertura per venue: Binance FAIL; Bybit FAIL; OKX PASS.

### CVD orario Binance — delta taker aggregato

- Stato: PARTIAL. Hourly Binance kline taker-buy base volume minus inferred taker-sell base volume for rolling 24h/7d/30d windows; not tick-level order-book delta.
| Mercato | Finestra | Delta BTC | Delta / volume % | Volume BTC | Buy BTC | Sell BTC |
|---|---:|---:|---:|---:|---:|---:|
| Spot BTCUSDT | 24h | 1,421.69 | 6.97% | 20,389.17 | 10,905.43 | 9,483.74 |
| Spot BTCUSDT | 7d | 6,275.94 | 3.27% | 191,806.43 | 99,041.18 | 92,765.25 |
| Spot BTCUSDT | 30d | -10,308.76 | -0.92% | 1,125,156.65 | 557,423.94 | 567,732.70 |
| Futures BTCUSDT | 24h | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 7d | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 30d | n/d | n/d% | n/d | n/d | n/d |

### Opzioni Deribit

- Stato: PARTIAL; open interest con ritardo provider di 8 ore.
- OI call/put: 270,169.0000 / 211,656.6000 BTC.
- Put/call OI: 0.7834.
- Put/call volume USD 24h: 0.4852.

| Scadenza | DTE | ATM IV % | OI call BTC | OI put BTC |
|---|---:|---:|---:|---:|
| 2026-12-20 | 1 | 48.92 | 1,663.50 | 1,131.00 |
| 2026-12-21 | 2 | 55.82 | 1,471.10 | 1,098.30 |
| 2026-12-22 | 3 | 61.59 | 270.00 | 294.60 |
| 2026-12-23 | 4 | 63.44 | 32.10 | 5.10 |
| 2026-12-25 | 6 | 64.98 | 121,566.10 | 88,848.30 |
| 2027-01-01 | 13 | 64.11 | 4,317.00 | 5,744.20 |
| 2027-01-08 | 20 | 64.03 | 493.20 | 418.80 |
| 2027-01-29 | 41 | 64.22 | 39,245.20 | 36,118.10 |
| 2027-02-26 | 69 | 62.51 | 12,139.50 | 13,328.50 |
| 2027-03-26 | 97 | 61.20 | 47,522.00 | 29,453.40 |
| 2027-06-25 | 188 | 59.06 | 20,916.90 | 15,918.50 |
| 2027-09-24 | 279 | 58.85 | 20,532.40 | 19,297.80 |

| Scadenza | 25Δ put IV % | 25Δ call IV % | Put-call skew vol points |
|---|---:|---:|---:|
| 2026-12-20 | n/d | n/d | n/d |
| 2026-12-21 | n/d | n/d | n/d |
| 2026-12-22 | 69.70 | n/d | n/d |
| 2026-12-23 | n/d | n/d | n/d |
- Gamma/dealer positioning: NOT_IDENTIFIABLE; Public open interest and option Greeks do not reveal whether dealers are net long or short; no dealer-side sign is inferred.

### ETF spot Bitcoin USA

- Stato: PASS; dati aggiornati al 2026-12-18 (circa 0 sessioni USA di ritardo).
- Flusso ultima sessione: 12,551,830.02 USD.
- AUM totale ultima sessione: 52,509,380,692.22 USD.
- Flusso cumulativo dalla partenza: 49,122,323,907.30 USD.
- Flusso ultime 21 sessioni: -5,025,067,222.68 USD.
- Flusso ultime 30 sessioni: -7,040,794,036.54 USD.
- Fonte/licenza: The Commoner Bitcoin ETF Tracker by TFTC, tftc.io/bitcoin-etf-flows / https://creativecommons.org/licenses/by/4.0/.

## 4. Macro e mercati USA

| Serie | Periodo osservato | Freschezza fino | Valore | Unità | Stato | Recuperato UTC | Fonte / metodo |
|---|---|---|---:|---|---|---|---|
| DGS2 — US Treasury 2Y yield | 2026-12-18 | 2026-12-18 | 4.8100 | percent | PASS | 2026-12-19T19:36:04.604066+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| DGS10 — US Treasury 10Y yield | 2026-12-18 | 2026-12-18 | 4.9800 | percent | PASS | 2026-12-19T19:36:04.616869+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| VIXCLS — CBOE VIX | 2026-12-18 | 2026-12-18 | 17.3900 | index points | PASS | 2026-12-19T19:39:05.235085+00:00 | Cboe official historical daily VIX close; independent of FRED transport |

Feed macro non acquisiti: {'DFII10': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DFII10&cosd=2025-12-19&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'FEDFUNDS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=FEDFUNDS&cosd=2021-12-20&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'CPIAUCSL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=CPIAUCSL&cosd=2021-12-20&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PCEPILFE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PCEPILFE&cosd=2021-12-20&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'UNRATE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=UNRATE&cosd=2021-12-20&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PAYEMS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PAYEMS&cosd=2021-12-20&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'DTWEXBGS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DTWEXBGS&cosd=2025-12-19&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'WALCL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL&cosd=2025-12-19&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'RRPONTSYD': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=RRPONTSYD&cosd=2025-12-19&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NFCI': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NFCI&cosd=2025-12-19&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'SP500': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=SP500&cosd=2025-12-19&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NASDAQCOM': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NASDAQCOM&cosd=2025-12-19&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'M2SL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=M2SL&cosd=2021-12-20&coed=2026-12-19 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))'}

## 5. Ciclo Bitcoin — confronto post-halving

- Stato: PASS; fonte: Bitstamp BTC/USD daily OHLCV; same venue and quote currency.
- Orizzonte corrente: 972 sessioni dal 20 aprile 2024.
- Limite: Descriptive comparison at the same elapsed days after halving; sample is small, cycles are structurally different, and this is not a timing forecast.
| Ciclo | Stato | Giorni/sessioni | Rendimento stesso orizzonte | Massimo rendimento | Giorni al picco | Drawdown massimo da picco |
|---|---|---:|---:|---:|---:|---:|
| 2012 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2016 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2020 cycle | PASS | 972 | 99.71% | 688.14% | 546 | -76.66% |
| 2024 cycle (current) | PASS | 972 | -29.68% | 91.92% | 534 | -65.50% |

## 6. Eventi, regolamentazione e geopolitica — feed descrittivi

- Stato: PARTIAL. Headlines and keyword tags are descriptive only; no sentiment, event-impact score or trading signal is inferred.
| Fonte | Stato | Acquisiti | Rilevanti nel report |
|---|---|---:|---:|
| Federal Reserve | PASS | 20 | 12 |
| SEC | PASS | 25 | 15 |
| White House | PASS | 30 | 2 |
| ECB | PASS | 15 | 9 |
| CFTC | NOT_CONFIGURED | n/d | 0 |
| GDELT | FAIL | n/d | 0 |
- 2026-12-18T21:12:39+00:00 — SEC — SEC Rescinds Regulation NMS Rules 611 and 610(e) [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-136-sec-rescinds-regulation-nms-rules-611-610e
- 2026-12-18T14:00:00+00:00 — ECB — Decisions taken by the Governing Council of the ECB (in addition to decisions setting interest rates) [macro_monetary] — https://www.ecb.europa.eu//press/govcdec/otherdec/2026/html/ecb.gc261218~2d21328f73.en.html
- 2026-12-18T13:50:00+00:00 — SEC — SEC Publishes Updated Market Statistics, Highlighting Increases in Proceeds Raised From IPO and Follow-On Offerings [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-135-sec-publishes-updated-market-statistics-highlighting-increases-proceeds-raised-ipo-follow-offerings
- 2026-12-18T09:00:00+00:00 — ECB — ECB wage tracker at 2.7% in 2027 [macro_monetary] — https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261218~93a5f27344.en.html
- 2026-12-17T20:30:00+00:00 — Federal Reserve — Federal Reserve Board invites comment on proposal to update more than 20 fixed-dollar thresholds across its banking regulations to reflect changes in the economy [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/bcreg20261217a.htm
- 2026-12-17T16:02:05+00:00 — White House — President Trump Calls on Congress to Pass The Epstein Victims Bill of Rights [regulatory] — https://www.whitehouse.gov/fact-sheets/2026/12/president-trump-calls-on-congress-to-pass-the-epstein-victims-bill-of-rights/
- 2026-12-17T16:00:00+00:00 — Federal Reserve — Federal Reserve Board issues enforcement action with former employee of Heritage State Bank [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/enforcement20261217a.htm
- 2026-12-17T16:00:00+00:00 — Federal Reserve — Federal Reserve Board announces termination of enforcement action with Peoples-Marion Bancorp, Inc. and The Peoples Bank [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/enforcement20261217b.htm
- 2026-12-17T14:00:00+00:00 — ECB — Christine Lagarde, Boris Vujčić: Monetary policy statement (with Q&A) [macro_monetary] — https://www.ecb.europa.eu//press/press_conference/monetary-policy-statement/2026/html/ecb.is261217~6ec8abb070.en.html
- 2026-12-17T13:15:00+00:00 — ECB — Monetary policy decisions [macro_monetary] — https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.mp261217~97b834c192.en.html
- 2026-12-16T14:30:24+00:00 — SEC — SEC Charges Investment Adviser RTW with Repeat Beneficial Ownership Reporting Violations During Contested Director Election [regulatory, geopolitical] — https://www.sec.gov/newsroom/press-releases/2026-134-sec-charges-investment-adviser-rtw-repeat-beneficial-ownership-reporting-violations-during-contested
- 2026-12-16T12:12:03+00:00 — White House — First Lady Melania Trump Secures Historic Legislative Victory as Fostering the Future Act Becomes Federal Law [regulatory] — https://www.whitehouse.gov/briefings-statements/2026/12/first-lady-melania-trump-secures-historic-legislative-victory-as-fostering-the-future-act-becomes-federal-law/

## 7. Fatti, interpretazioni, ipotesi e previsioni

### FATTI
- binance_acquisition_and_qa: PASS.
- bitstamp_acquisition_and_qa: PASS.
- coinbase_recent_cross_check: PASS.
- kraken_recent_cross_check: PASS.
- supplemental_market_context: PASS.
- walk_forward: SCORED_NOT_PROMOTED.
- Le metriche storiche sono diagnostiche di continuità, non prove prospettiche.
- Il ledger prospettico conteggia esclusivamente eventi SCORE maturati.
- Supplemental feed spot_ohlcv: PASS.
- Supplemental feed spot_live_quotes: PARTIAL.
- Supplemental feed per_exchange_derivatives: PARTIAL.
- Supplemental feed options: PARTIAL.
- Supplemental feed us_spot_etf_flows: PASS.
- Supplemental feed global_etp_flows: UNAVAILABLE.
- Supplemental feed exchange_flows_and_reserves: UNAVAILABLE.
- Supplemental feed liquidations: UNAVAILABLE.
- Supplemental feed macro_and_indices: PARTIAL.
- Supplemental feed spot_futures_cvd: PARTIAL.
- Supplemental feed geopolitical_regulatory_news: PARTIAL.
- Il confronto dei cicli post-halving è descrittivo e usa la stessa venue/quote e lo stesso orizzonte temporale.
### INTERPRETAZIONI
- Zero-return ha la MAE più bassa in tutti gli orizzonti storici confrontati.
- Ridge resta challenger non promosso; nessuna conclusione economica è autorizzata.
### IPOTESI
- Volume normalizzato e geometria delle candele potrebbero aggiungere informazione oltre le feature price-only. — stato: PROPOSED_NOT_RUN; esperimento: V5.6-OHLCV-001.
### FORECAST
- Point forecast emessi in questo run: 4.
- Forecast maturati/scorati in questo run: 4.
- Probabilità calibrate pubblicate: False.
- Eventuali valori nel ledger sono point forecast sperimentali; non sono probabilità calibrate né segnali operativi.

## 8. Validazione quantitativa

Le metriche seguenti sono diagnostiche sul periodo storico già ispezionato; non sono prova prospettica né PnL eseguibile.

| Orizzonte | N | Zero MAE | Drift MAE | Momentum MAE | Ridge MAE |
|---:|---:|---:|---:|---:|---:|
| 1 sessioni | 362 | 0.016819 | 0.016880 | 0.027608 | 0.016885 |
| 3 sessioni | 360 | 0.030783 | 0.031132 | 0.049003 | 0.031003 |
| 7 sessioni | 356 | 0.049228 | 0.050405 | 0.076765 | 0.049781 |
| 30 sessioni | 333 | 0.131859 | 0.134759 | 0.187984 | 0.135274 |

## 9. Ledger e rischio

- Stato ledger: VERIFIED_IN_WORKSPACE_PENDING_WORKFLOW_COMMIT; eventi prima/dopo: 168 / 176.
- Nuove previsioni: 4; duplicate soppresse: 0; score maturati: 4.
- Campione prospettico: INSUFFICIENT_PROSPECTIVE_EVIDENCE.
- Rischio: paper_only; live trading: False; esposizione teorica: 0.00%.
- Champion congelato: zero-return. Ridge è challenger non promosso.
- Nessun PnL economico o probabilità calibrata è dichiarato.

## 10. Revisione critica e conclusione

- Gate pre-report: PASS; cicli completati: 7; fallimenti bloccanti: [].
- Fattore osservato: Variazione close-to-close = 2.0031 % (Binance spot BTCUSDT, 2026-12-18T00:00:00+00:00).
- Fattore osservato: Ampiezza intraday high-low/open = 5.3613 % (Binance spot BTCUSDT, 2026-12-18T00:00:00+00:00).
- Fattore osservato: Volume rispetto alla mediana precedente = 1.0347 multiplo (Binance spot BTCUSDT, 2026-12-18T00:00:00+00:00).
- Limite principale: Assenza di evidenza prospettica maturata e di validazione economica eseguibile; il holdout storico è solo diagnostico.
- Evidenza che cambierebbe la valutazione: Un campione prospettico indipendente, almeno 200 osservazioni maturate per orizzonte, lift stabile contro zero-return/drift dopo HAC-Holm, calibrazione verificata e valore netto positivo dopo costi documentati e stress 1x/2x/3x.
- Prossimo esperimento: V5.6-OHLCV-001: challenger volume-surprise/candle-geometry, registrato prima del test e valutato esclusivamente sul ledger prospettico.

## 11. Limiti dichiarati

- Ridge is challenger only; no automatic promotion.
- Calibration and >=200 matured OOS forecasts per horizon are required before probabilities.
- Regime slices are descriptive; no regime-specific inferential claim is made.
- The reused historical holdout is continuity diagnostics only, not independent prospective evidence.
- No cost-adjusted strategy PnL, funding, slippage or execution backtest is claimed.
- No calibrated probability or live trading claim is permitted.

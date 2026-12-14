# BTC Quant Desk — report giornaliero

- Protocollo: **V5.6**
- Stato: **COMPLETE_NOT_PROMOTED**
- Avvio UTC: 2026-12-14T06:07:35.496092+00:00
- Fine UTC: 2026-12-14T06:12:41.114333+00:00
- Commit: `cec3e511fc2ff11062a870dfb54aa25efe8d2246`
- Workflow run: 49224540568

> I valori di mercato sono distinti tra osservazioni live, snapshot e candele chiuse. USD e USDT non sono convertiti né uniti.

## 1. Acquisizione e qualità dati

| Feed | Stato | Evidenza / dettaglio |
|---|---|---|
| binance_acquisition_and_qa | PASS | righe=3406, gap=0, duplicati=0, ultima candela=2026-12-13T00:00:00+00:00 |
| bitstamp_acquisition_and_qa | PASS | righe=3650, gap=0, duplicati=0, ultima candela=2026-12-13T00:00:00+00:00 |
| coinbase_recent_cross_check | PASS | righe=300, gap=0, duplicati=0, ultima candela=2026-12-13T00:00:00+00:00 |
| kraken_recent_cross_check | PASS | righe=720, gap=0, duplicati=0, ultima candela=2026-12-13T00:00:00+00:00 |
| supplemental_market_context | PASS | PASS |
| walk_forward | SCORED_NOT_PROMOTED | SCORED_NOT_PROMOTED |

## 2. Prezzi spot — ultime candele giornaliere chiuse

| Venue | Strumento | Candela UTC | Close | 1D | 7D | 30D | Range intraday | Vol 1D BTC | Vol 7D BTC | Vol 30D BTC |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Binance | BTCUSDT (USDT) | 2026-12-13T00:00:00+00:00 | 47,601.21 | -0.051% | 2.525% | -30.320% | 2.739% | 15,637.25 | 206,410.13 | 1,096,538.96 |
| Bitstamp | BTC/USD (USD) | 2026-12-13T00:00:00+00:00 | 47,577.02 | -0.060% | 2.524% | -30.265% | 2.714% | 642.63 | 14,616.57 | 67,881.47 |

### Quotazioni spot — ultimo scambio osservato

| Venue | Stato | Prezzo | Variazione 24h | Volume base 24h | Timestamp ultimo scambio UTC | Età sec |
|---|---|---:|---:|---:|---|---:|
| Bitstamp_BTCUSD_USD | PASS | 47,537.62 | -0.067% | 808.52 BTC | 2026-12-14T06:08:19+00:00 | 1.7 |

### Livelli tecnici descrittivi — non segnali

| Venue | SMA20 | SMA50 | SMA200 | Massimo 20D | Minimo 20D | ATR14 |
|---|---:|---:|---:|---:|---:|---:|
| Binance | 53,029.00 | 64,418.18 | 69,761.50 | 62,248.91 | 40,832.87 | 3,298.72 |
| Bitstamp | 52,974.79 | 64,333.62 | 69,702.19 | 62,125.00 | 40,782.16 | 3,307.23 |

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
- Snapshot acquisito UTC: 2026-12-14T06:08:36.023010+00:00.
- Ultimo prezzo: 47,536.20 USDT (ticker 2026-12-14T06:08:34.565000+00:00).
- Volume 24h: 99,416.17 BTC (9,941,617.05 contratti).
- Open interest snapshot: 32,016.32 BTC (1,521,553,396 USD; snapshot 2026-12-14T06:08:35.168000+00:00).
- OI storico giornaliero UTC: 1D -1.32%; 7D -5.65%; 30D -5.08% (ultimo punto 2026-12-14T00:00:00+00:00).
- Funding previsto per il prossimo settlement (2026-12-14T08:00:00+00:00): 0.00001408 (frazione per intervallo).
- Ultimo funding effettivamente settled: -0.00004699 al 2026-12-14T00:00:00+00:00 (stato settled).
- Settlement successivo dopo il periodo corrente: 2026-12-14T16:00:00+00:00.
- Storico funding: 100 settlement acquisiti.
- Delta taker futures BTC (buy − sell, barre UTC chiuse): 1D 1,651.96 BTC; 7D 9,291.78 BTC; 30D n/d BTC.
- Copertura delta taker: 29 barre UTC complete su 30 scaricate.
- Nota CVD: OKX BTC-USDT perpetual contract taker volume in BTC; buy minus sell. Completed UTC daily bars only; exchange-specific derivatives delta proxy, not spot CVD or total-market CVD.
- Liquidazioni: NOT_ACQUIRED; nessuna stima ricavata da endpoint non pertinenti.
- Copertura per venue: Binance FAIL; Bybit FAIL; OKX PASS.

### CVD orario Binance — delta taker aggregato

- Stato: PARTIAL. Hourly Binance kline taker-buy base volume minus inferred taker-sell base volume for rolling 24h/7d/30d windows; not tick-level order-book delta.
| Mercato | Finestra | Delta BTC | Delta / volume % | Volume BTC | Buy BTC | Sell BTC |
|---|---:|---:|---:|---:|---:|---:|
| Spot BTCUSDT | 24h | -1,583.94 | -9.15% | 17,314.66 | 7,865.36 | 9,449.30 |
| Spot BTCUSDT | 7d | -11,947.74 | -5.97% | 200,117.21 | 94,084.74 | 106,032.47 |
| Spot BTCUSDT | 30d | -19,429.99 | -1.78% | 1,094,232.82 | 537,401.42 | 556,831.41 |
| Futures BTCUSDT | 24h | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 7d | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 30d | n/d | n/d% | n/d | n/d | n/d |

### Opzioni Deribit

- Stato: PARTIAL; open interest con ritardo provider di 8 ore.
- OI call/put: 261,794.2000 / 207,544.4000 BTC.
- Put/call OI: 0.7928.
- Put/call volume USD 24h: 1.2801.

| Scadenza | DTE | ATM IV % | OI call BTC | OI put BTC |
|---|---:|---:|---:|---:|
| 2026-12-14 | 0 | 38.27 | 1,813.70 | 1,452.00 |
| 2026-12-15 | 1 | 56.47 | 656.20 | 764.00 |
| 2026-12-16 | 2 | 59.28 | 221.70 | 631.30 |
| 2026-12-17 | 3 | 60.52 | 50.40 | 178.10 |
| 2026-12-18 | 4 | 59.76 | 17,950.90 | 13,645.10 |
| 2026-12-25 | 11 | 59.85 | 116,860.50 | 88,839.00 |
| 2027-01-01 | 18 | 58.92 | 374.80 | 744.00 |
| 2027-01-29 | 46 | 59.97 | 35,003.50 | 32,179.20 |
| 2027-02-26 | 74 | 59.53 | 8,722.90 | 8,697.40 |
| 2027-03-26 | 102 | 58.39 | 42,718.70 | 27,575.00 |
| 2027-06-25 | 193 | 58.02 | 18,003.10 | 14,328.00 |
| 2027-09-24 | 284 | 57.45 | 19,417.80 | 18,511.30 |

| Scadenza | 25Δ put IV % | 25Δ call IV % | Put-call skew vol points |
|---|---:|---:|---:|
| 2026-12-14 | n/d | n/d | n/d |
| 2026-12-15 | n/d | n/d | n/d |
| 2026-12-16 | n/d | n/d | n/d |
| 2026-12-17 | n/d | n/d | n/d |
- Gamma/dealer positioning: NOT_IDENTIFIABLE; Public open interest and option Greeks do not reveal whether dealers are net long or short; no dealer-side sign is inferred.

### ETF spot Bitcoin USA

- Stato: PASS; dati aggiornati al 2026-12-11 (circa 1 sessioni USA di ritardo).
- Flusso ultima sessione: -197185479 USD.
- AUM totale ultima sessione: 54,512,034,178.13 USD.
- Flusso cumulativo dalla partenza: 50,024,656,906.61 USD.
- Flusso ultime 21 sessioni: -5,130,561,906.23 USD.
- Flusso ultime 30 sessioni: -7,651,607,332.63 USD.
- Fonte/licenza: The Commoner Bitcoin ETF Tracker by TFTC, tftc.io/bitcoin-etf-flows / https://creativecommons.org/licenses/by/4.0/.

## 4. Macro e mercati USA

| Serie | Periodo osservato | Freschezza fino | Valore | Unità | Stato | Recuperato UTC | Fonte / metodo |
|---|---|---|---:|---|---|---|---|
| DGS2 — US Treasury 2Y yield | 2026-12-11 | 2026-12-11 | 4.7400 | percent | PASS | 2026-12-14T06:09:40.382513+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| DGS10 — US Treasury 10Y yield | 2026-12-11 | 2026-12-11 | 4.8800 | percent | PASS | 2026-12-14T06:09:40.249027+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| VIXCLS — CBOE VIX | 2026-12-11 | 2026-12-11 | 23.2500 | index points | PASS | 2026-12-14T06:12:40.954218+00:00 | Cboe official historical daily VIX close; independent of FRED transport |

Feed macro non acquisiti: {'DFII10': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DFII10&cosd=2025-12-14&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'FEDFUNDS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=FEDFUNDS&cosd=2021-12-15&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'CPIAUCSL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=CPIAUCSL&cosd=2021-12-15&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PCEPILFE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PCEPILFE&cosd=2021-12-15&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'UNRATE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=UNRATE&cosd=2021-12-15&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PAYEMS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PAYEMS&cosd=2021-12-15&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'DTWEXBGS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DTWEXBGS&cosd=2025-12-14&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'WALCL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL&cosd=2025-12-14&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'RRPONTSYD': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=RRPONTSYD&cosd=2025-12-14&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NFCI': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NFCI&cosd=2025-12-14&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'SP500': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=SP500&cosd=2025-12-14&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NASDAQCOM': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NASDAQCOM&cosd=2025-12-14&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'M2SL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=M2SL&cosd=2021-12-15&coed=2026-12-14 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))'}

## 5. Ciclo Bitcoin — confronto post-halving

- Stato: PASS; fonte: Bitstamp BTC/USD daily OHLCV; same venue and quote currency.
- Orizzonte corrente: 967 sessioni dal 20 aprile 2024.
- Limite: Descriptive comparison at the same elapsed days after halving; sample is small, cycles are structurally different, and this is not a timing forecast.
| Ciclo | Stato | Giorni/sessioni | Rendimento stesso orizzonte | Massimo rendimento | Giorni al picco | Drawdown massimo da picco |
|---|---|---:|---:|---:|---:|---:|
| 2012 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2016 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2020 cycle | PASS | 967 | 94.47% | 688.14% | 546 | -76.66% |
| 2024 cycle (current) | PASS | 967 | -26.79% | 91.92% | 534 | -65.50% |

## 6. Eventi, regolamentazione e geopolitica — feed descrittivi

- Stato: PARTIAL. Headlines and keyword tags are descriptive only; no sentiment, event-impact score or trading signal is inferred.
| Fonte | Stato | Acquisiti | Rilevanti nel report |
|---|---|---:|---:|
| Federal Reserve | PASS | 20 | 10 |
| SEC | PASS | 25 | 15 |
| White House | PASS | 30 | 2 |
| ECB | PASS | 15 | 4 |
| CFTC | NOT_CONFIGURED | n/d | 0 |
| GDELT | FAIL | n/d | 0 |
- 2026-12-12T17:51:38+00:00 — White House — Congressional Bill H.R. 1520 Signed into Law [regulatory] — https://www.whitehouse.gov/briefings-statements/2026/12/congressional-bill-h-r-1520-signed-into-law/
- 2026-12-11T21:27:29+00:00 — White House — Providing for the Closing of Executive Departments and Agencies of the Federal Government on December 24, 2026 [regulatory] — https://www.whitehouse.gov/presidential-actions/2026/12/providing-for-the-closing-of-executive-departments-and-agencies-of-the-federal-government-on-december-24-2026/
- 2026-12-11T19:00:00+00:00 — SEC — SEC Proposes Amendments to Reduce Burdens and Streamline Reporting of Securities Loans, Short Positions [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-131-sec-proposes-amendments-reduce-burdens-streamline-reporting-securities-loans-short-positions
- 2026-12-11T17:39:07+00:00 — SEC — SEC Seeks Candidates for Membership on the Investor Advisory Committee [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-130-sec-seeks-candidates-membership-investor-advisory-committee
- 2026-12-11T16:18:00+00:00 — SEC — SEC Appoints Steven D. Laughton to Second Term on PCAOB [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-129-sec-appoints-steven-d-laughton-second-term-pcaob
- 2026-12-11T16:00:00+00:00 — Federal Reserve — Federal Reserve Board issues enforcement actions with former employee of BancFirst, former employee of Bank of Hawaii, and former employee of Frost Bank [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/enforcement20261211a.htm
- 2026-12-11T15:20:46+00:00 — SEC — SEC Publishes Staff Report on Capital-Raising Dynamics [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-128-sec-publishes-staff-report-capital-raising-dynamics
- 2026-12-10T16:45:00+00:00 — Federal Reserve — Agencies issue final rules to modernize the regulatory capital framework and maintain the strength of the banking system [regulatory] — https://www.federalreserve.gov/newsevents/pressreleases/bcreg20261210a.htm
- 2026-12-10T14:57:00+00:00 — SEC — SEC Proposes Amendments to Modernize Investment Adviser Recordkeeping Rule and Address Off-Channel Communications by Investment Advisers, Broker-Dealers, and Other Registrants [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-127-sec-proposes-amendments-modernize-investment-adviser-recordkeeping-rule-address-channel
- 2026-12-09T19:00:00+00:00 — Federal Reserve — Federal Reserve issues FOMC statement [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
- 2026-12-09T19:00:00+00:00 — Federal Reserve — Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209b.htm
- 2026-12-08T14:06:33+00:00 — SEC — SEC Proposes Amendments to Broker-Dealer Financial Responsibility Requirements for Crypto Assets [regulatory, crypto] — https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets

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
- Forecast maturati/scorati in questo run: 2.
- Probabilità calibrate pubblicate: False.
- Eventuali valori nel ledger sono point forecast sperimentali; non sono probabilità calibrate né segnali operativi.

## 8. Validazione quantitativa

Le metriche seguenti sono diagnostiche sul periodo storico già ispezionato; non sono prova prospettica né PnL eseguibile.

| Orizzonte | N | Zero MAE | Drift MAE | Momentum MAE | Ridge MAE |
|---:|---:|---:|---:|---:|---:|
| 1 sessioni | 362 | 0.016763 | 0.016815 | 0.027711 | 0.016845 |
| 3 sessioni | 360 | 0.030419 | 0.030731 | 0.049328 | 0.030715 |
| 7 sessioni | 356 | 0.048571 | 0.049692 | 0.077278 | 0.049117 |
| 30 sessioni | 333 | 0.127725 | 0.129856 | 0.188635 | 0.131073 |

## 9. Ledger e rischio

- Stato ledger: VERIFIED_IN_WORKSPACE_PENDING_WORKFLOW_COMMIT; eventi prima/dopo: 137 / 143.
- Nuove previsioni: 4; duplicate soppresse: 0; score maturati: 2.
- Campione prospettico: INSUFFICIENT_PROSPECTIVE_EVIDENCE.
- Rischio: paper_only; live trading: False; esposizione teorica: 0.00%.
- Champion congelato: zero-return. Ridge è challenger non promosso.
- Nessun PnL economico o probabilità calibrata è dichiarato.

## 10. Revisione critica e conclusione

- Gate pre-report: PASS; cicli completati: 7; fallimenti bloccanti: [].
- Fattore osservato: Variazione close-to-close = -0.0508 % (Binance spot BTCUSDT, 2026-12-13T00:00:00+00:00).
- Fattore osservato: Ampiezza intraday high-low/open = 2.7395 % (Binance spot BTCUSDT, 2026-12-13T00:00:00+00:00).
- Fattore osservato: Volume rispetto alla mediana precedente = 0.5739 multiplo (Binance spot BTCUSDT, 2026-12-13T00:00:00+00:00).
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

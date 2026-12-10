# BTC Quant Desk — report giornaliero

- Protocollo: **V5.6**
- Stato: **COMPLETE_NOT_PROMOTED**
- Avvio UTC: 2026-12-10T17:24:22.085554+00:00
- Fine UTC: 2026-12-10T17:29:37.992952+00:00
- Commit: `06fb8be585fd874a238f8d8f5102fe0af273ebc1`
- Workflow run: 48603575273

> I valori di mercato sono distinti tra osservazioni live, snapshot e candele chiuse. USD e USDT non sono convertiti né uniti.

## 1. Acquisizione e qualità dati

| Feed | Stato | Evidenza / dettaglio |
|---|---|---|
| binance_acquisition_and_qa | PASS | righe=3402, gap=0, duplicati=0, ultima candela=2026-12-09T00:00:00+00:00 |
| bitstamp_acquisition_and_qa | PASS | righe=3650, gap=0, duplicati=0, ultima candela=2026-12-09T00:00:00+00:00 |
| coinbase_recent_cross_check | PASS | righe=300, gap=0, duplicati=0, ultima candela=2026-12-09T00:00:00+00:00 |
| kraken_recent_cross_check | PASS | righe=720, gap=0, duplicati=0, ultima candela=2026-12-09T00:00:00+00:00 |
| supplemental_market_context | PASS | PASS |
| walk_forward | SCORED_NOT_PROMOTED | SCORED_NOT_PROMOTED |

## 2. Prezzi spot — ultime candele giornaliere chiuse

| Venue | Strumento | Candela UTC | Close | 1D | 7D | 30D | Range intraday | Vol 1D BTC | Vol 7D BTC | Vol 30D BTC |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Binance | BTCUSDT (USDT) | 2026-12-09T00:00:00+00:00 | 50,433.05 | 6.561% | -14.426% | -33.085% | 9.021% | 41,122.07 | 543,175.01 | 1,082,276.77 |
| Bitstamp | BTC/USD (USD) | 2026-12-09T00:00:00+00:00 | 50,430.51 | 6.647% | -14.326% | -32.998% | 9.054% | 3,702.89 | 36,768.49 | 71,334.21 |

### Quotazioni spot — ultimo scambio osservato

| Venue | Stato | Prezzo | Variazione 24h | Volume base 24h | Timestamp ultimo scambio UTC | Età sec |
|---|---|---:|---:|---:|---|---:|
| Bitstamp_BTCUSD_USD | PASS | 47,674.03 | -5.456% | 2,900.16 BTC | 2026-12-10T17:25:15+00:00 | 1.0 |

### Livelli tecnici descrittivi — non segnali

| Venue | SMA20 | SMA50 | SMA200 | Massimo 20D | Minimo 20D | ATR14 |
|---|---:|---:|---:|---:|---:|---:|
| Binance | 55,658.98 | 67,187.72 | 70,339.78 | 64,603.12 | 40,832.87 | 3,755.21 |
| Bitstamp | 55,588.89 | 67,097.58 | 70,279.15 | 64,504.62 | 40,782.16 | 3,762.80 |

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
- Snapshot acquisito UTC: 2026-12-10T17:25:31.912982+00:00.
- Ultimo prezzo: 47,677.70 USDT (ticker 2026-12-10T17:25:30.366000+00:00).
- Volume 24h: 215,813.39 BTC (21,581,339.39 contratti).
- Open interest snapshot: 30,935.15 BTC (1,474,452,836 USD; snapshot 2026-12-10T17:25:31.093000+00:00).
- OI storico giornaliero UTC: 1D -4.15%; 7D -16.44%; 30D -13.71% (ultimo punto 2026-12-10T00:00:00+00:00).
- Funding previsto per il prossimo settlement (2026-12-11T00:00:00+00:00): 0.00001562 (frazione per intervallo).
- Ultimo funding effettivamente settled: 0.00000534 al 2026-12-10T16:00:00+00:00 (stato settled).
- Settlement successivo dopo il periodo corrente: 2026-12-11T08:00:00+00:00.
- Storico funding: 100 settlement acquisiti.
- Delta taker futures BTC (buy − sell, barre UTC chiuse): 1D 7,371.83 BTC; 7D -19,701.38 BTC; 30D n/d BTC.
- Copertura delta taker: 29 barre UTC complete su 30 scaricate.
- Nota CVD: OKX BTC-USDT perpetual contract taker volume in BTC; buy minus sell. Completed UTC daily bars only; exchange-specific derivatives delta proxy, not spot CVD or total-market CVD.
- Liquidazioni: NOT_ACQUIRED; nessuna stima ricavata da endpoint non pertinenti.
- Copertura per venue: Binance FAIL; Bybit FAIL; OKX PASS.

### CVD orario Binance — delta taker aggregato

- Stato: PARTIAL. Hourly Binance kline taker-buy base volume minus inferred taker-sell base volume for rolling 24h/7d/30d windows; not tick-level order-book delta.
| Mercato | Finestra | Delta BTC | Delta / volume % | Volume BTC | Buy BTC | Sell BTC |
|---|---:|---:|---:|---:|---:|---:|
| Spot BTCUSDT | 24h | -3,830.48 | -9.78% | 39,178.09 | 17,673.80 | 21,504.28 |
| Spot BTCUSDT | 7d | -11,645.56 | -2.47% | 470,545.11 | 229,449.78 | 241,095.33 |
| Spot BTCUSDT | 30d | -16,424.48 | -1.50% | 1,094,538.97 | 539,057.24 | 555,481.72 |
| Futures BTCUSDT | 24h | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 7d | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 30d | n/d | n/d% | n/d | n/d | n/d |

### Opzioni Deribit

- Stato: PARTIAL; open interest con ritardo provider di 8 ore.
- OI call/put: 274,114.5000 / 214,944.7000 BTC.
- Put/call OI: 0.7841.
- Put/call volume USD 24h: 2.6951.

| Scadenza | DTE | ATM IV % | OI call BTC | OI put BTC |
|---|---:|---:|---:|---:|
| 2026-12-11 | 1 | 77.86 | 19,195.60 | 17,255.70 |
| 2026-12-12 | 2 | 78.93 | 477.60 | 1,482.10 |
| 2026-12-13 | 3 | 70.15 | 268.20 | 471.10 |
| 2026-12-14 | 4 | 69.95 | 29.10 | 46.10 |
| 2026-12-18 | 8 | 73.44 | 16,022.20 | 9,709.40 |
| 2026-12-25 | 15 | 70.98 | 116,026.90 | 87,965.90 |
| 2027-01-01 | 22 | 68.01 | 5.90 | 2.60 |
| 2027-01-29 | 50 | 66.66 | 33,980.10 | 30,430.80 |
| 2027-02-26 | 78 | 63.65 | 8,124.80 | 7,910.20 |
| 2027-03-26 | 106 | 62.49 | 42,726.50 | 27,270.50 |
| 2027-06-25 | 197 | 60.34 | 17,912.70 | 13,925.60 |
| 2027-09-24 | 288 | 59.94 | 19,344.90 | 18,474.70 |

| Scadenza | 25Δ put IV % | 25Δ call IV % | Put-call skew vol points |
|---|---:|---:|---:|
| 2026-12-11 | n/d | n/d | n/d |
| 2026-12-12 | n/d | n/d | n/d |
| 2026-12-13 | n/d | 63.54 | n/d |
| 2026-12-14 | n/d | n/d | n/d |
- Gamma/dealer positioning: NOT_IDENTIFIABLE; Public open interest and option Greeks do not reveal whether dealers are net long or short; no dealer-side sign is inferred.

### ETF spot Bitcoin USA

- Stato: PASS; dati aggiornati al 2026-12-09 (circa 1 sessioni USA di ritardo).
- Flusso ultima sessione: 177,114,317.85 USD.
- AUM totale ultima sessione: 58,719,278,259.53 USD.
- Flusso cumulativo dalla partenza: 50,262,893,938.75 USD.
- Flusso ultime 21 sessioni: -5,287,224,529.98 USD.
- Flusso ultime 30 sessioni: -7,258,968,079.09 USD.
- Fonte/licenza: The Commoner Bitcoin ETF Tracker by TFTC, tftc.io/bitcoin-etf-flows / https://creativecommons.org/licenses/by/4.0/.

## 4. Macro e mercati USA

| Serie | Periodo osservato | Freschezza fino | Valore | Unità | Stato | Recuperato UTC | Fonte / metodo |
|---|---|---|---:|---|---|---|---|
| DGS2 — US Treasury 2Y yield | 2026-12-09 | 2026-12-09 | 4.7800 | percent | PASS | 2026-12-10T17:26:36.745889+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| DGS10 — US Treasury 10Y yield | 2026-12-09 | 2026-12-09 | 4.9200 | percent | PASS | 2026-12-10T17:26:36.656735+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| VIXCLS — CBOE VIX | 2026-12-09 | 2026-12-09 | 20.7300 | index points | PASS | 2026-12-10T17:29:37.642980+00:00 | Cboe official historical daily VIX close; independent of FRED transport |

Feed macro non acquisiti: {'DFII10': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DFII10&cosd=2025-12-10&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'FEDFUNDS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=FEDFUNDS&cosd=2021-12-11&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'CPIAUCSL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=CPIAUCSL&cosd=2021-12-11&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PCEPILFE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PCEPILFE&cosd=2021-12-11&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'UNRATE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=UNRATE&cosd=2021-12-11&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PAYEMS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PAYEMS&cosd=2021-12-11&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'DTWEXBGS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DTWEXBGS&cosd=2025-12-10&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'WALCL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL&cosd=2025-12-10&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'RRPONTSYD': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=RRPONTSYD&cosd=2025-12-10&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NFCI': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NFCI&cosd=2025-12-10&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'SP500': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=SP500&cosd=2025-12-10&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NASDAQCOM': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NASDAQCOM&cosd=2025-12-10&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'M2SL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=M2SL&cosd=2021-12-11&coed=2026-12-10 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))'}

## 5. Ciclo Bitcoin — confronto post-halving

- Stato: PASS; fonte: Bitstamp BTC/USD daily OHLCV; same venue and quote currency.
- Orizzonte corrente: 963 sessioni dal 20 aprile 2024.
- Limite: Descriptive comparison at the same elapsed days after halving; sample is small, cycles are structurally different, and this is not a timing forecast.
| Ciclo | Stato | Giorni/sessioni | Rendimento stesso orizzonte | Massimo rendimento | Giorni al picco | Drawdown massimo da picco |
|---|---|---:|---:|---:|---:|---:|
| 2012 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2016 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2020 cycle | PASS | 963 | 93.69% | 688.14% | 546 | -76.66% |
| 2024 cycle (current) | PASS | 963 | -22.40% | 91.92% | 534 | -65.50% |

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
- 2026-12-10T16:45:00+00:00 — Federal Reserve — Agencies issue final rules to modernize the regulatory capital framework and maintain the strength of the banking system [regulatory] — https://www.federalreserve.gov/newsevents/pressreleases/bcreg20261210a.htm
- 2026-12-10T14:57:00+00:00 — SEC — SEC Proposes Amendments to Modernize Investment Adviser Recordkeeping Rule and Address Off-Channel Communications by Investment Advisers, Broker-Dealers, and Other Registrants [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-127-sec-proposes-amendments-modernize-investment-adviser-recordkeeping-rule-address-channel
- 2026-12-09T20:45:13+00:00 — White House — President Trump Ends Biden’s Race-Based Contracting Racket [regulatory] — https://www.whitehouse.gov/releases/2026/12/president-trump-ends-bidens-race-based-contracting-racket/
- 2026-12-09T20:15:56+00:00 — White House — Congressional Bills H.R. 973, H.R. 1190, H.R. 2478, H.R. 5235, H.R. 9496, and H.R. 1155 Signed into Law [macro_monetary] — https://www.whitehouse.gov/briefings-statements/2026/12/congressional-bills-h-r-973-h-r-1190-h-r-2478-h-r-5235-h-r-9496-and-h-r-1155-signed-into-law/
- 2026-12-09T19:00:00+00:00 — Federal Reserve — Federal Reserve issues FOMC statement [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm
- 2026-12-09T19:00:00+00:00 — Federal Reserve — Federal Reserve Board and Federal Open Market Committee release economic projections from the December 8-9 FOMC meeting [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209b.htm
- 2026-12-08T14:06:33+00:00 — SEC — SEC Proposes Amendments to Broker-Dealer Financial Responsibility Requirements for Crypto Assets [regulatory, crypto] — https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets
- 2026-12-08T12:10:05+00:00 — SEC — SEC Charges 26 Individuals and 8 Foreign and U.S.-based Entities in Ongoing Cross-Border Effort to Protect American Investors and Markets [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-125-sec-charges-26-individuals-8-foreign-us-based-entities-ongoing-cross-border-effort-protect-american
- 2026-12-07T17:58:00+00:00 — SEC — SEC Charges Recently Extradited Russian National in $40 Million Fake CD Investment Scheme [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-124-sec-charges-recently-extradited-russian-national-40-million-fake-cd-investment-scheme
- 2026-12-07T17:09:00+00:00 — SEC — SEC Charges Co-Founders, Former CFO, and Tennessee-Based Whiskey Company Uncle Nearest for Fraudulently Inflating Millions of Dollars of Revenue to Attract Private Investors [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-123-sec-charges-co-founders-former-cfo-tennessee-based-whiskey-company-uncle-nearest-fraudulently
- 2026-12-04T21:30:00+00:00 — Federal Reserve — Federal Reserve Board announces approval of application by First Bancorp [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/orders20261204a.htm
- 2026-12-04T13:55:00+00:00 — SEC — SEC Charges Nasdaq for Failure to Comply With Listing Rule in Its Review of Microcap IPO Applications [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-122-sec-charges-nasdaq-failure-comply-listing-rule-its-review-microcap-ipo-applications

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
- Forecast maturati/scorati in questo run: 0.
- Probabilità calibrate pubblicate: False.
- Eventuali valori nel ledger sono point forecast sperimentali; non sono probabilità calibrate né segnali operativi.

## 8. Validazione quantitativa

Le metriche seguenti sono diagnostiche sul periodo storico già ispezionato; non sono prova prospettica né PnL eseguibile.

| Orizzonte | N | Zero MAE | Drift MAE | Momentum MAE | Ridge MAE |
|---:|---:|---:|---:|---:|---:|
| 1 sessioni | 362 | 0.016535 | 0.016603 | 0.027622 | 0.016601 |
| 3 sessioni | 360 | 0.030368 | 0.030694 | 0.049637 | 0.030579 |
| 7 sessioni | 356 | 0.047791 | 0.048954 | 0.077284 | 0.048315 |
| 30 sessioni | 333 | 0.122937 | 0.124825 | 0.187053 | 0.126163 |

## 9. Ledger e rischio

- Stato ledger: VERIFIED_IN_WORKSPACE_PENDING_WORKFLOW_COMMIT; eventi prima/dopo: 121 / 125.
- Nuove previsioni: 4; duplicate soppresse: 0; score maturati: 0.
- Campione prospettico: INSUFFICIENT_PROSPECTIVE_EVIDENCE.
- Rischio: paper_only; live trading: False; esposizione teorica: 0.00%.
- Champion congelato: zero-return. Ridge è challenger non promosso.
- Nessun PnL economico o probabilità calibrata è dichiarato.

## 10. Revisione critica e conclusione

- Gate pre-report: PASS; cicli completati: 7; fallimenti bloccanti: [].
- Fattore osservato: Variazione close-to-close = 6.5605 % (Binance spot BTCUSDT, 2026-12-09T00:00:00+00:00).
- Fattore osservato: Ampiezza intraday high-low/open = 9.0213 % (Binance spot BTCUSDT, 2026-12-09T00:00:00+00:00).
- Fattore osservato: Volume rispetto alla mediana precedente = 1.7805 multiplo (Binance spot BTCUSDT, 2026-12-09T00:00:00+00:00).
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

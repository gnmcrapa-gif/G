# BTC Quant Desk — report giornaliero

- Protocollo: **V5.6**
- Stato: **COMPLETE_NOT_PROMOTED**
- Avvio UTC: 2026-12-08T17:02:09.694010+00:00
- Fine UTC: 2026-12-08T17:07:18.691945+00:00
- Commit: `c5569a134303fb26b444c367bfae1c592e4a12a1`
- Workflow run: 48113250219

> I valori di mercato sono distinti tra osservazioni live, snapshot e candele chiuse. USD e USDT non sono convertiti né uniti.

## 1. Acquisizione e qualità dati

| Feed | Stato | Evidenza / dettaglio |
|---|---|---|
| binance_acquisition_and_qa | PASS | righe=3400, gap=0, duplicati=0, ultima candela=2026-12-07T00:00:00+00:00 |
| bitstamp_acquisition_and_qa | PASS | righe=3650, gap=0, duplicati=0, ultima candela=2026-12-07T00:00:00+00:00 |
| coinbase_recent_cross_check | PASS | righe=300, gap=0, duplicati=0, ultima candela=2026-12-07T00:00:00+00:00 |
| kraken_recent_cross_check | PASS | righe=720, gap=0, duplicati=0, ultima candela=2026-12-07T00:00:00+00:00 |
| supplemental_market_context | PARTIAL | PARTIAL |
| walk_forward | SCORED_NOT_PROMOTED | SCORED_NOT_PROMOTED |

## 2. Prezzi spot — ultime candele giornaliere chiuse

| Venue | Strumento | Candela UTC | Close | 1D | 7D | 30D | Range intraday | Vol 1D BTC | Vol 7D BTC | Vol 30D BTC |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Binance | BTCUSDT (USDT) | 2026-12-07T00:00:00+00:00 | 47,428.06 | 2.152% | -20.440% | -37.486% | 6.245% | 47,593.23 | 517,961.42 | 1,040,355.94 |
| Bitstamp | BTC/USD (USD) | 2026-12-07T00:00:00+00:00 | 47,408.34 | 2.161% | -20.374% | -37.413% | 6.230% | 3,812.47 | 33,210.11 | 68,835.22 |

### Quotazioni spot — ultimo scambio osservato

| Venue | Stato | Prezzo | Variazione 24h | Volume base 24h | Timestamp ultimo scambio UTC | Età sec |
|---|---|---:|---:|---:|---|---:|
| Bitstamp_BTCUSD_USD | PASS | 46,360.91 | -2.194% | 2,466.42 BTC | 2026-12-08T17:02:55+00:00 | 1.2 |

### Livelli tecnici descrittivi — non segnali

| Venue | SMA20 | SMA50 | SMA200 | Massimo 20D | Minimo 20D | ATR14 |
|---|---:|---:|---:|---:|---:|---:|
| Binance | 57,023.67 | 68,531.83 | 70,612.44 | 65,002.00 | 40,832.87 | 3,849.39 |
| Bitstamp | 56,947.52 | 68,438.95 | 70,551.10 | 64,936.34 | 40,782.16 | 3,856.35 |

## 3. Copertura dei dati supplementari

| Categoria | Stato | Nota / limite |
|---|---|---|
| spot_ohlcv | PASS | Primary Binance/Bitstamp acquisition is reported separately. |
| spot_live_quotes | PARTIAL |  |
| per_exchange_derivatives | PARTIAL |  |
| options | PARTIAL |  |
| us_spot_etf_flows | STALE |  |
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
- Snapshot acquisito UTC: 2026-12-08T17:03:14.437473+00:00.
- Ultimo prezzo: 46,350.30 USDT (ticker 2026-12-08T17:03:12.570000+00:00).
- Volume 24h: 153,725.36 BTC (15,372,535.79 contratti).
- Open interest snapshot: 31,269.63 BTC (1,450,454,124 USD; snapshot 2026-12-08T17:03:13.591000+00:00).
- OI storico giornaliero UTC: 1D -8.08%; 7D -5.53%; 30D -7.61% (ultimo punto 2026-12-08T00:00:00+00:00).
- Funding previsto per il prossimo settlement (2026-12-09T00:00:00+00:00): 0.00003677 (frazione per intervallo).
- Ultimo funding effettivamente settled: 0.00000559 al 2026-12-08T16:00:00+00:00 (stato settled).
- Settlement successivo dopo il periodo corrente: 2026-12-09T08:00:00+00:00.
- Storico funding: 100 settlement acquisiti.
- Delta taker futures BTC (buy − sell, barre UTC chiuse): 1D 3,717.00 BTC; 7D -25,428.65 BTC; 30D n/d BTC.
- Copertura delta taker: 29 barre UTC complete su 30 scaricate.
- Nota CVD: OKX BTC-USDT perpetual contract taker volume in BTC; buy minus sell. Completed UTC daily bars only; exchange-specific derivatives delta proxy, not spot CVD or total-market CVD.
- Liquidazioni: NOT_ACQUIRED; nessuna stima ricavata da endpoint non pertinenti.
- Copertura per venue: Binance FAIL; Bybit FAIL; OKX PASS.

### CVD orario Binance — delta taker aggregato

- Stato: PARTIAL. Hourly Binance kline taker-buy base volume minus inferred taker-sell base volume for rolling 24h/7d/30d windows; not tick-level order-book delta.
| Mercato | Finestra | Delta BTC | Delta / volume % | Volume BTC | Buy BTC | Sell BTC |
|---|---:|---:|---:|---:|---:|---:|
| Spot BTCUSDT | 24h | -2,739.63 | -9.47% | 28,924.40 | 13,092.38 | 15,832.02 |
| Spot BTCUSDT | 7d | -7,216.39 | -1.39% | 519,127.89 | 255,955.75 | 263,172.14 |
| Spot BTCUSDT | 30d | -11,832.66 | -1.12% | 1,056,468.24 | 522,317.79 | 534,150.45 |
| Futures BTCUSDT | 24h | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 7d | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 30d | n/d | n/d% | n/d | n/d | n/d |

### Opzioni Deribit

- Stato: PARTIAL; open interest con ritardo provider di 8 ore.
- OI call/put: 265,210.9000 / 205,943.6000 BTC.
- Put/call OI: 0.7765.
- Put/call volume USD 24h: 2.3864.

| Scadenza | DTE | ATM IV % | OI call BTC | OI put BTC |
|---|---:|---:|---:|---:|
| 2026-12-09 | 1 | 84.27 | 950.50 | 737.90 |
| 2026-12-10 | 2 | 91.08 | 505.70 | 393.80 |
| 2026-12-11 | 3 | 92.36 | 18,676.50 | 15,345.10 |
| 2026-12-12 | 4 | 90.32 | 2.70 | 11.80 |
| 2026-12-18 | 10 | 83.62 | 13,986.80 | 7,792.90 |
| 2026-12-25 | 17 | 78.46 | 115,161.30 | 88,191.10 |
| 2027-01-29 | 52 | 70.95 | 31,380.70 | 30,021.90 |
| 2027-02-26 | 80 | 68.60 | 6,896.00 | 6,264.90 |
| 2027-03-26 | 108 | 67.47 | 41,045.00 | 26,196.80 |
| 2027-06-25 | 199 | 64.69 | 17,427.00 | 12,687.50 |
| 2027-09-24 | 290 | 63.07 | 19,178.70 | 18,299.90 |

| Scadenza | 25Δ put IV % | 25Δ call IV % | Put-call skew vol points |
|---|---:|---:|---:|
| 2026-12-09 | n/d | n/d | n/d |
| 2026-12-10 | n/d | n/d | n/d |
| 2026-12-11 | n/d | n/d | n/d |
| 2026-12-12 | 111.21 | n/d | n/d |
- Gamma/dealer positioning: NOT_IDENTIFIABLE; Public open interest and option Greeks do not reveal whether dealers are net long or short; no dealer-side sign is inferred.

### ETF spot Bitcoin USA

- Stato: STALE; dati aggiornati al 2026-12-04 (circa 2 sessioni USA di ritardo).
- Flusso ultima sessione: -535,599,577.09 USD.
- AUM totale ultima sessione: 56,037,941,070.57 USD.
- Flusso cumulativo dalla partenza: 49,453,769,367.22 USD.
- Flusso ultime 21 sessioni: -7,139,551,577.47 USD.
- Flusso ultime 30 sessioni: -7,919,691,518.43 USD.
- Fonte/licenza: The Commoner Bitcoin ETF Tracker by TFTC, tftc.io/bitcoin-etf-flows / https://creativecommons.org/licenses/by/4.0/.

## 4. Macro e mercati USA

| Serie | Periodo osservato | Freschezza fino | Valore | Unità | Stato | Recuperato UTC | Fonte / metodo |
|---|---|---|---:|---|---|---|---|
| DGS2 — US Treasury 2Y yield | 2026-12-07 | 2026-12-07 | 4.7900 | percent | PASS | 2026-12-08T17:04:17.678393+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| DGS10 — US Treasury 10Y yield | 2026-12-07 | 2026-12-07 | 5.0100 | percent | PASS | 2026-12-08T17:04:17.768904+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| VIXCLS — CBOE VIX | 2026-12-07 | 2026-12-07 | 23.2600 | index points | PASS | 2026-12-08T17:07:18.419330+00:00 | Cboe official historical daily VIX close; independent of FRED transport |

Feed macro non acquisiti: {'DFII10': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DFII10&cosd=2025-12-08&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'FEDFUNDS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=FEDFUNDS&cosd=2021-12-09&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'CPIAUCSL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=CPIAUCSL&cosd=2021-12-09&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PCEPILFE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PCEPILFE&cosd=2021-12-09&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'UNRATE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=UNRATE&cosd=2021-12-09&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PAYEMS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PAYEMS&cosd=2021-12-09&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'DTWEXBGS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DTWEXBGS&cosd=2025-12-08&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'WALCL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL&cosd=2025-12-08&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'RRPONTSYD': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=RRPONTSYD&cosd=2025-12-08&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NFCI': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NFCI&cosd=2025-12-08&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'SP500': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=SP500&cosd=2025-12-08&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NASDAQCOM': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NASDAQCOM&cosd=2025-12-08&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'M2SL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=M2SL&cosd=2021-12-09&coed=2026-12-08 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))'}

## 5. Ciclo Bitcoin — confronto post-halving

- Stato: PASS; fonte: Bitstamp BTC/USD daily OHLCV; same venue and quote currency.
- Orizzonte corrente: 961 sessioni dal 20 aprile 2024.
- Limite: Descriptive comparison at the same elapsed days after halving; sample is small, cycles are structurally different, and this is not a timing forecast.
| Ciclo | Stato | Giorni/sessioni | Rendimento stesso orizzonte | Massimo rendimento | Giorni al picco | Drawdown massimo da picco |
|---|---|---:|---:|---:|---:|---:|
| 2012 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2016 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2020 cycle | PASS | 961 | 92.95% | 688.14% | 546 | -76.66% |
| 2024 cycle (current) | PASS | 961 | -27.05% | 91.92% | 534 | -65.50% |

## 6. Eventi, regolamentazione e geopolitica — feed descrittivi

- Stato: PARTIAL. Headlines and keyword tags are descriptive only; no sentiment, event-impact score or trading signal is inferred.
| Fonte | Stato | Acquisiti | Rilevanti nel report |
|---|---|---:|---:|
| Federal Reserve | PASS | 20 | 10 |
| SEC | PASS | 25 | 15 |
| White House | PASS | 30 | 0 |
| ECB | PASS | 15 | 5 |
| CFTC | NOT_CONFIGURED | n/d | 0 |
| GDELT | FAIL | n/d | 0 |
- 2026-12-08T14:06:33+00:00 — SEC — SEC Proposes Amendments to Broker-Dealer Financial Responsibility Requirements for Crypto Assets [regulatory, crypto] — https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets
- 2026-12-08T12:10:05+00:00 — SEC — SEC Charges 26 Individuals and 8 Foreign and U.S.-based Entities in Ongoing Cross-Border Effort to Protect American Investors and Markets [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-125-sec-charges-26-individuals-8-foreign-us-based-entities-ongoing-cross-border-effort-protect-american
- 2026-12-07T17:58:00+00:00 — SEC — SEC Charges Recently Extradited Russian National in $40 Million Fake CD Investment Scheme [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-124-sec-charges-recently-extradited-russian-national-40-million-fake-cd-investment-scheme
- 2026-12-07T17:09:00+00:00 — SEC — SEC Charges Co-Founders, Former CFO, and Tennessee-Based Whiskey Company Uncle Nearest for Fraudulently Inflating Millions of Dollars of Revenue to Attract Private Investors [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-123-sec-charges-co-founders-former-cfo-tennessee-based-whiskey-company-uncle-nearest-fraudulently
- 2026-12-04T21:30:00+00:00 — Federal Reserve — Federal Reserve Board announces approval of application by First Bancorp [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/orders20261204a.htm
- 2026-12-04T13:55:00+00:00 — SEC — SEC Charges Nasdaq for Failure to Comply With Listing Rule in Its Review of Microcap IPO Applications [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-122-sec-charges-nasdaq-failure-comply-listing-rule-its-review-microcap-ipo-applications
- 2026-12-04T11:47:02+00:00 — SEC — SEC Charges Freedom Holding Corp. and CEO Timur Turlov with Fraud [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-121-sec-charges-freedom-holding-corp-ceo-timur-turlov-fraud
- 2026-12-04T08:15:00+00:00 — ECB — Boris Vujčić: The AI opportunity for the euro area and the ECB [macro_monetary] — https://www.ecb.europa.eu//press/key/date/2026/html/ecb.sp261204~b7cc128979.en.html
- 2026-12-02T18:15:00+00:00 — SEC — SEC Publishes Guidance Regarding Proxy Voting Responsibilities for Investment Advisers [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-120-sec-publishes-guidance-regarding-proxy-voting-responsibilities-investment-advisers
- 2026-12-02T15:00:00+00:00 — ECB — Philip R. Lane: The euro yield curve: 2026 versus 2019 [macro_monetary] — https://www.ecb.europa.eu//press/key/date/2026/html/ecb.sp261202_1~29936d0754.en.html
- 2026-12-02T09:00:00+00:00 — ECB — ECB publishes new digital euro progress report [macro_monetary] — https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261202~8d3afd2a05.en.html
- 2026-12-01T21:00:52+00:00 — SEC — SEC Charges Morgan Stanley Entities with Security-Based Swap Reporting Violations [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-119-sec-charges-morgan-stanley-entities-security-based-swap-reporting-violations

## 7. Fatti, interpretazioni, ipotesi e previsioni

### FATTI
- binance_acquisition_and_qa: PASS.
- bitstamp_acquisition_and_qa: PASS.
- coinbase_recent_cross_check: PASS.
- kraken_recent_cross_check: PASS.
- supplemental_market_context: PARTIAL.
- walk_forward: SCORED_NOT_PROMOTED.
- Le metriche storiche sono diagnostiche di continuità, non prove prospettiche.
- Il ledger prospettico conteggia esclusivamente eventi SCORE maturati.
- Supplemental feed spot_ohlcv: PASS.
- Supplemental feed spot_live_quotes: PARTIAL.
- Supplemental feed per_exchange_derivatives: PARTIAL.
- Supplemental feed options: PARTIAL.
- Supplemental feed us_spot_etf_flows: STALE.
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
- Forecast maturati/scorati in questo run: 16.
- Probabilità calibrate pubblicate: False.
- Eventuali valori nel ledger sono point forecast sperimentali; non sono probabilità calibrate né segnali operativi.

## 8. Validazione quantitativa

Le metriche seguenti sono diagnostiche sul periodo storico già ispezionato; non sono prova prospettica né PnL eseguibile.

| Orizzonte | N | Zero MAE | Drift MAE | Momentum MAE | Ridge MAE |
|---:|---:|---:|---:|---:|---:|
| 1 sessioni | 362 | 0.016505 | 0.016572 | 0.027543 | 0.016549 |
| 3 sessioni | 360 | 0.030119 | 0.030476 | 0.049254 | 0.030279 |
| 7 sessioni | 356 | 0.046828 | 0.047989 | 0.076805 | 0.047376 |
| 30 sessioni | 333 | 0.120246 | 0.122155 | 0.186157 | 0.123455 |

## 9. Ledger e rischio

- Stato ledger: VERIFIED_IN_WORKSPACE_PENDING_WORKFLOW_COMMIT; eventi prima/dopo: 96 / 116.
- Nuove previsioni: 4; duplicate soppresse: 0; score maturati: 16.
- Campione prospettico: INSUFFICIENT_PROSPECTIVE_EVIDENCE.
- Rischio: paper_only; live trading: False; esposizione teorica: 0.00%.
- Champion congelato: zero-return. Ridge è challenger non promosso.
- Nessun PnL economico o probabilità calibrata è dichiarato.

## 10. Revisione critica e conclusione

- Gate pre-report: PASS; cicli completati: 7; fallimenti bloccanti: [].
- Fattore osservato: Variazione close-to-close = 2.1524 % (Binance spot BTCUSDT, 2026-12-07T00:00:00+00:00).
- Fattore osservato: Ampiezza intraday high-low/open = 6.2449 % (Binance spot BTCUSDT, 2026-12-07T00:00:00+00:00).
- Fattore osservato: Volume rispetto alla mediana precedente = 2.2171 multiplo (Binance spot BTCUSDT, 2026-12-07T00:00:00+00:00).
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

# BTC Quant Desk — report giornaliero

- Protocollo: **V5.6**
- Stato: **COMPLETE_NOT_PROMOTED**
- Avvio UTC: 2026-12-09T17:22:45.438868+00:00
- Fine UTC: 2026-12-09T17:27:58.533279+00:00
- Commit: `bbc0be807e477cfd3ae307a21bbf2e41776050c8`
- Workflow run: 48360815691

> I valori di mercato sono distinti tra osservazioni live, snapshot e candele chiuse. USD e USDT non sono convertiti né uniti.

## 1. Acquisizione e qualità dati

| Feed | Stato | Evidenza / dettaglio |
|---|---|---|
| binance_acquisition_and_qa | PASS | righe=3401, gap=0, duplicati=0, ultima candela=2026-12-08T00:00:00+00:00 |
| bitstamp_acquisition_and_qa | PASS | righe=3650, gap=0, duplicati=0, ultima candela=2026-12-08T00:00:00+00:00 |
| coinbase_recent_cross_check | PASS | righe=300, gap=0, duplicati=0, ultima candela=2026-12-08T00:00:00+00:00 |
| kraken_recent_cross_check | PASS | righe=720, gap=0, duplicati=0, ultima candela=2026-12-08T00:00:00+00:00 |
| supplemental_market_context | PASS | PASS |
| walk_forward | SCORED_NOT_PROMOTED | SCORED_NOT_PROMOTED |

## 2. Prezzi spot — ultime candele giornaliere chiuse

| Venue | Strumento | Candela UTC | Close | 1D | 7D | 30D | Range intraday | Vol 1D BTC | Vol 7D BTC | Vol 30D BTC |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Binance | BTCUSDT (USDT) | 2026-12-08T00:00:00+00:00 | 47,328.08 | -0.211% | -20.719% | -36.771% | 4.168% | 25,943.59 | 520,476.77 | 1,056,841.87 |
| Bitstamp | BTC/USD (USD) | 2026-12-08T00:00:00+00:00 | 47,287.13 | -0.256% | -20.693% | -36.733% | 4.195% | 2,160.53 | 33,974.07 | 69,806.34 |

### Quotazioni spot — ultimo scambio osservato

| Venue | Stato | Prezzo | Variazione 24h | Volume base 24h | Timestamp ultimo scambio UTC | Età sec |
|---|---|---:|---:|---:|---|---:|
| Bitstamp_BTCUSD_USD | PASS | 50,789.15 | 7.410% | 3,141.93 BTC | 2026-12-09T17:23:34+00:00 | 1.2 |

### Livelli tecnici descrittivi — non segnali

| Venue | SMA20 | SMA50 | SMA200 | Massimo 20D | Minimo 20D | ATR14 |
|---|---:|---:|---:|---:|---:|---:|
| Binance | 56,236.67 | 67,839.62 | 70,471.38 | 64,603.12 | 40,832.87 | 3,715.65 |
| Bitstamp | 56,163.06 | 67,747.89 | 70,410.28 | 64,504.62 | 40,782.16 | 3,722.94 |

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
| geopolitical_regulatory_news | PASS | Headlines and keyword tags are descriptive only; no sentiment, event-impact score or trading signal is inferred. |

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
- Snapshot acquisito UTC: 2026-12-09T17:23:54.041651+00:00.
- Ultimo prezzo: 50,786.10 USDT (ticker 2026-12-09T17:23:52.687000+00:00).
- Volume 24h: 193,607.10 BTC (19,360,710.01 contratti).
- Open interest snapshot: 32,715.92 BTC (1,661,055,921 USD; snapshot 2026-12-09T17:23:53.084000+00:00).
- OI storico giornaliero UTC: 1D 6.67%; 7D -3.36%; 30D -5.82% (ultimo punto 2026-12-09T00:00:00+00:00).
- Funding previsto per il prossimo settlement (2026-12-10T00:00:00+00:00): -0.00008042 (frazione per intervallo).
- Ultimo funding effettivamente settled: -0.00003777 al 2026-12-09T16:00:00+00:00 (stato settled).
- Settlement successivo dopo il periodo corrente: 2026-12-10T08:00:00+00:00.
- Storico funding: 100 settlement acquisiti.
- Delta taker futures BTC (buy − sell, barre UTC chiuse): 1D 91.72 BTC; 7D -26,704.89 BTC; 30D n/d BTC.
- Copertura delta taker: 29 barre UTC complete su 30 scaricate.
- Nota CVD: OKX BTC-USDT perpetual contract taker volume in BTC; buy minus sell. Completed UTC daily bars only; exchange-specific derivatives delta proxy, not spot CVD or total-market CVD.
- Liquidazioni: NOT_ACQUIRED; nessuna stima ricavata da endpoint non pertinenti.
- Copertura per venue: Binance FAIL; Bybit FAIL; OKX PASS.

### CVD orario Binance — delta taker aggregato

- Stato: PARTIAL. Hourly Binance kline taker-buy base volume minus inferred taker-sell base volume for rolling 24h/7d/30d windows; not tick-level order-book delta.
| Mercato | Finestra | Delta BTC | Delta / volume % | Volume BTC | Buy BTC | Sell BTC |
|---|---:|---:|---:|---:|---:|---:|
| Spot BTCUSDT | 24h | 793.59 | 2.44% | 32,569.00 | 16,681.29 | 15,887.70 |
| Spot BTCUSDT | 7d | -8,931.09 | -1.68% | 533,186.14 | 262,127.53 | 271,058.62 |
| Spot BTCUSDT | 30d | -11,981.30 | -1.12% | 1,070,175.41 | 529,097.05 | 541,078.35 |
| Futures BTCUSDT | 24h | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 7d | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 30d | n/d | n/d% | n/d | n/d | n/d |

### Opzioni Deribit

- Stato: PARTIAL; open interest con ritardo provider di 8 ore.
- OI call/put: 268,878.5000 / 209,118.5000 BTC.
- Put/call OI: 0.7777.
- Put/call volume USD 24h: 1.1474.

| Scadenza | DTE | ATM IV % | OI call BTC | OI put BTC |
|---|---:|---:|---:|---:|
| 2026-12-10 | 1 | 85.91 | 1,262.90 | 1,126.80 |
| 2026-12-11 | 2 | 79.93 | 19,340.30 | 15,742.60 |
| 2026-12-12 | 3 | 77.11 | 231.60 | 187.60 |
| 2026-12-13 | 4 | 68.68 | 3.30 | 1.60 |
| 2026-12-18 | 9 | 71.67 | 14,429.70 | 8,383.70 |
| 2026-12-25 | 16 | 67.07 | 116,010.10 | 87,888.80 |
| 2027-01-29 | 51 | 62.54 | 31,834.90 | 29,846.10 |
| 2027-02-26 | 79 | 60.60 | 7,730.50 | 7,218.50 |
| 2027-03-26 | 107 | 59.42 | 41,121.40 | 26,787.60 |
| 2027-06-25 | 198 | 58.28 | 17,599.70 | 13,346.90 |
| 2027-09-24 | 289 | 58.16 | 19,314.10 | 18,588.30 |

| Scadenza | 25Δ put IV % | 25Δ call IV % | Put-call skew vol points |
|---|---:|---:|---:|
| 2026-12-10 | n/d | n/d | n/d |
| 2026-12-11 | n/d | n/d | n/d |
| 2026-12-12 | n/d | n/d | n/d |
| 2026-12-13 | 78.07 | n/d | n/d |
- Gamma/dealer positioning: NOT_IDENTIFIABLE; Public open interest and option Greeks do not reveal whether dealers are net long or short; no dealer-side sign is inferred.

### ETF spot Bitcoin USA

- Stato: PASS; dati aggiornati al 2026-12-08 (circa 1 sessioni USA di ritardo).
- Flusso ultima sessione: 418,131,502.25 USD.
- AUM totale ultima sessione: 55,863,269,118.44 USD.
- Flusso cumulativo dalla partenza: 50,085,779,620.90 USD.
- Flusso ultime 21 sessioni: -5,665,420,777.84 USD.
- Flusso ultime 30 sessioni: -7,260,089,019.94 USD.
- Fonte/licenza: The Commoner Bitcoin ETF Tracker by TFTC, tftc.io/bitcoin-etf-flows / https://creativecommons.org/licenses/by/4.0/.

## 4. Macro e mercati USA

| Serie | Periodo osservato | Freschezza fino | Valore | Unità | Stato | Recuperato UTC | Fonte / metodo |
|---|---|---|---:|---|---|---|---|
| DGS2 — US Treasury 2Y yield | 2026-12-08 | 2026-12-08 | 4.8300 | percent | PASS | 2026-12-09T17:24:57.537703+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| DGS10 — US Treasury 10Y yield | 2026-12-08 | 2026-12-08 | 5.0100 | percent | PASS | 2026-12-09T17:24:57.627143+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| VIXCLS — CBOE VIX | 2026-12-08 | 2026-12-08 | 21.8300 | index points | PASS | 2026-12-09T17:27:58.367085+00:00 | Cboe official historical daily VIX close; independent of FRED transport |

Feed macro non acquisiti: {'DFII10': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DFII10&cosd=2025-12-09&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'FEDFUNDS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=FEDFUNDS&cosd=2021-12-10&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'CPIAUCSL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=CPIAUCSL&cosd=2021-12-10&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PCEPILFE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PCEPILFE&cosd=2021-12-10&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'UNRATE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=UNRATE&cosd=2021-12-10&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PAYEMS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PAYEMS&cosd=2021-12-10&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'DTWEXBGS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DTWEXBGS&cosd=2025-12-09&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'WALCL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL&cosd=2025-12-09&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'RRPONTSYD': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=RRPONTSYD&cosd=2025-12-09&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NFCI': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NFCI&cosd=2025-12-09&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'SP500': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=SP500&cosd=2025-12-09&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NASDAQCOM': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NASDAQCOM&cosd=2025-12-09&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'M2SL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=M2SL&cosd=2021-12-10&coed=2026-12-09 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))'}

## 5. Ciclo Bitcoin — confronto post-halving

- Stato: PASS; fonte: Bitstamp BTC/USD daily OHLCV; same venue and quote currency.
- Orizzonte corrente: 962 sessioni dal 20 aprile 2024.
- Limite: Descriptive comparison at the same elapsed days after halving; sample is small, cycles are structurally different, and this is not a timing forecast.
| Ciclo | Stato | Giorni/sessioni | Rendimento stesso orizzonte | Massimo rendimento | Giorni al picco | Drawdown massimo da picco |
|---|---|---:|---:|---:|---:|---:|
| 2012 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2016 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2020 cycle | PASS | 962 | 93.98% | 688.14% | 546 | -76.66% |
| 2024 cycle (current) | PASS | 962 | -27.24% | 91.92% | 534 | -65.50% |

## 6. Eventi, regolamentazione e geopolitica — feed descrittivi

- Stato: PASS. Headlines and keyword tags are descriptive only; no sentiment, event-impact score or trading signal is inferred.
| Fonte | Stato | Acquisiti | Rilevanti nel report |
|---|---|---:|---:|
| Federal Reserve | PASS | 20 | 10 |
| SEC | PASS | 25 | 15 |
| White House | PASS | 30 | 0 |
| ECB | PASS | 15 | 5 |
| CFTC | NOT_CONFIGURED | n/d | 0 |
| GDELT | PASS | 50 | 0 |
- 2026-12-09T15:15:00+00:00 — philstar.com — With Duterte in court , Lerma tells ICC of pain seeing killings cheered [regulatory] — https://www.philstar.com/headlines/2026/12/09/2575755/duterte-court-lerma-tells-icc-pain-seeing-killings-cheered
- 2026-12-09T15:15:00+00:00 — oneindia.com — Gadi Eisenkot Gets UTJ Support , Moves Closer To Removing Benjamin Netanyahu As Israel PM [geopolitical] — https://www.oneindia.com/international/gadi-eisenkot-gets-utj-support-moves-closer-to-removing-benjamin-netanyahu-as-israel-pm-8284293.html
- 2026-12-09T15:15:00+00:00 — timesofindia.indiatimes.com — 2028 ambitions , Iran war , Nvidia row : Marco Rubio faces grilling at year - end briefing [geopolitical] — https://timesofindia.indiatimes.com/world/us/2028-ambitions-iran-war-nvidia-row-marco-rubio-faces-grilling-at-year-end-briefing/articleshow/136596309.cms
- 2026-12-09T15:15:00+00:00 — thedailybeast.com — Donald Trump Jr .  Awesome  Prediction for Truth Social Backfires as Bitcoin Prices Slump [crypto] — https://www.thedailybeast.com/donald-trump-jrs-awesome-prediction-for-truth-social-backfires-as-bitcoin-prices-slump
- 2026-12-08T14:06:33+00:00 — SEC — SEC Proposes Amendments to Broker-Dealer Financial Responsibility Requirements for Crypto Assets [regulatory, crypto] — https://www.sec.gov/newsroom/press-releases/2026-126-sec-proposes-amendments-broker-dealer-financial-responsibility-requirements-crypto-assets
- 2026-12-08T12:10:05+00:00 — SEC — SEC Charges 26 Individuals and 8 Foreign and U.S.-based Entities in Ongoing Cross-Border Effort to Protect American Investors and Markets [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-125-sec-charges-26-individuals-8-foreign-us-based-entities-ongoing-cross-border-effort-protect-american
- 2026-12-07T17:58:00+00:00 — SEC — SEC Charges Recently Extradited Russian National in $40 Million Fake CD Investment Scheme [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-124-sec-charges-recently-extradited-russian-national-40-million-fake-cd-investment-scheme
- 2026-12-07T17:09:00+00:00 — SEC — SEC Charges Co-Founders, Former CFO, and Tennessee-Based Whiskey Company Uncle Nearest for Fraudulently Inflating Millions of Dollars of Revenue to Attract Private Investors [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-123-sec-charges-co-founders-former-cfo-tennessee-based-whiskey-company-uncle-nearest-fraudulently
- 2026-12-04T21:30:00+00:00 — Federal Reserve — Federal Reserve Board announces approval of application by First Bancorp [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/orders20261204a.htm
- 2026-12-04T13:55:00+00:00 — SEC — SEC Charges Nasdaq for Failure to Comply With Listing Rule in Its Review of Microcap IPO Applications [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-122-sec-charges-nasdaq-failure-comply-listing-rule-its-review-microcap-ipo-applications
- 2026-12-04T11:47:02+00:00 — SEC — SEC Charges Freedom Holding Corp. and CEO Timur Turlov with Fraud [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-121-sec-charges-freedom-holding-corp-ceo-timur-turlov-fraud
- 2026-12-04T08:15:00+00:00 — ECB — Boris Vujčić: The AI opportunity for the euro area and the ECB [macro_monetary] — https://www.ecb.europa.eu//press/key/date/2026/html/ecb.sp261204~b7cc128979.en.html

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
- Supplemental feed geopolitical_regulatory_news: PASS.
- Il confronto dei cicli post-halving è descrittivo e usa la stessa venue/quote e lo stesso orizzonte temporale.
### INTERPRETAZIONI
- Zero-return ha la MAE più bassa in tutti gli orizzonti storici confrontati.
- Ridge resta challenger non promosso; nessuna conclusione economica è autorizzata.
### IPOTESI
- Volume normalizzato e geometria delle candele potrebbero aggiungere informazione oltre le feature price-only. — stato: PROPOSED_NOT_RUN; esperimento: V5.6-OHLCV-001.
### FORECAST
- Point forecast emessi in questo run: 4.
- Forecast maturati/scorati in questo run: 1.
- Probabilità calibrate pubblicate: False.
- Eventuali valori nel ledger sono point forecast sperimentali; non sono probabilità calibrate né segnali operativi.

## 8. Validazione quantitativa

Le metriche seguenti sono diagnostiche sul periodo storico già ispezionato; non sono prova prospettica né PnL eseguibile.

| Orizzonte | N | Zero MAE | Drift MAE | Momentum MAE | Ridge MAE |
|---:|---:|---:|---:|---:|---:|
| 1 sessioni | 362 | 0.016544 | 0.016607 | 0.027618 | 0.016600 |
| 3 sessioni | 360 | 0.030161 | 0.030502 | 0.049437 | 0.030339 |
| 7 sessioni | 356 | 0.047320 | 0.048481 | 0.077200 | 0.047857 |
| 30 sessioni | 333 | 0.121606 | 0.123504 | 0.186672 | 0.124840 |

## 9. Ledger e rischio

- Stato ledger: VERIFIED_IN_WORKSPACE_PENDING_WORKFLOW_COMMIT; eventi prima/dopo: 116 / 121.
- Nuove previsioni: 4; duplicate soppresse: 0; score maturati: 1.
- Campione prospettico: INSUFFICIENT_PROSPECTIVE_EVIDENCE.
- Rischio: paper_only; live trading: False; esposizione teorica: 0.00%.
- Champion congelato: zero-return. Ridge è challenger non promosso.
- Nessun PnL economico o probabilità calibrata è dichiarato.

## 10. Revisione critica e conclusione

- Gate pre-report: PASS; cicli completati: 7; fallimenti bloccanti: [].
- Fattore osservato: Variazione close-to-close = -0.2108 % (Binance spot BTCUSDT, 2026-12-08T00:00:00+00:00).
- Fattore osservato: Ampiezza intraday high-low/open = 4.1683 % (Binance spot BTCUSDT, 2026-12-08T00:00:00+00:00).
- Fattore osservato: Volume rispetto alla mediana precedente = 1.1610 multiplo (Binance spot BTCUSDT, 2026-12-08T00:00:00+00:00).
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

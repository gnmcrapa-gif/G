# BTC Quant Desk — report giornaliero

- Protocollo: **V5.6**
- Stato: **COMPLETE_NOT_PROMOTED**
- Avvio UTC: 2026-12-16T22:55:23.695606+00:00
- Fine UTC: 2026-12-16T23:00:29.506948+00:00
- Commit: `712d3f187e37f10dcc717bfb2667e14335921e84`
- Workflow run: 49925894624

> I valori di mercato sono distinti tra osservazioni live, snapshot e candele chiuse. USD e USDT non sono convertiti né uniti.

## 1. Acquisizione e qualità dati

| Feed | Stato | Evidenza / dettaglio |
|---|---|---|
| binance_acquisition_and_qa | PASS | righe=3408, gap=0, duplicati=0, ultima candela=2026-12-15T00:00:00+00:00 |
| bitstamp_acquisition_and_qa | PASS | righe=3650, gap=0, duplicati=0, ultima candela=2026-12-15T00:00:00+00:00 |
| coinbase_recent_cross_check | PASS | righe=300, gap=0, duplicati=0, ultima candela=2026-12-15T00:00:00+00:00 |
| kraken_recent_cross_check | PASS | righe=720, gap=0, duplicati=0, ultima candela=2026-12-15T00:00:00+00:00 |
| supplemental_market_context | PASS | PASS |
| walk_forward | SCORED_NOT_PROMOTED | SCORED_NOT_PROMOTED |

## 2. Prezzi spot — ultime candele giornaliere chiuse

| Venue | Strumento | Candela UTC | Close | 1D | 7D | 30D | Range intraday | Vol 1D BTC | Vol 7D BTC | Vol 30D BTC |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Binance | BTCUSDT (USDT) | 2026-12-15T00:00:00+00:00 | 44,306.35 | -3.135% | -6.385% | -32.203% | 5.488% | 43,175.80 | 200,038.44 | 1,101,798.17 |
| Bitstamp | BTC/USD (USD) | 2026-12-15T00:00:00+00:00 | 44,240.93 | -3.178% | -6.442% | -32.263% | 5.449% | 3,564.90 | 14,160.68 | 70,136.44 |

### Quotazioni spot — ultimo scambio osservato

| Venue | Stato | Prezzo | Variazione 24h | Volume base 24h | Timestamp ultimo scambio UTC | Età sec |
|---|---|---:|---:|---:|---|---:|
| Bitstamp_BTCUSD_USD | PASS | 43,891.09 | -0.795% | 4,202.28 BTC | 2026-12-16T22:56:08+00:00 | 2.5 |

### Livelli tecnici descrittivi — non segnali

| Venue | SMA20 | SMA50 | SMA200 | Massimo 20D | Minimo 20D | ATR14 |
|---|---:|---:|---:|---:|---:|---:|
| Binance | 51,516.83 | 63,013.01 | 69,476.34 | 62,248.91 | 40,832.87 | 3,221.07 |
| Bitstamp | 51,465.21 | 62,931.23 | 69,417.40 | 62,125.00 | 40,782.16 | 3,225.76 |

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
- Snapshot acquisito UTC: 2026-12-16T22:56:23.809930+00:00.
- Ultimo prezzo: 43,935.10 USDT (ticker 2026-12-16T22:56:22.802000+00:00).
- Volume 24h: 212,176.23 BTC (21,217,622.91 contratti).
- Open interest snapshot: 31,995.60 BTC (1,406,011,262 USD; snapshot 2026-12-16T22:56:23.144000+00:00).
- OI storico giornaliero UTC: 1D 6.08%; 7D -0.72%; 30D 4.80% (ultimo punto 2026-12-16T00:00:00+00:00).
- Funding previsto per il prossimo settlement (2026-12-17T00:00:00+00:00): 0.00008557 (frazione per intervallo).
- Ultimo funding effettivamente settled: 0.00006317 al 2026-12-16T16:00:00+00:00 (stato settled).
- Settlement successivo dopo il periodo corrente: 2026-12-17T08:00:00+00:00.
- Storico funding: 100 settlement acquisiti.
- Delta taker futures BTC (buy − sell, barre UTC chiuse): 1D -2,245.00 BTC; 7D -2,358.85 BTC; 30D n/d BTC.
- Copertura delta taker: 29 barre UTC complete su 30 scaricate.
- Nota CVD: OKX BTC-USDT perpetual contract taker volume in BTC; buy minus sell. Completed UTC daily bars only; exchange-specific derivatives delta proxy, not spot CVD or total-market CVD.
- Liquidazioni: NOT_ACQUIRED; nessuna stima ricavata da endpoint non pertinenti.
- Copertura per venue: Binance FAIL; Bybit FAIL; OKX PASS.

### CVD orario Binance — delta taker aggregato

- Stato: PARTIAL. Hourly Binance kline taker-buy base volume minus inferred taker-sell base volume for rolling 24h/7d/30d windows; not tick-level order-book delta.
| Mercato | Finestra | Delta BTC | Delta / volume % | Volume BTC | Buy BTC | Sell BTC |
|---|---:|---:|---:|---:|---:|---:|
| Spot BTCUSDT | 24h | 1,179.25 | 3.29% | 35,816.15 | 18,497.70 | 17,318.45 |
| Spot BTCUSDT | 7d | -3,263.41 | -1.68% | 193,765.69 | 95,251.14 | 98,514.55 |
| Spot BTCUSDT | 30d | -12,207.62 | -1.09% | 1,114,872.39 | 551,332.39 | 563,540.00 |
| Futures BTCUSDT | 24h | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 7d | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 30d | n/d | n/d% | n/d | n/d | n/d |

### Opzioni Deribit

- Stato: PARTIAL; open interest con ritardo provider di 8 ore.
- OI call/put: 273,035.1000 / 221,188.8000 BTC.
- Put/call OI: 0.8101.
- Put/call volume USD 24h: 1.5868.

| Scadenza | DTE | ATM IV % | OI call BTC | OI put BTC |
|---|---:|---:|---:|---:|
| 2026-12-17 | 1 | 70.46 | 1,352.50 | 1,273.40 |
| 2026-12-18 | 2 | 72.42 | 19,619.10 | 14,301.10 |
| 2026-12-19 | 3 | 74.80 | 921.50 | 2,370.50 |
| 2026-12-20 | 4 | 68.99 | 134.00 | 64.60 |
| 2026-12-25 | 9 | 73.69 | 119,323.30 | 91,175.40 |
| 2027-01-01 | 16 | 71.99 | 911.00 | 2,582.20 |
| 2027-01-29 | 44 | 70.76 | 36,616.50 | 34,034.30 |
| 2027-02-26 | 72 | 68.08 | 9,879.40 | 11,948.00 |
| 2027-03-26 | 100 | 66.76 | 44,863.60 | 29,409.80 |
| 2027-06-25 | 191 | 62.84 | 19,260.10 | 15,091.80 |
| 2027-09-24 | 282 | 61.79 | 20,154.10 | 18,937.70 |

| Scadenza | 25Δ put IV % | 25Δ call IV % | Put-call skew vol points |
|---|---:|---:|---:|
| 2026-12-17 | n/d | n/d | n/d |
| 2026-12-18 | n/d | n/d | n/d |
| 2026-12-19 | n/d | n/d | n/d |
| 2026-12-20 | n/d | n/d | n/d |
- Gamma/dealer positioning: NOT_IDENTIFIABLE; Public open interest and option Greeks do not reveal whether dealers are net long or short; no dealer-side sign is inferred.

### ETF spot Bitcoin USA

- Stato: PASS; dati aggiornati al 2026-12-15 (circa 1 sessioni USA di ritardo).
- Flusso ultima sessione: -250,804,207.70 USD.
- AUM totale ultima sessione: 52,619,953,333.63 USD.
- Flusso cumulativo dalla partenza: 49,480,754,645.15 USD.
- Flusso ultime 21 sessioni: -5,205,016,426.28 USD.
- Flusso ultime 30 sessioni: -7,153,561,894.81 USD.
- Fonte/licenza: The Commoner Bitcoin ETF Tracker by TFTC, tftc.io/bitcoin-etf-flows / https://creativecommons.org/licenses/by/4.0/.

## 4. Macro e mercati USA

| Serie | Periodo osservato | Freschezza fino | Valore | Unità | Stato | Recuperato UTC | Fonte / metodo |
|---|---|---|---:|---|---|---|---|
| DGS2 — US Treasury 2Y yield | 2026-12-16 | 2026-12-16 | 4.7100 | percent | PASS | 2026-12-16T22:57:28.712445+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| DGS10 — US Treasury 10Y yield | 2026-12-16 | 2026-12-16 | 4.9000 | percent | PASS | 2026-12-16T22:57:28.620870+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| VIXCLS — CBOE VIX | 2026-12-15 | 2026-12-15 | 25.4000 | index points | PASS | 2026-12-16T23:00:29.164767+00:00 | Cboe official historical daily VIX close; independent of FRED transport |

Feed macro non acquisiti: {'DFII10': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DFII10&cosd=2025-12-16&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'FEDFUNDS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=FEDFUNDS&cosd=2021-12-17&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'CPIAUCSL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=CPIAUCSL&cosd=2021-12-17&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PCEPILFE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PCEPILFE&cosd=2021-12-17&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'UNRATE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=UNRATE&cosd=2021-12-17&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PAYEMS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PAYEMS&cosd=2021-12-17&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'DTWEXBGS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DTWEXBGS&cosd=2025-12-16&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'WALCL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL&cosd=2025-12-16&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'RRPONTSYD': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=RRPONTSYD&cosd=2025-12-16&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NFCI': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NFCI&cosd=2025-12-16&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'SP500': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=SP500&cosd=2025-12-16&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NASDAQCOM': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NASDAQCOM&cosd=2025-12-16&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'M2SL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=M2SL&cosd=2021-12-17&coed=2026-12-16 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))'}

## 5. Ciclo Bitcoin — confronto post-halving

- Stato: PASS; fonte: Bitstamp BTC/USD daily OHLCV; same venue and quote currency.
- Orizzonte corrente: 969 sessioni dal 20 aprile 2024.
- Limite: Descriptive comparison at the same elapsed days after halving; sample is small, cycles are structurally different, and this is not a timing forecast.
| Ciclo | Stato | Giorni/sessioni | Rendimento stesso orizzonte | Massimo rendimento | Giorni al picco | Drawdown massimo da picco |
|---|---|---:|---:|---:|---:|---:|
| 2012 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2016 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2020 cycle | PASS | 969 | 96.29% | 688.14% | 546 | -76.66% |
| 2024 cycle (current) | PASS | 969 | -31.93% | 91.92% | 534 | -65.50% |

## 6. Eventi, regolamentazione e geopolitica — feed descrittivi

- Stato: PARTIAL. Headlines and keyword tags are descriptive only; no sentiment, event-impact score or trading signal is inferred.
| Fonte | Stato | Acquisiti | Rilevanti nel report |
|---|---|---:|---:|
| Federal Reserve | PASS | 20 | 10 |
| SEC | PASS | 25 | 15 |
| White House | PASS | 30 | 3 |
| ECB | PASS | 15 | 5 |
| CFTC | NOT_CONFIGURED | n/d | 0 |
| GDELT | FAIL | n/d | 0 |
- 2026-12-16T14:30:24+00:00 — SEC — SEC Charges Investment Adviser RTW with Repeat Beneficial Ownership Reporting Violations During Contested Director Election [regulatory, geopolitical] — https://www.sec.gov/newsroom/press-releases/2026-134-sec-charges-investment-adviser-rtw-repeat-beneficial-ownership-reporting-violations-during-contested
- 2026-12-16T12:12:03+00:00 — White House — First Lady Melania Trump Secures Historic Legislative Victory as Fostering the Future Act Becomes Federal Law [regulatory] — https://www.whitehouse.gov/briefings-statements/2026/12/first-lady-melania-trump-secures-historic-legislative-victory-as-fostering-the-future-act-becomes-federal-law/
- 2026-12-15T19:34:10+00:00 — White House — Doral Declaration [regulatory] — https://www.whitehouse.gov/presidential-actions/2026/12/doral-declaration/
- 2026-12-15T19:01:01+00:00 — White House — Newsom’s Gutless Mercy-for-Killers Scheme Rebuked by California Supreme Court [regulatory] — https://www.whitehouse.gov/releases/2026/12/newsoms-gutless-mercy-for-killers-scheme-rebuked-by-california-supreme-court/
- 2026-12-15T18:00:14+00:00 — SEC — SEC Hosts Examinations Summit With CFTC, FINRA and NFA [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-133-sec-hosts-examinations-summit-cftc-finra-nfa
- 2026-12-14T16:45:00+00:00 — SEC — SEC Approves 2027 PCAOB Budget and Accounting Support Fee [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-132-sec-approves-2027-pcaob-budget-accounting-support-fee
- 2026-12-14T16:40:00+00:00 — ECB — ECB selects design for new euro banknotes [macro_monetary] — https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261214~b573aaf2f2.en.html
- 2026-12-14T15:00:00+00:00 — ECB — ECB adopts opinions on appointment of its future President and two Executive Board members [macro_monetary] — https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261214_1~0cab69b29f.en.html
- 2026-12-11T19:00:00+00:00 — SEC — SEC Proposes Amendments to Reduce Burdens and Streamline Reporting of Securities Loans, Short Positions [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-131-sec-proposes-amendments-reduce-burdens-streamline-reporting-securities-loans-short-positions
- 2026-12-11T17:39:07+00:00 — SEC — SEC Seeks Candidates for Membership on the Investor Advisory Committee [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-130-sec-seeks-candidates-membership-investor-advisory-committee
- 2026-12-11T16:18:00+00:00 — SEC — SEC Appoints Steven D. Laughton to Second Term on PCAOB [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-129-sec-appoints-steven-d-laughton-second-term-pcaob
- 2026-12-11T16:00:00+00:00 — Federal Reserve — Federal Reserve Board issues enforcement actions with former employee of BancFirst, former employee of Bank of Hawaii, and former employee of Frost Bank [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/enforcement20261211a.htm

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
- Point forecast emessi in questo run: 0.
- Forecast maturati/scorati in questo run: 0.
- Probabilità calibrate pubblicate: False.
- Eventuali valori nel ledger sono point forecast sperimentali; non sono probabilità calibrate né segnali operativi.

## 8. Validazione quantitativa

Le metriche seguenti sono diagnostiche sul periodo storico già ispezionato; non sono prova prospettica né PnL eseguibile.

| Orizzonte | N | Zero MAE | Drift MAE | Momentum MAE | Ridge MAE |
|---:|---:|---:|---:|---:|---:|
| 1 sessioni | 362 | 0.016778 | 0.016834 | 0.027689 | 0.016853 |
| 3 sessioni | 360 | 0.030494 | 0.030803 | 0.049311 | 0.030761 |
| 7 sessioni | 356 | 0.048660 | 0.049779 | 0.077163 | 0.049218 |
| 30 sessioni | 333 | 0.129227 | 0.131666 | 0.188224 | 0.132617 |

## 9. Ledger e rischio

- Stato ledger: VERIFIED_IN_WORKSPACE_PENDING_WORKFLOW_COMMIT; eventi prima/dopo: 154 / 154.
- Nuove previsioni: 0; duplicate soppresse: 4; score maturati: 0.
- Campione prospettico: INSUFFICIENT_PROSPECTIVE_EVIDENCE.
- Rischio: paper_only; live trading: False; esposizione teorica: 0.00%.
- Champion congelato: zero-return. Ridge è challenger non promosso.
- Nessun PnL economico o probabilità calibrata è dichiarato.

## 10. Revisione critica e conclusione

- Gate pre-report: PASS; cicli completati: 7; fallimenti bloccanti: [].
- Fattore osservato: Variazione close-to-close = -3.1348 % (Binance spot BTCUSDT, 2026-12-15T00:00:00+00:00).
- Fattore osservato: Ampiezza intraday high-low/open = 5.4885 % (Binance spot BTCUSDT, 2026-12-15T00:00:00+00:00).
- Fattore osservato: Volume rispetto alla mediana precedente = 1.7294 multiplo (Binance spot BTCUSDT, 2026-12-15T00:00:00+00:00).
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

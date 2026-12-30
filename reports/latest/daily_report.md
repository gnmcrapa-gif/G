# BTC Quant Desk — report giornaliero

- Protocollo: **V5.6**
- Stato: **COMPLETE_NOT_PROMOTED**
- Avvio UTC: 2026-12-30T23:41:36.053798+00:00
- Fine UTC: 2026-12-30T23:46:46.076822+00:00
- Commit: `9e4ea4f5bb3012db43e4a96b71072045d7c37f33`
- Workflow run: 52847137988

> I valori di mercato sono distinti tra osservazioni live, snapshot e candele chiuse. USD e USDT non sono convertiti né uniti.

## 1. Acquisizione e qualità dati

| Feed | Stato | Evidenza / dettaglio |
|---|---|---|
| binance_acquisition_and_qa | PASS | righe=3422, gap=0, duplicati=0, ultima candela=2026-12-29T00:00:00+00:00 |
| bitstamp_acquisition_and_qa | PASS | righe=3650, gap=0, duplicati=0, ultima candela=2026-12-29T00:00:00+00:00 |
| coinbase_recent_cross_check | PASS | righe=300, gap=0, duplicati=0, ultima candela=2026-12-29T00:00:00+00:00 |
| kraken_recent_cross_check | PASS | righe=720, gap=0, duplicati=0, ultima candela=2026-12-29T00:00:00+00:00 |
| supplemental_market_context | PASS | PASS |
| walk_forward | SCORED_NOT_PROMOTED | SCORED_NOT_PROMOTED |

## 2. Prezzi spot — ultime candele giornaliere chiuse

| Venue | Strumento | Candela UTC | Close | 1D | 7D | 30D | Range intraday | Vol 1D BTC | Vol 7D BTC | Vol 30D BTC |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Binance | BTCUSDT (USDT) | 2026-12-29T00:00:00+00:00 | 48,074.98 | -1.937% | 0.086% | -19.892% | 3.191% | 18,623.52 | 145,517.21 | 1,089,068.13 |
| Bitstamp | BTC/USD (USD) | 2026-12-29T00:00:00+00:00 | 48,026.00 | -1.925% | 0.127% | -19.879% | 3.246% | 1,058.59 | 10,061.22 | 76,725.07 |

### Quotazioni spot — ultimo scambio osservato

| Venue | Stato | Prezzo | Variazione 24h | Volume base 24h | Timestamp ultimo scambio UTC | Età sec |
|---|---|---:|---:|---:|---|---:|
| Bitstamp_BTCUSD_USD | PASS | 49,718.75 | 3.525% | 1,437.85 BTC | 2026-12-30T23:42:21+00:00 | 1.7 |

### Livelli tecnici descrittivi — non segnali

| Venue | SMA20 | SMA50 | SMA200 | Massimo 20D | Minimo 20D | ATR14 |
|---|---:|---:|---:|---:|---:|---:|
| Binance | 47,114.76 | 54,548.93 | 68,229.22 | 50,704.68 | 42,507.00 | 2,514.79 |
| Bitstamp | 47,070.08 | 54,488.15 | 68,171.38 | 50,667.33 | 42,455.93 | 2,515.29 |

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
- Snapshot acquisito UTC: 2026-12-30T23:42:41.635810+00:00.
- Ultimo prezzo: 49,736.50 USDT (ticker 2026-12-30T23:42:40.366000+00:00).
- Volume 24h: 136,724.40 BTC (13,672,440.30 contratti).
- Open interest snapshot: 31,801.25 BTC (1,581,587,308 USD; snapshot 2026-12-30T23:42:40.981000+00:00).
- OI storico giornaliero UTC: 1D -6.32%; 7D -2.63%; 30D -5.75% (ultimo punto 2026-12-30T00:00:00+00:00).
- Funding previsto per il prossimo settlement (2026-12-31T00:00:00+00:00): 0.00004022 (frazione per intervallo).
- Ultimo funding effettivamente settled: 0.00003912 al 2026-12-30T16:00:00+00:00 (stato settled).
- Settlement successivo dopo il periodo corrente: 2026-12-31T08:00:00+00:00.
- Storico funding: 100 settlement acquisiti.
- Delta taker futures BTC (buy − sell, barre UTC chiuse): 1D -306.91 BTC; 7D 5,776.87 BTC; 30D n/d BTC.
- Copertura delta taker: 29 barre UTC complete su 30 scaricate.
- Nota CVD: OKX BTC-USDT perpetual contract taker volume in BTC; buy minus sell. Completed UTC daily bars only; exchange-specific derivatives delta proxy, not spot CVD or total-market CVD.
- Liquidazioni: NOT_ACQUIRED; nessuna stima ricavata da endpoint non pertinenti.
- Copertura per venue: Binance FAIL; Bybit FAIL; OKX PASS.

### CVD orario Binance — delta taker aggregato

- Stato: PARTIAL. Hourly Binance kline taker-buy base volume minus inferred taker-sell base volume for rolling 24h/7d/30d windows; not tick-level order-book delta.
| Mercato | Finestra | Delta BTC | Delta / volume % | Volume BTC | Buy BTC | Sell BTC |
|---|---:|---:|---:|---:|---:|---:|
| Spot BTCUSDT | 24h | 212.10 | 1.05% | 20,243.86 | 10,227.98 | 10,015.88 |
| Spot BTCUSDT | 7d | 749.36 | 0.52% | 143,178.43 | 71,963.90 | 71,214.53 |
| Spot BTCUSDT | 30d | -6,074.75 | -0.56% | 1,087,219.89 | 540,572.57 | 546,647.32 |
| Futures BTCUSDT | 24h | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 7d | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 30d | n/d | n/d% | n/d | n/d | n/d |

### Opzioni Deribit

- Stato: PARTIAL; open interest con ritardo provider di 8 ore.
- OI call/put: 182,412.1000 / 145,197.8000 BTC.
- Put/call OI: 0.7960.
- Put/call volume USD 24h: 1.3663.

| Scadenza | DTE | ATM IV % | OI call BTC | OI put BTC |
|---|---:|---:|---:|---:|
| 2026-12-31 | 1 | 51.77 | 1,858.80 | 596.70 |
| 2027-01-01 | 2 | 59.76 | 7,622.60 | 10,068.00 |
| 2027-01-02 | 3 | 58.21 | 264.10 | 246.60 |
| 2027-01-03 | 4 | 52.28 | 47.70 | 89.60 |
| 2027-01-08 | 9 | 56.66 | 5,563.20 | 3,864.80 |
| 2027-01-15 | 16 | 55.86 | 1,616.50 | 2,344.40 |
| 2027-01-29 | 30 | 56.54 | 46,665.20 | 39,413.40 |
| 2027-02-26 | 58 | 56.54 | 15,177.80 | 14,629.50 |
| 2027-03-26 | 86 | 56.51 | 60,335.80 | 34,083.60 |
| 2027-06-25 | 177 | 55.98 | 21,406.70 | 18,753.90 |
| 2027-09-24 | 268 | 55.40 | 21,738.40 | 21,064.50 |
| 2027-12-31 | 366 | 55.92 | 115.30 | 42.80 |

| Scadenza | 25Δ put IV % | 25Δ call IV % | Put-call skew vol points |
|---|---:|---:|---:|
| 2026-12-31 | n/d | n/d | n/d |
| 2027-01-01 | n/d | n/d | n/d |
| 2027-01-02 | n/d | n/d | n/d |
| 2027-01-03 | n/d | n/d | n/d |
- Gamma/dealer positioning: NOT_IDENTIFIABLE; Public open interest and option Greeks do not reveal whether dealers are net long or short; no dealer-side sign is inferred.

### ETF spot Bitcoin USA

- Stato: PASS; dati aggiornati al 2026-12-29 (circa 1 sessioni USA di ritardo).
- Flusso ultima sessione: -12,616,620.92 USD.
- AUM totale ultima sessione: 55,261,385,884.86 USD.
- Flusso cumulativo dalla partenza: 49,265,013,543.00 USD.
- Flusso ultime 21 sessioni: -1,987,574,536.05 USD.
- Flusso ultime 30 sessioni: -5,420,757,528.43 USD.
- Fonte/licenza: The Commoner Bitcoin ETF Tracker by TFTC, tftc.io/bitcoin-etf-flows / https://creativecommons.org/licenses/by/4.0/.

## 4. Macro e mercati USA

| Serie | Periodo osservato | Freschezza fino | Valore | Unità | Stato | Recuperato UTC | Fonte / metodo |
|---|---|---|---:|---|---|---|---|
| DGS2 — US Treasury 2Y yield | 2026-12-30 | 2026-12-30 | 4.8300 | percent | PASS | 2026-12-30T23:43:45.332243+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| DGS10 — US Treasury 10Y yield | 2026-12-30 | 2026-12-30 | 5.0600 | percent | PASS | 2026-12-30T23:43:45.422519+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| VIXCLS — CBOE VIX | 2026-12-29 | 2026-12-29 | 15.5500 | index points | PASS | 2026-12-30T23:46:45.917881+00:00 | Cboe official historical daily VIX close; independent of FRED transport |

Feed macro non acquisiti: {'DFII10': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DFII10&cosd=2025-12-30&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'FEDFUNDS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=FEDFUNDS&cosd=2021-12-31&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'CPIAUCSL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=CPIAUCSL&cosd=2021-12-31&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PCEPILFE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PCEPILFE&cosd=2021-12-31&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'UNRATE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=UNRATE&cosd=2021-12-31&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PAYEMS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PAYEMS&cosd=2021-12-31&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'DTWEXBGS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DTWEXBGS&cosd=2025-12-30&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'WALCL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL&cosd=2025-12-30&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'RRPONTSYD': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=RRPONTSYD&cosd=2025-12-30&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NFCI': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NFCI&cosd=2025-12-30&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'SP500': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=SP500&cosd=2025-12-30&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NASDAQCOM': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NASDAQCOM&cosd=2025-12-30&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'M2SL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=M2SL&cosd=2021-12-31&coed=2026-12-30 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))'}

## 5. Ciclo Bitcoin — confronto post-halving

- Stato: PASS; fonte: Bitstamp BTC/USD daily OHLCV; same venue and quote currency.
- Orizzonte corrente: 983 sessioni dal 20 aprile 2024.
- Limite: Descriptive comparison at the same elapsed days after halving; sample is small, cycles are structurally different, and this is not a timing forecast.
| Ciclo | Stato | Giorni/sessioni | Rendimento stesso orizzonte | Massimo rendimento | Giorni al picco | Drawdown massimo da picco |
|---|---|---:|---:|---:|---:|---:|
| 2012 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2016 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2020 cycle | PASS | 983 | 145.99% | 688.14% | 546 | -76.66% |
| 2024 cycle (current) | PASS | 983 | -26.10% | 91.92% | 534 | -65.50% |

## 6. Eventi, regolamentazione e geopolitica — feed descrittivi

- Stato: PASS. Headlines and keyword tags are descriptive only; no sentiment, event-impact score or trading signal is inferred.
| Fonte | Stato | Acquisiti | Rilevanti nel report |
|---|---|---:|---:|
| Federal Reserve | PASS | 20 | 10 |
| SEC | PASS | 25 | 15 |
| White House | PASS | 30 | 3 |
| ECB | PASS | 15 | 9 |
| CFTC | NOT_CONFIGURED | n/d | 0 |
| GDELT | PASS | 50 | 0 |
- 2026-12-30T23:15:00+00:00 — ghanamma.com — Accra floods : Nana Akomea calls for sanctions against MMDCEs over building in waterways – Ghanamma . com [geopolitical] — https://www.ghanamma.com/2026/12/30/accra-floods-nana-akomea-calls-for-sanctions-against-mmdces-over-building-in-waterways-3/
- 2026-12-30T23:15:00+00:00 — halsteadgazette.co.uk — Ukraine and Russia swap hundreds of prisoners before brief ceasefire begins [geopolitical] — https://www.halsteadgazette.co.uk/news/national/26856121.ukraine-russia-swap-hundreds-prisoners-brief-ceasefire-begins/
- 2026-12-30T23:15:00+00:00 — theprovince.com — Fidelity Investments Canada ULC Announces Final December 2026 Cash Distributions for Fidelity ETFs and ETF Series of Fidelity Mutual Funds [crypto] — https://theprovince.com/press-releases/pr-newswire/fidelity-investments-canada-ulc-announces-final-december-2026-cash-distributions-for-fidelity-etfs-and-etf-series-of-fidelity-mutual-funds/
- 2026-12-30T23:15:00+00:00 — ghanamma.com — Russia and Ukraine swap 350 POWs each ahead of brief New Year ceasefire – Ghanamma . com [geopolitical] — https://www.ghanamma.com/2026/12/30/russia-and-ukraine-swap-350-pows-each-ahead-of-brief-new-year-ceasefire-25/
- 2026-12-30T23:15:00+00:00 — owensoundsuntimes.com — Fidelity Investments Canada ULC Announces Final December 2026 Cash Distributions for Fidelity ETFs and ETF Series of Fidelity Mutual Funds [crypto] — https://www.owensoundsuntimes.com/press-releases/pr-newswire/fidelity-investments-canada-ulc-announces-final-december-2026-cash-distributions-for-fidelity-etfs-and-etf-series-of-fidelity-mutual-funds/
- 2026-12-30T23:15:00+00:00 — abc.net.au — Old school shops hold stories of Bathurst post - war migration [geopolitical] — https://www.abc.net.au/news/2026-12-31/old-school-shops-hold-stories-of-bathurst-post-war-migration/107523944
- 2026-12-30T20:26:20+00:00 — White House — President Trump Signed 103 Congressional Bills Into Law and Issued 3 Vetoes [regulatory] — https://www.whitehouse.gov/briefings-statements/2026/12/president-trump-signed-103-congressional-bills-into-law-and-issued-3-vetoes/
- 2026-12-28T17:19:17+00:00 — White House — President Trump Delivers for Our Nation’s Heroes By Signing The Historic Take Care of America’s Veteran’s Act [regulatory] — https://www.whitehouse.gov/releases/2026/12/president-trump-delivers-for-our-nations-heroes-by-signing-the-historic-take-care-of-americas-veterans-act/
- 2026-12-28T16:57:52+00:00 — White House — Fact Sheet: President Donald J. Trump Signs the Major Richard Star Take Care of America’s Veterans Act into Law [regulatory] — https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-donald-j-trump-signs-the-major-richard-star-take-care-of-americas-veterans-act-into-law/
- 2026-12-21T21:00:00+00:00 — Federal Reserve — Federal Reserve Board announces that its additional capital requirement for the largest and most complex banks will be maintained at 2026 levels through December 31, 2027, until its final rule revising the requirement takes effect [regulatory, macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/bcreg20261221a.htm
- 2026-12-21T16:52:41+00:00 — SEC — SEC Charges Broad Street Capital Markets, Its CEO, and Head Trader, and SRN Advisors and Its Co-Founders in $68 Million Fraud Scheme [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-137-sec-charges-broad-street-capital-markets-its-ceo-head-trader-srn-advisors-its-co-founders-68-million
- 2026-12-21T11:00:00+00:00 — ECB — ECB updates macroprudential policy strategy for banking sector focusing on build-up of releasable capital buffers [macro_monetary] — https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261221_1~3342f1c4a1.en.html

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
- Forecast maturati/scorati in questo run: 4.
- Probabilità calibrate pubblicate: False.
- Eventuali valori nel ledger sono point forecast sperimentali; non sono probabilità calibrate né segnali operativi.

## 8. Validazione quantitativa

Le metriche seguenti sono diagnostiche sul periodo storico già ispezionato; non sono prova prospettica né PnL eseguibile.

| Orizzonte | N | Zero MAE | Drift MAE | Momentum MAE | Ridge MAE |
|---:|---:|---:|---:|---:|---:|
| 1 sessioni | 362 | 0.017343 | 0.017408 | 0.027896 | 0.017422 |
| 3 sessioni | 360 | 0.031559 | 0.031853 | 0.049765 | 0.031830 |
| 7 sessioni | 356 | 0.050087 | 0.051253 | 0.077134 | 0.050633 |
| 30 sessioni | 333 | 0.139033 | 0.142784 | 0.184951 | 0.142079 |

## 9. Ledger e rischio

- Stato ledger: VERIFIED_IN_WORKSPACE_PENDING_WORKFLOW_COMMIT; eventi prima/dopo: 251 / 259.
- Nuove previsioni: 4; duplicate soppresse: 0; score maturati: 4.
- Campione prospettico: INSUFFICIENT_PROSPECTIVE_EVIDENCE.
- Rischio: paper_only; live trading: False; esposizione teorica: 0.00%.
- Champion congelato: zero-return. Ridge è challenger non promosso.
- Nessun PnL economico o probabilità calibrata è dichiarato.

## 10. Revisione critica e conclusione

- Gate pre-report: PASS; cicli completati: 7; fallimenti bloccanti: [].
- Fattore osservato: Variazione close-to-close = -1.9365 % (Binance spot BTCUSDT, 2026-12-29T00:00:00+00:00).
- Fattore osservato: Ampiezza intraday high-low/open = 3.1910 % (Binance spot BTCUSDT, 2026-12-29T00:00:00+00:00).
- Fattore osservato: Volume rispetto alla mediana precedente = 0.7459 multiplo (Binance spot BTCUSDT, 2026-12-29T00:00:00+00:00).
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

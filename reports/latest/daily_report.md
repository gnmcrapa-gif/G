# BTC Quant Desk — report giornaliero

- Protocollo: **V5.6**
- Stato: **COMPLETE_NOT_PROMOTED**
- Avvio UTC: 2026-12-26T19:57:19.927374+00:00
- Fine UTC: 2026-12-26T20:02:21.103799+00:00
- Commit: `fa1d92e869c5e715fe23c622476bb2395818fd7b`
- Workflow run: 52000476519

> I valori di mercato sono distinti tra osservazioni live, snapshot e candele chiuse. USD e USDT non sono convertiti né uniti.

## 1. Acquisizione e qualità dati

| Feed | Stato | Evidenza / dettaglio |
|---|---|---|
| binance_acquisition_and_qa | PASS | righe=3418, gap=0, duplicati=0, ultima candela=2026-12-25T00:00:00+00:00 |
| bitstamp_acquisition_and_qa | PASS | righe=3650, gap=0, duplicati=0, ultima candela=2026-12-25T00:00:00+00:00 |
| coinbase_recent_cross_check | PASS | righe=300, gap=0, duplicati=0, ultima candela=2026-12-25T00:00:00+00:00 |
| kraken_recent_cross_check | PASS | righe=720, gap=0, duplicati=0, ultima candela=2026-12-25T00:00:00+00:00 |
| supplemental_market_context | PASS | PASS |
| walk_forward | SCORED_NOT_PROMOTED | SCORED_NOT_PROMOTED |

## 2. Prezzi spot — ultime candele giornaliere chiuse

| Venue | Strumento | Candela UTC | Close | 1D | 7D | 30D | Range intraday | Vol 1D BTC | Vol 7D BTC | Vol 30D BTC |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Binance | BTCUSDT (USDT) | 2026-12-25T00:00:00+00:00 | 49,907.12 | 1.411% | 9.107% | -17.452% | 3.261% | 23,880.16 | 162,656.35 | 1,085,579.53 |
| Bitstamp | BTC/USD (USD) | 2026-12-25T00:00:00+00:00 | 49,875.53 | 1.401% | 9.137% | -17.400% | 3.233% | 1,283.40 | 10,977.89 | 75,549.93 |

### Quotazioni spot — ultimo scambio osservato

| Venue | Stato | Prezzo | Variazione 24h | Volume base 24h | Timestamp ultimo scambio UTC | Età sec |
|---|---|---:|---:|---:|---|---:|
| Bitstamp_BTCUSD_USD | PASS | 49,468.24 | -0.816% | 999.19 BTC | 2026-12-26T19:58:03+00:00 | 1.5 |

### Livelli tecnici descrittivi — non segnali

| Venue | SMA20 | SMA50 | SMA200 | Massimo 20D | Minimo 20D | ATR14 |
|---|---:|---:|---:|---:|---:|---:|
| Binance | 46,909.30 | 56,673.01 | 68,502.82 | 51,100.24 | 42,507.00 | 2,838.13 |
| Bitstamp | 46,869.07 | 56,607.19 | 68,444.77 | 51,085.80 | 42,455.93 | 2,836.55 |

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
- Snapshot acquisito UTC: 2026-12-26T19:58:15.854748+00:00.
- Ultimo prezzo: 49,475.10 USDT (ticker 2026-12-26T19:58:14.263000+00:00).
- Volume 24h: 100,665.15 BTC (10,066,515.04 contratti).
- Open interest snapshot: 34,867.55 BTC (1,725,410,256 USD; snapshot 2026-12-26T19:58:15.234000+00:00).
- OI storico giornaliero UTC: 1D 0.99%; 7D 10.06%; 30D 9.21% (ultimo punto 2026-12-26T00:00:00+00:00).
- Funding previsto per il prossimo settlement (2026-12-27T00:00:00+00:00): 0.00000679 (frazione per intervallo).
- Ultimo funding effettivamente settled: 0.00001283 al 2026-12-26T16:00:00+00:00 (stato settled).
- Settlement successivo dopo il periodo corrente: 2026-12-27T08:00:00+00:00.
- Storico funding: 100 settlement acquisiti.
- Delta taker futures BTC (buy − sell, barre UTC chiuse): 1D 2,214.02 BTC; 7D 4,337.84 BTC; 30D n/d BTC.
- Copertura delta taker: 29 barre UTC complete su 30 scaricate.
- Nota CVD: OKX BTC-USDT perpetual contract taker volume in BTC; buy minus sell. Completed UTC daily bars only; exchange-specific derivatives delta proxy, not spot CVD or total-market CVD.
- Liquidazioni: NOT_ACQUIRED; nessuna stima ricavata da endpoint non pertinenti.
- Copertura per venue: Binance FAIL; Bybit FAIL; OKX PASS.

### CVD orario Binance — delta taker aggregato

- Stato: PARTIAL. Hourly Binance kline taker-buy base volume minus inferred taker-sell base volume for rolling 24h/7d/30d windows; not tick-level order-book delta.
| Mercato | Finestra | Delta BTC | Delta / volume % | Volume BTC | Buy BTC | Sell BTC |
|---|---:|---:|---:|---:|---:|---:|
| Spot BTCUSDT | 24h | -605.40 | -3.81% | 15,875.27 | 7,634.93 | 8,240.33 |
| Spot BTCUSDT | 7d | -618.50 | -0.39% | 159,640.15 | 79,510.82 | 80,129.33 |
| Spot BTCUSDT | 30d | -4,796.93 | -0.44% | 1,082,898.66 | 539,050.86 | 543,847.79 |
| Futures BTCUSDT | 24h | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 7d | n/d | n/d% | n/d | n/d | n/d |
| Futures BTCUSDT | 30d | n/d | n/d% | n/d | n/d | n/d |

### Opzioni Deribit

- Stato: PARTIAL; open interest con ritardo provider di 8 ore.
- OI call/put: 177,006.7000 / 139,157.9000 BTC.
- Put/call OI: 0.7862.
- Put/call volume USD 24h: 0.8018.

| Scadenza | DTE | ATM IV % | OI call BTC | OI put BTC |
|---|---:|---:|---:|---:|
| 2026-12-27 | 1 | 44.04 | 1,317.40 | 805.60 |
| 2026-12-28 | 2 | 49.47 | 1,049.10 | 1,172.20 |
| 2026-12-29 | 3 | 55.06 | 400.80 | 223.10 |
| 2026-12-30 | 4 | 57.05 | 3.20 | 3.40 |
| 2027-01-01 | 6 | 60.17 | 7,462.30 | 9,923.70 |
| 2027-01-08 | 13 | 57.83 | 4,026.70 | 2,558.80 |
| 2027-01-15 | 20 | 57.73 | 1,023.30 | 363.30 |
| 2027-01-29 | 34 | 58.03 | 46,140.00 | 38,142.30 |
| 2027-02-26 | 62 | 57.60 | 14,867.40 | 14,851.60 |
| 2027-03-26 | 90 | 57.63 | 58,050.80 | 32,542.50 |
| 2027-06-25 | 181 | 57.88 | 21,108.90 | 17,707.90 |
| 2027-09-24 | 272 | 57.88 | 21,548.50 | 20,858.80 |

| Scadenza | 25Δ put IV % | 25Δ call IV % | Put-call skew vol points |
|---|---:|---:|---:|
| 2026-12-27 | n/d | n/d | n/d |
| 2026-12-28 | n/d | n/d | n/d |
| 2026-12-29 | 61.44 | n/d | n/d |
| 2026-12-30 | n/d | 57.37 | n/d |
- Gamma/dealer positioning: NOT_IDENTIFIABLE; Public open interest and option Greeks do not reveal whether dealers are net long or short; no dealer-side sign is inferred.

### ETF spot Bitcoin USA

- Stato: PASS; dati aggiornati al 2026-12-24 (circa 1 sessioni USA di ritardo).
- Flusso ultima sessione: 281,710,395.50 USD.
- AUM totale ultima sessione: 55,703,178,935.74 USD.
- Flusso cumulativo dalla partenza: 49,129,760,547.93 USD.
- Flusso ultime 21 sessioni: -2,964,978,735.85 USD.
- Flusso ultime 30 sessioni: -6,025,458,264.91 USD.
- Fonte/licenza: The Commoner Bitcoin ETF Tracker by TFTC, tftc.io/bitcoin-etf-flows / https://creativecommons.org/licenses/by/4.0/.

## 4. Macro e mercati USA

| Serie | Periodo osservato | Freschezza fino | Valore | Unità | Stato | Recuperato UTC | Fonte / metodo |
|---|---|---|---:|---|---|---|---|
| DGS2 — US Treasury 2Y yield | 2026-12-24 | 2026-12-24 | 4.8500 | percent | PASS | 2026-12-26T19:59:20.278735+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| DGS10 — US Treasury 10Y yield | 2026-12-24 | 2026-12-24 | 5.0400 | percent | PASS | 2026-12-26T19:59:20.455475+00:00 | official Treasury daily par yield curve; independent of FRED transport |
| VIXCLS — CBOE VIX | 2026-12-24 | 2026-12-24 | 14.8200 | index points | PASS | 2026-12-26T20:02:20.766197+00:00 | Cboe official historical daily VIX close; independent of FRED transport |

Feed macro non acquisiti: {'DFII10': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DFII10&cosd=2025-12-26&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'FEDFUNDS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=FEDFUNDS&cosd=2021-12-27&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'CPIAUCSL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=CPIAUCSL&cosd=2021-12-27&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PCEPILFE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PCEPILFE&cosd=2021-12-27&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'UNRATE': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=UNRATE&cosd=2021-12-27&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'PAYEMS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=PAYEMS&cosd=2021-12-27&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'DTWEXBGS': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=DTWEXBGS&cosd=2025-12-26&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'WALCL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=WALCL&cosd=2025-12-26&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'RRPONTSYD': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=RRPONTSYD&cosd=2025-12-26&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NFCI': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NFCI&cosd=2025-12-26&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'SP500': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=SP500&cosd=2025-12-26&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'NASDAQCOM': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=NASDAQCOM&cosd=2025-12-26&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))', 'M2SL': 'ConnectionError: HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Max retries exceeded with url: /graph/fredgraph.csv?id=M2SL&cosd=2021-12-27&coed=2026-12-26 (Caused by ReadTimeoutError("HTTPSConnectionPool(host=\'fred.stlouisfed.org\', port=443): Read timed out. (read timeout=30)"))'}

## 5. Ciclo Bitcoin — confronto post-halving

- Stato: PASS; fonte: Bitstamp BTC/USD daily OHLCV; same venue and quote currency.
- Orizzonte corrente: 979 sessioni dal 20 aprile 2024.
- Limite: Descriptive comparison at the same elapsed days after halving; sample is small, cycles are structurally different, and this is not a timing forecast.
| Ciclo | Stato | Giorni/sessioni | Rendimento stesso orizzonte | Massimo rendimento | Giorni al picco | Drawdown massimo da picco |
|---|---|---:|---:|---:|---:|---:|
| 2012 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2016 cycle | INSUFFICIENT_HISTORY | n/d | n/d% | n/d% | n/d | n/d% |
| 2020 cycle | PASS | 979 | 143.64% | 688.14% | 546 | -76.66% |
| 2024 cycle (current) | PASS | 979 | -23.26% | 91.92% | 534 | -65.50% |

## 6. Eventi, regolamentazione e geopolitica — feed descrittivi

- Stato: PARTIAL. Headlines and keyword tags are descriptive only; no sentiment, event-impact score or trading signal is inferred.
| Fonte | Stato | Acquisiti | Rilevanti nel report |
|---|---|---:|---:|
| Federal Reserve | PASS | 20 | 12 |
| SEC | PASS | 25 | 15 |
| White House | PASS | 30 | 1 |
| ECB | PASS | 15 | 9 |
| CFTC | NOT_CONFIGURED | n/d | 0 |
| GDELT | FAIL | n/d | 0 |
- 2026-12-23T22:11:25+00:00 — White House — President Trump Signs Farm Bill Into Law, Delivering Historic Victory for American Farmers, Ranchers, and Agriculture [regulatory] — https://www.whitehouse.gov/releases/2026/12/president-trump-signs-farm-bill-into-law-delivering-historic-victory-for-american-farmers-ranchers-and-agriculture/
- 2026-12-21T21:00:00+00:00 — Federal Reserve — Federal Reserve Board announces that its additional capital requirement for the largest and most complex banks will be maintained at 2026 levels through December 31, 2027, until its final rule revising the requirement takes effect [regulatory, macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/bcreg20261221a.htm
- 2026-12-21T16:52:41+00:00 — SEC — SEC Charges Broad Street Capital Markets, Its CEO, and Head Trader, and SRN Advisors and Its Co-Founders in $68 Million Fraud Scheme [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-137-sec-charges-broad-street-capital-markets-its-ceo-head-trader-srn-advisors-its-co-founders-68-million
- 2026-12-21T11:00:00+00:00 — ECB — ECB updates macroprudential policy strategy for banking sector focusing on build-up of releasable capital buffers [macro_monetary] — https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261221_1~3342f1c4a1.en.html
- 2026-12-21T00:00:00+00:00 — ECB — Philip R. Lane: The December 2026 monetary policy decision [macro_monetary] — https://www.ecb.europa.eu//press/key/date/2026/html/ecb.sp261221~52c73f342b.en.pdf
- 2026-12-18T21:12:39+00:00 — SEC — SEC Rescinds Regulation NMS Rules 611 and 610(e) [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-136-sec-rescinds-regulation-nms-rules-611-610e
- 2026-12-18T14:00:00+00:00 — ECB — Decisions taken by the Governing Council of the ECB (in addition to decisions setting interest rates) [macro_monetary] — https://www.ecb.europa.eu//press/govcdec/otherdec/2026/html/ecb.gc261218~2d21328f73.en.html
- 2026-12-18T13:50:00+00:00 — SEC — SEC Publishes Updated Market Statistics, Highlighting Increases in Proceeds Raised From IPO and Follow-On Offerings [regulatory] — https://www.sec.gov/newsroom/press-releases/2026-135-sec-publishes-updated-market-statistics-highlighting-increases-proceeds-raised-ipo-follow-offerings
- 2026-12-18T09:00:00+00:00 — ECB — ECB wage tracker at 2.7% in 2027 [macro_monetary] — https://www.ecb.europa.eu//press/pr/date/2026/html/ecb.pr261218~93a5f27344.en.html
- 2026-12-17T20:30:00+00:00 — Federal Reserve — Federal Reserve Board invites comment on proposal to update more than 20 fixed-dollar thresholds across its banking regulations to reflect changes in the economy [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/bcreg20261217a.htm
- 2026-12-17T16:00:00+00:00 — Federal Reserve — Federal Reserve Board issues enforcement action with former employee of Heritage State Bank [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/enforcement20261217a.htm
- 2026-12-17T16:00:00+00:00 — Federal Reserve — Federal Reserve Board announces termination of enforcement action with Peoples-Marion Bancorp, Inc. and The Peoples Bank [macro_monetary] — https://www.federalreserve.gov/newsevents/pressreleases/enforcement20261217b.htm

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
| 1 sessioni | 362 | 0.017345 | 0.017406 | 0.027821 | 0.017415 |
| 3 sessioni | 360 | 0.031395 | 0.031682 | 0.049615 | 0.031640 |
| 7 sessioni | 356 | 0.049872 | 0.051040 | 0.076975 | 0.050388 |
| 30 sessioni | 333 | 0.136942 | 0.140450 | 0.186442 | 0.140150 |

## 9. Ledger e rischio

- Stato ledger: VERIFIED_IN_WORKSPACE_PENDING_WORKFLOW_COMMIT; eventi prima/dopo: 223 / 231.
- Nuove previsioni: 4; duplicate soppresse: 0; score maturati: 4.
- Campione prospettico: INSUFFICIENT_PROSPECTIVE_EVIDENCE.
- Rischio: paper_only; live trading: False; esposizione teorica: 0.00%.
- Champion congelato: zero-return. Ridge è challenger non promosso.
- Nessun PnL economico o probabilità calibrata è dichiarato.

## 10. Revisione critica e conclusione

- Gate pre-report: PASS; cicli completati: 7; fallimenti bloccanti: [].
- Fattore osservato: Variazione close-to-close = 1.4106 % (Binance spot BTCUSDT, 2026-12-25T00:00:00+00:00).
- Fattore osservato: Ampiezza intraday high-low/open = 3.2607 % (Binance spot BTCUSDT, 2026-12-25T00:00:00+00:00).
- Fattore osservato: Volume rispetto alla mediana precedente = 0.9021 multiplo (Binance spot BTCUSDT, 2026-12-25T00:00:00+00:00).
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

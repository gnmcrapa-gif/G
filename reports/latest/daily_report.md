# BTC Quant Desk — report giornaliero

- Protocollo: **V5.6**
- Stato: **BLOCKED**
- Avvio UTC: 2026-12-07T16:58:17.566955+00:00
- Fine UTC: 2026-12-07T16:58:55.812416+00:00
- Commit: `b1c11d09a0692bae86a387df4270e2ca54ba3842`
- Workflow run: 47872904331

> I valori di mercato sono distinti tra osservazioni live, snapshot e candele chiuse. USD e USDT non sono convertiti né uniti.

## 1. Acquisizione e qualità dati

| Feed | Stato | Evidenza / dettaglio |
|---|---|---|

## 2. Prezzi spot — ultime candele giornaliere chiuse

| Venue | Strumento | Candela UTC | Close | 1D | 7D | 30D | Range intraday | Vol 1D BTC | Vol 7D BTC | Vol 30D BTC |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|

### Quotazioni spot — ultimo scambio osservato

| Venue | Stato | Prezzo | Variazione 24h | Volume base 24h | Timestamp ultimo scambio UTC | Età sec |
|---|---|---:|---:|---:|---|---:|

### Livelli tecnici descrittivi — non segnali

| Venue | SMA20 | SMA50 | SMA200 | Massimo 20D | Minimo 20D | ATR14 |
|---|---:|---:|---:|---:|---:|---:|

## 3. Copertura dei dati supplementari

| Categoria | Stato | Nota / limite |
|---|---|---|
| spot_ohlcv | NOT_RUN | Primary Binance/Bitstamp acquisition is reported separately. |
| spot_live_quotes | NOT_RUN |  |
| per_exchange_derivatives | NOT_RUN |  |
| options | NOT_RUN |  |
| us_spot_etf_flows | NOT_RUN |  |
| global_etp_flows | NOT_RUN |  |
| exchange_flows_and_reserves | UNAVAILABLE | No verifiable exchange-wallet-label dataset is configured; raw blockchain transfers are not exchange netflows. |
| liquidations | UNAVAILABLE | No public, complete cross-exchange liquidation history source is configured. |
| macro_and_indices | NOT_RUN |  |
| spot_futures_cvd | NOT_RUN | Hourly taker-volume delta has not yet been acquired. |
| geopolitical_regulatory_news | NOT_IMPLEMENTED | No verified event feed is yet wired into this run. |

## 7. Fatti, interpretazioni, ipotesi e previsioni

### FATTI
- Le metriche storiche sono diagnostiche di continuità, non prove prospettiche.
- Il ledger prospettico conteggia esclusivamente eventi SCORE maturati.
- Supplemental feed spot_ohlcv: NOT_RUN.
- Supplemental feed spot_live_quotes: NOT_RUN.
- Supplemental feed per_exchange_derivatives: NOT_RUN.
- Supplemental feed options: NOT_RUN.
- Supplemental feed us_spot_etf_flows: NOT_RUN.
- Supplemental feed global_etp_flows: NOT_RUN.
- Supplemental feed exchange_flows_and_reserves: UNAVAILABLE.
- Supplemental feed liquidations: UNAVAILABLE.
- Supplemental feed macro_and_indices: NOT_RUN.
- Supplemental feed spot_futures_cvd: NOT_RUN.
- Supplemental feed geopolitical_regulatory_news: NOT_IMPLEMENTED.
- Il confronto dei cicli post-halving è descrittivo e usa la stessa venue/quote e lo stesso orizzonte temporale.
### INTERPRETAZIONI
- Il confronto storico non dimostra un vantaggio uniforme del challenger.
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

## 9. Ledger e rischio

- Stato ledger: n/d; eventi prima/dopo: n/d / n/d.
- Nuove previsioni: 0; duplicate soppresse: 0; score maturati: 0.
- Campione prospettico: n/d.
- Rischio: paper_only; live trading: False; esposizione teorica: 0.00%.
- Champion congelato: zero-return. Ridge è challenger non promosso.
- Nessun PnL economico o probabilità calibrata è dichiarato.

## 10. Revisione critica e conclusione

- Gate pre-report: FAIL; cicli completati: 7; fallimenti bloccanti: ['primary_sources_acquired_and_qa', 'rolling_volume_outlier_method', 'venue_quote_separation', 'binance_archive_month_day_completeness', 'bitstamp_pagination_accounting', 'five_year_history_available', 'primary_data_freshness', 'target_execution_and_no_leakage', 'holdout_honest_label', 'benchmark_completeness', 'numeric_units_and_source_provenance', 'probability_claim_guard', 'runtime_efficiency_budget'].
- Limite principale: Assenza di evidenza prospettica maturata e di validazione economica eseguibile; il holdout storico è solo diagnostico.
- Evidenza che cambierebbe la valutazione: Un campione prospettico indipendente, almeno 200 osservazioni maturate per orizzonte, lift stabile contro zero-return/drift dopo HAC-Holm, calibrazione verificata e valore netto positivo dopo costi documentati e stress 1x/2x/3x.
- Prossimo esperimento: V5.6-OHLCV-001: challenger volume-surprise/candle-geometry, registrato prima del test e valutato esclusivamente sul ledger prospettico.

## 11. Limiti dichiarati

- No model claim or positive exposure is permitted when acquisition, QA, or evaluation is blocked.

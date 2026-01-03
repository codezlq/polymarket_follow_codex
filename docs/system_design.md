# Polymarket CRYPTO Smart Copy — System Design

This document captures the end-to-end requirements and architecture for the Polymarket CRYPTO “smart copy” system, aligning with the business flow, metrics, idempotency keys, schemas, and operational guardrails described in the latest product brief.

## 0. Scope & System Boundary
- **What it does:** Track CRYPTO markets only, mine profitable wallets from resolved markets, score “smart money”, watch their trades, aggregate copy signals (default 5-of-M within 10 minutes), place protected copy trades, manage exits (resonance/time/risk), compute PnL with full lineage, and push notifications.
- **What it does not do:** No backtest/simulation module (interfaces reserved for future use).
- **Dry-run default:** Execution defaults to dry-run; toggling `execution.dry_run=false` enables live trading without structural changes.
- **API hosts (fixed defaults):**
  - Gamma API: `https://gamma-api.polymarket.com`
  - Data API: `https://data-api.polymarket.com`
  - CLOB API: `https://clob.polymarket.com`
- **Auth layering (CLOB):** L1 wallet signer → derive API key; L2 API key for order management.

## 1. Business Flow (Input → Process → Output → Storage)
1) **Market screening (category=CRYPTO)**  
   - Build `markets_resolved[]` (recent 10 resolved for cold start + resolved in last 90 days) and `markets_hot_active[]` (top-K by hot_score).  
   - Store in `markets`.

2) **Profit wallet pool from resolved markets**  
   - For each resolved market, compute wallet-level market PnL = payout − net_cost.  
   - If PnL > 0, add to `profit_wallet_pool`; store per-market rows in `wallet_market_pnl`.

3) **Smart money feature computation**  
   - Pull last 7/30/90 day trades for each profit wallet; rebuild round trips (0 → non-zero → 0).  
   - Compute 13 metrics (see §2), holding-period stats, and copytrap coefficient.  
   - Store in `wallet_features_daily`.

4) **Smart wallet screening & scoring**  
   - Stage0 hard filters (trade count, holding, copytrap, concentration).  
   - Stage1 scoring keeps the 13-metric structure; amount metrics use log/percentile/winsorize to debias size.  
   - Store in `smart_wallets`.

5) **Smart wallet trade monitoring → events**  
   - Poll activity; drop events below `min_copy_amount`; ignore second-scale in/out or symmetric reversals (copytrap).  
   - Store `wallet_trade_events` and optionally publish Redis Stream.

6) **Signal aggregation (N-of-M within Δt)**  
   - Group by (market_id, outcome_id, side); trigger when N≥5 in 10 minutes, with wallet-cluster dedupe (one vote per cluster).  
   - Store and publish `signals`.

7) **Order execution**  
   - Inputs: signals; sizing modes (fixed/weighted/risk budget).  
   - Protections: limit/price guard, max slippage, min amount, idempotent `client_order_id`, retries with backoff, status tracking.  
   - Store `orders`, `fills`, `positions`.

8) **Exit management**  
   - Triggers: smart-money resonance exits (K-of-N trimming/closing), time exits, risk exits (SL/liquidity/failed attempts).  
   - Actions persisted in orders/fills/positions (optional `exit_actions`).

9) **PnL & notifications**  
   - Full lineage attribution: signal → orders → fills → positions → pnl.  
   - Store `pnl_snapshots`, `daily_reports`; push via webhook (signal/fill/risk/daily).

## 2. Metrics (13D + Holding + Copytrap)
### 2.1 Base fields (windowed)
- `profit_W`, `buy_count_W`, `sell_count_W`, `total_buy_cost_W`, `total_sell_revenue_W`, `markets_traded_W`.
- Per-market `profit_market_i`.
- Round-trip derived (30d): `median_hold_time_30d`, `avg_hold_time_30d`, `flip_rate_30d`.

### 2.2–2.10 Profitability & concentration metrics
- **1) 30d win rate:** score = `win_rate_30d`.
- **2) 7d profit (cap 50k):** `score = 0.5*raw + 0.5*max(log_fix, pct_fix)`, raw linear 0–50k.
- **3) 30d profit (cap 100k):** same form with 100k cap.
- **4/5) Avg profit per buy/sell:** linear 300→0, 2000→1 plus ROI fix; penalize low counts.
- **6) Buy/sell style:** if `avg_buy/avg_sell > 1.5`, score = 0.5*score_5 with count penalty; else 0.
- **7) Total profit (top30 wins/losses):** raw linear 10k→0, 100k→1; combine with log/pct fix.
- **8/9/10) Profit concentration (top1/5/10 ratios):** thresholds 0.75/1.0/1.5; each grants `score_7/6` if within bounds.

### 2.11 Loss concentration (11/12/13)
- Use absolute loss ratios (top1/5/10) mirrored to profit thresholds; each grants `score_7/6` if within bounds.

### 2.12 Holding-period enrichment
- Hard filter defaults: `median_hold_time_30d >= 60s (or 5m)` and `flip_rate_30d <= 0.3`.  
- Optional bonus: `hold_score = clamp(median_hold_time / target_hold, 0, 1)` with small weight.

### 2.13 Copytrap coefficient
- Sample last K=50 trades/markets; count events with: small amount (near min_copy), low liquidity, and buy→sell within 60s with ±5% size symmetry.  
- `copytrap_coeff = count / K`; any `copytrap_coeff > 0` is excluded from smart wallet library.

## 3. Copy Rules (Signals, Sizing, Exits)
- **Signal trigger:** key = (market_id, outcome_id, side); window 10 minutes; threshold 5 smart wallets; event must be real trade, ≥ `min_copy_amount`, and not second-scale in/out. Output includes `signal_id`, wallet list, suggested sizing, risk params.
- **Sizing modes:** (A) fixed amount (e.g., USDC 100), (B) weighted by smart_score, (C) risk-budget allocation with daily cap.
- **Exits:**  
  - Resonance: K-of-N smart wallets reduce/close while we hold.  
  - Time: `T_max` or `T_idle` without reinforcement.  
  - Risk: stop-loss, slippage/liquidity deterioration, consecutive failures.

## 4. Data Contracts & Idempotency
- **Canonical IDs:** `wallet_id` = proxy_wallet; `market_id` from markets API; `condition_id`; `outcome_id`.
- **Idempotency keys:**  
  - `event_id = hash(wallet_id + market_id + side + price + size + ts + tx_hash_if_any)`  
  - `signal_id = hash(signal_key + floor(ts/window) + sorted(wallet_ids))`  
  - `client_order_id = "sig:{signal_id}:v1"`  
  - `fill_id = exchange fillId or hash(order_id + fill_ts + price + size)`
- **Uniqueness enforced at DB:** rely on PK/UNIQUE, not if-guards.

## 5. Schema (PostgreSQL recommendation)
- **markets** `(market_id PK, condition_id, slug, category, status, start_time, end_time, resolve_time, hot_score, volume_24h, liquidity, spread, indexes on (category,status), (resolve_time desc), (hot_score desc))`
- **wallet_market_pnl** `(wallet_id, market_id PK, pnl, roi, buy_count, sell_count, first_trade_ts, last_trade_ts)`
- **profit_wallet_pool** `(wallet_id PK, source_markets_count, profit_30d, profit_90d, updated_at)`
- **wallet_features_daily** `(wallet_id, as_of_date PK, score_1..score_13, raw fields, median_hold_time_30d, avg_hold_time_30d, flip_rate_30d, copytrap_coeff)`
- **smart_wallets** `(wallet_id PK, smart_score, tier, is_copy_allowed, reason_tags json, updated_at)`
- **wallet_trade_events** `(event_id PK, wallet_id, market_id, outcome_id, side, price, size, notional, ts, raw json; indexes on (market_id, ts desc), (wallet_id, ts desc))`
- **signals** `(signal_id PK, market_id, outcome_id, side, window_start_ts, window_end_ts, threshold_n, wallet_ids json/array, wallet_clusters json?, suggested_notional, status; indexes on (status, window_end_ts desc), (market_id, window_end_ts desc))`
- **orders** `(order_id PK, client_order_id UNIQUE, signal_id, market_id, outcome_id, side, price, size, notional, status, exchange_order_id, error; indexes on (signal_id), (status))`
- **fills** `(fill_id PK, order_id, price, size, notional, ts; indexes on (order_id, ts))`
- **positions** `(position_id PK, market_id, outcome_id, net_size, avg_entry_price, unrealized_pnl, realized_pnl, last_update_ts; optional UNIQUE(market_id, outcome_id))`
- **pnl_snapshots** `(as_of_ts PK, equity, realized_pnl, unrealized_pnl, by_market json, by_signal json)`
- **notifications_log** `(id PK, type, payload json, sent_at, status, payload_hash UNIQUE optional)`
- **service_cursors** `(service_name PK, cursor_key, cursor_value, updated_at)`
- **exit_actions** (optional) `(exit_action_id PK, position_ref, rule, ts_bucket, payload)`

## 6. Event Protocol (Redis Streams)
- Streams: `stream:signals` (signal_aggregator → order_executor) and `stream:orders` (order_executor → notifier/pnl_reporter/exit_manager).
- Each message carries `trace_id`, `idempotency_key`, `version`, `payload`.

## 7. Cross-Cutting Concerns
- **Rate limiting:** Shared token-bucket + concurrency semaphore per host/endpoint; supports 10-second quota windows. Default to official Polymarket limits (e.g., Gamma /markets 300/10s; Data /trades 200/10s; Data general 1000/10s; CLOB /book 1500/10s). Exponential backoff + jitter on 429/5xx.
- **Checkpointing:** `service_cursors` per service; always backfill a small window (`last_seen_ts - safety_backfill`) and rely on idempotency to dedupe.
- **Logging/trace:** structlog JSON with `trace_id` injected across HTTP calls and pipeline stages.

## 8. Repository Structure (monorepo target)
```
polymarket-smart-copy/
  README.md
  docker-compose.yml
  .env.example
  config.yaml
  libs/
    __init__.py
    http_client.py
    rate_limit.py
    idempotency.py
    time_utils.py
    logging.py
    db.py
    models.py
    schemas.py
    cursor_store.py
    utils.py
  services/
    market_analyzer/
    profit_wallet_extractor/
    wallet_feature_builder/
      calculators/{pnl_calc.py,roundtrip_rebuild.py,metrics_13.py,hold_metrics.py,copytrap.py}
    smart_wallet_scorer/
    signal_watcher/
    signal_aggregator/
    order_executor/
    exit_manager/
    pnl_reporter/
    notifier/
  tests/
    test_idempotency.py
    test_metrics_13.py
    test_copytrap.py
    test_signal_aggregation.py
```

## 9. Service Responsibilities (with idempotency & cursors)
- **market_analyzer:** Fetch CRYPTO markets via Gamma; compute hot_score; upsert `markets`; cursor `(category → last_fetch_ts)`.
- **profit_wallet_extractor:** For resolved markets, compute wallet PnL via Data API `/trades`; upsert `(wallet_id, market_id)` into `wallet_market_pnl`; refresh `profit_wallet_pool`; cursor `(market_id → last_processed_ts)`.
- **wallet_feature_builder:** Rebuild round trips, compute 13 metrics + holding + copytrap; write `(wallet_id, as_of_date)`; cursor `(wallet_id → last_activity_ts)`.
- **smart_wallet_scorer:** Hard filter, debiased scoring, tiering; upsert `smart_wallets` with `reason_tags`.
- **signal_watcher:** Poll smart wallets (is_copy_allowed=true); filter min_copy_amount and copytrap patterns; write `wallet_trade_events` with `event_id`; cursor `(wallet_id → last_seen_ts)`; publish `stream:wallet_events`.
- **signal_aggregator:** Aggregate events to signals (5-of-N/10m), dedupe clusters, upsert `signals` with `signal_id`, publish `stream:signals`.
- **order_executor:** Consume signals; sizing; price/slippage protections; idempotent `client_order_id`; dry-run default; sync statuses; write orders/fills/positions.
- **exit_manager:** Resonance/time/risk exits; idempotent `exit_action_id`; place via order_executor client.
- **pnl_reporter:** Hourly snapshots, daily reports, full attribution to signals/markets.
- **notifier:** Webhook channels (signal/order/fill/risk/daily); `notifications_log` for idempotency.

## 10. Configuration & Ops
- **config.yaml:** Contains API bases, rate limits, signal window/threshold, sizing mode, execution params (min_copy_amount, max_slippage_bps, dry_run), exit rules, filters, notify webhooks, DB/Redis URLs.
- **docker-compose:** Minimal Postgres + Redis for local/dev; services can run locally or as containers.
- **Testing targets:** `test_idempotency.py`, `test_metrics_13.py`, `test_copytrap.py`, `test_signal_aggregation.py`.

## 11. Implementation Prompts (Phase B0–B9)
- B0: Infra (libs, schema.sql, compose, README) with fixed API hosts, dry-run default, 12+1 tables with PK/UNIQUE covering idempotency.
- B1–B9: Per-service prompts to generate full files; each enforces cursors, rate-limit HTTP via `libs/http_client`, and upserts keyed by idempotency fields.
- B7 TS-option noted (order_executor_ts) if switching execution to Node/TS; Python side only publishes signals/queries results.

## 12. Next Steps
- Start with B0 to lay down schemas, config, and shared libs.
- Proceed iteratively per Bx prompt, ensuring each directory is self-contained and rerunnable thanks to PK/UNIQUE idempotency.
- Maintain dry-run until live credentials and risk controls are validated.

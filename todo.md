# AI Signals — Project TODO

## Backend
- [x] Database schema: signals table, user_settings table, system_config table
- [x] Market data service: fetch live 1m candles from Yahoo Finance data API for forex pairs, gold, BTC
- [x] Indicator library: RSI, MACD, EMA/SMA, Stochastic, Bollinger Bands
- [x] Signal engine: compute CALL/PUT signals with confidence/accuracy score per pair per expiration
- [x] Scheduled endpoint /api/scheduled/generateSignals with cron authentication (Heartbeat cron itself created after deploy)
- [x] Fallback signal generation on-demand when cron hasn't run (dev environment)
- [x] Outcome tracking: resolve expired signals as WON/LOST using price at expiration
- [x] Win-rate stats per pair endpoint
- [x] tRPC routers: signals.latest, signals.recent, signals.history, signals.stats, settings.get/save
- [x] Vitest tests for indicators + signal engine + signals/settings routers (23 tests)
- [x] Direct Yahoo Finance fallback when Data API quota exhausted, with 60s candle cache
- [x] Closed-market detection (stale candles > 30 min): skip generation, defer outcome scoring

## Frontend
- [x] Dark theme with green accents matching AI Signals design (index.css tokens, fonts)
- [x] Sidebar navigation: AI Signals, Dashboard, Trade-Book (history), Brokers, with HFX-style logo
- [x] Latest AI Signal card: pair, CALL ↑ / PUT ↓, entry time, expiration, accuracy %, Market: Live
- [x] Next signal countdown timer (00:00:00 format)
- [x] "How AI Signals Works" 4-step section
- [x] Signal Settings panel: expiration time chips (1m,2m,3m,5m,10m,15m,30m,45m,1hr,2hr,3hr,4hr), currency pair select, All Currency Pairs checkbox, Save Settings button
- [x] Recent Signals list with WON/LOST badges and local times
- [x] Signal history page (Trade-Book) with outcome tracking and per-pair win-rate stats
- [x] Broker quick-links section: Pocket Option, Quotex, IQCent, VideForex, RaceOption, BinaryCent, QX Broker
- [x] UTC storage, local-time display everywhere
- [x] Manus OAuth login for per-user settings persistence (signals themselves are public; settings require login)
- [x] Real-time updates via polling (refetch interval)
- [x] Disclaimer footer: informational purposes only, not financial advice
- [x] Responsive mobile layout

## Deployment
- [x] Save checkpoint (157b66aa)
- [x] Create Heartbeat cron for signal generation (task ML6tSWtG9WbPKdemQ6oTQa, every 3 min, verified running in production)

## Layout Rework (user request — no sidebar, embed in main site)
- [x] Remove left sidebar navigation entirely
- [x] New slim top navigation bar (AI Signals, Dashboard, Trade-Book, Brokers) with user avatar/login
- [x] Home page two-column layout: signal card + countdown + how-it-works left; Signal Settings and Recent Signals stacked right
- [x] Settings panel styling per screenshot: compact chips, pair select, All Currency Pairs, gradient Save button
- [x] PUT signals show red border/glow on signal card (per screenshot)
- [x] Update Dashboard/Trade-Book/Brokers pages to use the new top-nav layout
- [x] Verify all pages, run tests, save checkpoint

## Header Removal (user request)
- [x] Remove the top header/navigation bar entirely; pages accessible via direct URLs only
- [x] Preserve sign-in access for settings persistence without the header (floating account control top-right)
- [x] Verify pages and save checkpoint (5e6e6f6b)

## Avatar Removal (user request)
- [x] Remove the floating account avatar/sign-in control entirely
- [x] Persist signal settings in browser localStorage (works without login; still syncs to account if a session exists)
- [x] Verify pages and save checkpoint (0d1688b6)

## Recent Signals Fix (user-reported bug)
- [x] Recent Signals list not reflecting latest signals correctly — PUT signals missing; list shows only CALLs from the batch while featured card differs
- [x] Investigate signals.recent query ordering/filtering; ensure it shows the true latest signals (root cause: ORDER BY id DESC returned only the tail of the newest batch; fixed with per-(pair, expiration) dedupe + expiration filter from user settings)
- [x] Verify fix on live data, run tests (26 passing incl. 3 new dedupe tests), save checkpoint (58ea51d8, auto-published)

## Scanning State + Recent Signals Fixes (user request)
- [x] Scanning/pending state: when countdown hits 00:00:00, show "AI SIGNAL SCANNING..." card (radar icon, Status: Scanning, Entry Time/Expiration/Accuracy/Market = flashing "Pending") until the next signal arrives
- [x] Countdown bar shows flashing "PENDING" + "SCANNING — Searching for high probability setups" instead of a stale 00:00:00
- [x] Recent Signals always shows exactly the last 5 signals
- [x] View All link carries the current expiration filter to Trade-Book so it reflects the same signals (Home passes expiration+pair; Dashboard passes expiration=1; TradeBook reads query params on mount)
- [x] Verify pages, run tests, save checkpoint

## Back Navigation (user-reported issue)
- [x] User cannot get back to the main page from Trade-Book/Dashboard/Brokers — added a "Back to AI Signals" link on all sub-pages (keeps the app chrome-free for embedding)
- [x] Verify visually, run tests, save checkpoint

## Recent Signals count fix (user-reported)
- [x] Recent Signals shows fewer than 5 rows — dedupe per (pair, expiration) collapsed to 2 rows when only BTC/ETH are live; fixed with per-(pair, expiration, batch) dedupe so older batches fill the list to 5 (4 regression tests, 27 total)
- [x] Verify, run tests, save checkpoint

## Entry Price Point on signal card (user request)
- [x] Add "Entry Price Point" row to the featured signal card (between Expiration and Accuracy), showing the entry price in the direction color; flashing "Pending" during scanning state
- [x] Verify, run tests, save checkpoint

## Adaptive learning system (user request)
- [x] Schema: indicator_stats table (per pair+expiration-bucket rolling EMA win rate per indicator, plus 'overall' row with loss streak)
- [x] Adaptive indicator weighting: resolver updates indicator stats on outcome resolution; generator scales indicator votes by recent per-indicator win rate (×0.25–×1.75, eased in below 20 samples)
- [x] Loss-streak filtering: suppress signals when rolling win rate < 42% (min 20 samples) or 4+ consecutive losses — UI shows scanning state instead
- [x] Calibrated accuracy: displayed accuracy blends engine confidence with observed win rate (observed share grows with samples, capped 60%)
- [x] Surface learning in UI: Adaptive AI Learning panel on Dashboard (per-indicator win rates, weight multipliers, samples, loss streaks)
- [x] Tests for weighting math, streak filter, and calibration (15 new; 42 total pass)
- [x] Verify end to end, save checkpoint
- [x] Home flow: scanning state covers adaptive suppression — when a pair/expiration is suppressed no new batch row exists, the countdown expires and the card stays in scanning instead of showing a stale signal (verified in dev logs: suppression firing for BTC 1m and ETH 30m)
- [x] Add "Adaptive AI" indicator on Home signal card area (badge with tooltip, links to Dashboard learning panel)
- [x] Save checkpoint after adaptive learning verification

## Market Closed card (user request)
- [x] Shared forex market-hours helper: closed Fri 5:00 PM – Sun 5:00 PM ET; compute ms until next open (DST-safe via Intl America/New_York, tested across both DST transitions)
- [x] MARKET CLOSED card per mockup: red lock header, clock icon, Market Status/Opens/Closes/Hours/Sessions/Best Time rows, world-map dot pattern
- [x] Countdown bar: "Next live market opens in" D:H:M:S live ticker + "Live Market Open Sun 5:00 PM ET" chip (verified ticking in real time)
- [x] Show closed card when the selected pair is forex/commodity and market is closed; crypto (BTC/ETH) signals continue on weekends; all-pairs mode shows closed card only when no live crypto signal exists
- [x] Tests for market-hours math (14 new; 56 total pass); verified visually, save checkpoint

## Recent Signals vs Trade-Book mismatch (user bug report)
- [x] Diagnose why multiple near-identical rows exist for the same pair/expiration/batch (racing cron + freshness-guard cycles both inserting batches; in-flight guard installed too late)
- [x] Fix generation so exactly one signal is written per pair/expiration per batch (DB-level guard skips combos with an entry in the current interval window; in-flight guard now installed synchronously covering the whole cycle)
- [x] True DB-level uniqueness: batchKey column (`pair|exp|entry-minute`) with UNIQUE index; inserts use onDuplicateKeyUpdate no-op so cross-instance races cannot create duplicates (backfilled 6,368 existing rows; verified new cycle writes keyed rows)
- [x] Clean up existing duplicate rows in the signals table (deleted 2,022 duplicates, kept newest per pair/expiration/minute-batch; 8,390 → 6,368 rows)
- [x] Make Trade-Book list use the same source/ordering as Recent Signals (history query now batch-deduped via MAX(id) subquery with matching ordering)
- [x] Tests for dedupe/generation guard (2 new; 58 total pass); verified both lists match, save checkpoint

## 1m-5m signals never appear (user bug report)
- [x] Diagnose: loss-streak suppression was permanently blocking short-expiration buckets — stats poisoned during the duplicate-row era (one real loss recorded up to 8x → EMA 0.00, streak 56-82), and suppressed buckets never published so stats could never recover (deadlock)
- [x] Add recovery: probation — shouldSuppress lets a signal through when no new outcome has arrived for 15 min (SUPPRESSION_COOLDOWN_MS), so suppression is a brief pause, never a permanent block; missing updatedAt fails open
- [x] Reset poisoned learning rows in DB (overall → EMA 0.46/streak 0/samples≤50; indicator EMAs pulled 70% toward neutral)
- [x] Tests for the recovery behavior (3 new; 61 total pass); verified live 1m signals now appear (BTC + ETH 1m generated and rendering on Home)
- [x] Save checkpoint and deliver

## Cost optimizations (user approved)
- [x] Skip market-data fetching and signal generation for forex/gold pairs while the forex market is closed (weekends) — crypto continues; resolution also skips closed-market pairs (deferred scoring unchanged, 48h push bound kept)
- [x] Share one candle fetch per pair per cycle across all expiration buckets — 5m/15m candles are now derived by downsampling the cached 1m fetch (OHLC aggregation), so per pair per cycle at most 2 API calls (1m + 60m) instead of 4; unwanted buckets trigger no fetch at all
- [x] Demand-driven generation: signal_views registry (comboKey, 24h TTL, 60s throttle) — cron generates only recently-viewed combos; signals.latest records views and per-combo freshness triggers on-demand generation on first view; fails open if registry unavailable
- [x] Ensure outcome resolution still works for pending signals without extra fetch volume (one 1m fetch per pair with pending expiries, only when tradable)
- [x] Tests for the new gating logic and downsampling (8 new: 5 gating + 3 fetch-sharing incl. per-pair API call counts; 69 total pass); verified live — view rows recorded, on-demand BTC 5m signal generated within seconds, Home renders normally; save checkpoint

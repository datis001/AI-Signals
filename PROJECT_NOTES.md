# AI Signals — Internal Build Notes

## Key facts (do not lose)
- Project: /home/ubuntu/ai-signals (web-db-user template, tRPC + Express + Drizzle/MySQL + React 19 + Tailwind 4)
- Dev preview: port 3000
- Market data: built-in Data API `YahooFinance/get_stock_chart` via `server/_core/dataApi.ts` callDataApi. IMPORTANT: query params must be strings — `includeAdjustedClose: "false"` (boolean caused 400 errors).
- 13 pairs in shared/signals.ts (10 forex majors incl EUR/USD GBP/USD USD/JPY..., BTC/USD, ETH/USD, XAU/USD via GC=F).
- Signal engine: server/signalEngine.ts — confluence voting (RSI, MACD, EMA9/21 trend, Bollinger %B, StochK, ROC). Regime-aware: trending (|EMA spread| > 0.0008) = trend-following votes; ranging = mean-reversion votes. Accuracy = 62 + |score|*32, clamped 50-99.
- signalService.ts: runSignalCycle() = resolveOutcomes() + generateSignals(). Buckets: 1m candles for 1-5min exp, 5m for 10-15, 15m for 30-60, 60m for 120-240. ensureFreshSignals() freshness guard triggers a cycle when latest batch older than 3 min (called non-blocking from signals.latest query).
- Cron: POST /api/scheduled/generateSignals mounted in server/_core/index.ts; handler in server/scheduledHandlers.ts; sdk.authenticateRequest supports isCron already (built into template sdk.ts).
- After deploy: create heartbeat cron `manus-heartbeat create --name generate-signals --cron "0 */3 * * * *" --path /api/scheduled/generateSignals --description "AI signal generation every 3 minutes"` (project-level, §4a).
- DB tables: signals (pair, direction CALL/PUT, expirationMinutes, entryTimeUtc/expiresAtUtc bigint epoch ms UTC, accuracy, priceAtSignal/priceAtExpiry, outcome pending/won/lost/push, indicators JSON, market), user_settings (userId unique, expirationMinutes, selectedPair, allPairs), system_config.
- First manual run created 156 signals (13 pairs x 12 expirations). Tests: 13 passed (signalEngine.test.ts + auth.logout.test.ts).
- UI: dark theme green accents in index.css (oklch emerald ~ 0.78 0.16 165); JetBrains Mono for signal card; DashboardLayout customized with HFX logo (orange/green/red bars), nav: AI Signals /, Dashboard /dashboard, Trade-Book /trade-book, Brokers /brokers; header with greeting + avatar.
- Pages done: Home.tsx (latest signal card + countdown + how-it-works + settings panel + recent signals), TradeBook.tsx (stats strip, per-pair win rates, filterable history table).
- Pages still needed: Dashboard.tsx (overview stats), Brokers.tsx (7 broker cards). Routes need registering in App.tsx (also set ThemeProvider defaultTheme="dark").
- Brokers exact names/urls in shared/signals.ts BROKERS const: Pocket Option, Quotex, IQCent, VideForex, RaceOption, BinaryCent, QX Broker.
- User requirements: signal labels exactly "CALL ↑" / "PUT ↓"; UTC stored, local display; signal every 3 min; Manus OAuth auth; old site www.hfxcalculator.com, new site new.hfxcalculator.com.
- todo.md tracks features. No checkpoint saved yet (single checkpoint at end before delivery).

## Layout rework request (user, latest)
- User does NOT want the left sidebar (their main site already has one). Devs will link to this app from new.hfxcalculator.com; app is standalone.
- Reference screenshot (user, /home/ubuntu/upload/pasted_file_r8HZIl_image.png): NO sidebar. Two-column layout: LEFT = "LATEST AI SIGNAL • LIVE MARKET" header, big signal card (ETH/USD — PUT ↓ in RED with red border/glow on card when PUT; Entry Time/Expiration/Accuracy/Market in mono green), then "Next signal update in: 00:00:44" bar, then HOW AI SIGNALS WORKS 4-step card, then disclaimer text. RIGHT column (~350px): SIGNAL SETTINGS card (1. Expiration time chips 1m..4hr compact 5-per-row, 2. Select currency pair dropdown, All Currency Pairs checkbox, gradient green→orange Save Settings button), below it RECENT SIGNALS card with View All link and rows (pair – CALL↑ green/PUT↓ red, time, LIVE badge).
- Timezone note under signal card shows e.g. "Times shown in your local timezone (America/New_York). Stored in UTC."
- Keep Dashboard/Trade-Book/Brokers accessible via a slim top nav bar (I decided; also keeps user avatar + login).
- Checkpoint saved before rework: 157b66aa (v1 with sidebar). Delivered to user already.
- User plans Option 1: publish + bind subdomain (e.g. signals.hfxcalculator.com), devs add menu link. Cron activation still pending user clicking Publish.
- Note: transient network timeouts to Yahoo direct endpoint observed in dev logs (ConnectTimeoutError) — sandbox network blip; fallback + cache handle it.

## Session updates (post-UI build)
- All 4 pages built & screenshot-verified: Home (/), Dashboard (/dashboard), TradeBook (/trade-book), Brokers (/brokers). App.tsx routes registered, ThemeProvider defaultTheme="dark". UI matches reference design well.
- marketData.ts now: 60s in-memory candle cache; fetchChart() tries Data API then falls back to direct https://query1.finance.yahoo.com/v8/finance/chart/{symbol}?interval=&range= with browser User-Agent (Data API quota was exhausted - "usage exhausted" 400).
- lastPrice now = last close (not regularMarketPrice which is stale/rounded to 4dp; exact-equality push bug fixed with relative epsilon 1e-7).
- marketState="CLOSED" detection: last candle older than 30 min => CLOSED. generateSignals skips CLOSED pairs (forex closed on Sat); resolveOutcomes defers scoring while closed (push after 48h).
- NOTE: It is Saturday Jul 18 2026 — forex/gold markets closed, only BTC/ETH producing live signals now. This is expected behavior.
- Vitest: 13 tests passing. TS check clean. Screenshots taken and look good.
- Remaining: countdown shows 00:00:00 when latest batch older than 3min (ensureFreshSignals triggers regen non-blocking, ok); maybe clamp negative countdown handled. Need: final pnpm test, save checkpoint, cron creation AFTER user publishes (heartbeat needs deployment), deliver.

## Recent Signals bug fix (user-reported, Jul 18 evening)
- Site published & live: hfxcalculator-aisignals.manus.space. Billing issue resolved by user. Cron ML6tSWtG9WbPKdemQ6oTQa every 3 min verified in production (writes ~120 signals per run).
- Symptom: Recent Signals list showed only CALL rows, duplicated ETH/BTC pairs, all same timestamp; featured PUT never appeared in the list.
- Root cause: getRecentSignals = ORDER BY id DESC LIMIT 8 → returns tail of newest batch (each batch = 12 rows per pair, crypto inserted last), so the list was the last few inserts (long expirations, crypto only, single direction).
- Fix applied in server/signalService.ts getRecentSignals: scan up to 600 newest rows, dedupe newest per (pair, expiration), return up to limit.
- STILL TODO: Home.tsx should pass expirationMinutes (user's selected expiration) to trpc.signals.recent so list mirrors featured card context; check Dashboard.tsx "Latest Activity" (same recent query, dedupe now server-side so likely fine); add vitest for dedupe; pnpm check + test; screenshot verify; checkpoint; deliver.

## Scanning State Request (Jul 18, user mockup)
User mockup shows during countdown=00:00:00 (waiting for next signal):
- Card: radar icon + "AI SIGNAL" label + big green "SCANNING..." heading; underlined divider
- Rows: Status: Scanning | Entry Time: Pending | Expiration: Pending | Accuracy: Pending | Market: Pending (green flashing values)
- Footer text: "AI is analyzing multiple markets to find the highest probability setup."
- Countdown bar: "Next signal update in:" + flashing "PENDING" + spinner icon with "SCANNING" (green) / subtitle "Searching for high probability setups"
- Recent Signals must show exactly last 5
- View All must carry expiration filter to /trade-book via query params (?expiration=1)
- CSS added: .animate-pending-flash (1.1s flash), .animate-radar-sweep (2.4s rotate) in index.css
- Scanning state trigger: nextUpdateMs <= 0 (countdown expired, new batch not yet arrived)
- Dashboard.tsx also has bare /trade-book link + limit:10 recent query (lines ~23-27, ~77-80)
- TradeBook.tsx filters: pair/expiration/outcome useState "all" defaults; init from window.location.search query params
- routers.ts: signals.recent input { pair?, expirationMinutes?, limit } (max 100); signals.history { pair?, expirationMinutes?, outcome?, page, pageSize }

# AI Signals — Developer Handoff Guide

This is the complete source code for the **AI Signals** binary options (HFX) signal dashboard built for new.hfxcalculator.com.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Tailwind CSS 4, shadcn/ui, wouter (routing), TanStack Query |
| API | tRPC 11 over Express 4 (type-safe end to end) |
| Database | MySQL (Drizzle ORM, schema in `drizzle/schema.ts`) |
| Build | Vite 7 (client), esbuild (server), pnpm |
| Tests | Vitest (`pnpm test`) — 23 tests covering indicators, signal engine, and routers |

## Project Structure

```
client/src/pages/Home.tsx        → Main AI Signals page (signal card, settings, recent signals)
client/src/pages/Dashboard.tsx   → Stats overview (/dashboard)
client/src/pages/TradeBook.tsx   → Signal history with outcomes (/trade-book)
client/src/pages/Brokers.tsx     → Broker quick links (/brokers)
client/src/components/DashboardLayout.tsx → Bare page wrapper (headerless, for embedding)
client/src/index.css             → Dark theme + green accent design tokens

server/marketData.ts             → Live candle fetching (Yahoo Finance chart API, 1-minute candles)
server/indicators.ts             → RSI, MACD, EMA/SMA, Bollinger Bands, Stochastic, momentum
server/signalEngine.ts           → CALL/PUT decision logic + accuracy scoring
server/signalService.ts          → Signal generation runs, outcome (WON/LOST) resolution
server/scheduledHandlers.ts      → POST /api/scheduled/generateSignals (cron endpoint, fires every 3 min)
server/routers.ts                → tRPC API (signals.latest, signals.recent, signals.history, stats, settings)

drizzle/schema.ts                → Tables: users, signals, user_settings, system_config
shared/signals.ts                → Pairs list, expiration options, broker links (shared client/server)
```

## How the Signal Engine Works

1. A scheduler calls `POST /api/scheduled/generateSignals` every 3 minutes.
2. The service fetches live 1-minute candles for 13 assets (10 forex majors, BTC/USD, ETH/USD, XAU/USD).
3. `signalEngine.ts` computes 6 indicators and combines them into a CALL/PUT vote with a confidence (accuracy) score.
4. One signal per pair per expiration (12 expirations: 1m–4hr) is stored **in UTC** in the `signals` table.
5. A resolver checks expired signals against the market price at expiry and marks them WON / LOST / PUSH.
6. Markets detected as closed (stale candles, e.g. forex weekends) are skipped — no fake signals.
7. The frontend polls via tRPC and converts all UTC timestamps to the visitor's local timezone in the browser.

## Running Locally

```bash
pnpm install
# Set DATABASE_URL (MySQL) in .env
pnpm drizzle-kit generate   # generate migrations if schema changed
pnpm dev                    # starts Express + Vite on port 3000
pnpm test                   # run the test suite
pnpm build && pnpm start    # production build
```

## Required Environment Variables (self-hosting)

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | MySQL connection string |
| `JWT_SECRET` | Session cookie signing (only needed if you keep auth) |

## Things to Replace When Self-Hosting

The app was built on the Manus platform; a few pieces are platform-managed and need substitutes if your team hosts it elsewhere:

1. **Scheduler** — On Manus, a managed cron hits `/api/scheduled/generateSignals` every 3 minutes with a signed header. Self-hosted, replace with any cron (e.g. `node-cron`, system crontab, or your infra's scheduler) calling that endpoint, and adapt the auth check in `server/scheduledHandlers.ts`.
2. **Auth (optional)** — Manus OAuth files live in `server/_core/oauth.ts`. The UI no longer requires login (settings persist in localStorage), so you can remove auth entirely or wire in your existing hfxcalculator user system.
3. **Market data** — `server/marketData.ts` primarily uses the Yahoo Finance public chart API (no key needed) with in-memory caching. For production-grade reliability consider a paid feed (Twelve Data, Polygon.io, Finnhub) — the fetch layer is isolated in one file to make swapping easy.

## Notes

- All signal timestamps are stored in UTC; conversion to local time happens client-side only.
- Signal accuracy is an indicator-agreement confidence score, not a guaranteed win probability. The Trade-Book records real WON/LOST outcomes for honest performance measurement.
- Direction labels are exactly "CALL ↑" and "PUT ↓" per spec; broker names are exactly: Pocket Option, Quotex, IQCent, VideForex, RaceOption, BinaryCent, QX Broker.

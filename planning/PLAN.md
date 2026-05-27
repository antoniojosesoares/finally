# FinAlly — AI Trading Workstation

## Project Specification

## 1. Vision

FinAlly (Finance Ally) is a visually stunning AI-powered trading workstation that streams live market data, lets users trade a simulated portfolio, and integrates an LLM chat assistant that can analyze positions and execute trades on the user's behalf. It looks and feels like a modern Bloomberg terminal with an AI copilot.

This is the capstone project for an agentic AI coding course. It is built entirely by Coding Agents demonstrating how orchestrated AI agents can produce a production-quality full-stack application. Agents interact through files in `planning/`.

## 2. User Experience

### First Launch

The user runs a single Docker command (or a provided start script). A browser opens to `http://localhost:8000`. No login, no signup. They immediately see:

- A watchlist of 10 default tickers with live-updating prices in a grid
- $10,000 in virtual cash
- A dark, data-rich trading terminal aesthetic
- An AI chat panel ready to assist

### What the User Can Do

- **Watch prices stream** — prices flash green (uptick) or red (downtick) with subtle CSS animations that fade
- **View sparkline mini-charts** — price action beside each ticker in the watchlist, accumulated on the frontend from the SSE stream since page load (sparklines fill in progressively)
- **Click a ticker** to see a larger detailed chart in the main chart area
- **Buy and sell shares** — market orders only, instant fill at current price, no fees, no confirmation dialog
- **Monitor their portfolio** — a heatmap (treemap) showing positions sized by weight and colored by P&L, plus a P&L chart tracking total portfolio value over time
- **View a positions table** — ticker, quantity, average cost, current price, unrealized P&L, % change
- **Chat with the AI assistant** — ask about their portfolio, get analysis, and have the AI execute trades and manage the watchlist through natural language
- **Manage the watchlist** — add/remove tickers manually or via the AI chat

### Visual Design

- **Dark theme**: backgrounds around `#0d1117` or `#1a1a2e`, muted gray borders, no pure black
- **Price flash animations**: brief green/red background highlight on price change, fading over ~500ms via CSS transitions
- **Connection status indicator**: a small colored dot (green = connected, yellow = reconnecting, red = disconnected) visible in the header
- **Professional, data-dense layout**: inspired by Bloomberg/trading terminals — every pixel earns its place
- **Responsive but desktop-first**: optimized for wide screens, functional on tablet

### Color Scheme
- Accent Yellow: `#ecad0a`
- Blue Primary: `#209dd7`
- Purple Secondary: `#753991` (submit buttons)

## 3. Architecture Overview

### Single Container, Single Port

```
┌─────────────────────────────────────────────────┐
│  Docker Container (port 8000)                   │
│                                                 │
│  FastAPI (Python/uv)                            │
│  ├── /api/*          REST endpoints             │
│  ├── /api/stream/*   SSE streaming              │
│  └── /*              Static file serving         │
│                      (Next.js export)            │
│                                                 │
│  SQLite database (volume-mounted)               │
│  Background tasks: market data + snapshots      │
└─────────────────────────────────────────────────┘
```

- **Frontend**: Next.js with TypeScript, built as a static export (`output: 'export'`), served by FastAPI as static files
- **Backend**: FastAPI (Python), managed as a `uv` project
- **Database**: SQLite, single file at `db/finally.db`, volume-mounted for persistence
- **Real-time data**: Server-Sent Events (SSE) — simpler than WebSockets, one-way server→client push, works everywhere
- **AI integration**: LiteLLM → OpenRouter (Cerebras for fast inference), with structured outputs for trade execution
- **Market data**: Environment-variable driven — simulator by default, real data via Massive API if key provided

### Why These Choices

| Decision | Rationale |
|---|---|
| SSE over WebSockets | One-way push is all we need; simpler, no bidirectional complexity, universal browser support |
| Static Next.js export | Single origin, no CORS issues, one port, one container, simple deployment |
| SQLite over Postgres | No auth = no multi-user = no need for a database server; self-contained, zero config |
| Single Docker container | Students run one command; no docker-compose for production, no service orchestration |
| uv for Python | Fast, modern Python project management; reproducible lockfile; what students should learn |
| Market orders only | Eliminates order book, limit order logic, partial fills — dramatically simpler portfolio math |

---

## 4. Directory Structure

```
finally/
├── frontend/                 # Next.js TypeScript project (static export)
├── backend/                  # FastAPI uv project (Python)
│   └── db/                   # Schema definitions, seed data, migration logic
├── planning/                 # Project-wide documentation for agents
│   ├── PLAN.md               # This document
│   └── ...                   # Additional agent reference docs
├── scripts/
│   ├── start_mac.sh          # Launch Docker container (macOS/Linux)
│   ├── stop_mac.sh           # Stop Docker container (macOS/Linux)
│   ├── start_windows.ps1     # Launch Docker container (Windows PowerShell)
│   └── stop_windows.ps1      # Stop Docker container (Windows PowerShell)
├── test/                     # Playwright E2E tests + docker-compose.test.yml
├── db/                       # Volume mount target (SQLite file lives here at runtime)
│   └── .gitkeep              # Directory exists in repo; finally.db is gitignored
├── Dockerfile                # Multi-stage build (Node → Python)
├── .env                      # Environment variables (gitignored, .env.example committed)
└── .gitignore
```

### Key Boundaries

- **`frontend/`** is a self-contained Next.js project. It knows nothing about Python. It talks to the backend via `/api/*` endpoints and `/api/stream/*` SSE endpoints. Internal structure is up to the Frontend Engineer agent.
- **`backend/`** is a self-contained uv project with its own `pyproject.toml`. It owns all server logic including database initialization, schema, seed data, API routes, SSE streaming, market data, and LLM integration. Internal structure is up to the Backend/Market Data agents.
- **`backend/db/`** contains schema SQL definitions and seed logic. The backend lazily initializes the database on first request — creating tables and seeding default data if the SQLite file doesn't exist or is empty.
- **`db/`** at the top level is the runtime volume mount point. The SQLite file (`db/finally.db`) is created here by the backend and persists across container restarts via Docker volume.
- **`planning/`** contains project-wide documentation, including this plan. All agents reference files here as the shared contract.
- **`test/`** contains Playwright E2E tests and supporting infrastructure (e.g., `docker-compose.test.yml`). Unit tests live within `frontend/` and `backend/` respectively, following each framework's conventions.
- **`scripts/`** contains start/stop scripts that wrap Docker commands.

---

## 5. Environment Variables

```bash
# Required: OpenRouter API key for LLM chat functionality
OPENROUTER_API_KEY=your-openrouter-api-key-here

# Optional: Massive (Polygon.io) API key for real market data
# If not set, the built-in market simulator is used (recommended for most users)
MASSIVE_API_KEY=

# Optional: Set to "true" for deterministic mock LLM responses (testing)
LLM_MOCK=false
```

### Behavior

- If `MASSIVE_API_KEY` is set and non-empty → backend uses Massive REST API for market data
- If `MASSIVE_API_KEY` is absent or empty → backend uses the built-in market simulator
- If `LLM_MOCK=true` → backend returns deterministic mock LLM responses (for E2E tests)
- The backend reads `.env` from the project root (mounted into the container or read via docker `--env-file`)

---

## 6. Market Data

> **Status: implemented.** See `planning/MARKET_DATA_SUMMARY.md` for the as-built module breakdown, public API, and test results. This section captures the design contract — downstream code must consume the existing module surface in `backend/app/market/` rather than re-deriving it.

### Two Implementations, One Interface

Both the simulator and the Massive client implement the `MarketDataSource` abstract base class. The factory `create_market_data_source(cache)` reads `MASSIVE_API_KEY` and returns the right source. All downstream code (SSE streaming, portfolio valuation, trade execution) reads from `PriceCache` and is source-agnostic.

> "Massive" is the Python package name; under the hood it wraps Polygon.io. Setting `MASSIVE_API_KEY` enables real market data via Polygon.io.

### Simulator (default)

- Geometric Brownian Motion with per-ticker drift/volatility from `seed_prices.py`
- Tick interval: 500ms
- Cholesky-correlated moves: tech 0.6, finance 0.5, cross-sector 0.3
- ~0.1% chance per tick per ticker of a 2-5% shock event for visual drama
- Realistic seed prices (AAPL ~$190, GOOGL ~$175, etc.)
- In-process asyncio task; no external dependencies
- Always-on — does not simulate market-closed gaps

### Massive API (optional)

- REST polling (not WebSocket) — works on all tiers
- Polls the union of cached tickers on a configurable interval
- Free tier (5 calls/min): poll every 15 seconds; paid tiers 2-15 seconds
- Outside market hours, Polygon returns the last close; the UI will show flat prices in this case — acceptable for the demo

### Public surface (consumed by portfolio, chat, SSE)

```python
from app.market import PriceCache, create_market_data_source

cache = PriceCache()
source = create_market_data_source(cache)  # reads MASSIVE_API_KEY
await source.start(["AAPL", ...])

cache.get("AAPL")          # PriceUpdate or None
cache.get_price("AAPL")    # float or None
cache.get_all()            # dict[str, PriceUpdate]
await source.add_ticker("TSLA")
await source.remove_ticker("AAPL")
await source.stop()
```

### SSE Streaming

- Endpoint: `GET /api/stream/prices`
- Long-lived; client uses native `EventSource` (built-in auto-reconnect).
- Server pushes whenever any ticker's price changes (version-counter detection in `PriceCache`); push cadence aligns with the source's tick rate (~500ms simulator, 15s+ Massive).
- Each event is a default-named `message` with a single JSON object in `data:`:

```json
{
  "ticker": "AAPL",
  "price": 191.42,
  "previous_price": 191.30,
  "change": 0.12,
  "direction": "up",
  "timestamp": "2026-05-26T14:23:01.123Z"
}
```

- `direction` is `"up"`, `"down"`, or `"flat"`. `timestamp` is UTC ISO 8601.

---

## 7. Database

### SQLite with Lazy Initialization

The backend opens the SQLite file on startup. If the file doesn't exist or required tables are missing, it creates the schema and seeds default data. No separate migration step; fresh Docker volumes start clean and seeded automatically.

### Concurrency

The backend uses `aiosqlite` with a single shared connection guarded by an `asyncio.Lock`. Trades and snapshots commit inside SQLite transactions for atomicity. This is sufficient for the single-user load; if multi-user is ever added, switch to per-request connections and enable WAL mode.

### Timestamps

All `*_at` columns are UTC ISO 8601 strings (e.g. `2026-05-26T14:23:01.123Z`). Code writes timestamps as `datetime.now(timezone.utc).isoformat()`.

### Schema

The app is single-user; there is no `user_id` column on any table. Watchlist and positions use `ticker` as the natural primary key. Append-only logs (trades, snapshots, chat messages) keep UUID ids for stable references.

**user_profile** — Single-row table holding user state.

- `cash_balance` REAL NOT NULL (seeded to `10000.0`)
- `created_at` TEXT NOT NULL (ISO UTC)
- Enforced single-row via `CHECK (rowid = 1)`.

**watchlist** — Tickers the user is watching.

- `ticker` TEXT PRIMARY KEY
- `added_at` TEXT NOT NULL (ISO UTC)

**positions** — Current holdings (one row per held ticker).

- `ticker` TEXT PRIMARY KEY
- `quantity` REAL NOT NULL (fractional shares supported)
- `avg_cost` REAL NOT NULL
- `updated_at` TEXT NOT NULL (ISO UTC)
- Rows are deleted when `quantity` reaches 0 after a sell.

**trades** — Append-only trade log.

- `id` TEXT PRIMARY KEY (UUID)
- `ticker` TEXT NOT NULL
- `side` TEXT NOT NULL (`"buy"` or `"sell"`)
- `quantity` REAL NOT NULL
- `price` REAL NOT NULL
- `executed_at` TEXT NOT NULL (ISO UTC)

**portfolio_snapshots** — Portfolio value over time. Recorded every 30 seconds by a background task, immediately after each trade, and once at seed time so the P&L chart has an anchor at $10,000.

- `id` TEXT PRIMARY KEY (UUID)
- `total_value` REAL NOT NULL
- `recorded_at` TEXT NOT NULL (ISO UTC)

**chat_messages** — Conversation history with the LLM.

- `id` TEXT PRIMARY KEY (UUID)
- `role` TEXT NOT NULL (`"user"` or `"assistant"`)
- `content` TEXT NOT NULL
- `actions` TEXT (JSON; trades executed, watchlist changes; null for user messages)
- `created_at` TEXT NOT NULL (ISO UTC)

### Default Seed Data

On lazy init:

- `user_profile`: one row with `cash_balance=10000.0`
- `watchlist`: AAPL, GOOGL, MSFT, AMZN, TSLA, NVDA, META, JPM, V, NFLX
- `portfolio_snapshots`: one row with `total_value=10000.0` at the seed timestamp

---

## 8. API Endpoints

All endpoints return JSON. Errors use FastAPI's default shape: `{"detail": "..."}` with an appropriate HTTP status code.

### Market Data

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/stream/prices` | SSE stream of live price updates (see §6 for payload) |

### Portfolio

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/portfolio` | Current positions, cash balance, total value, unrealized P&L |
| POST | `/api/portfolio/trade` | Execute a market order |
| GET | `/api/portfolio/history?since=...&limit=...` | Portfolio value snapshots (default last 1000, max 5000) |

**`POST /api/portfolio/trade`** — body: `{"ticker": "AAPL", "side": "buy", "quantity": 10}`.

- Fill price is `PriceCache.get_price(ticker)`. If the cache has no entry yet, the endpoint first calls `source.add_ticker(ticker)` and waits up to 5 seconds for the first price; if still missing, returns `503` with `"detail": "price unavailable"`.
- Off-watchlist trades are allowed; the trade does **not** auto-add to the watchlist.
- Buys validate sufficient cash; sells validate sufficient quantity. Validation failures return `400`.
- Cash update, position upsert (or delete when quantity hits 0), trade log insert, and portfolio snapshot all commit inside a single SQLite transaction.

### Watchlist

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/watchlist` | Current watchlist tickers with latest prices |
| POST | `/api/watchlist` | Add a ticker: `{"ticker": "PYPL"}` — calls `source.add_ticker()` |
| DELETE | `/api/watchlist/{ticker}` | Remove from watchlist; calls `source.remove_ticker()` only if no open position exists for that ticker |

### Chat

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/chat` | Send a message: `{"content": "..."}`; returns `{message, trades_executed, watchlist_changes_applied, errors}` |

### System

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/health` | Returns `{"status": "ok", "market_data": "simulator"\|"massive", "cache_size": N}` |

---

## 9. LLM Integration

When writing code to make calls to LLMs, use cerebras-inference skill to use LiteLLM via OpenRouter to the `openrouter/openai/gpt-oss-120b` model with Cerebras as the inference provider. Structured Outputs should be used to interpret the results.

There is an OPENROUTER_API_KEY in the .env file in the project root.

### How It Works

When the user sends a chat message, the backend:

1. Loads the user's current portfolio context (cash, positions with P&L, watchlist with live prices, total portfolio value)
2. Loads the last 20 rows from `chat_messages` in chronological order (older history remains in the table for review)
3. Constructs a prompt with a system message, portfolio context, conversation history, and the user's new message
4. Calls the LLM via LiteLLM → OpenRouter, requesting structured output, using the cerebras-inference skill
5. Parses the complete structured JSON response
6. Auto-executes any trades or watchlist changes specified in the response
7. Stores the message and executed actions in `chat_messages`
8. Returns the complete JSON response to the frontend (no token-by-token streaming — Cerebras inference is fast enough that a loading indicator is sufficient)

### Structured Output Schema

The LLM is instructed to respond with JSON matching this schema:

```json
{
  "message": "Your conversational response to the user",
  "trades": [
    {"ticker": "AAPL", "side": "buy", "quantity": 10}
  ],
  "watchlist_changes": [
    {"ticker": "PYPL", "action": "add"}
  ]
}
```

- `message` (required): The conversational text shown to the user
- `trades` (optional): Array of trades to auto-execute. Each trade goes through the same validation as manual trades (sufficient cash for buys, sufficient shares for sells)
- `watchlist_changes` (optional): Array of watchlist modifications

### Auto-Execution

Trades specified by the LLM execute automatically — no confirmation dialog. This is a deliberate design choice:
- It's a simulated environment with fake money, so the stakes are zero
- It creates an impressive, fluid demo experience
- It demonstrates agentic AI capabilities — the core theme of the course

If a trade fails validation (e.g., insufficient cash), the error is included in the chat response so the LLM can inform the user.

### System Prompt Guidance

The LLM should be prompted as "FinAlly, an AI trading assistant" with instructions to:
- Analyze portfolio composition, risk concentration, and P&L
- Suggest trades with reasoning
- Execute trades when the user asks or agrees
- Manage the watchlist proactively
- Be concise and data-driven in responses
- Always respond with valid structured JSON

### LLM Mock Mode

When `LLM_MOCK=true`, the backend returns deterministic mock responses instead of calling OpenRouter. This enables fast, free, reproducible E2E tests; development without an API key; and CI/CD pipelines.

**Mock contract** (so E2E tests and the frontend agree on shape):

- Default mock response: `{"message": "[MOCK] received: <first 40 chars of user input>", "trades": [], "watchlist_changes": []}`.
- If the user message starts with the literal prefix `mock-buy:TICKER:QTY` (e.g., `mock-buy:AAPL:5`), the mock returns one parsed trade `{"ticker": "AAPL", "side": "buy", "quantity": 5}` and a confirming message. This deterministically exercises the trade auto-execution path.
- If the user message starts with `mock-watch:TICKER` (e.g., `mock-watch:PYPL`), the mock returns one `watchlist_changes` entry `{"ticker": "PYPL", "action": "add"}`.

---

## 10. Frontend Design

### Layout

The frontend is a single-page application with a dense, terminal-inspired layout. The specific component architecture and layout system is up to the Frontend Engineer, but the UI should include these elements:

- **Watchlist panel** — grid/table of watched tickers with: ticker symbol, current price (flashing green/red on change), session change % (anchored against the first price observed for that ticker since page load), and a sparkline mini-chart accumulated from SSE since page load.
- **Main chart area** — larger chart for the currently selected ticker, fed by the same SSE-accumulated buffer as the sparklines. Page refresh discards the buffer and the chart re-fills as new ticks arrive — acceptable for the demo scope.
- **Portfolio heatmap** — treemap visualization where each rectangle is a position, sized by portfolio weight, colored by P&L (green = profit, red = loss)
- **P&L chart** — line chart showing total portfolio value over time, using data from `portfolio_snapshots`
- **Positions table** — tabular view of all positions: ticker, quantity, avg cost, current price, unrealized P&L, % change
- **Trade bar** — simple input area: ticker field, quantity field, buy button, sell button. Market orders, instant fill.
- **AI chat panel** — docked/collapsible sidebar. Message input, scrolling conversation history, loading indicator while waiting for LLM response. Trade executions and watchlist changes shown inline as confirmations.
- **Header** — portfolio total value (updating live), connection status indicator, cash balance

### Technical Notes

- Use `EventSource` for SSE connection to `/api/stream/prices`
- Use TradingView's Lightweight Charts (canvas) for the main chart and watchlist sparklines
- Price flash effect: on receiving a new price, briefly apply a CSS class with background color transition, then remove it
- All API calls go to the same origin (`/api/*`) — no CORS configuration needed
- Tailwind CSS for styling with a custom dark theme

---

## 11. Docker & Deployment

### Multi-Stage Dockerfile

```
Stage 1: Node 20 slim
  - Copy frontend/
  - npm install && npm run build (produces static export)

Stage 2: Python 3.12 slim
  - Install uv
  - Copy backend/
  - uv sync (install Python dependencies from lockfile)
  - Copy frontend build output into a static/ directory
  - WORKDIR /app
  - Expose port 8000
  - CMD: uvicorn serving FastAPI app
```

FastAPI serves the static frontend files and all API routes on port 8000. Working directory inside the container is `/app`; the backend writes the SQLite file at `/app/db/finally.db`.

### Docker Volume

The SQLite database persists via a bind mount of the project's `db/` directory:

```bash
docker run -v "$(pwd)/db:/app/db" -p 8000:8000 --env-file .env finally
```

A bind mount (rather than a named volume) is intentional: students can inspect `db/finally.db` directly on the host with the SQLite CLI or any GUI tool.

### Logging

Use the standard `logging` module. INFO for trade execution, SSE connect/disconnect, market-data source startup; DEBUG for individual price updates; WARNING for validation failures and LLM JSON parse retries. Output goes to stdout for Docker log capture.

### Start/Stop Scripts

**`scripts/start_mac.sh`** (macOS/Linux):
- Builds the Docker image if not already built (or if `--build` flag passed)
- Runs the container with the volume mount, port mapping, and `.env` file
- Prints the URL to access the app
- Optionally opens the browser

**`scripts/stop_mac.sh`** (macOS/Linux):
- Stops and removes the running container
- Does NOT remove the volume (data persists)

**`scripts/start_windows.ps1`** / **`scripts/stop_windows.ps1`**: PowerShell equivalents for Windows.

All scripts should be idempotent — safe to run multiple times.

---

## 12. Testing Strategy

### Backend Unit Tests (pytest, within `backend/`)

- Market data: simulator generates valid prices, GBM math is correct, Massive API response parsing works, both implementations conform to the abstract interface (already implemented — see `MARKET_DATA_SUMMARY.md`, 73 tests passing)
- Portfolio: trade execution logic, P&L calculations, edge cases (selling more than owned, buying with insufficient cash, selling at a loss), atomicity of the trade transaction
- LLM: structured output parsing handles all valid schemas, graceful handling of malformed responses, trade validation within chat flow, mock-mode shortcuts (`mock-buy:`, `mock-watch:`)
- API routes: correct status codes, response shapes, error handling

Frontend behavior is covered exclusively by the E2E suite — no component-level unit tests. For a single-user demo with one user flow, RTL coverage duplicates Playwright at higher maintenance cost.

### E2E Tests (in `test/`)

**Infrastructure**: A separate `docker-compose.test.yml` in `test/` that spins up the app container plus a Playwright container. This keeps browser dependencies out of the production image.

**Environment**: Tests run with `LLM_MOCK=true` by default for speed and determinism.

**Key Scenarios**:
- Fresh start: default watchlist appears, $10k balance shown, prices are streaming
- Add and remove a ticker from the watchlist
- Buy shares: cash decreases, position appears, portfolio updates
- Sell shares: cash increases, position updates or disappears
- Portfolio visualization: heatmap renders with correct colors, P&L chart has data points
- AI chat (mocked): send a message, receive a response, trade execution appears inline
- SSE resilience: disconnect and verify reconnection

---

## 13. Decisions Log

Non-obvious decisions made during plan refinement. See git history for the original review notes that motivated each.

- **Single-user schema.** Removed `user_id` columns; `watchlist`/`positions` use `ticker` as PK. `user_profile` is a one-row table without an id. Append-only logs (`trades`, `portfolio_snapshots`, `chat_messages`) keep UUID ids. Future multi-user will require an SSE/background-task rework regardless, not just a column add.
- **Main chart data source.** Sparklines and detail chart both accumulate from the SSE stream client-side since page load. Page refresh discards the buffer.
- **Off-watchlist trading allowed.** `POST /api/portfolio/trade` auto-calls `source.add_ticker()` and waits up to 5s for a first price; 503 if still missing. Trade does not auto-add to watchlist.
- **LLM context window: last 20 messages.** Older history stays in `chat_messages`.
- **LLM mock contract.** Deterministic `[MOCK] received: ...` reply by default. `mock-buy:TICKER:QTY` and `mock-watch:TICKER` prefixes deterministically exercise trades and watchlist actions for E2E.
- **Storage volume.** Bind mount `-v "$(pwd)/db:/app/db"` so students can inspect `finally.db` directly.
- **Concurrency.** `aiosqlite` with a single shared connection + `asyncio.Lock`; trades commit in one transaction.
- **Frontend stack.** Next.js static export retained.
- **Charting.** Lightweight Charts for both watchlist sparklines and the main chart. Recharts dropped.
- **Frontend unit tests dropped.** Playwright E2E covers frontend behavior.
- **Cloud deployment / Terraform stretch removed** from scope.
- **Error responses.** FastAPI default `{"detail": "..."}` everywhere.
- **Timestamps.** All `*_at` columns are UTC ISO 8601.
- **Initial $10k snapshot** seeded at first init so the P&L chart has an anchor.

### Open items still worth a decision

- Whether the simulator should emulate "market closed" gaps for parity with Massive (currently always-on).
- Whether `portfolio_snapshots` should run at 30s only while an SSE client is connected, or unconditionally (currently unconditional).
- Whether to add a server-side per-ticker ring buffer later, so the main chart survives page refresh (currently SSE-only).

---

## 14. Review Feedback

### Issues

**High: SSE payload contract may conflict with the implemented market-data module.**
Section 6 specifies that `/api/stream/prices` emits one ticker update per SSE message with an ISO-8601 `timestamp`. Verify that the implemented router in `backend/app/market/stream.py` emits exactly this shape — one object per event — rather than a bulk map of all cached prices. Also confirm that `timestamp` is serialized as ISO-8601 and not as Unix seconds. Because Section 6 declares market data as already implemented and says downstream code must consume it as-is, any mismatch between the plan's contract and the actual implementation will cause frontend agents to build against the wrong shape and fail at runtime. Resolve before frontend work begins.

**Medium: timestamp format is internally inconsistent.**
Section 7 shows `...Z`-suffixed examples (e.g. `2026-05-26T14:23:01.123Z`) but instructs implementers to write `datetime.now(timezone.utc).isoformat()`, which produces `+00:00`-suffixed strings, not `Z`. Define and enforce a single helper across the codebase, for example:

```python
datetime.now(timezone.utc).isoformat(timespec="milliseconds").replace("+00:00", "Z")
```

or update all examples to accept `+00:00`.

**Medium: required backend dependencies are not listed anywhere as an explicit checklist.**
The plan references `aiosqlite` (Section 7), `litellm` and OpenRouter (Section 9), and a dotenv/settings package for reading `.env`, but `backend/pyproject.toml` currently only includes FastAPI, uvicorn, numpy, massive, and rich. Because Docker runs `uv sync` from the lockfile, any agent that adds a new feature without first running `uv add <dep>` will produce a broken image. Add a dependency checklist to this plan (or to `backend/CLAUDE.md`) covering at minimum: `aiosqlite`, `litellm`, `python-dotenv` (or equivalent).

### Questions and Clarifications

- **Watchlist initial render.** `GET /api/watchlist` is specified to return tickers with latest prices, but the UI watchlist grid also needs session-change % (anchored to first observed price since page load). That baseline is accumulated client-side from SSE. On first render before any SSE tick arrives, what should the change field show — zero, null, or omitted? Clarify expected initial-state behavior.

- **Chat message persistence.** Section 7 defines `chat_messages` with a `role` column supporting `"user"` and `"assistant"`. Section 9 says to store "the message and executed actions". Confirm that both the user message and the assistant response are each written as separate rows (one `role="user"`, one `role="assistant"`), so conversation history reconstruction is straightforward.

- **`GET /api/watchlist` response shape.** The spec says "current watchlist tickers with latest prices" but does not give the exact JSON shape. Specify the response schema (e.g. `[{"ticker": "AAPL", "price": 191.42}]`) so frontend and backend agents agree without negotiation.

- **Off-watchlist tickers in the price stream.** If a user buys a ticker not on their watchlist, the trade endpoint calls `source.add_ticker()`. Will that ticker then appear in the SSE stream? If yes, the frontend will receive price updates for tickers it has no watchlist row for — is that intentional, and how should the frontend handle it?

### Simplification Opportunities

- **`user_profile` single-row enforcement via `CHECK (rowid = 1)`** is a non-obvious SQLite trick. A simpler guard is to use `INSERT OR REPLACE` with a hardcoded `id = 1` integer PK, which is idiomatic and self-documenting.

- **LLM context: last 20 messages** — with Cerebras fast inference and a small context, you could simplify to "all messages in the last session" (i.e. since last DB reset) capped at a token budget, avoiding the arbitrary 20-row magic number. But the current approach is fine for the demo.

- **`portfolio_snapshots` background task** — consider recording a snapshot only after a trade and on SSE connect (not on a fixed 30s timer), which eliminates a background task entirely and keeps the P&L chart anchored to meaningful events. The current 30s timer is fine for the demo but adds moving parts.

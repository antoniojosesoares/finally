# FinAlly — AI Trading Workstation

An AI-powered trading workstation with live market data, simulated portfolio management, and an LLM chat assistant that can analyze positions and execute trades.

## Features

- Live-streaming prices with flash animations (green/red uptick/downtick)
- Watchlist with sparkline mini-charts
- Buy/sell market orders against a $10,000 virtual portfolio
- Portfolio heatmap (treemap) and P&L chart
- AI chat assistant (FinAlly) that analyzes positions and executes trades via natural language

## Quick Start

```bash
cp .env.example .env
# Edit .env and add your OPENROUTER_API_KEY
./scripts/start_mac.sh
```

Open [http://localhost:8000](http://localhost:8000).

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENROUTER_API_KEY` | Yes | OpenRouter API key for LLM chat |
| `MASSIVE_API_KEY` | No | Polygon.io key for real market data (uses simulator if unset) |
| `LLM_MOCK` | No | Set `true` for deterministic mock LLM responses (testing) |

## Architecture

Single Docker container on port 8000:

- **Frontend**: Next.js static export (TypeScript, Tailwind, Lightweight Charts)
- **Backend**: FastAPI + Python (uv), SSE for real-time prices
- **Database**: SQLite at `db/finally.db` (volume-mounted, persists across restarts)
- **AI**: LiteLLM → OpenRouter → Cerebras inference

## Development

```bash
# Backend
cd backend && uv run uvicorn app.main:app --reload

# Frontend
cd frontend && npm run dev
```

## Testing

```bash
# Backend unit tests
cd backend && uv run pytest

# E2E tests (requires Docker)
cd test && docker compose -f docker-compose.test.yml up
```

## Scripts

| Script | Description |
|--------|-------------|
| `scripts/start_mac.sh` | Build and run Docker container (macOS/Linux) |
| `scripts/stop_mac.sh` | Stop and remove container |
| `scripts/start_windows.ps1` | Windows PowerShell equivalent |
| `scripts/stop_windows.ps1` | Windows PowerShell stop |

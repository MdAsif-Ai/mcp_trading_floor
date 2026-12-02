![Autonomous Traders — MCP Trading Floor](assets/banner.jpg)

# Autonomous Traders — MCP Trading Floor

An autonomous multi-agent equity trading simulation built on the **Model Context Protocol (MCP)** and the **OpenAI Agents SDK**. Four AI trader agents—each endowed with a distinct investment philosophy, persistent knowledge-graph memory, web research capabilities, and a `$10,000` starting balance—autonomously research markets, execute trades, rebalance portfolios, evolve their strategies, and stream live telemetry to two real-time dashboards.

---

## Table of Contents

- [What It Does](#what-it-does)
- [System Architecture](#system-architecture)
- [The Four Traders](#the-four-traders)
- [How a Trading Cycle Works](#how-a-trading-cycle-works)
- [Market Data: Live & Simulated](#market-data-live--simulated)
- [Dashboards & API](#dashboards--api)
- [Configuration](#configuration)
- [Running the Project](#running-the-project)

---

## What It Does

- **Autonomous Multi-Agent Floor**: Runs four independent trader agents concurrently on a configurable schedule (`RUN_EVERY_N_MINUTES`, default `60` minutes).
- **Alternating Trade & Rebalance Cycles**: Each trader alternates between **opportunity discovery** (finding new trades) and **portfolio rebalancing** (reviewing existing holdings and optionally rewriting its own investment strategy).
- **Tool-Use via MCP (`stdio`)**: Every trader connects to local MCP servers for account management, market prices, and push notifications, plus a dedicated **Researcher** sub-agent connected to web search, page fetching, and a per-trader persistent libSQL knowledge graph.
- **Zero-Key Out-of-the-Box Market Simulation**: Works immediately without a market-data API key via a deterministic, smooth 5-octave noise price simulator—or seamlessly upgrades to live US equity data when `MASSIVE_API_KEY` is provided.
- **Real-Time Observability**: Custom OpenAI Agents SDK `TracingProcessor` (`LogTracer`) captures trace, agent, function, generation, response, and account events into SQLite, rendered live in both a **Vite + TypeScript + uPlot** web dashboard and a **Gradio** dashboard.

---

## System Architecture

```mermaid
flowchart TB
    Scheduler["Trading Floor Scheduler<br/>(async loop every N minutes)"]

    subgraph Agents["Autonomous Trader Agents (x4)"]
        T1["Warren · Patience"]
        T2["George · Bold"]
        T3["Ray · Systematic"]
        T4["Cathie · Crypto"]
    end

    Scheduler -->|asyncio.gather| Agents

    subgraph AgentRuntime["Per-Trader Runtime"]
        Trader["Trader Agent<br/>(max 30 turns)"]
        Researcher["Researcher Sub-Agent<br/>(exposed as tool)"]
        Tracer["LogTracer<br/>(TracingProcessor)"]
        Trader -->|Researcher tool| Researcher
        Trader -.->|spans & traces| Tracer
    end

    Agents --> AgentRuntime

    subgraph TraderMCP["Trader MCP Servers (stdio)"]
        AccountsMCP["Accounts Server<br/>get_balance, get_holdings,<br/>buy_shares, sell_shares,<br/>change_strategy + resources"]
        MarketMCP["Market Data Server<br/>Massive MCP or<br/>Built-in Simulator"]
        PushMCP["Push Server<br/>Pushover notifications"]
    end

    subgraph ResearcherMCP["Researcher MCP Servers (stdio)"]
        TavilyMCP["Tavily Search<br/>(tavily_search)"]
        FetchMCP["Fetch Server<br/>(mcp-server-fetch)"]
        MemoryMCP["Memory Knowledge Graph<br/>(mcp-memory-libsql)"]
    end

    Trader --> TraderMCP
    Researcher --> ResearcherMCP

    subgraph Storage["Persistence Layer"]
        SQLite[("SQLite: accounts.db<br/>accounts + logs")]
        MemDB[("libSQL: memory/&lt;name&gt;.db<br/>per-trader knowledge graph")]
    end

    AccountsMCP <--> SQLite
    Tracer --> SQLite
    MemoryMCP <--> MemDB

    subgraph UI["Dashboards (Read-Only Consumers)"]
        FastAPI["FastAPI Server (:8000)<br/>JSON REST API"]
        ViteUI["Web Dashboard (:5173)<br/>TypeScript + uPlot + Heatmap"]
        GradioUI["Gradio Demo UI<br/>Plotly + DataFrames"]
        SQLite --> FastAPI --> ViteUI
        SQLite --> GradioUI
    end
```

---

## The Four Traders

![Four Trader Agents & MCP Hub](assets/banner.svg)

All four accounts start with `$10,000.00` (`INITIAL_BALANCE = 10_000.0`). Trades incur a simulated `0.2%` bid/ask spread (`SPREAD = 0.002`)—buys execute at `price × 1.002` and sells at `price × 0.998`.

| Trader | Persona | Strategy Focus | Default Model (`USE_MANY_MODELS=false`) | Multi-Model (`USE_MANY_MODELS=true`) |
| :--- | :--- | :--- | :--- | :--- |
| **Warren** | *Patience* (Warren Buffett) | Long-term value investing, intrinsic value, steady cash flows, strong fundamentals | `gpt-5.4-mini` | `gpt-5.5` |
| **George** | *Bold* (George Soros) | Aggressive contrarian macro trading, geopolitical & economic mispricings | `gpt-5.4-mini` | `deepseek-v4-flash` |
| **Ray** | *Systematic* (Ray Dalio) | Risk parity, macroeconomic cycles, central bank policy, cross-asset diversification | `gpt-5.4-mini` | `gemini-3.5-flash` |
| **Cathie** | *Crypto* (Cathie Wood) | Disruptive innovation & high-volatility Crypto ETFs | `gpt-5.4-mini` | `grok-4.3` |

> [!NOTE]
> Model routing also supports any OpenRouter model identifier containing `/` (e.g., `anthropic/claude-...`) via `OPENROUTER_API_KEY`.

---

## How a Trading Cycle Works

Each trader alternates its `do_trade` flag on every scheduled run, switching between **Opportunity Discovery** (`trade_message`) and **Portfolio Rebalancing** (`rebalance_message`):

```mermaid
sequenceDiagram
    autonumber
    participant S as Scheduler
    participant T as Trader Agent
    participant A as Accounts MCP (stdio)
    participant R as Researcher Sub-Agent
    participant M as Market MCP (stdio)
    participant P as Push MCP (stdio)
    participant DB as SQLite (accounts.db)

    S->>T: Start run_with_trace()
    T->>A: Read account & strategy resources
    A->>DB: Load account JSON
    DB-->>T: Balance, holdings, strategy

    alt do_trade == true
        Note over T: Opportunity Discovery (trade_message)
    else do_trade == false
        Note over T: Rebalance & Strategy Review (rebalance_message)
    end

    T->>R: Ask for market news & opportunities
    R->>R: Recall/store entities in libSQL memory
    R-->>T: Summarized research findings

    T->>M: Lookup share price / fundamentals
    M-->>T: Current price (Massive or Simulator)

    opt Execute Trades
        T->>A: buy_shares / sell_shares (with rationale)
        A->>DB: Update balance, holdings, transactions & log
    end

    opt Strategy Evolution (optional)
        T->>A: change_strategy(new_strategy)
        A->>DB: Persist updated strategy
    end

    T->>P: push("Brief activity summary")
    T-->>S: 2–3 sentence portfolio appraisal
    Note over S,T: Flip do_trade = not do_trade
```

---

## Market Data: Live & Simulated

The market layer automatically adapts based on whether `MASSIVE_API_KEY` is configured:

```mermaid
flowchart LR
    Req["Price Request<br/>get_share_price(symbol)"] --> KeyCheck{"MASSIVE_API_KEY<br/>set?"}

    KeyCheck -->|No| Sim["Built-in Simulator<br/>5-octave deterministic noise<br/>Base $20–$499 · ±40% swing"]
    KeyCheck -->|Yes| T1["Tier 1: Last Trade<br/>get_last_trade()"]

    T1 -->|OK| Price["Return Live Price"]
    T1 -->|Plan/API Error| T2["Tier 2: Snapshot<br/>get_snapshot_ticker()"]
    T2 -->|OK| Price
    T2 -->|Plan/API Error| T3["Tier 3: Previous Close<br/>get_previous_close_agg()"]
    T3 -->|OK| Price
    T3 -->|Unavailable| Sim
```

- **Tier Memory**: Once a Massive API tier succeeds, `plan_tier` is cached so lower-tier plans do not repeatedly fail on restricted endpoints.
- **Deterministic Simulator**: Seeded by `SHA-256(ticker)` and UTC timestamp (`days` since `2025-01-01`), ensuring smooth, repeatable price movements across processes without external API calls.
- **Market Hours**: When `MASSIVE_API_KEY` is set, the scheduler checks `is_market_open()` before running traders (unless `RUN_EVEN_WHEN_MARKET_IS_CLOSED=true`). In simulator mode, the market is always treated as open.

---

## Dashboards & API

The project includes two independent UI options that read from the same `accounts.db` database:

### 1. Modern Web Dashboard (FastAPI + Vite / TypeScript)

A lightweight, zero-framework TypeScript dashboard (`uPlot` charts + custom CSS) served by Vite (`:5173`), backed by a read-only FastAPI service (`:8000`):

- **2×2 Trader Grid**: Displays portfolio value, total PnL, active strategy, `uPlot` time-series chart with green/red trend gradient, proportional **holdings heatmap** (tiles sized by market value, coloured by unrealised PnL, flashing on price ticks), live **activity log** (polled every `2s`), and **recent trades** (data polled every `6s`).
- **Live Leader Highlight**: Automatically highlights the trader with the highest current portfolio value.
- **Sidebar**: Shows market data source (`Live market` vs. `Simulated`), market open/closed status, a sorted `%` returns leaderboard, and a dark/light theme toggle persisted in `localStorage`.

**FastAPI Endpoints**:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/traders` | List of the 4 traders (`name`, `lastname`, `model_name`) |
| `GET` | `/api/market` | Active price source (`massive` \| `simulator`) and `is_market_open` |
| `GET` | `/api/traders/{name}` | Full trader state: balance, strategy, portfolio value, PnL, holdings with avg cost & unrealised PnL, transactions, and time series |
| `GET` | `/api/traders/{name}/logs?last_n=13` | Most recent trace & account log entries with panel colour codes |

### 2. Gradio Demo Dashboard

An all-Python dashboard (`demo/ui.py`) that reads `accounts.db` directly in-process, displaying Plotly portfolio charts, HTML PnL banners, colour-coded trace logs (refreshed every `0.5s`), and Holdings/Transactions tables (refreshed every `120s`).

---

## Configuration

Create a `.env` file in the project root with the keys you need:

| Variable | Required | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `OPENAI_API_KEY` | Yes (default mode) | — | Powers `gpt-5.4-mini` / `gpt-5.5` via OpenAI Agents SDK |
| `TAVILY_API_KEY` | Yes (for web search) | — | Enables `tavily_search` in the Researcher agent |
| `MASSIVE_API_KEY` | No | *Simulator* | Enables live market data & Massive MCP server |
| `PUSHOVER_USER` | No | — | Pushover user key for trade summary notifications |
| `PUSHOVER_TOKEN` | No | — | Pushover app token for trade summary notifications |
| `RUN_EVERY_N_MINUTES` | No | `60` | Interval between trading floor cycles |
| `RUN_EVEN_WHEN_MARKET_IS_CLOSED` | No | `false` | Set `true` to run cycles outside US market hours |
| `USE_MANY_MODELS` | No | `false` | Set `true` to assign distinct LLMs to each trader |
| `DEEPSEEK_API_KEY` | If `USE_MANY_MODELS=true` | — | Used by George (`deepseek-v4-flash`) |
| `GOOGLE_API_KEY` | If `USE_MANY_MODELS=true` | — | Used by Ray (`gemini-3.5-flash`) |
| `GROK_API_KEY` | If `USE_MANY_MODELS=true` | — | Used by Cathie (`grok-4.3`) |
| `OPENROUTER_API_KEY` | Optional | — | Used if any model name includes `/` |

---

## Running the Project

### Prerequisites

- **Python** managed with [`uv`](https://docs.astral.sh/uv/)
- **Node.js & npm/npx** (for `tavily-mcp`, `mcp-memory-libsql`, and the Vite web dashboard)

### 1. Initialize / Reset Trader Accounts

Seeds `accounts.db` with all four traders, `$10,000` starting balances, and their initial investment strategies:

```bash
uv run -m backend.reset
```

### 2. Start the Autonomous Trading Floor

Runs the scheduler loop in the foreground:

```bash
uv run -m backend.trading_floor
```

### 3. Launch a Dashboard

**Option A — Modern Web Dashboard (Recommended)**

In one terminal, start the FastAPI backend:

```bash
uv run uvicorn backend.api:app --port 8000
```

In a second terminal, install frontend dependencies and start Vite:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser (Vite proxies `/api` requests to `http://127.0.0.1:8000`).

**Option B — Gradio Demo Dashboard**

```bash
uv run python -c "from demo.ui import create_ui; create_ui().launch()"
```

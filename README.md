# SynapseTrade

**Adaptive multi-agent trading intelligence for Solana. Built on nanobot, powered by Kimi K2, gated by humans.**

SynapseTrade is a semi-autonomous Solana memecoin trading system that deploys four specialized AI agents — each with autonomous tool access, persistent memory, and real-time streaming — to detect, evaluate, and propose trades under human oversight. Agents learn from outcomes and adapt their confidence over time.

---

## What It Does

SynapseTrade runs two parallel trading modules:

| Module | What It Does | Detection Speed |
|--------|-------------|-----------------|
| **Whale Copy Tracker** | Polls tracked whale wallets via Helius, evaluates their buy signals for copy-trade opportunities | ~5 seconds |
| **Token Launch Sniper** | Listens to PumpDev WebSocket for new token launches, evaluates snipe entries | ~2-5 seconds |

Both modules feed into a **human approval gate** — every trade proposal requires explicit user approval before execution via Jupiter Swap API.

### The Four Agents

| Agent | Role | Trigger | Key Tools |
|-------|------|---------|-----------|
| `whale_tracker` | Detect whale buys, evaluate copy-trades | Cron every 5s | Helius, DexScreener, RugCheck, wallet scoring |
| `token_sniper` | Evaluate new token launches | PumpDev WebSocket | DexScreener, RugCheck, PumpDev, creator check |
| `portfolio_manager` | Execute approved trades, track P&L, suggest exits | Cron every 60s + approvals | Jupiter swap, price oracle, position tracking |
| `risk_guardian` | Monitor drawdowns, detect rugs, emergency close | P&L < -30%, panic button, re-flags | Emergency close, market correlation, RugCheck batch |

### Key Capabilities

- **Autonomous tool selection**: Agents dynamically choose which data tools to call based on context — not rigid pre-fetching
- **Dream memory**: Persistent memory learns which whale patterns and launch signals are predictive across sessions
- **Competitive evaluation**: Multiple evaluation strategies score the same opportunity simultaneously — best proposal wins
- **Real-time agent streaming**: Watch agents think in real time via the React reasoning panel
- **Adaptive analysis depth**: Tokens scoring below 20 are rejected in 2 seconds; high-potential tokens get full deep-dive analysis
- **Safety-first architecture**: Every token passes RugCheck + Solscan safety analysis before reaching the LLM

---

## Architecture

```
React UI (Port 5173)
  Live Feed | Portfolio | Agent Reasoning Panel
                | WebSocket / REST
                |
    FastAPI — Thin Gateway + Human Approval Gate
      /proposals  /portfolio  /wallets  /settings  /ws/feed
                |
      nanobot Agent Runtime
      ┌─────────────────────────────────────────┐
      |  whale_tracker  |  token_sniper         |
      |  portfolio_mgr  |  risk_guardian        |
      |                                         |
      |  Shared: Dream Memory, Langfuse Tracing,|
      |          MCP Tool Registry, Cron        |
      └─────────────────────────────────────────┘
                |
      Data: Helius | DexScreener | RugCheck | Jupiter | PumpDev WS
```

### Design Principles

1. **Speed matters, but intelligence wins.** Agents spend compute on analysis quality, not just execution velocity.
2. **Human-in-the-loop.** No trade executes without explicit approval. Auto-execute is opt-in only.
3. **Fail closed.** If a safety API fails or times out, the token is marked unsafe — never the reverse.
4. **Learn or die.** Dream memory persists outcomes so agents improve their scoring over time.
5. **Transparent reasoning.** Every agent decision is streamed to the UI and traced in Langfuse.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Agent runtime | nanobot-ai (multi-agent orchestration, tool system, Dream memory) |
| LLM reasoning | Moonshot Kimi K2 |
| API gateway | FastAPI + WebSocket |
| Frontend | React 19 + Vite |
| Database | SQLite (async via aiosqlite) |
| ORM | SQLAlchemy 2.0 |
| Trade execution | Jupiter Swap API v6 |
| Data sources | Helius API, DexScreener, RugCheck.xyz, PumpDev WebSocket |
| Observability | Langfuse |
| Tool protocol | MCP (Model Context Protocol) |
| Wallet | solana-py Keypair |
| Config | Pydantic Settings |
| Logging | structlog |

---

## Project Structure

```
synapsetrade/
├── backend/
│   ├── main.py                          # FastAPI app + nanobot init
│   ├── config.py                        # Pydantic settings
│   │
│   ├── nanobot_config/
│   │   ├── agents.yaml                  # 4 agent definitions
│   │   ├── memory_config.yaml           # Dream memory settings
│   │   ├── cron_jobs.yaml               # Scheduled triggers
│   │   └── mcp_servers.json             # MCP registry
│   │
│   ├── nanobot_tools/                   # Trading tools (20 total)
│   │   ├── helius_tools.py
│   │   ├── dexscreener_tools.py
│   │   ├── rugcheck_tools.py
│   │   ├── jupiter_tools.py
│   │   ├── database_tools.py
│   │   ├── scoring_tools.py
│   │   └── market_tools.py
│   │
│   ├── nanobot_bridge/                  # FastAPI <-> nanobot
│   │   ├── proposal_gate.py             # Human approval interception
│   │   ├── stream_relay.py              # WS relay to React
│   │   ├── lifecycle.py                 # Init/shutdown hooks
│   │   └── event_mapper.py
│   │
│   ├── routers/                         # FastAPI routes
│   │   ├── proposals.py
│   │   ├── portfolio.py
│   │   ├── wallets.py
│   │   ├── settings.py
│   │   ├── health.py
│   │   └── ws.py
│   │
│   ├── database/
│   │   ├── db.py
│   │   └── models.py                    # Proposal, Position, Wallet, AgentLog, RiskEvent
│   │
│   ├── services/                        # Low-level API clients
│   │   ├── helius.py
│   │   ├── dexscreener.py
│   │   ├── rugcheck.py
│   │   ├── jupiter.py
│   │   └── pumpdev_ws.py
│   │
│   ├── scoring/
│   │   ├── launch_scorer.py             # 0-100 launch score
│   │   └── whale_scorer.py              # Wallet performance score
│   │
│   └── utils/
│       ├── logging_config.py
│       └── time_utils.py
│
├── frontend/                            # React 19 + Vite
│   └── src/
│       ├── components/
│       │   ├── LiveFeed.tsx
│       │   ├── ProposalCard.tsx
│       │   ├── Portfolio.tsx
│       │   ├── AgentStream.tsx          # Real-time reasoning
│       │   ├── AgentStatus.tsx
│       │   └── SettingsPanel.tsx
│       ├── hooks/
│       │   ├── useWebSocket.ts
│       │   ├── useProposals.ts
│       │   ├── usePortfolio.ts
│       │   └── useAgentStream.ts
│       ├── api/
│       │   └── client.ts
│       └── App.tsx
│
├── mcp_servers/                         # MCP tool servers (optional)
├── tests/
├── requirements.txt
├── .env.example
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## Quick Start

### Prerequisites

- Python 3.11+
- Node.js 20+
- Solana wallet with base58 private key
- API keys: Helius, Moonshot (Kimi K2), Langfuse (optional)

### 1. Clone and Install

```bash
git clone https://github.com/yourusername/synapsetrade.git
cd synapsetrade

# Backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Frontend
cd frontend
npm install
```

### 2. Configure Environment

```bash
cp .env.example .env
# Edit .env with your API keys and wallet
```

Key variables:
```bash
KIMI_API_KEY=your_moonshot_key
HELIUS_API_KEY=your_helius_key
WALLET_PRIVATE_KEY=your_base58_key
MAX_POSITION_SIZE_USD=50
JUPITER_SLIPPAGE_BPS=300
```

### 3. Run

```bash
# Backend
cd backend
uvicorn main:app --reload --port 8000

# Frontend (new terminal)
cd frontend
npm run dev
```

The UI is available at `http://localhost:5173`. The API is at `http://localhost:8000`.

---

## How a Trade Flows Through the System

```
[1] New token launches on PumpDev
          |
[2] token_sniper agent receives WebSocket event
          |
[3] Agent dynamically selects tools:
    - token_score_calculator (numeric score: 0-100)
    - dexscreener_token_data (price, liquidity, volume)
    - rugcheck_safety (mint authority, LP lock, holder concentration)
    - creator_wallet_check (is creator new?)
          |
[4] Kimi K2 evaluates with tool results + Dream memory recall
          |
[5] risk_guardian audits the evaluation (second opinion)
          |
[6] Proposal appears in React Live Feed with:
    - Confidence score, reasoning, data sources used
    - Real-time agent thought stream
    - 3-minute countdown timer
          |
[7] User clicks Approve
          |
[8] portfolio_manager executes via Jupiter Swap API
          |
[9] Position opened, streamed to Portfolio view
          |
[10] Outcome stored in Dream memory for future learning
```

---

## Safety Architecture

Every token passes a multi-layer safety stack before reaching human eyes:

| Layer | What It Checks | Tool |
|-------|---------------|------|
| Numeric score | Volume, liquidity, buy ratio, age | `token_score_calculator` (must be >= 50) |
| RugCheck.xyz | Mint authority, freeze authority | `rugcheck_safety` |
| Solscan | LP locked, top 10 holder % | `rugcheck_safety` |
| Creator analysis | New wallet check, past token history | `creator_wallet_check` |
| LLM reasoning | Kimi K2 evaluates all signals together | `kimi-k2` inference |
| Human gate | Explicit approve/reject required | React UI |

**Fail-closed design**: If any safety API fails or times out, the token is marked unsafe. No exceptions.

---

## Configuration

All tuning parameters are environment-driven via `.env`:

```bash
# Agent control
AGENT_WHALE_ENABLED=true
AGENT_SNIPER_ENABLED=true
AGENT_PORTFOLIO_ENABLED=true
AGENT_RISK_ENABLED=true

# Timing
WHALE_POLL_INTERVAL=5s
PORTFOLIO_UPDATE_INTERVAL=60s
RISK_CHECK_INTERVAL=30s
PROPOSAL_EXPIRY_SECONDS=180

# Trading limits
MAX_POSITION_SIZE_USD=50
JUPITER_SLIPPAGE_BPS=300
FAST_PATH_SCORE_THRESHOLD=85        # Skip LLM for high-confidence tokens
FAST_PATH_ENABLED=true

# Danger mode (use with caution)
AUTO_APPROVE_ENABLED=false          # Auto-execute without human approval
AUTO_APPROVE_MAX_SIZE_USD=5
AUTO_APPROVE_MIN_SCORE=90

# LLM tuning
KIMI_TIMEOUT_SECONDS=3              # LLM call timeout
LLM_FALLBACK_ENABLED=true           # Rule-based fallback on timeout
```

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/proposals` | List proposals (filter by status) |
| `POST` | `/proposals/{id}/approve` | Approve and execute trade |
| `POST` | `/proposals/{id}/reject` | Reject proposal |
| `GET` | `/portfolio/positions` | Open positions with P&L |
| `GET` | `/portfolio/history` | Trade history + realized P&L |
| `POST` | `/portfolio/positions/{id}/close` | Close position |
| `GET` | `/wallets` | List tracked whale wallets |
| `POST` | `/wallets` | Add wallet to track |
| `GET` | `/settings` | Current configuration |
| `GET` | `/health` | System + agent health status |
| `WS` | `/ws/feed` | Real-time proposals + positions |
| `WS` | `/ws/agents` | Agent thought stream |

---

## Observability

Every agent decision is traced:

- **Langfuse**: Full audit trail of tool calls, LLM decisions, latency, token usage
- **AgentLog model**: Database-stored event history for debugging
- **WebSocket streaming**: Real-time agent thought process visible in UI
- **Structured logs**: Queryable JSON logs via structlog

Access Langfuse dashboard at your configured host to review agent behavior, identify failure patterns, and tune performance.

---

## Implementation Roadmap

| Phase | Duration | Deliverables |
|-------|----------|-------------|
| **Phase 0** — Foundation | Day 1-2 | Clean up legacy code, fix vulnerabilities, restructure dirs |
| **Phase 1** — nanobot Integration | Day 2-4 | Agent config, trading tools, FastAPI bridge |
| **Phase 2** — Services | Day 4-6 | Jupiter execution, parallel safety checks, Helius polling |
| **Phase 3** — Agent Activation | Day 6-8 | All 4 agents running with Kimi K2, fast-path bypass |
| **Phase 4** — Risk System | Day 8-9 | Panic button, emergency close, correlation monitoring |
| **Phase 5** — Frontend | Day 9-12 | Agent streaming, live feed, portfolio, settings |
| **Phase 6** — Polish | Day 12-14 | Langfuse, Docker, integration testing |

---

## Security & Vulnerabilities

All known vulnerabilities from the v1 codebase are addressed:

| Issue | Fix |
|-------|-----|
| Safety API silent failures | Fail-closed: API failure = `safe=False` |
| No HTTP timeouts | 5-second timeout on all external calls |
| Prompt injection | Regex substitution + brace stripping |
| Race conditions in P&L | Atomic DB transactions |
| Unbounded memory growth | Semaphore (max 5 concurrent evaluations) |
| Blockhash expiry | Auto-retry with fresh blockhash |
| No audit trail | Langfuse tracing + AgentLog model |
| No emergency stop | Panic button + risk_guardian agent |

---

## License

MIT

---

*Built with nanobot, Kimi K2, FastAPI, and React. For the Solana ecosystem.*

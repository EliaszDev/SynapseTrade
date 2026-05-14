# 🧠 SynapseTrade

> Adaptive multi-agent trading intelligence for Solana. Four specialized AI agents — each with autonomous tools, persistent memory, and real-time streaming — work together under your oversight. Built on **nanobot**, powered by **Kimi K2**.

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://python.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi)](https://fastapi.tiangolo.com)
[![Solana](https://img.shields.io/badge/Solana-Mainnet-9945FF?logo=solana)](https://solana.com)
[![nanobot](https://img.shields.io/badge/nanobot-ai-FF6B6B)](https://github.com/HKUDS/nanobot)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## ✨ What It Does

SynapseTrade runs **two parallel trading modules** managed by four specialized agents. Every trade requires **your explicit approval** before execution.

### 🐋 Whale Tracker Agent
Monitors a curated list of high-profit wallets via the **Helius API**.
- Scores wallets by **win rate**, **average P&L**, and **recency** using Dream memory
- When a tracked whale buys a token → proposes a **copy trade** sized to your budget (default $50)
- Dynamically selects tools — only fetches the data it needs, when it needs it
- Includes suggested **take-profit** and **stop-loss** levels

### 🚀 Token Sniper Agent
Listens to **PumpDev WebSocket** for brand-new token launches.
- Scores every launch on **volume velocity**, **buy pressure**, **liquidity depth**, and **safety**
- **Three evaluator strategies compete** (Momentum, Safety-first, Whale-context) — best proposal wins
- Flags rug risks via **RugCheck.xyz** + **Solscan** (mint authority, freeze authority, holder concentration)
- If the score passes threshold → proposes a **snipe entry** with layered TP targets

### 🧠 Agent Reasoning Panel (New)
Watch your agents think in real time. The React UI streams the full agent decision process — tool calls, LLM reasoning, confidence shifts — not just the final proposal.

### 🛡️ Risk Guardian Agent (New)
Monitors open positions and market conditions 24/7.
- Triggers on: position drawdown >30%, portfolio correlation spike, RugCheck re-flag, manual panic button
- Can **emergency-close all positions** in <5 seconds
- Learns from past risk events via Dream memory

### 🖐️ Human-in-the-Loop
All proposals land in a **React UI** with a 3-minute countdown. You click **Approve** or **Reject**. Auto-execute is opt-in only and capped at $5.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                     React UI (Port 5173)                            │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │  Live Feed   │  │  Portfolio   │  │  Agent Reasoning Panel   │  │
│  │  Approve/Rej │  │  Open Pos    │  │  (real-time thought      │  │
│  └──────┬───────┘  └──────┬───────┘  │   stream from agents)    │  │
│         │                 │           └──────────┬───────────────┘  │
│         └─────────────────┴──────────────────────┘                    │
│                            │                                        │
│                    WebSocket / REST                                 │
└────────────────────────────┼────────────────────────────────────────┘
                             │
┌────────────────────────────┼────────────────────────────────────────┐
│              FastAPI — Thin Gateway + Human Approval Gate           │
│                                                                     │
│   ┌──────────────┐         ┌──────────────┐                        │
│   │ Whale Tracker│◄────────┤ Helius API   │                        │
│   │ (Kimi K2)    │         │ Wallet Hist. │                        │
│   └──────┬───────┘         └──────────────┘                        │
│          │                                                          │
│   ┌──────┴───────┐         ┌──────────────┐                        │
│   │ Token Sniper │◄────────┤ PumpDev WS   │                        │
│   │ (Kimi K2)    │         │ DexScreener  │                        │
│   └──────┬───────┘         └──────────────┘                        │
│          │                                                          │
│   ┌──────┴───────┐         ┌──────────────┐                        │
│   │ Risk Guardian│◄────────┤ RugCheck     │                        │
│   │ (Kimi K2)    │         │ Solscan      │                        │
│   └──────┬───────┘         └──────────────┘                        │
│          │                                                          │
│   ┌──────┴───────┐         ┌──────────────┐                        │
│   │ Portfolio    │◄────────┤ Jupiter      │                        │
│   │ Manager      │         │ Swap API v6  │                        │
│   └──────┬───────┘         └──────────────┘                        │
│          │                                                          │
│   ┌──────┴───────┐         ┌──────────────┐                        │
│   │  Proposal    │         │  SQLite      │                        │
│   │  Engine      │         │  (SQLAlchemy)│                        │
│   └──────────────┘         └──────────────┘                        │
│                                                                     │
│   Shared: Dream Memory, Langfuse Tracing, MCP Tool Registry         │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Agent Framework | `nanobot-ai` — multi-agent orchestration, tool system, Dream memory |
| LLM | Moonshot **Kimi K2** via API |
| Whale Data | Helius Wallet API (free tier) |
| New Token Feed | PumpDev WebSocket |
| Pair / Market Data | DexScreener REST API |
| Safety / Red Flags | RugCheck.xyz + Solscan API |
| Swap Execution | Jupiter Swap API v6 |
| Backend | FastAPI + WebSockets + `asyncio` |
| Database | SQLite (SQLAlchemy 2.0, async via aiosqlite) |
| Frontend | React 19 + Vite + Tailwind CSS |
| Observability | Langfuse — agent decision tracing |
| Tool Protocol | MCP (Model Context Protocol) |
| Wallet | `solana-py` Keypair |
| Config | Pydantic Settings |
| Logging | structlog |

---

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Node.js 20+
- A Solana wallet keypair (paper trade mode works without real funds)
- Free API keys: [Helius](https://helius.xyz), [Moonshot/Kimi](https://platform.moonshot.cn)

### 1. Clone & Install

```bash
git clone https://github.com/EliaszDev/synapsetrade.git
cd synapsetrade

# Backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Frontend
cd frontend
npm install
```

### 2. Configure Environment

```bash
cp .env.example .env
```

Edit `.env` with your keys:

```env
# ── LLM Provider ───────────────────────────────────────────
KIMI_API_KEY=your_kimi_key
KIMI_API_BASE=https://api.moonshot.cn/v1
KIMI_MODEL=kimi-k2

# ── Data Sources ───────────────────────────────────────────
HELIUS_API_KEY=your_helius_key
HELIUS_RPC_URL=https://mainnet.helius-rpc.com/?api-key=xxx

# ── Wallet ─────────────────────────────────────────────────
WALLET_PRIVATE_KEY=your_base58_keypair

# ── Trading ────────────────────────────────────────────────
MAX_POSITION_SIZE_USD=50
SLIPPAGE_BPS=300
MIN_SNIPE_SCORE=50
PROPOSAL_EXPIRY_SECONDS=180

# ── Speed Tuning ───────────────────────────────────────────
WHALE_POLL_INTERVAL=5s
FAST_PATH_ENABLED=true
FAST_PATH_SCORE_THRESHOLD=85
LLM_TIMEOUT_SECONDS=3

# ── Danger Mode (USE WITH CAUTION) ────────────────────────
AUTO_APPROVE_ENABLED=false
AUTO_APPROVE_MAX_SIZE_USD=5
AUTO_APPROVE_MIN_SCORE=90

# ── Observability ─────────────────────────────────────────
LANGFUSE_PUBLIC_KEY=pk-lf-xxx
LANGFUSE_SECRET_KEY=sk-lf-xxx
LANGFUSE_HOST=https://cloud.langfuse.com
```

> ⚠️ **Never commit `.env`**. It is already gitignored.

### 3. Run

```bash
# Terminal 1 — Backend
cd backend
uvicorn main:app --reload --port 8000

# Terminal 2 — Frontend
cd frontend
npm run dev
```

Open `http://localhost:5173`.

---

## 📁 Repository Structure

```
synapsetrade/
├── backend/
│   ├── main.py                          # FastAPI entrypoint + nanobot init
│   ├── config.py                        # Pydantic settings
│   │
│   ├── nanobot_config/
│   │   ├── agents.yaml                  # 4 agent definitions
│   │   ├── memory_config.yaml           # Dream memory settings
│   │   ├── cron_jobs.yaml               # Scheduled triggers
│   │   └── mcp_servers.json             # MCP tool server registry
│   │
│   ├── nanobot_tools/                   # Trading-specific tools (20 total)
│   │   ├── helius_tools.py              # Wallet polling, balance, tx status
│   │   ├── dexscreener_tools.py         # Token market data
│   │   ├── rugcheck_tools.py            # Safety analysis
│   │   ├── jupiter_tools.py             # Quote + swap execution
│   │   ├── database_tools.py            # CRUD operations
│   │   ├── scoring_tools.py             # Launch + whale score calc
│   │   └── market_tools.py              # Correlation, price feeds
│   │
│   ├── nanobot_bridge/                  # FastAPI ↔ nanobot integration
│   │   ├── proposal_gate.py             # Human approval interception
│   │   ├── stream_relay.py              # WS stream relay to React
│   │   ├── lifecycle.py                 # nanobot init/shutdown hooks
│   │   └── event_mapper.py              # nanobot events ↔ FastAPI models
│   │
│   ├── routers/                         # FastAPI routes
│   │   ├── proposals.py                 # Approve / reject / list
│   │   ├── portfolio.py                 # Positions + history + P&L
│   │   ├── wallets.py                   # Watchlist CRUD
│   │   ├── settings.py                  # Runtime config changes
│   │   ├── health.py                    # Health check + agent status
│   │   └── ws.py                        # WebSocket relay
│   │
│   ├── database/
│   │   ├── db.py                        # Async session factory
│   │   └── models.py                    # Proposal, Position, Wallet, AgentLog, RiskEvent
│   │
│   ├── services/                        # Low-level API clients
│   │   ├── helius.py                    # Helius API client
│   │   ├── dexscreener.py               # DexScreener API client
│   │   ├── rugcheck.py                  # RugCheck + Solscan client
│   │   ├── jupiter.py                   # Jupiter Swap API client
│   │   └── pumpdev_ws.py                # PumpDev WebSocket listener
│   │
│   ├── scoring/
│   │   ├── launch_scorer.py             # Token launch score 0-100
│   │   └── whale_scorer.py              # Wallet P&L / win-rate engine
│   │
│   └── utils/
│       ├── logging_config.py            # structlog setup
│       └── time_utils.py                # UTC helpers
│
├── frontend/
│   └── src/
│       ├── components/
│       │   ├── LiveFeed.tsx             # Real-time proposal stream
│       │   ├── ProposalCard.tsx         # Single proposal display
│       │   ├── Portfolio.tsx            # Open positions + P&L
│       │   ├── TradeHistory.tsx         # Closed positions
│       │   ├── WalletManager.tsx        # Tracked whale wallets
│       │   ├── AgentStream.tsx          # Real-time agent reasoning
│       │   ├── AgentStatus.tsx          # Agent health dashboard
│       │   └── SettingsPanel.tsx        # Runtime config
│       ├── hooks/
│       │   ├── useWebSocket.ts          # WS connection management
│       │   ├── useProposals.ts          # Proposal CRUD
│       │   ├── usePortfolio.ts          # Position data
│       │   ├── useAgentStream.ts        # Agent thought streaming
│       │   └── useSettings.ts           # Config management
│       ├── api/
│       │   └── client.ts                # HTTP API client
│       ├── types/
│       │   └── index.ts                 # TypeScript interfaces
│       ├── App.tsx
│       └── main.tsx
│
├── mcp_servers/                         # MCP tool servers (optional)
├── tests/
│   ├── test_agents.py                   # Agent behavior tests
│   ├── test_tools.py                    # Tool integration tests
│   ├── test_bridge.py                   # FastAPI ↔ nanobot tests
│   ├── test_scoring.py                  # Scoring logic tests
│   └── test_services.py                 # API client tests
│
├── .env.example
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

## 🔌 API Overview

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | System + agent health status |
| `GET` | `/proposals` | List proposals (filter by status) |
| `POST` | `/proposals/{id}/approve` | Approve → Jupiter execution |
| `POST` | `/proposals/{id}/reject` | Reject proposal |
| `GET` | `/portfolio/positions` | Open positions + live P&L |
| `GET` | `/portfolio/history` | Closed trades + realized P&L |
| `POST` | `/portfolio/positions/{id}/close` | Close position |
| `GET` | `/wallets` | Whale watchlist |
| `POST` | `/wallets` | Add wallet |
| `DELETE` | `/wallets/{address}` | Remove wallet |
| `GET` | `/settings` | Current configuration |
| `WS` | `/ws/feed` | Real-time proposals + positions |
| `WS` | `/ws/agents` | Agent thought stream |

---

## 🤝 Contributing

We welcome contributors! Solana trading tooling is a community effort.

### How to Contribute

1. **Fork** the repo and clone your fork
2. Create a **feature branch**: `git checkout -b feature/amazing-thing`
3. **Install pre-commit hooks** (optional but appreciated):
   ```bash
   pip install pre-commit
   pre-commit install
   ```
4. Make your changes, add tests if applicable
5. **Commit** with clear messages: `feat: add competitive evaluator agent`
6. **Push** and open a **Pull Request** against `main`

### Good First Issues

Look for issues tagged `good first issue` or `help wanted`. Some ideas:
- Add more safety checks (honeypot detection, liquidity lock verification)
- Improve the launch scoring algorithm with additional signals
- Build a backtesting mode with historical DexScreener data
- Add Telegram / Discord bot notifications for proposals
- Add multi-wallet portfolio aggregation
- Build a forensic explorer agent for deep on-chain analysis
- Improve Dream memory with embedding-based retrieval

### Code Style
- **Python**: PEP 8, type hints encouraged, `black` + `ruff` formatting
- **React**: Functional components, Tailwind for styling

---

## ⚠️ Risk & Safety Notes

- **Start small.** The default `MAX_POSITION_SIZE_USD` is $50. Consider $5–$10 for your first live week.
- **New token sniping is high risk.** Most launches fail. Treat snipe proposals as lottery tickets with asymmetric payoff.
- **Whale copy-trading has lag.** 5-second polling + agent processing means you will not front-run the whale. This works better for mid-cap momentum than micro-cap dumps.
- **Auto-approve is dangerous.** The `AUTO_APPROVE_ENABLED` flag removes the human safety gate. Only use with very small sizes ($5 max) and only after extensive live testing.
- **Never share your private key.** `.env` is gitignored, but double-check before pushing.
- **This is not financial advice.** SynapseTrade is an alpha research tool. You are responsible for every trade you approve.

---

## 📜 License

MIT — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- [Helius](https://helius.xyz) — Solana infrastructure & wallet APIs
- [DexScreener](https://dexscreener.com) — DEX pair data
- [PumpDev](https://pumpdev.io) — Real-time token launch stream
- [RugCheck](https://rugcheck.xyz) — Token safety reports
- [Jupiter](https://jup.ag) — Swap aggregation & execution
- [nanobot](https://github.com/HKUDS/nanobot) — Multi-agent framework
- [Moonshot / Kimi](https://www.kimi.com) — LLM backend
- [Langfuse](https://langfuse.com) — Observability & tracing

---

<p align="center">
  Built with 💜 by <a href="https://github.com/EliaszDev">EliaszDev</a> and contributors.
</p>

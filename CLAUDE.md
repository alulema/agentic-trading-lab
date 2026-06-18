# agentic-trading-lab

> **For the implementing agent:** This file is the complete brief. Read it fully before writing code. It defines *what* to build, the *hard constraints* you must not violate, and the *architecture* to follow. When in doubt, prefer the safe/simulated path. This project is a **portfolio demo** — see "Portfolio integration" at the end.

---

## 1. What this is (and what it is NOT)

An **agent-orchestrated, end-to-end automated trading pipeline** inspired by Polymarket copy-trading bots. An LLM agent ingests real on-chain / prediction-market data, tracks wallets, builds signals, and decides **buy / sell / pass** every few seconds — and the system measures, honestly, whether those decisions have edge.

**The thesis of this project is NOT "make real money."** It is: *"An agent builds and operates a full trading pipeline end-to-end, and we measure with real data whether its decisions beat a dumb baseline."*

### Non-negotiable framing
- This is a **paper-trading / simulation** project. Real money is **out of scope**.
- The honest, likely outcome (an 8B local model does **not** consistently beat baseline) is **acceptable and is the content** — do not fudge results to look profitable.

---

## 2. Hard constraints (MUST follow — these are safety rails, not preferences)

1. **NO REAL MONEY.** All order execution goes through a `PaperBroker` (simulated fills against the real order book, with modeled slippage and fees). A `LiveBroker` may exist **only as a stub behind an off-by-default feature flag** (`ENABLE_LIVE_TRADING=false`). Never wire real fund execution as the default. Never commit a real wallet private key.
2. **LOCAL LLM BY DEFAULT (cost = ~zero).** The decision model runs locally via **Ollama** (or **vLLM** for throughput). No paid API calls are required to run the demo. See the `DecisionProvider` abstraction (§5).
3. **HARD-RULES LAYER OVER THE LLM.** The LLM only *proposes* a decision. A deterministic rules layer can **veto** it: per-trade size cap, total-exposure cap, circuit breaker (halt on drawdown), and an allow-list of markets. The model never has unmediated control.
4. **SECRETS NEVER IN CODE.** Use Azure Key Vault + Managed Identity (see §8). Local dev uses `.env` (git-ignored). No secrets in the repo, ever.
5. **LEGAL/ETHICAL GUARDRAILS.** "Insider detection" here means **statistical pattern detection on public on-chain data** (clustering wallets, timing analysis) — NOT acting on non-public information and NOT front-running. Respect Polymarket ToS and geo restrictions (CFTC). This is a public portfolio piece under the author's real name; keep it clean.

---

## 3. Architecture — 6-stage pipeline

```
1. INGEST        2. WALLET TRACKING   3. SIGNALS         4. DECISION         5. EXECUTION       6. EVAL + OBS
on-chain +    →  scoring +         →  feature        →  LLM (JSON) +     →  PaperBroker     →  backtest vs
Data/Gamma API   pgvector profiles    engineering        hard-rules veto     (sim ledger)       baseline +
(Postgres)                            (pure code)         buy/sell/pass                          Langfuse/Phoenix
```

1. **Ingest** — Poll Polymarket **Data API** (trades/positions/prices) + **Gamma API** (market metadata) every N seconds. Optionally read Polygon (chain ID 137) on-chain events. Persist raw data to **Postgres**. This is the "hundreds of thousands of trades" store.
2. **Wallet tracking + scoring** — Per tracked wallet compute: historical win-rate, realized P&L, avg size, timing vs. price moves, category concentration. Embed each wallet's **behavior profile** into **pgvector** → cluster/similarity to find wallets that move together or enter *before* big moves. This is the (legitimate, statistical) "smart-money / insider-pattern" detection.
3. **Signals (feature engineering)** — Deterministic features only: spread, liquidity, estimated slippage, order-book momentum, divergence of price vs. smart-wallet flow. **No LLM here** — this is cheap pure code. Output: a clean feature snapshot per market.
4. **Decision (LLM)** — The agent receives the feature snapshot + current position and returns **structured JSON**: `{action: "buy"|"sell"|"pass", size: number, confidence: number, rationale: string}`. Then the **hard-rules layer** validates/vetoes. The `rationale` is surfaced in the UI (it's the "watch it think" moment).
5. **Execution (paper)** — `ExecutionEngine` with swappable backends: `PaperBroker` (default) simulates fills against the live book with realistic fees + slippage and maintains a **simulated ledger** (fills, mark-to-market P&L). `LiveBroker` is an off-by-default stub using `py-clob-client`.
6. **Eval + observability** — Trace every decision (input features → prompt → output → simulated result) in **Langfuse or Phoenix**. **Offline evals:** backtest over historical data; compare the agent vs. baselines (buy-and-hold, random, blind-copy-of-one-wallet). **Online evals:** simulated Sharpe, hit-rate, cumulative P&L, drawdown. The "agent vs. baseline P&L" chart is the climax of the demo.

---

## 4. Tech stack

| Layer | Choice |
|---|---|
| Language / runtime | Python 3.11+, async-first (`asyncio`, `httpx`) |
| Data store | Postgres + **pgvector** extension |
| LLM (default) | Local via **Ollama**; **vLLM** if throughput needed. Suggested models: Qwen 2.5 (7B/14B) or Llama 3.1 8B for reliable JSON; DeepSeek-R1 distill for richer `rationale` (slower). |
| Structured output | Ollama `format` param with a JSON schema (force the decision schema). Don't "parse text and pray." |
| Agent surface | A custom **MCP server** exposing the pipeline as tools (§6) |
| Observability / evals | Langfuse or Phoenix (LLM-level) + Azure Monitor/App Insights (infra-level) |
| UI | Streamlit/Gradio first; FastAPI + WebSocket/SSE + lightweight frontend (Plotly/Recharts) if published (§7) |
| Execution client (off by default) | `py-clob-client` (official Polymarket CLOB client) |
| Infra / IaC | Azure (§8), Bicep + `azd` |

---

## 5. Key abstraction: `DecisionProvider`

The LLM must sit behind an interface so backends are swappable **by config, not code change**:

```python
class DecisionProvider(Protocol):
    async def decide(self, snapshot: FeatureSnapshot, position: Position) -> Decision: ...

# Implementations:
#   OllamaProvider     (default)
#   VLLMProvider       (higher throughput)
#   AzureFoundryProvider / AzureOpenAIProvider  (optional 3rd backend — see cert note §9)
#   AnthropicProvider  (optional, for the "local 8B vs frontier model" comparison post)
```

`Decision` is the validated `{action, size, confidence, rationale}` object. The provider only *proposes*; the hard-rules layer (a separate module) approves or vetoes.

**Why this matters:** it enables a blog comparison ("local 8B vs. Azure-hosted vs. Opus") at zero lock-in cost, and it keeps the system provider-agnostic.

---

## 6. MCP server (the agentic surface)

Wrap the pipeline in an MCP server so the system can be **operated and queried conversationally**. Minimum tools:

- `get_market_snapshot(market_id)` → current features for a market
- `get_wallet_score(wallet)` → behavior profile + smart-money score
- `get_open_positions()` → current simulated positions + P&L
- `run_backtest(params)` → run an offline eval and return metrics vs. baseline

This is what makes the demo *live*: "which wallets are most active today and what would the bot do?" — answered by the agent calling these tools.

---

## 7. UI — two complementary views

- **Charts view ("how it's doing"):** simulated P&L vs. baseline (the hero chart), equity + drawdown, hit-rate, decision-confidence over time, wallet-activity heatmap.
- **Text view ("what it's thinking now"):** a live, terminal-style feed streaming each decision, e.g. `BUY market X · size $50 · conf 0.72 · because: 3 smart-wallets entered 8s ago, spread < 1%`. The LLM `rationale` shines here.

Build order: **Streamlit first** (validate fast, read directly from Postgres + the sim ledger). If published to the blog, migrate only the **presentation layer** to FastAPI + WebSocket (reuse the MCP/backend data; don't rewrite logic).

---

## 8. Azure infrastructure (all "invisible" infra is Azure)

| Concern | Azure service | Notes |
|---|---|---|
| Compute (services, jobs, UI) | **Azure Container Apps (ACA)** | Serverless, scale-to-zero, microservices |
| Database | **Azure DB for PostgreSQL Flexible Server** | Enable the **pgvector** extension |
| Secrets | **Azure Key Vault** + **Managed Identity** | Goal: "zero secrets in code." Prefer Managed Identity; Key Vault for what can't use it |
| Container images | **Azure Container Registry (ACR)** | |
| Infra observability | **Azure Monitor + Application Insights** | Complements Langfuse/Phoenix (which is LLM-level) |
| Batch backtests | **ACA Jobs** | Start-run-die tasks, not always-on |
| IaC | **Bicep + `azd`** | `azd up` should deploy the whole demo. Great blog material. |

**Open decision (flag to the user, do not assume):** where the GPU/LLM runs — (a) local PC during dev, (b) **ACA serverless GPU** (scale-to-zero, all-in-Azure, bounded cost) if published, or (c) dedicated GPU VM/AKS (most expensive). The `DecisionProvider` makes this a config switch.

**Security pattern (AZ-204-aligned):** Managed Identity everywhere possible, Key Vault for the rest. The story is "zero secrets in the codebase."

---

## 9. Certification alignment (context, not a build requirement)

This demo is built partly to reinforce **AI-200** (agentic AI). It naturally exercises: agent design, tool use / function-calling with a forced schema, orchestration with guardrails, evals/observability, and responsible-AI/governance (paper-only, Key Vault, Managed Identity). The one AI-200 area not covered by default is **Azure-managed models** — adding the optional `AzureFoundryProvider`/`AzureOpenAIProvider` backend (§5) closes that gap and doubles as a "local vs. Azure-hosted" comparison. (AI-103 is a later, separate goal — not a driver here.)

---

## 10. Suggested repo structure

```
agentic-trading-lab/
├── CLAUDE.md                  # this file
├── README.md                  # public-facing, blog/portfolio framing
├── infra/                     # Bicep + azd (ACA, Postgres, Key Vault, ACR, Monitor)
├── src/
│   ├── ingest/                # Data/Gamma API pollers → Postgres
│   ├── wallets/               # scoring + pgvector profiles
│   ├── signals/               # deterministic feature engineering
│   ├── decision/
│   │   ├── providers/         # ollama.py, vllm.py, azure.py, anthropic.py
│   │   ├── schema.py          # Decision / FeatureSnapshot models
│   │   └── rules.py           # HARD-RULES veto layer (limits, circuit breaker, allow-list)
│   ├── execution/
│   │   ├── paper_broker.py     # default; simulated ledger
│   │   └── live_broker.py      # off-by-default stub (py-clob-client)
│   ├── eval/                  # backtests, baselines, metrics
│   └── mcp_server/            # MCP tools (§6)
├── ui/                        # Streamlit first; FastAPI+WS later
├── tests/
└── .env.example               # documents config; NO real secrets
```

---

## 11. Implementation order (milestones)

1. **Scaffold** repo structure + `Decision`/`FeatureSnapshot` schemas + `DecisionProvider` interface with `OllamaProvider`.
2. **Ingest + Postgres** — pollers writing real Data/Gamma API data.
3. **PaperBroker + simulated ledger** — so anything can "trade" safely from day one.
4. **Signals** (deterministic features) → **Decision** (LLM JSON) → **hard-rules veto**. End-to-end loop on paper.
5. **Wallet scoring + pgvector**.
6. **Eval/backtest vs. baselines** + Langfuse/Phoenix tracing.
7. **MCP server** exposing the tools.
8. **UI** (Streamlit) → optional FastAPI+WS for publishing.
9. **Azure infra** (Bicep/`azd`) + Managed Identity/Key Vault wiring.

Ship the paper loop (1–4) before anything fancy. Every milestone should be demoable on its own.

---

## 12. Verified reference material (trustworthy)

- `Polymarket/py-clob-client` — official CLOB client (the execution layer, kept on paper).
- Polymarket Docs — *Create Order*: all orders are limit; market = marketable-price limit; order types GTC/GTD/FOK/FAK.
- `aarora4/Awesome-Prediction-Market-Tools` — curated list to mine feature ideas.
- `Xyryllium/polymarket-tracker-bot` — has paper-trading already; good pattern reference.
- NautilusTrader Polymarket integration — if you want a serious backtesting/execution framework instead of hand-rolling.

**⚠️ Avoid:** most generic `polymarket-copy-trading-bot` repos in search results are SEO/scam repos (telltale: description repeats the same keyword many times; obfuscated code; ask for your private key). Read them only as "what NOT to do." If a real wallet is ever connected, use a fresh, empty one.

---

## 13. Portfolio integration

This project will be integrated into the **demos portfolio of the author's personal website/blog** (an AI-demos blog). Build with that in mind:

- The `README.md` should be **public-facing**: explain the honest thesis, show the hero "agent vs. baseline" chart, and link the live/recorded demo.
- Keep the live **text feed + charts UI** presentable enough to embed or screen-record for a blog post.
- The narrative angle for the post: *"I asked an agent to build and deploy a full trading bot end-to-end — then measured, with real data, whether it actually works."* The honest answer is the value; do not oversell.
- Favor clean, readable, well-commented code — it will be read by blog visitors, not just run.
```

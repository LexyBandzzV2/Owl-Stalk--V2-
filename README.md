<img width="1536" height="1024" alt="Owl Stalk" src="[https://chatgpt.com/backend-api/estuary/content?id=file_000000004bbc71f7bd3da2412522719f&ts=492882&p=fs&cid=1&sig=d1f2bc7b10a9b10cc00c2912e8bd46052841057daa5db7769bcd1dc6b7faa8e2&v=0]" />



# Owl Stalk — Automated Multi-Market Trading System

> A 24/7 fully automated AI trading bot that scans multiple markets continuously,
> scores trade setups through a proprietary quality model, and executes with
> precision-scaled risk management.

---

## What Is This?

AlgoBot is a multi-market algorithmic trading system designed to run around the clock,
scanning tradable assets across crypto, stocks, and commodities to identify high-quality
trade setups. It doesn't trade everything it sees — it filters aggressively through a
point-based scoring model and only executes when a setup meets a defined quality threshold.

The bot is designed to operate like a disciplined professional trader: scan hard,
think carefully, risk proportionally, and know when to stop.

---

## Architecture Overview
```
┌─────────────────────────────────────────────────────┐
│                    MARKET SCANNER                   │
│   Continuous 24/7 scan across all target markets    │
└───────────────────────┬─────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────┐
│                 ANALYSIS ENGINE                     │
│   Market structure + indicator + timeframe checks   │
└───────────────────────┬─────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────┐
│                  SCORING MODEL                      │
│        Proprietary point-based quality filter       │
│              Minimum threshold: 70/100              │
└───────────────────────┬─────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────┐
│               EXECUTION ENGINE                      │
│      Risk-scaled position sizing and execution      │
└───────────────────────┬─────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────┐
│              DATABASE & MEMORY LOOP                 │
│   SQL logging → Local LLM → Model refinement loop   │
└───────────────────────┬─────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────┐
│           CONVERSATIONAL LLM INTERFACE              │
│     Talk to the bot — review trades, get insights   │
└─────────────────────────────────────────────────────┘
```

---

## Core Features

### Multi-Market Scanning
The bot scans continuously across multiple asset classes simultaneously. The goal is
not high trade volume — it is maximizing the number of valid, high-quality setups
encountered throughout the day. More markets = more occurrences of the strategy = more
opportunities to compound toward the daily target.

### Proprietary Point Scoring System
Every potential trade is scored across multiple dimensions. Trades below the minimum
point threshold are ignored entirely. Only setups that meet the quality bar get capital.
The scoring system reflects how a disciplined human trader would prioritize evidence.

### Risk Scaled to Setup Quality
The bot does not risk the same amount on every trade. Position size scales according
to how strongly a setup scored. A stronger setup earns more trust and therefore
more allocated capital. This is one of the core design principles of the system.

| Setup Quality | Account Risk |
|---------------|--------------|
| Minimum threshold | 1–2% |
| Strong setup | 2–3% |
| Very strong setup | 3–4% |
| Maximum confidence | 4–5% |

### Multi-Timeframe Alignment (Hard-Coded)
The bot evaluates signals across multiple timeframes simultaneously. One timeframe
alone is never sufficient. Cross-timeframe alignment is a hard requirement before
any trade can be executed. This dramatically reduces false signals.

### Machine Learning Layer
The ML layer does not replace the strategy — it learns from it. After each trade, the
outcome is logged and fed back into a local model that continuously refines signal
weighting, improves pattern recognition, and over time develops a predictive edge
for earlier entries without sacrificing confirmation rigor.

### Self-Improving Data Loop
```
trade data → SQL database → local LLM → refined model → better trades → more data
```

Every trade makes the bot smarter. The system is designed to compound its intelligence
the same way a trader compounds capital.

### Conversational Interface
A local language model is connected to the bot, enabling direct conversation to review
trades, understand decisions, monitor confidence levels, and check the bot's current
market perspective. The bot can explain every entry and every pass.

---

## MD File System

The bot operates with a set of internal doctrine files (`.md`) that define how it thinks,
what it values, and how it makes decisions. These files are loaded into the bot's context
to keep it grounded in the strategy at all times. Think of them as the bot's operating manuals.

| File | Role |
|------|------|
| `TIMEFRAME.md` | Cross-timeframe alignment rules |
| `ENTRY.md` | Entry logic and execution types |
| `POINTS.md` | Scoring system and weighting |
| `RISK_REWARD.md` | Position sizing rules |
| `DAILY_TARGET_30_50.md` | Daily goal and stop rules |
| `SOUL_MIND_ROUTINE_REASONING.md` | Bot identity and discipline doctrine |
| `HIGH_LOW_RESISTANCE.md` | Structure identification logic |
| `SCANNING_MARKETS.md` | Market scanning process |
| `STRATEGY.md` | Your Trading Strategy |
| `LOSSES_WINS_RULES.md` | Daily loss and win stop rules |
| `CANDLE_RECOGNITION.md` | Safe vs. unsafe candle identification |
| `TECHNICAL_ANALYSIS.md` | Structural pattern recognition |
| `BACKTESTING.md` | Backtesting methodology |
| `DATABASE_MEMORY_LOOP.md` | Data storage and self-improvement loop |
| `LLM_CONVERSATION_LAYER.md` | Conversational interface documentation |

---

## Bot Behavior Rules

**It only trades when quality is high.** Below the minimum score threshold,
signals are completely ignored regardless of how they look individually.

**It knows when to stop.** Daily loss limits and daily profit targets are both
enforced. The bot stops trading once either threshold is hit. Quality over volume.

**It reasons before every trade.** Before executing, the bot runs through a
reasoning checklist confirming all required conditions are met. If any condition
is unmet, it passes on the trade.

**It learns continuously.** Every trade is logged with full context and fed back
into the model. The bot studies its own history to improve over time.

**It can communicate.** Through the conversational LLM layer, the bot can explain
its decisions, describe what it is currently seeing in the market, and reflect on
past trades — making it a transparent and reviewable system.

---

## Tech Stack

- Language: Python
- Database: SQL / Supabase / AWS or Azure
- Data Visualization: Power BI
- Machine Learning: Local LLM (self-hosted model)
- Market Data: API integrations for crypto, equities, commodities
- Backtesting: Historical data validation against the point scoring model

---

## Daily Goal

The bot targets **30–50% profitability** relative to current account size each day.
This is achieved through selective, high-quality execution across many markets —
not through high trade volume or reckless risk-taking.

Work ethic: scan constantly, execute selectively, protect capital aggressively,
and know when the day's work is done.

---

## Note on Strategy

The specific trading indicators, entry conditions, scoring weights, and signal
logic used by this bot are proprietary and are not disclosed in this public
repository. This README describes the system architecture, feature set, and
behavioral design of the bot only.

---

## Status

Currently in development and backtesting phase. Paper trading to follow.
Live deployment pending validation of the scoring model against historical data.

---

*Built by a proprietary trader. System architecture designed for disciplined,
quality-first automated trading.*

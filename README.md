# Agentic Backtester: NL Strategy Engine

> Convert natural language trading strategies into executable C++ backtests using a multi-agent compiler pipeline.

**Status: 🚧 In Progress**

---

## What It Does

You describe a trading strategy in plain English. The system parses your intent, generates a validated C++ strategy file, compiles and executes it against historical OHLCV data, and returns performance metrics — all without writing a single line of code manually.

**Example:**
```
Input:  "Go long Nifty 50 when the 5-min RSI drops below 30 and price is above the 50 EMA"
Output: Sharpe Ratio, Max Drawdown, Sortino Ratio + NL query interface over results
```

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    User (Natural Language)               │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│              Strategy Parser Agent (LangChain)          │
│   NL → Structured JSON Schema (indicators, conditions,  │
│         entry/exit rules, timeframe, instrument)        │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│             C++ Code Generator Agent                    │
│   JSON Schema → C++ strategy file from templates        │
│                                                         │
│   ┌─────────────────────────────────────────────────┐   │
│   │         Dry-Run Compilation Guardrail           │   │
│   │   Catches hallucinations before execution       │   │
│   │   Lints generated code → sanitizes → retries   │   │
│   └─────────────────────────────────────────────────┘   │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│              C++ Backtest Engine                        │
│   Processes historical OHLCV tick data                  │
│   Outputs trade log (entry, exit, PnL per trade)        │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│              Analytics & Query Layer (FastAPI)          │
│   Sharpe Ratio · Max Drawdown · Sortino Ratio           │
│   NL follow-up queries over performance results         │
└─────────────────────────────────────────────────────────┘
```

---

## How It Works

### 1. Strategy Parser Agent
Takes a natural language strategy description and extracts structured intent — indicators (RSI, EMA, VWAP), conditions (crossover, threshold), entry/exit rules, instrument, and timeframe — into a validated JSON schema.

### 2. C++ Code Generator Agent
Consumes the JSON schema and fills a pre-written C++ strategy template. The generated file is self-contained and typed — no dynamic code at runtime.

### 3. Dry-Run Compilation Guardrail
Before execution, the generated C++ file is passed through a compilation check. If it fails, the error is fed back to the generator agent for correction. This loop prevents hallucinated or malformed code from reaching the backtest engine.

### 4. C++ Backtest Engine
A pre-compiled C++ core ingests historical OHLCV data and the generated strategy file, simulates trades tick-by-tick, and outputs a binary trade log.

### 5. Analytics & Query Layer
A FastAPI service computes Sharpe Ratio, Maximum Drawdown, and Sortino Ratio from the trade log. Exposes a natural language query interface so you can ask follow-up questions like *"Why did drawdown spike in October?"*

---

## Tech Stack

| Layer | Tech |
|---|---|
| Strategy Parsing | LangChain, Python |
| Code Generation | Python, C++ Templates |
| Backtest Engine | C++ |
| Agent-Engine Bridge | gRPC |
| Analytics API | FastAPI |
| Data | OHLCV (CSV / Parquet) |

---

## Roadmap

- [ ] Strategy Parser Agent — NL to JSON schema
- [ ] C++ strategy template design
- [ ] Code Generator Agent
- [ ] Dry-run compilation guardrail
- [ ] C++ backtest engine core
- [ ] gRPC bridge (Python ↔ C++)
- [ ] Analytics computation (Sharpe, Drawdown, Sortino)
- [ ] FastAPI query layer
- [ ] NL follow-up query interface

---

## Motivation

In quantitative research, the bottleneck isn't compute — it's the gap between a trader's intuition and executable code. This project explores using a multi-agent system to close that gap, while keeping the performance-critical path in C++ where it belongs.

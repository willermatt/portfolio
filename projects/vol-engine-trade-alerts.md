# Vol Engine & Trade Alerts: options analytics with deterministic guardrails

**Status:** In development. Personal tools for one user. Vol Engine runs locally; Trade Alerts is deployed in shadow mode. Neither places trades, and nothing here claims a trading edge.  
**Case study:** [operanteng.com/work/vol-engine-trade-alerts](https://operanteng.com/work/vol-engine-trade-alerts)

## Business problem

Options positioning analysis is usually bought as a chart or PDF that cannot be checked, replayed or adjusted, and rarely says how fresh its data was. A morning trading plan is only useful if someone watches the market all day for its conditions, and stale data can make a setup look valid when it is not.

## Solution

Two independent Python systems with no shared code or data:

- **Vol Engine** computes its own implied volatility and Greeks from an options chain, models gamma, vanna and charm exposure under a stated positioning assumption, and stores every snapshot so any output can be replayed bit for bit.
- **Trade Alerts** uses Claude once a day to turn written research into structured rules, then checks those rules against live data in plain Python and sends a Telegram alert when they are met. The trader decides and places any trade by hand.

Both refuse to act on stale or incomplete data: they label it, withhold it or stay silent.

## Architecture

```mermaid
flowchart LR
  F[Licensed market-data feed] --> V[Validate and normalize<br/>fresh / degraded / stale]
  V --> C[IV, Greeks, modeled exposure,<br/>price x time scenarios]
  C --> S[(Append-only snapshot store)]
  S --> VD[Local dashboard]
  R[Daily research] --> AI[Claude: structured rules]
  AI --> SC[Schema validation]
  SC --> RE[Deterministic rule engine]
  F --> RE
  RE --> T[Telegram alert<br/>taken / skip replies]
```

## Technology

Python 3.14, NumPy, SciPy, SQLite (WAL), vanilla JavaScript canvas, FastAPI, Jinja2, Chart.js, python-telegram-bot, Claude API, Docker, Railway, pytest.

## Key design decisions

- **No order placement, by design.** Neither system has brokerage access.
- **AI writes the plan, code checks the market.** Whether a rule is met is decided by deterministic Python, not a model call.
- **Withhold rather than guess.** Low coverage, stale quotes or an unconfirmed economic calendar keep the systems silent or label output degraded.
- **Security.** The market-data key is entered at a hidden prompt and held in memory only; the dashboards are loopback-only or behind single-use signed links; commands are accepted from one allowed user; AI spend is capped.

## Verified

- Vol Engine: latest recorded run passed 329 tests; read-only live validation days recorded in December 2026
- Trade Alerts: 192 tests passed before the latest deployment; production acceptance recorded for the shadow-mode deployment

## Limits

Exposure figures are model estimates: open interest does not reveal who holds a position. Confidence weights are experimental and uncalibrated. Strategy rules, thresholds and data-vendor details are intentionally omitted from this page.

## Screenshots

Synthetic session run through the real engine; not trading results:

![Vol Engine four-panel exposure view](https://operanteng.com/portfolio/vol-engine/four-panel.webp)
![Trade Alerts data health page](https://operanteng.com/portfolio/trade-alerts/data-health.webp)

## My role

Problem definition from my own trading research, quantitative and data-contract specifications, risk boundaries (no execution, fail closed), acceptance and live validation. Implementation was AI-assisted under that process.

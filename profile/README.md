<div align="center">
  <h1>LainStreet</h1>
  <p><strong>Quantitative finance, systematic trading research, and market tooling.</strong></p>
</div>

---

## About LainStreet

LainStreet is a quantitative finance and algorithmic trading organization. Our work focuses on systematic market research, rigorous strategy validation, backtesting infrastructure, and automated execution systems across equities, forex, commodities, and digital assets.

## Repositories

Repositories in this organization are **private** by default and organized into modular projects:

| Area | Scope |
| --- | --- |
| **Execution & Strategies** | Systematic strategy implementations, MetaTrader 5 (MQL5) expert advisors, paper-trading forward checkers, and live signal watchdogs (`gotobi-ea`, `strategy-lab`). |
| **Backtesting & Validation** | Multi-vendor historical backtesting, out-of-sample testing, null-model controls, prop-firm rule simulations, and cross-strategy comparison benchmarks (`backtest-compare`, `quant-lab`, `savings-edge-check`, `savings-trading-platform`). |
| **Research & Analysis Engine** | Multi-component market analysis engine, structured quantitative research libraries, and local analysis apps (`algo-engine`, `knowledge-packs`, `markets-and-money`, `markets-app`). |

## Repository Conventions

- **Stack:** Primarily Python and MQL5.
- **Self-contained projects:** Each repository maintains its own virtual environment (`.venv`), test suite (`make test` / `pytest`), and clean `.gitignore`.
- **Data & secrets:** Raw tick/bar datasets, credentials, broker keys, and `.env` files are excluded from version control across all repositories.

---

<sub>Internal research and trading software only. Nothing in this organization constitutes financial advice or a public investment service.</sub>

# CLAUDE.md — BackTest Repository Guide

This file provides context for AI assistants working in this repository.

## Project Overview

A **cryptocurrency backtesting toolkit** written in Python. It tests MACD-based trading strategies on historical Bitcoin/USD minute-level OHLCV data. The project is proof-of-concept in scope: no formal packaging, no test suite, no CI/CD.

## Repository Structure

```
BackTest/
├── backtest(basic MACD).py    # Main strategy engine — downloads data, runs MACD signals, writes 'outcome' CSV
├── backtest(basic MACD_5m).py # Timeframe converter — resamples 1m data to 5m, writes 'his_data_5m' CSV
├── cal_profit.py              # P&L calculator — simulates trades from signal CSV, writes 'result(basic MACD)' CSV
├── .gitignore                 # Ignores 'his_data' (the downloaded raw CSV)
└── README.md                  # Minimal project description
```

### Generated Files (not committed)

| File | Producer | Consumer |
|---|---|---|
| `his_data` | `backtest(basic MACD).py` (download step) | `backtest(basic MACD_5m).py`, MACD analysis step |
| `his_data_5m` | `backtest(basic MACD_5m).py` | (manual inspection) |
| `outcome` | `backtest(basic MACD).py` | (manual inspection / renamed to trades file) |
| `trades(basic MACD)` | manually renamed from `outcome` | `cal_profit.py` |
| `result(basic MACD)` | `cal_profit.py` | (manual inspection) |

## Dependencies

No `requirements.txt` exists. Install manually:

```bash
pip install pandas ta-lib requests numpy typing_extensions
```

> **Note:** `TA-Lib` requires its C library to be installed first.
> On Debian/Ubuntu: `sudo apt-get install libta-lib-dev`
> On macOS: `brew install ta-lib`

## Running the Scripts

Scripts are standalone and must be run in order:

```bash
# Step 1: Download data and generate MACD trading signals
python "backtest(basic MACD).py"
# Outputs: his_data, outcome

# Step 2 (optional): Convert 1-minute data to 5-minute bars
python "backtest(basic MACD_5m).py"
# Inputs: his_data
# Outputs: his_data_5m

# Step 3: Calculate P&L from signals
# First, manually rename 'outcome' to 'trades(basic MACD)'
python cal_profit.py
# Inputs: trades(basic MACD)
# Outputs: result(basic MACD)
```

## Strategy Logic

### MACD Signal Generation (`backtest(basic MACD).py`)

Parameters: fast=12, slow=26, signal=9 (talib defaults).

State machine with `flag` variable:

| `flag` value | Meaning |
|---|---|
| `-1` | No open position (initial state) |
| `0` | Short position open |
| `1` | Long position open |

Entry rules (from `flag == -1`):
- **Buy (1):** MACD < 0, MACDsignal < 0, MACDhist > 0 (histogram turns positive in negative territory)
- **Sell (0):** MACD > 0, MACDsignal > 0, MACDhist < 0 (histogram turns negative in positive territory)

Exit rules:
- Long exit: MACDhist <= 0
- Short exit: MACDhist >= 0

### P&L Simulation (`cal_profit.py`)

- Starting capital: $200 USD
- Position sizing: 70% of available funds per trade
- Long: buys `money * 0.7 / price` units; remaining cash = `money * 0.3`
- Short: sells `money * 0.7 / price` units; cash increases to `money * 1.7`
- Positions are always closed at the next trade signal's price

## Known Bugs and Issues

These are documented bugs present in the original code — do not silently fix without noting the change:

1. **`backtest(basic MACD).py` line 12:** `csv_file.close` is missing parentheses — the file is never actually closed. Should be `csv_file.close()`.

2. **`backtest(basic MACD).py` lines 20-23:** Dead code block — `hp_5m` is assigned a class object (`pandas.DataFrame` without `()`), and the loop immediately overwrites it. This block does nothing useful.

3. **Strategy bug (line 38 comment):** The algorithm cannot buy or sell immediately after a trade — it must wait one extra bar before re-entering. This is an acknowledged logic gap in the state machine transitions.

4. **`backtest(basic MACD).py` line 37 / `cal_profit.py`:** The variable `x` is incremented but never used for any logic.

5. **Deprecated API throughout:** All three scripts use `DataFrame.append()`, which was removed in pandas 2.0. Replace with `pd.concat([df, pd.DataFrame([row])], ignore_index=True)`.

6. **`backtest(basic MACD_5m).py` line 2:** `from typing_extensions import runtime` is imported but never used.

7. **`cal_profit.py` line 21:** The short-position cash calculation (`money * 1.7`) does not correctly simulate a real short — it assumes proceeds are added to cash without accounting for margin or borrowing costs.

## Code Conventions

- **Style:** Procedural Python, no classes or functions defined.
- **Naming:** Inconsistent — some variables use camelCase (`hp_5m`), others lowercase (`flag`, `money`). No enforced convention.
- **No linter or formatter** is configured (no `.flake8`, `.pylintrc`, `pyproject.toml`, etc.).
- **No type annotations** are used (except the unused import in the 5m script).
- **CSV I/O:** All data is exchanged via CSV files on disk. There is no database.

## Data Source

Historical BTCUSD minute data from CryptoDATAdownload (FTX exchange):

```
https://www.cryptodatadownload.com/cdd/FTX_BTCUSD_minute.csv
```

> **Note:** FTX exchange collapsed in November 2022. This URL may no longer serve valid data. If downloading fails, supply a local `his_data` CSV with columns: `unix`, `close` (at minimum). The MACD script also expects OHLCV columns.

Expected CSV columns (based on CryptoDATAdownload format):
`unix`, `date`, `symbol`, `open`, `high`, `low`, `close`, `Volume BTC`, `Volume USD`

## Development Notes for AI Assistants

- **No tests exist.** Do not assume any test framework is set up. If adding tests, use `pytest`.
- **No CI/CD exists.** Changes are not automatically validated.
- **File names contain spaces and parentheses** — always quote them in shell commands.
- **The gitignore only excludes `his_data`** (the raw downloaded data). All generated output files (`outcome`, `his_data_5m`, `result(basic MACD)`, `trades(basic MACD)`) are also not tracked but not explicitly listed — keep generated files out of commits.
- **pandas compatibility:** If updating any script, replace all `.append()` calls with `pd.concat()`.
- **The scripts are meant to be run top-to-bottom**, not imported as modules. There are no `if __name__ == "__main__":` guards.
- When making changes, preserve the overall procedural structure unless explicitly asked to refactor.

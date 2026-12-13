# Backtest

`bt` is a local quantitative research toolkit with Python workflows and a Rust simulation engine. It provides three separate paths: single-asset OHLCV backtests, multi-asset panel backtests, and replay or tuning of scanner signals.

## Data flow

- **Import and validation:** `bt data import` reads a local CSV or Parquet file, checks it against a canonical schema, and writes normalized Parquet data under `data/raw/` by default (`records` data goes under `data/records/`). `bt data validate` checks a file or directory without fetching market data.
- **OHLCV backtest:** a configured local Parquet file is loaded by Python, a registered strategy computes signals, and the Rust engine simulates fills, fees, slippage, portfolio limits, and risk controls. Results are written to `experiments/runs/<run-id>/` with metrics, the frozen config, an equity curve, and a reproducibility manifest.
- **Panel backtest:** a long-format multi-asset panel is loaded and aligned, a panel strategy produces target weights, and the portfolio engine simulates the portfolio before report and walk-forward analysis.
- **Scanner replay:** scanner logs and local OHLCV data are used for historical replay and parameter analysis. This is separate from the core data import path.

The core data store is import-only. It does not fetch exchange data automatically. Experiment fetchers live under `scripts/experiments/` and make their own external data requests.

## Requirements

- Python 3.11 or newer
- Rust toolchain with Cargo, needed to build the native engine
- [uv](https://docs.astral.sh/uv/)

Install the default dependencies from the repository root:

```bash
uv sync
uv run bt --help
```

Optional machine-learning and reinforcement-learning dependencies are available as extras:

```bash
uv sync --extra ml --extra rl
```

## Local workflow

List available local datasets, validate a file, or import a local CSV or Parquet file:

```bash
uv run bt data list
uv run bt data validate --path /path/to/bars.parquet
uv run bt data import --path /path/to/bars.csv --type ohlcv
```

When no output path is supplied, an OHLCV import is placed under `data/raw/imported/ohlcv/`. The import command reports the resulting path. It does not download data.

The tracked example config points to `data/features/BTC-USDT-1h.parquet`. That dataset is not included in the repository. To use your own local file, copy the config, set `backtest.data_path` to the file, and run:

```bash
cp configs/default.yaml configs/local.yaml
# Edit configs/local.yaml and set backtest.data_path to an available local Parquet file.
uv run bt backtest --config configs/local.yaml
```

A single-asset backtest requires `timestamp`, `open`, `high`, `low`, `close`, and `volume` columns. Panel runs take a long-format Parquet panel and a panel config, for example with `bt backtest-panel --panel PATH_TO_PANEL.parquet --config configs/panel/CONFIG.yaml`.

## Offline use and data availability

The import, validation, and backtest commands operate on local files and do not place exchange orders. They can run without market-data access when dependencies and the required dataset are already present. Market data is gitignored, so a fresh checkout does not include the datasets; see `data/raw/README.md` for the documented data sources, limits, and rebuild recipes. Fetch scripts under `scripts/experiments/` require network access and are not run automatically by `bt`.

Backtest results are simulations, not live execution results. They depend on the supplied data, strategy, fill model, and configured cost and risk assumptions.

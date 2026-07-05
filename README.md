# Algorithmic Trading Strategy — Moving Average Crossover

A Python project that designs and backtests a moving-average crossover trading strategy on NSE-listed stock data, comparing it against a simple buy-and-hold benchmark.

## Overview

This project builds a rules-based trading strategy using two moving averages (20-day and 50-day), detects buy/sell signals from their crossovers, and backtests the strategy's performance over a year of real market data — including handling a real-world data quality issue (a stock split) along the way.

## What it does

- Loads and cleans historical stock price data sourced from NSE India
- Detects and corrects for a stock split that distorted the raw price series
- Calculates 20-day (short-term) and 50-day (long-term) moving averages
- Identifies buy/sell signals at the exact point the two averages cross
- Backtests three approaches:
  - **Long-only** — holds the stock during uptrends, sits in cash during downtrends
  - **Long-short** — holds during uptrends, shorts during downtrends
  - **Buy-and-hold** — a passive benchmark for comparison
- Visualizes price action with buy/sell markers, and compares cumulative returns across all three strategies

## Example Results

Using HDFC Bank (HDFCBANK.NS) data over a 1-year period:

| Strategy | Final Return |
|---|---|
| Buy-and-Hold | -19.8% |
| Long-Only | -1.7% |
| **Long-Short** | **+13.7%** |

The strategy correctly detected a major downtrend and either avoided it (long-only) or profited from it (long-short), significantly outperforming a passive buy-and-hold approach over the same period.

## Tech Stack

- Python 3
- Pandas
- NumPy
- Matplotlib

## Project Structure

```
algo-trading-strategy/
├── data/
│   └── stock_price_data.csv      # Historical price data from NSE
├── trading_strategy.ipynb        # Main notebook with full analysis
└── README.md
```

## How It Works

1. **Data Cleaning** — Historical price data from NSE is loaded and cleaned (removing comma-formatted numbers, converting dates, sorting chronologically).
2. **Stock Split Adjustment** — Daily returns are scanned for abnormal single-day price changes to detect stock splits, and historical prices before the split date are adjusted accordingly.
3. **Moving Averages** — 20-day and 50-day rolling averages are calculated on the adjusted price series.
4. **Signal Detection** — Each day is labeled based on whether the short-term average is above or below the long-term average; the exact day this label flips marks a buy or sell signal.
5. **Backtesting** — Daily returns are multiplied by the prior day's signal (avoiding look-ahead bias) and compounded over time to calculate strategy performance, compared against a buy-and-hold benchmark.

## Data Source

Historical stock price data was sourced from [NSE India](https://www.nseindia.com/report-detail/eq_security).

## Limitations

- Does not account for transaction costs, slippage, or taxes
- Based on a single stock and a single 1-year period — results are not generalizable to all market conditions
- The long-short version assumes unlimited ability to short the stock, which may not reflect real-world constraints

## Author

N T Mehak

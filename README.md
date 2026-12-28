# S&P 500 Volatility Analysis

A comparison of two indicators of future S&P 500 volatility: recent realized volatility and the VIX. The analysis uses daily closing data, evaluates 30-calendar-day horizons, and examines how forecast errors vary across market conditions.

The main file is [`volatility_analysis.ipynb`](volatility_analysis.ipynb).

## Method

- Download S&P 500 and VIX daily closes from FRED.
- Calculate log returns and annualized historical volatility over the previous 30 calendar days.
- Measure realized volatility over the following 30 calendar days.
- Compare historical volatility and the VIX using MAE, RMSE and average error.
- Examine market regimes and use a moving-block bootstrap to account for overlapping forward windows.

Historical and forward volatility use the sample standard deviation of daily returns, multiplied by `sqrt(252)` and expressed in percentage points. The VIX is already annualized. These are comparable volatility *proxies*, not identical measures: in particular, the VIX reflects option prices and risk-neutral pricing, while the realized measure is calculated from subsequent returns.

## Run

Python 3.10+:

```bash
pip install -r requirements.txt
jupyter notebook volatility_analysis.ipynb
```

Run all cells in order. An internet connection is required to retrieve the FRED series. Tables and plots are written to `outputs/` (not tracked by Git). Results may change as FRED updates its rolling historical data window.

## Notes

The regime split is descriptive: its thresholds are calculated from the full evaluation sample, not fitted as a real-time trading rule. Forward volatility windows overlap, so the daily errors are dependent; the block-bootstrap intervals are exploratory and sensitive to block length. There is no fitted prediction model or trading backtest here.

Data: [FRED SP500](https://fred.stlouisfed.org/series/SP500) (S&P Dow Jones Indices) and [FRED VIXCLS](https://fred.stlouisfed.org/series/VIXCLS) (Cboe). The S&P 500 series is a price index and excludes dividends. See [Cboe's VIX description](https://www.cboe.com/tradable_products/vix/vix_options/specifications) for index methodology.
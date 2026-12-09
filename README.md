# Time Series Analysis of Gold Futures ('GC=F') and the Impact of Global Macro Shocks

A brief technical analysis of the temporal dynamics of gold futures ('GC=F') using econometric and statistical tools, evaluating stationarity and employing an ARIMA model to generate a 60-day forecast of returns.

# 1. Objective

To examine the behavior—over the current decade—of one of the world’s primary financial safe-haven assets, and to assess the impact of geopolitical and macro-financial events on its temporal dynamics.

# 2. Data and Methodology

- Data source: Yahoo Finance (via the `yfinance` library), using the ticker 'GC=F'.
- Description and stationarity: Graphical analysis, key descriptive indicators, time series decomposition, and the Augmented Dickey-Fuller (ADF) statistical test.
- ARIMA: Differencing the series to achieve stationarity, using the `auto_arima` function to determine optimal parameters, and subsequently generating a 60-day forecast of returns.

# 3. Findings

- While the impact of wartime events was notable, it did not affect the evolution of futures prices as significantly as macro-financial shocks did.
- As expected, the original series was found to be non-stationary due to its inherent trend. Following 2022, an intensified upward trend is observed; while this trend appears to break after mid-2026, it is premature to draw such a conclusion, given the current global macro-fiscal context. - As expected, the returns—within the 60-day forecast—have an expected value that tends toward zero, given a 95% confidence interval.

# 4. Tools

- Language: Python
- Editing environment: Google Colab
- Libraries: 'pandas', 'numpy', 'statsmodels', 'matplotlib', 'yfinance', 'pmdarima'.

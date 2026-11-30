# Apple-VaR-Test
Backtested fixed, monthly and 250-day rolling 99% Gaussian VaR models on Apple (AAPL) stock by comparing actual with expected breaches, and visualized the results in three graphs.

## METHOD
- Downloaded daily APPLE closing levels (2010-2026) from yahoo finance using yfinance
- Calculated daily returns, their mean and standard deviation
- Calculated 99% VaR as 2.326 X standard deviation - mean
- Counted days with losses bigger than the VaR

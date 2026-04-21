## Results & Conclusion

| Metric | Value |
|--------|-------|
| Stock | Reliance Industries (NSE: RELIANCE.NS) |
| Data | 5 years of live OHLCV data via yfinance (2021–2026) |
| Model | Random Forest Regressor (100 trees) |
| Split | Chronological 80/20 (no shuffle — time series) |
| MAE | ₹7.70 |
| R² | 0.976 |

### Key findings
- Previous close and moving averages are the strongest predictors
- MA crossover (MA7 − MA21) captures short-term trend direction
- Chronological splitting is critical for financial data — random
  shuffling would leak future data into training

### Live prediction (as of 2026-04-21)
| | Price |
|---|---|
| Today's closing price | ₹1364.10 |
| Predicted next close | ₹1364.90 |
| Predicted movement | +₹0.80 |

### Important note
This is a learning project. Stock prices are influenced by news,
global events, and sentiment that no historical OHLCV model can capture.
This model should not be used for real trading decisions.
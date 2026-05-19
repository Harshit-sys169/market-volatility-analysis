![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange?logo=scikit-learn&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

# Market Volatility Analysis in India

Financial market analysis module for studying volatility patterns and market trends.

## Project Overview

Analyzes market volatility patterns in Indian financial markets. Demonstrates time series data processing, rolling statistics calculation, and volatility visualization techniques.

## Key Techniques

### Time Series Processing
- Loading market data from multiple sources
- Handling missing values and gaps
- Calculating returns and log-returns

### Volatility Metrics
- Rolling standard deviation of returns
- Exponentially weighted moving volatility
- GARCH volatility estimation

### Visualization
- Time series plotting
- Volatility trends over time
- Market drawdown analysis
- Risk-return scatter plots

## Project Structure
```
market-volatility-analysis/
├── market_volatility_india.py
├── requirements.txt
└── README.md
```

## How to Run

```bash
pip install -r requirements.txt
python market_volatility_india.py
```

## Technologies Used
- **Data Processing:** pandas, numpy
- **Time Series:** statsmodels
- **Visualization:** matplotlib, seaborn
- **Data Source:** yfinance or CSV

## References
- Time Series Analysis: Hamilton, J. D. (1994). Time Series Analysis. Princeton University Press
- Volatility Forecasting: Andersen, T. G., & Bollerslev, T. (1998). Answering the Skeptics
- GARCH Models: Bollerslev, T. (1986). Generalized autoregressive conditional heteroskedasticity

---

**Author:** Harshit  
**GitHub:** https://github.com/Harshit-sys169

# Bitcoin Market Sentiment vs Trader Performance Analysis

> Exploring the relationship between the Bitcoin Fear & Greed Index and real trader behaviour on the Hyperliquid perpetual DEX.

## Overview

This assignment analyses **211,000+ trades** from **32 traders** on Hyperliquid against daily Bitcoin market sentiment data to uncover hidden patterns and derive smarter trading strategies.

## Datasets

| File | Description | Rows |
|---|---|---|
| `fear_greed_index.csv` | Daily Bitcoin Fear & Greed Index (2018–2025) | 2,644 |
| `historical_data.csv` | Hyperliquid trader transaction history | 211,224 |

## Key Findings

- **Extreme Greed** yields the highest avg PnL per trade ($130) and win rate (89.2%)
- **Fear** zones generate the most total PnL ($3.36M) — traders are most active and productive here
- Traders go **68% long** during Extreme Fear — a contrarian strategy that still wins 76% of the time
- **HYPE** token maintains 85–97% win rates across ALL sentiment zones
- **August 2024 anomaly**: Win rate crashed to 70% despite low sentiment — fear alone doesn't guarantee profit

## Strategy Insights

| Sentiment | Recommended Action |
|---|---|
| Extreme Fear | Go long — contrarian buys on HYPE, BTC, ETH historically win |
| Fear | Highest volume zone — increase sizing, prefer HYPE and SOL |
| Neutral | Reduce sizing — worst avg PnL efficiency |
| Greed | Start building short positions |
| Extreme Greed | High-conviction shorts or profit-taking |

## Setup & Running

```bash
# Clone the repo
git clone https://github.com/helldeadshot/bitcoin-sentiment-analysis.git
cd bitcoin-sentiment-analysis

# Install dependencies
pip install pandas numpy matplotlib jupyter

# Launch the notebook
jupyter notebook analysis.ipynb
```

## Project Structure

```
├── analysis.ipynb          # Main analysis notebook (all code + charts)
├── fear_greed_index.csv    # Bitcoin Fear & Greed Index dataset
├── historical_data.csv     # Hyperliquid trader data
└── README.md               # This file
```

## Technologies

- Python 3.10+
- pandas, numpy — data processing
- matplotlib — visualisation
- Jupyter Notebook — analysis environment

---

**Author:** Happy | B.Tech CSE, MDU UIET Rohtak (2026)

# Web3 Trading Data Science Assignment

This project analyzes the relationship between trader behavior and market sentiment using historical trading data and the Fear & Greed Index.

## Objective
To understand how trading behavior (risk, volume, and profitability) changes during Fear and Greed market conditions and derive insights that can support smarter trading strategies.

## Datasets Used
- **Bitcoin Fear & Greed Index** – Daily market sentiment data
- **Hyperliquid Historical Trader Data** – Trade-level data including size, direction, and profit/loss

## Methodology
- Cleaned and standardized timestamps from both datasets
- Merged trade-level data with daily market sentiment using date alignment
- Simplified sentiment into two categories:
  - Fear (Fear + Extreme Fear)
  - Greed (Greed + Extreme Greed)
- Neutral sentiment days were excluded to align with the assignment objective
- Performed exploratory data analysis to compare behavior across sentiments

## Key Findings
- Trading volume and average trade size are higher during Greed periods
- Traders take more risk during Greed, but profitability does not increase proportionally
- Fear periods show more conservative trading behavior and lower exposure
- Directional bias intensifies during Greed, indicating speculative behavior

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Google Colab

## Notebook
https://colab.research.google.com/drive/1_GdxhzfwbwNH3Gd3mdf5gamvXJJ4Qi8Q?usp=sharing
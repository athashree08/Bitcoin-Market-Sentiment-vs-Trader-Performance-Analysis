# Bitcoin Market Sentiment vs Trader Performance

## Overview

This project explores the relationship between Bitcoin market sentiment and trader performance using the Bitcoin Fear & Greed Index and Hyperliquid historical trading data.

The goal is to identify patterns in trader behavior under different sentiment conditions and derive insights that may support smarter trading decisions.

## Dataset Sources

1. Bitcoin Fear & Greed Index Dataset
2. Hyperliquid Historical Trader Dataset

## Project Workflow

1. Data Cleaning and Preprocessing
2. Dataset Integration
3. Feature Engineering
4. Exploratory Data Analysis
5. Insight Generation
6. Strategy Recommendations

## Features Engineered

* profit_flag
* trade_size_category
* trader_total_pnl
* trader_tier
* day_of_week

## How to Run

1. Clone the repository

```bash
git clone <repository-url>
```

2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the notebook

```bash
jupyter notebook
```

4. Run all cells sequentially.

## Main Findings

* Extreme Greed produced the highest average profitability.
* Fear-period trades had the largest average trade sizes.
* Elite traders consistently outperformed other trader groups.
* Trade direction effectiveness varied across sentiment conditions.
* Profitability was concentrated among a small number of traders.

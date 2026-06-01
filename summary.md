
# Bitcoin Market Sentiment vs Trader Performance Analysis

## Methodology

The objective of this project was to explore the relationship between Bitcoin market sentiment and trader performance using two datasets: the Bitcoin Fear & Greed Index and historical trader activity from Hyperliquid.

The analysis began with data cleaning and preprocessing, including handling timestamps, standardizing column names, checking for missing values and duplicates, and preparing both datasets for integration. The datasets were then merged using trading dates and corresponding sentiment dates.

To support the analysis, several features were engineered, including profit flags, trade size categories, trader performance tiers, and day-of-week indicators. Exploratory Data Analysis (EDA) was then performed to compare profitability, win rates, trade sizes, and trader behavior across different market sentiment conditions.

## Key Insights

1. Extreme Greed produced the highest average profit per trade and the highest win rate among all sentiment categories.

2. Fear-period trades had the largest average trade size, indicating that traders tended to take larger positions during fearful market conditions.

3. Elite traders consistently outperformed all other trader tiers regardless of market sentiment.

4. The strongest elite trader performance was observed during Extreme Fear and Extreme Greed periods, suggesting that experienced traders may be better at navigating highly emotional market environments.

5. Trade direction appeared to interact with sentiment. BUY trades performed better during Extreme Fear, while SELL trades generated higher average profits during Extreme Greed.

6. Profitability was concentrated among a relatively small number of traders, with the top accounts contributing a disproportionately large share of total profits.

## Strategy Recommendations

Based on the findings, traders should pay close attention to periods of Extreme Fear and Extreme Greed, as these conditions were associated with the strongest profit opportunities.

Market sentiment should not be used as a standalone trading signal. The results suggest that trader skill, execution quality, and position management have a larger impact on profitability than sentiment alone.

Monitoring the behavior of consistently profitable traders during extreme market conditions may provide valuable insights into risk management and trade timing strategies.

Finally, sentiment indicators can be used as contextual signals to support decision-making, but should be combined with additional market and trader-level information before forming trading strategies.

# Bitcoin Market Sentiment vs Trader Performance Analysis

## Project Overview

This project explores the relationship between Bitcoin Market Sentiment (Fear & Greed Index) and historical trader performance from the Hyperliquid exchange.

The objective is to analyze whether market sentiment influences trading behavior and profitability while uncovering insights that can support smarter trading strategies.

---

## Dataset

### 1. Bitcoin Fear & Greed Index
Contains daily market sentiment information.

**Columns Used**
- Date
- Classification (Fear, Extreme Fear, Neutral, Greed, Extreme Greed)

---

### 2. Historical Trader Data (Hyperliquid)

Contains historical trading records.

**Important Columns Used**
- Account
- Coin
- Side
- Execution Price
- Size USD
- Closed PnL
- Leverage
- Timestamp IST

---

## Objective

The primary objectives of this analysis are:

- Merge trader data with market sentiment.
- Study trader profitability under different market sentiments.
- Identify the most traded and most profitable cryptocurrencies.
- Analyze trader behavior during Fear and Greed periods.
- Generate visual insights using exploratory data analysis (EDA).

---

## Data Preprocessing

The following preprocessing steps were performed:

- Loaded both datasets using Pandas.
- Converted timestamp columns into datetime format.
- Extracted the trading date from the timestamp.
- Standardized date formats in both datasets.
- Merged both datasets on the Date column.
- Verified missing values and duplicate records.

---

## Exploratory Data Analysis

The following analyses were performed:

### Market Sentiment Analysis

- Average Closed PnL by Market Sentiment
- Total Profit by Market Sentiment
- Win Rate by Market Sentiment
- Number of Trades under each Sentiment

---

### Trading Analysis

- Total Number of Traders
- Most Traded Coins
- Top 10 Most Profitable Coins
- Buy vs Sell Trade Distribution

---

### Data Visualization

Visualizations include:

- Bar Chart of Average Profit by Sentiment
- Number of Trades by Market Sentiment
- Top 10 Most Profitable Coins
- Coin Trading Frequency

---

## Key Findings

- Trading activity was highest during **Fear** market conditions.
- **Extreme Greed** produced the highest average profit per trade.
- A few cryptocurrencies contributed the majority of total profits.
- Market sentiment shows a measurable relationship with trading performance.
- Trading behavior changes noticeably across different market sentiment categories.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Project Structure

```
├── historical_data.csv
├── fear_greed_index.csv
├── analysis.ipynb
├── README.md
```

---

## How to Run

1. Clone the repository.

```bash
git clone <repository-link>
```

2. Install dependencies.

```bash
pip install pandas numpy matplotlib
```

3. Launch Jupyter Notebook.

```bash
jupyter notebook
```

4. Open the notebook and execute all cells.

---

## Conclusion

This analysis demonstrates that market sentiment has a significant influence on trader behavior and profitability. By combining historical trading data with the Bitcoin Fear & Greed Index, valuable insights can be extracted regarding trading performance, market psychology, and profitable trading opportunities.

The project showcases practical skills in:

- Data Cleaning
- Data Merging
- Exploratory Data Analysis (EDA)
- Data Visualization
- Business Insight Generation

---

## Author

Prakhar Johari
B.Tech Electronics Engineering
Aspiring AI & Machine Learning Engineer
GitHub: https://github.com/PrakharJohari
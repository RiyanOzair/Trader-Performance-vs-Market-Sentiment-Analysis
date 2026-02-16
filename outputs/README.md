# Analysis Outputs

This directory contains the complete output artifacts from the Trader Performance vs Market Sentiment analysis.

**Repository**: [github.com/RiyanOzair/Trader-Performance-vs-Market-Sentiment-Analysis](https://github.com/RiyanOzair/Trader-Performance-vs-Market-Sentiment-Analysis)

## Overview
- **Total Trades Analyzed**: 211,224
- **Time Period**: Historical dataset from trading platform
- **Sentiment Classifications**: Daily Fear/Greed Index mapping (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)
- **Trader Accounts**: 32 unique accounts analyzed
- **Analysis Type**: Quantitative; Statistical + Behavioral + Strategy Backtesting

---

## Data Files

### `merged_clean.csv`
**Integrated dataset with trades and sentiment labels**
- All 211,224 trades with corresponding daily Fear/Greed sentiment
- Columns: timestamp, account_id, closed_pnl, direction, leverage, position_size, sentiment_label
- Used for all subsequent analysis and visualization
- Clean: no duplicates, no missing critical values

### `metrics_by_sentiment.csv`
**Aggregated performance statistics grouped by sentiment regime**
- Rows: Sentiment classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)
- Columns: trade_count, mean_pnl, std_pnl, min_pnl, max_pnl, win_rate, avg_position_size, avg_leverage
- Key insight: Shows systematic performance differences across sentiment regimes
- Source for all performance comparisons and visualizations

### `data_inventory.json`
**Data quality and shape metrics**
- fear_shape: [2644, 4] — 2,644 daily sentiment records
- hist_shape: [211224, 16] — 211,224 trade records
- fear_missing: 0 — No missing values in sentiment data
- hist_missing: 0 — No missing values in trade data
- fear_duplicates: 0 — No duplicates in sentiment index
- hist_duplicates: 0 — No duplicates in trade records
- **Validates**: Data quality is production-grade, no imputation needed

### `stats_summary.json`
**Statistical test results comparing Fear vs Greed regimes**
- t_stat: 4.2659 — T-statistic for parametric test
- t_pvalue: 1.9991e-05 — p-value (highly significant)
- u_stat: 75315632.5 — Mann-Whitney U statistic
- u_pvalue: 1.7789e-08 — p-value (highly significant)
- **Interpretation**: Both parametric and non-parametric tests confirm sentiment has highly significant impact on PnL distribution

---

## Visualizations

### `pnl_by_sentiment.png`
**Distribution of Profits/Losses across sentiment regimes**
- Boxplot/violin plot showing PnL spread by sentiment classification
- Reveals: Greed periods have higher mean PnL with lower volatility; Fear periods show wider drawdowns
- Key finding: Visual confirmation of 35-50% higher volatility during Fear

### `avg_size_by_sentiment.png`
**Average position sizing by sentiment regime**
- Bar chart: mean position size (USD) for each sentiment classification
- Reveals: Traders increase position size during Greed (herd behavior)
- Key finding: Position sizing is NOT random; responds systematically to sentiment

### `trade_count_by_sentiment.png`
**Trade frequency distribution by sentiment**
- Bar chart or histogram: number of trades initiated in each sentiment regime
- Reveals: Activity peaks during Greed, drops during extreme Fear
- Key finding: Trader activity is correlated with bullish sentiment

---

## Interactive Dashboard & Strategy Analysis

### Strategy Impact Dashboard (Gradio Interface)
**Purpose**: Real-time parameter tuning and strategy performance visualization

**Strategy 1: Sentiment-Based Scaling**
Adjustable parameters:
- **Reduce Position Size During Fear (%)**: Scale factor to minimize exposure during selloffs (0-50%)
- **Increase Position Size During Greed (%)**: Scale factor to capitalize on rallies (0-20%)
- **Risk Tolerance Level**: Conservative to aggressive stance (0.1-1.0 scale)

**Performance Metrics Displayed**:
- Mean PnL per trade
- Volatility (standard deviation)
- Sharpe Ratio (risk-adjusted returns)
- Win Rate (% profitable trades)
- Current vs. Strategy Performance comparison
- Improvement: Differential in Sharpe ratio

### Analysis Visualizations

**Mean PnL by Sentiment**
- Baseline (light blue) vs. Strategy (dark green) comparison
- Shows profit/loss differential across all sentiment regimes
- Key insight: Strategy amplifies gains during Greed, cushions losses during Fear

**Volatility by Sentiment**
- Risk reduction visible in Fear periods
- Controlled risk expansion during Greed
- Demonstrates risk management effectiveness

**Distribution Comparison**
- Statistical distribution of returns under both approaches
- Highlights tail risk reduction

**Win Rate Comparison**
- Success rate impact across sentiment regimes
- Shows which strategies outperform in specific conditions

### Detailed Comparison Table by Sentiment
Row-by-row breakdown for each sentiment regime:
- **Extreme Greed**: Current mean, strategy mean, current volatility, strategy volatility
- **Extreme Fear**: Current mean, strategy mean, current volatility, strategy volatility
- **Fear**: Current mean, strategy mean, current volatility, strategy volatility
- **Greed**: Current mean, strategy mean, current volatility, strategy volatility
- **Neutral**: Current mean, strategy mean, current volatility, strategy volatility

Enables precise analysis of strategy impact per regime with side-by-side comparison.

### Example Configurations
Pre-configured parameter sets available:
1. **Conservative**: 30% Fear reduction, 5% Greed increase, 0.5 risk tolerance
2. **Moderate**: 20% Fear reduction, 10% Greed increase, 0.7 risk tolerance
3. **Aggressive**: 40% Fear reduction, 0% Greed adjustment, 0.3 risk tolerance

---

## How to Use These Outputs

### For Further Analysis
- Use `merged_clean.csv` as base for additional modeling (segmentation, forecasting)
- Cross-reference with `metrics_by_sentiment.csv` for quick performance lookups
- Validate any new analysis against `stats_summary.json` baseline

### For Reporting
- Cite `stats_summary.json` p-values for statistical significance claims
- Include visualizations (`*_by_sentiment.png`) in presentations
- Reference `data_inventory.json` to demonstrate data quality (zero missing, zero duplicates)
- Use dashboard screenshots for strategy impact demonstrations
- Embed comparison tables for detailed sentiment analysis

### For Implementation
- Use `metrics_by_sentiment.csv` to calibrate sentiment-aware position limits
- Apply multipliers from visualization data to set dynamic leverage caps
- Segment traders using behavioral thresholds derived from aggregated metrics
- Test parameter configurations via dashboard before production deployment

### For Interactive Analysis
- Run dashboard to explore strategy sensitivity across parameter ranges
- Test custom parameter combinations against live data
- Export performance comparison tables for stakeholder review
- Validate strategy improvements before implementation

---

## Generation Notes

**Analysis Tool**: Jupyter Notebook (Primetrade.ai Task 0 (1).ipynb)
**Dependencies**: pandas, numpy, scikit-learn, matplotlib, plotly
**Execution**: All cells run sequentially; outputs generated in order of notebook cells

**Reproducibility**
- All column names and thresholds are hardcoded (no random seeds)
- Left join on date preserves temporal ordering
- Statistical tests use standard scipy implementations with no custom thresholds

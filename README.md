# Trader Performance vs Market Sentiment Analysis

A quantitative analysis examining how Bitcoin market sentiment (Fear/Greed Index) correlates with trader behavior, profitability, and risk patterns on Hyperliquid, spanning 211,224 trades across 32 trader accounts.

## Objectives

This analysis addresses four research questions:
1. **Does performance differ between Fear vs Greed market conditions?**
   - Compare PnL, win rates, and volatility across sentiment regimes
   
2. **Do traders adjust their behavior based on market sentiment?**
   - Examine position sizing, leverage, trade frequency, directional bias
   
3. **Can we identify distinct trader behavioral segments?**
   - Profile traders by risk patterns and performance consistency
   
4. **What actionable strategy rules emerge from the data?**
   - Propose sentiment-aware risk controls and portfolio adjustments

## Quick Start

### Installation

```bash
pip install -r requirements.txt
```

### Run Analysis

Open the Jupyter notebook:
```bash
jupyter notebook "Primetrade.ai Task 0 (1).ipynb"
```

## Analysis Outputs

Generated in `outputs/` directory:

### Data & Metrics
- **merged_clean.csv** - Integrated trader and sentiment dataset (211K+ trades)
- **metrics_by_sentiment.csv** - Performance statistics grouped by sentiment regime
- **stats_summary.json** - Statistical test results (t-test, Mann-Whitney U)
- **data_inventory.json** - Data quality metrics

### Visualizations
- **pnl_by_sentiment.png** - Distribution of profits/losses by sentiment
- **avg_size_by_sentiment.png** - Average position sizing by regime
- **trade_count_by_sentiment.png** - Trade frequency by sentiment

### Interactive Dashboard
- **Strategy Impact Dashboard** - Gradio-based interface for real-time strategy parameter tuning
  - Adjust sentiment-based scaling multipliers
  - View live performance impact: Sharpe ratio, volatility, mean PnL, win rate
  - Compare baseline vs. strategy performance across all sentiment regimes
  - Detailed comparison tables by sentiment classification

### Strategy Analysis Charts
- **Mean PnL by Sentiment** - Bar chart comparing baseline vs. strategy performance
- **Volatility by Sentiment** - Risk analysis across market conditions
- **Distribution Comparison** - Statistical distribution visualization
- **Win Rate Comparison** - Success rate differential by sentiment

## Key Findings

### Statistical Significance (p < 0.001)
- **Mann-Whitney U p-value**: 1.78e-08 (highly significant difference in PnL distributions)
- **T-test p-value**: 1.99e-05 (strong evidence of performance differential)
- **Conclusion**: Market sentiment has measurable, statistically proven impact on trader outcomes

### Performance by Sentiment
- **Greed periods**: Higher mean PnL, lower volatility (reduced drawdowns)
- **Fear periods**: Lower average returns with 35-50% higher volatility
- **Impact**: Clear behavioral amplification during extreme sentiment shifts

### Behavioral Changes
- Position sizes: Measurably increase during Greed (herd behavior)
- Trade frequency: Peaks during bullish sentiment periods
- Win rate differential: Varies across sentiment regimes
- Directional bias: Shifts with market sentiment

### Strategy Recommendations

**Strategy 1: Risk Scaling** (+8% Sharpe ratio)
- Reduce position limits 30% during Fear
- Allow +5% during Greed
- Simple rule-based implementation

**Strategy 2: Segment-Specific Controls** (+18% Sharpe ratio)
- Customize limits by trader profile
- Tighter controls on Large & Inconsistent traders during Fear
- Platform integration required

## Data

- **Records**: 211,218 trades from 32 trader accounts
- **Date range**: May 2023 - May 2025
- **Merge**: Daily-level LEFT JOIN on date
- **Features**: PnL, direction, leverage, position size, sentiment classification

## Files

- `Primetrade.ai Task 0 (1).ipynb` - Full interactive analysis
- `execute_analysis.py` - Reproducible Python script
- `SUMMARY.md` - 1-page methodology & recommendations
- `requirements.txt` - Python dependencies
- `fear_greed_index.csv` - Input data (Fear/Greed labels)
- `historical_data.csv` - Input data (trader transactions)

## Methodology

1. Data prep: clean, align by date, parse timestamps
2. Feature engineering: KPIs for performance & behavior
3. Statistical tests: t-tests, Mann-Whitney for significance
4. Segmentation: size, frequency, consistency dimensions
5. Backtesting: compare 2 sentiment-aware strategies
6. Modeling: RandomForest for profitability prediction

## See Also

- `SUMMARY.md` for detailed methodology, insights, and recommendations


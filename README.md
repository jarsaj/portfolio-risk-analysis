# jarsaj

# Multi-Asset Portfolio Risk Analysis

## Overview
A quantitative risk analysis of a 7-stock international portfolio spanning 
2005-2024, built using institutional-grade financial data from CRSP and Bloomberg.
The project covers portfolio construction, risk metrics, stress testing across 
three major market crises, and rolling correlation analysis.

## Portfolio
**US Equities (CRSP)**
- Apple (AAPL) — Technology
- JPMorgan (JPM) — Financials
- Johnson & Johnson (JNJ) — Healthcare/Defensive
- Caterpillar (CAT) — Industrials/Cyclical

**European Equities (Bloomberg)**
- BNP Paribas (BNP) — European Financials
- LVMH (MC) — European Luxury/Cyclical
- Nestlé (NESN) — European Consumer Staples/Defensive

## Data Sources
- **CRSP** (Center for Research in Security Prices) via WRDS — US equity daily returns
- **Bloomberg Terminal** — European equity prices, bond yields, FX rates

## Key Findings

### Portfolio Risk Metrics (2005-2024)
| Metric | Value |
|--------|-------|
| Annualised Return | 15.27% |
| Annualised Volatility | 20.03% |
| Sharpe Ratio | 0.76 |
| Maximum Drawdown | -52.60% |

### Stress Testing Results
| Scenario | Portfolio Return | Volatility |
|----------|----------------|------------|
| 2008 Financial Crisis | -33.98% | 54.23% |
| 2020 COVID Crash | -19.76% | 59.42% |
| 2022 Rate Hike Shock | -13.82% | 22.10% |

### Key Insights
- Geographic diversification reduced portfolio volatility from 22.22% (US only) 
  to 20.03% (international), demonstrating the benefit of cross-border allocation
- Nestlé and JNJ were the most resilient assets across all crisis periods, 
  confirming the defensive characteristics of consumer staples and healthcare
- Rolling correlation analysis confirmed correlation breakdown during crises — 
  JPM-BNP correlation rose from 0.295 in normal periods to 0.644 during COVID, 
  reducing diversification benefit precisely when it was most needed
- Each crisis had a distinct character: 2008 was a sustained grind, COVID was 
  a sharp spike with fast recovery, 2022 showed sector rotation with CAT and 
  JNJ gaining while growth and European stocks fell

## Technical Stack
- **Python** — Pandas, NumPy, Matplotlib, Seaborn
- **Data** — CRSP via WRDS, Bloomberg Terminal
- **Tools** — Jupyter Notebook, Git

## Structure
- portfolio_risk.ipynb    # Main analysis notebook
- README.md               # Project documentation

## Note on Data
Raw data files are not included in this repository due to CRSP and Bloomberg 
licensing restrictions. The notebook documents all data sources and query 
parameters required to reproduce the analysis.
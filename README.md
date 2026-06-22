# Security Analysis and Portfolio Management (SAPM)

An analytical and computational toolkit designed to evaluate financial securities, assess market risks, and construct optimized asset portfolios. This repository leverages quantitative financial models to assist in data-driven investment decision-making.

---

## 🚀 Overview

This repository provides foundational scripts and analytical frameworks for security evaluation and asset management. By combining statistical modeling with modern portfolio theory, the project focuses on reducing investment uncertainty, analyzing asset risk-return profiles, and executing dynamic rebalancing strategies.

### Core Objectives
* **Fundamental & Technical Analysis:** Quantitative evaluation of market indicators, stock trends, and historical metrics.
* **Risk-Return Modeling:** Evaluation of asset volatility, expected returns, and covariance across different market sectors.
* **Portfolio Optimization:** Implementation of foundational allocation frameworks (e.g., Markowitz Efficient Frontier) to build optimal risk-adjusted portfolios.

---

## 🛠️ Feature Roadmap / Key Components

* [ ] **Data Ingestion:** Automated pipeline using financial APIs (e.g., `yfinance`, `Alpha Vantage`) to fetch real-time and historical market data.
* [ ] **Security Evaluation:** Implementation of technical indicators (e.g., MACD, RSI) alongside fundamental valuation models.
* [ ] **Portfolio Construction:** Markowitz Mean-Variance Optimization, calculating Sharpe Ratios, and plotting the Efficient Frontier.
* [ ] **Risk Management & Simulations:** Monte Carlo simulations for portfolio future-value forecasting and Value at Risk (VaR) assessment.

---

## 📁 Repository Structure

```text
├── data/                  # Raw and processed historical market data (CSV/JSON)
├── notebooks/             # Jupyter notebooks for exploratory data analysis (EDA)
├── src/                   # Production-grade source code
│   ├── analysis/          # Technical indicators and fundamental valuation scripts
│   ├── optimization/      # Asset allocation algorithms (e.g., Mean-Variance)
│   └── utils/             # Helper modules for data fetching and mathematical transforms
├── requirements.txt       # Project dependencies
└── README.md              # Project documentation

## 📈 Theoretical Frameworks Used
This project implements and builds upon several key economic and quantitative finance theories:
Modern Portfolio Theory (MPT): Maximizing expected return for a given level of risk based on the mathematics of diversification.
Capital Asset Pricing Model (CAPM): Determining the theoretically required rate of return for an asset based on its systematic risk ($\beta$).
Quantitative Technical Trading: Using lag-optimized indicators to detect trend reversals and signal rebalancing intervals.

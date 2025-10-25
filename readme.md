# Fear & Greed Index vs S&P 500 (2011–2023)

This project explores the relationship between the **CNN Fear & Greed Index** — a market sentiment indicator — and the **S&P 500 index** between 2011 and 2023.  
It was developed as a small personal project to practice data analysis, visualization, and linear regression with Python.

---

## Objectives
- Load, clean, and visualize historical **Fear & Greed Index** and **S&P 500** data.  
- Compare both time series to detect possible correlations.  
- Test whether investor sentiment (Fear & Greed) helps explain stock market movements using **linear regression**.  
- Experiment with transformations (zoomed periods, log models) to check for different behaviors.

---

## Tools and Libraries
- `pandas` – data manipulation  
- `numpy` – mathematical operations  
- `matplotlib` – data visualization  
- `yfinance` – financial data download  
- `scikit-learn` – regression models 

## Main Findings

### 1. Correlation analysis
- **Pearson correlation coefficient:** ≈ `0.0136`  
- → Virtually **no linear relationship** between the Fear & Greed Index and the S&P 500 across 2011–2023.

---

### 2. Linear regression (full period)
- **Equation:** `S&P500 = 2606.63 + 0.66 * FearGreed`  
- **R² = 0.00019**  
- → Only **0.019%** of the S&P 500’s variation is explained by the Fear & Greed Index.

---

### 3. Zoomed regression (Nov 2020 – Aug 2021)
- **Equation:** `S&P500 = 4487.98 – 10.32 * FearGreed`  
- Negative slope indicates a **local inverse relationship**:  
  higher optimism was followed by slight corrections in the market.

---

### 4. Logarithmic model (full period)
- **Equation:** `log(S&P500) = 7.779 + 0.00042 * FearGreed`  
- Interpreted as: a 1-point rise in the index → **+0.042% increase** in the S&P 500.  
- → Still **economically and statistically insignificant**.

---

##  Model Limitations
This is a simple **bivariate linear regression** and should be interpreted with caution:

1. **Omitted Variable Bias** – Ignores interest rates, inflation, earnings, etc.  
2. **Non-stationarity** – Both series trend over time; raw correlations may be misleading.  
3. **Reverse Causality** – Sentiment might react *to* price changes, not cause them.  
4. **Linearity Assumption** – The true relationship could be nonlinear or lagged.  

Hence, the results are **descriptive**, not **causal**.  
Further research could test lagged correlations, returns instead of levels,  
or nonlinear models (e.g., VAR, LSTM, etc.).

##  Author
Project by **Arnau Santanach**  
Created as part of a personal learning journey in Python data analysis

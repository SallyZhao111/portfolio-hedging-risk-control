# 📊 Dynamic Portfolio Hedging and Risk Control

This project implements and compares multiple portfolio construction and hedging strategies using historical equity and ETF return data. The primary objective is to evaluate whether **beta-based hedging is sufficient for risk control**, and how it compares to strategies that directly constrain portfolio variance.

---

## 🎯 Objective

- Hedge market exposure of a single stock (AAPL)
- Construct beta-neutral portfolios
- Compare **beta control vs. variance control**
- Evaluate **static vs. dynamic hedging**
- Analyze out-of-sample performance and risk metrics

---

## 📌 Data & Universe

- **Target Asset:** AAPL  
- **Market Proxy:** SPY  
- **Hedging Universe (ETFs):**
FXE, EWJ, GLD, QQQ, SHV, DBA, USO, XBI, ILF, EPP, FEZ


---

## ⚙️ Methodology

### 1. Minimum-Variance Portfolio with Target Beta

Solve:

$$
\min_w \quad w^T \Sigma w
$$

Subject to:

$$
\beta^T w = \beta_{target}, \quad \mathbf{1}^T w = 1
$$

Used to:
- Construct portfolios with specific beta levels
- Verify the **two-fund theorem**

---

### 2. Beta Hedging Strategy

Construct a hedge basket such that:

$$
\beta_{basket} = \beta_{AAPL}
$$

Portfolio:
Long AAPL - Short Hedge Basket



Goal:
- Neutralize market beta
- Retain **idiosyncratic return**

---

### 3. Beta-Neutral Minimum-Variance Portfolio

Extended universe:

$$
V = U \cup \{AAPL\}
$$

Optimization:

$$
\beta^T w = 0
$$

Compared with:
- Hedged AAPL position

Metrics:
- Expected return  
- Volatility  
- Beta  
- Out-of-sample performance  

---

### 4. Dynamic Weekly Re-Hedging

- Rolling window: **60 trading days**
- Rebalance frequency: **Weekly**

At each rebalance:
1. Estimate covariance and beta
2. Recompute hedge portfolio
3. Hold for next week

Purpose:
- Test responsiveness to changing market conditions

---

### 5. Risk Control Strategies

#### 🔹 Beta-Control Strategy

$$
\min_w \quad w^T \Sigma w - \lambda \rho^T w
$$

Subject to:

$$
\beta^T w \leq 1, \quad \mathbf{1}^T w = 1
$$

---

#### 🔹 Variance-Control Strategy

$$
\min_w \quad w^T \Sigma w - \lambda \rho^T w
$$

Subject to:

$$
w^T \Sigma w \leq \sigma_{SPY}^2, \quad \mathbf{1}^T w = 1
$$

---

## 📈 Evaluation Metrics

- Daily returns
- Cumulative returns
- Mean return
- Volatility
- 95% Historical VaR
- Skewness
- Kurtosis
- Realized beta vs. SPY
- Total out-of-sample return

---

## 🔍 Key Findings

### ✅ Beta-Neutral Optimization vs. Hedging

- Achieves the same beta neutrality as manual hedging
- Lower volatility
- Higher expected return
- More efficient portfolio construction

---

### ⚠️ Dynamic Hedging

- Slight improvement over static hedging
- Limited by:
  - Estimation error
  - Basis risk
  - Idiosyncratic risk

---

### 🚨 Beta ≠ Total Risk Control

- Beta constraint alone is insufficient
- Portfolio can be beta-neutral but still highly volatile

---

### 🏆 Variance Control Outperforms

- More stable returns
- Better downside protection
- Lower tail risk

👉 **Conclusion:**  
Direct variance control provides a more robust risk management framework than beta-based hedging.

---

## 🛠 Tech Stack

- Python  
- pandas  
- NumPy  
- yfinance  
- CVXOPT  
- CVXPY  
- Matplotlib  
- SciPy  

---

## 📁 Project Structure

.
├── Untitled-1.ipynb      # Core analysis and backtesting
├── README.md            # Project documentation
├── data/                # Input data (raw / processed)
└── figures/             # Output visualizations


---

## ▶️ How to Run

### 1. Install dependencies

```bash
pip install numpy pandas matplotlib scipy yfinance cvxopt cvxpy
```
### 2. Run notebook

```bash
jupyter notebook portfolio_hedging.ipynb
```

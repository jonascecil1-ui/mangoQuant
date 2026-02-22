<div align="center">

# 🥭 MangoQuant  
### *Systematic Modeling of Agricultural Commodity Prices*

</div>

---

## 📌 Inspiration

Agricultural commodities are foundational to global markets, yet they remain underexplored in quantitative research compared to equities or digital assets.

We asked a focused question:

> **Can mango commodity prices be modeled systematically, and can weak predictive signals be transformed into a disciplined trading strategy?**

Mango pricing reflects seasonality, export dynamics, supply constraints, and weather variability — making it an ideal case study for combining time-series modeling with quantitative risk management.

---

## ⚙️ What It Does

MangoQuant is a data-driven quantitative trading framework that:

- 📊 Models mango price dynamics using engineered time-series features  
- 🔮 Predicts next-day price direction  
- 🔁 Translates predictions into a systematic long/short strategy  
- 📉 Applies volatility-based risk management  
- 💸 Incorporates transaction costs and slippage  
- 🧪 Evaluates performance strictly out-of-sample  

Rather than focusing solely on prediction accuracy, the system emphasizes **risk-adjusted capital allocation**.

---

# 🧠 How We Built It

## 1️⃣ Feature Engineering

We constructed features using strictly historical data to eliminate look-ahead bias.

### 🔁 Lag Features
`P(t-1), P(t-2), P(t-3), P(t-7), P(t-14), P(t-30)`

### 📈 Rolling Statistics
- Rolling mean  
- Rolling volatility  

### 🔄 Seasonality Encoding
- Sine and cosine cyclical time encodings  

We also incorporated **weather data from India and Mexico**, two of the largest mango producers globally.

---

## 2️⃣ Modeling Approach

We evaluated:

- Linear Regression  
- Ridge Regression  
- ElasticNet  

Due to multicollinearity and a large engineered feature set, **ElasticNet** performed best by balancing L1 and L2 regularization.

We then reframed the problem as next-day direction classification:

- `1` → Price increases  
- `0` → Price decreases  

📊 **Out-of-sample accuracy:** ~51.3%

While close to random, even weak directional signals can be monetized with proper risk structuring.

---

# 📈 Trading Strategy

Predictions were translated into systematic trades:

- 🟢 Long if model predicts increase  
- 🔴 Short if model predicts decrease  
- 📅 One trade per day  
- ⏳ Strict chronological train/test split  

---

## 🛡 Risk Controls

- Volatility-targeted position sizing (2% risk per trade)  
- Transaction cost modeling  
- Slippage modeling  
- Leverage cap  
- Turnover penalties  

These constraints ensured realistic backtesting and prevented inflated performance.

---

# 📊 Out-of-Sample Results

**Initial capital:** `$10,000`  
**Final net equity:** `~$11,243`

### 📌 Performance Metrics

- **Total Return:** ~12%  
- **Sharpe Ratio:** ~0.73  
- **Max Drawdown:** ~-16%  
- **Win Rate:** ~51.3%

> Profitability emerged from structured risk-reward dynamics — not high prediction accuracy.

---

# ⚠️ Challenges

- High multicollinearity across engineered features  
- Overfitting risk with limited observations  
- Strict avoidance of look-ahead bias  
- Realistic modeling of transaction costs  
- Balancing predictive performance with capital preservation  

We intentionally reduced complexity and added execution friction to ensure robustness.

---

# 🏆 What We’re Proud Of

- Built a full quantitative pipeline from raw commodity data  
- Converted weak directional signals into positive risk-adjusted returns  
- Implemented volatility-based capital allocation  
- Performed strict out-of-sample validation  
- Avoided common pitfalls such as data leakage  

Most importantly, we transformed a predictive exercise into a disciplined trading framework.

---

# 📚 What We Learned

- Commodity price magnitude is extremely noisy  
- Directional structure can exist even when accuracy is near random  
- Risk management matters more than prediction rate  
- Feature engineering must be paired with regularization  
- Realistic backtesting requires cost and slippage modeling  
- Weak signals can become profitable when structured correctly  

---

# 🚀 What’s Next

Future improvements include:

- Incorporating futures pricing data  
- Adding export/import macroeconomic indicators  
- Expanding weather inputs to regional granularity  
- Implementing regime detection models  
- Applying ensemble classifiers for nonlinear structure  

MangoQuant demonstrates how machine learning and risk management intersect in real-world agricultural markets.

---

# 🛠 Built With

- 🐍 Python  
- 📓 Jupyter Notebook  
- 🤖 scikit-learn  
- 🌦 WeatherAPI  

---

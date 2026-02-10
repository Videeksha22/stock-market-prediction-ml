# 📈 Stock Market Prediction using Machine Learning

This project demonstrates how **machine learning** can be applied to **predict stock market trends** using historical data. The model focuses on predicting whether the **S&P 500 index** will go **up or down the next day** based on past price movements.

---

## 🧠 Project Overview

Predicting stock prices is challenging due to market volatility and external factors. Instead of predicting exact prices, this project frames the problem as a **binary classification task**:

* **Target = 1** → Price goes up the next day
* **Target = 0** → Price goes down or stays the same

The project uses:

* Historical S&P 500 data
* Feature engineering with rolling averages
* A **Random Forest Classifier**
* Backtesting to evaluate real-world performance

---

## 📂 Dataset

* **Source:** Yahoo Finance
* **Ticker Used:** `^GSPC` (S&P 500 Index)
* **Time Period:** 1990 – Present
* **Features:**

  * Open
  * High
  * Low
  * Close
  * Volume

The dataset is fetched dynamically using the `yfinance` library.

---

## ⚙️ Methodology

### 1️⃣ Data Collection

Historical stock data is downloaded using `yfinance` and cleaned by removing unnecessary columns such as dividends and stock splits.

### 2️⃣ Feature Engineering

* Created a **Tomorrow** column (next day closing price)
* Generated a **Target** variable based on price movement
* Added rolling averages over multiple horizons:

  * 2 days
  * 5 days
  * 60 days
  * 250 days
  * 1000 days

These rolling features help capture short-term and long-term trends.

### 3️⃣ Model Selection

* **Algorithm:** Random Forest Classifier
* **Why Random Forest?**

  * Handles non-linearity well
  * Robust to noise
  * Reduces overfitting using ensemble learning

### 4️⃣ Backtesting Strategy

Instead of a simple train-test split, a **walk-forward backtesting approach** is used:

* Train on past data
* Test on future unseen data
* Repeat over multiple windows

This mimics real-world trading conditions.

---

## 📊 Evaluation Metric

* **Precision Score** is used instead of accuracy

Why precision?

* In trading, **false positives are costly**
* Precision focuses on how often positive predictions are correct

Typical precision values for stock prediction models range between **50–60%**, which is considered realistic.

---

## 🧪 Results

* The model achieves **moderate precision**, consistent with real-world financial ML systems
* Results improve with additional engineered features
* Demonstrates the difficulty of stock market prediction using historical data alone

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* yfinance

---

## ▶️ How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Videeksha22/stock-market-prediction-ml.git
```

2. Install required dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook Stock_Market_Prediction.ipynb
```

4. Run all cells sequentially

---

## 📌 Key Learnings

* Stock markets are **highly noisy and non-stationary**
* High accuracy is **not realistic** for market prediction
* Feature engineering and evaluation strategy matter more than algorithm choice
* Precision is a more meaningful metric than accuracy for trading problems

---
> ⚠️ **Disclaimer:** This project is for **educational and research purposes only**. Stock market prediction is inherently uncertain, and this model is **not financial advice**.

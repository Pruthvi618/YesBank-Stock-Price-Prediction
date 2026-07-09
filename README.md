# 📈 Yes Bank Stock Price Prediction using Machine Learning

## 📌 Project Overview

This project aims to predict the monthly closing stock price of Yes Bank using Machine Learning techniques. The dataset contains historical monthly stock prices, including Opening, Highest, Lowest, and Closing prices. The objective is to build regression models that accurately predict the closing stock price and compare their performance.

---

## 📊 Business Problem

Yes Bank experienced significant fluctuations in its stock price due to the financial crisis and fraud allegations involving its founder. Predicting stock prices using historical data can help investors, analysts, and financial institutions make informed investment decisions.

---

## 🎯 Objective

- Analyze historical stock price trends.
- Perform Exploratory Data Analysis (EDA).
- Build Machine Learning regression models.
- Compare multiple regression algorithms.
- Predict the monthly closing stock price.

---

## 📁 Dataset Information

The dataset contains **185 monthly observations** with the following features:

| Feature | Description |
|----------|-------------|
| Date | Month and Year |
| Open | Opening Stock Price |
| High | Highest Stock Price |
| Low | Lowest Stock Price |
| Close | Closing Stock Price (Target Variable) |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## 📈 Exploratory Data Analysis

The following visualizations were created:

- Closing Price Trend
- Box Plot
- Histogram
- Scatter Plot
- Line Chart
- Violin Plot
- Correlation Heatmap
- Pair Plot
- Year-wise Average Closing Price
- Monthly Average Closing Price
- Regression Plot
- High vs Low Price Analysis
- Stock Price Range Analysis

---

## ⚙️ Feature Engineering

- Converted Date into datetime format
- Extracted Year and Month
- Selected relevant numerical features
- Applied Feature Scaling using StandardScaler

---

## 🤖 Machine Learning Models

The following regression models were implemented:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

Hyperparameter tuning was performed using **GridSearchCV**.

---

## 📊 Evaluation Metrics

The models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 🏆 Best Performing Model

Among all the models tested, the **Random Forest Regressor** achieved the best prediction performance with lower prediction error and a higher R² Score.

---

## 📂 Project Structure

```
YesBank-Stock-Price-Prediction
│
├── Data
│   └── data_YesBank_StockPrices.csv
│
├── Notebook
│   └── YesBank_Stock_Price_Prediction.ipynb
│
├── Images
│
├── README.md
│
└── requirements.txt
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/YesBank-Stock-Price-Prediction.git
```

Move into the project directory

```bash
cd YesBank-Stock-Price-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook using Jupyter Notebook or Google Colab.

---

## 📌 Results

- Successfully predicted Yes Bank's monthly closing stock price.
- Built and compared three Machine Learning regression models.
- Random Forest Regressor produced the highest prediction accuracy.
- Historical stock prices proved to be effective predictors of the closing price.

---

## 💡 Future Improvements

- Use LSTM and GRU deep learning models for time-series forecasting.
- Include technical indicators such as RSI, MACD, and Moving Averages.
- Integrate real-time stock market data using APIs.
- Deploy the model using Streamlit or Flask.

---

## 👨‍💻 Author

**Pruthvi**

Machine Learning | Data Science | Python | SQL | PySpark

---

# 📈 AI-Powered Stock Price Prediction using LSTM, Technical Indicators & Sentiment Analysis

## Overview

This project is an AI-driven stock market prediction system that combines **Deep Learning**, **Technical Analysis**, and **Natural Language Processing (NLP)** to forecast stock prices. Using historical Tesla (TSLA) market data, the application calculates key technical indicators, analyzes financial news sentiment with a transformer-based language model, and trains an LSTM (Long Short-Term Memory) neural network to predict future stock prices.

The objective of this project is to demonstrate how multiple data sources—including historical price movements, technical indicators, and real-time market sentiment—can be integrated into a single machine learning pipeline for intelligent financial forecasting.

---

## Key Features

* 📊 Downloads historical Tesla (TSLA) stock data using Yahoo Finance.
* 📈 Calculates important technical indicators:

  * 50-Day Moving Average (MA50)
  * 200-Day Moving Average (MA200)
  * Relative Strength Index (RSI)
* 📰 Scrapes the latest financial news headlines from Yahoo Finance.
* 🤖 Performs sentiment analysis using the **DistilBERT** transformer model from Hugging Face.
* 🧠 Preprocesses stock price data using Min-Max normalization.
* 🔥 Builds and trains a deep learning **LSTM Neural Network** using TensorFlow/Keras.
* 📉 Predicts future stock prices based on historical market trends.
* 📊 Visualizes actual versus predicted stock prices using Matplotlib.

---

## Project Workflow

1. Retrieve historical stock market data from Yahoo Finance.
2. Compute technical indicators to capture market trends and momentum.
3. Collect recent financial news headlines related to Tesla.
4. Analyze news sentiment using a pre-trained transformer model.
5. Normalize stock price data and prepare sequential datasets for LSTM training.
6. Train the LSTM model on historical price sequences.
7. Generate stock price predictions.
8. Compare predicted prices with actual market prices through graphical visualization.

---

## Technologies Used

* Python
* TensorFlow / Keras
* Scikit-learn
* Pandas
* NumPy
* Matplotlib
* yFinance API
* BeautifulSoup
* Requests
* Hugging Face Transformers
* DistilBERT
* Natural Language Processing (NLP)
* Long Short-Term Memory (LSTM)

---

## Machine Learning Pipeline

```
Historical Stock Data
          │
          ▼
Technical Indicators (MA50, MA200, RSI)
          │
          ▼
Data Preprocessing & Scaling
          │
          ▼
Sequence Generation
          │
          ▼
LSTM Neural Network
          │
          ▼
Stock Price Prediction
          │
          ▼
Performance Visualization
```

Meanwhile,

```
Yahoo Finance News
          │
          ▼
Web Scraping
          │
          ▼
DistilBERT Sentiment Analysis
          │
          ▼
Market Sentiment Insights
```

---

## Applications

This project can be used for:

* AI-based financial forecasting
* Stock market trend analysis
* Educational deep learning projects
* Machine learning portfolio projects
* NLP and sentiment analysis demonstrations
* Data science and predictive analytics research

---

## Future Improvements

* Support prediction for multiple stocks.
* Integrate live market data for real-time forecasting.
* Include additional technical indicators such as MACD and Bollinger Bands.
* Improve prediction accuracy using Bidirectional LSTM or GRU models.
* Build an interactive dashboard using Streamlit or Flask.
* Incorporate sentiment scores directly into the prediction model.
* Enable multi-day forecasting instead of next-step prediction.

---

## Conclusion

This project demonstrates a practical implementation of AI in financial analytics by combining **Deep Learning**, **Technical Analysis**, and **Natural Language Processing** into a unified prediction pipeline. It showcases how historical market data and news sentiment can be leveraged together to generate intelligent stock price forecasts, making it an excellent portfolio project for Machine Learning, Data Science, and AI enthusiasts.

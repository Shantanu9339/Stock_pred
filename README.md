# 📈 Stock Analysis & RAG Chatbot

An end-to-end **AI-powered stock analysis platform** that combines **time-series forecasting, machine learning, financial data scraping, sentiment analysis, and Retrieval-Augmented Generation (RAG)** into a single interactive dashboard built with Streamlit.

---

##  Overview

This project provides a **comprehensive stock intelligence system** that:
- Predicts stock prices using multiple models  
- Analyzes financial fundamentals from Screener.in  
- Extracts insights from annual reports (PDFs)  
- Evaluates market sentiment from news  
- Enables a **chatbot grounded in real financial data**

---

##  Key Features

### 📊 Multi-Model Stock Prediction
- **ARIMA & SARIMA** – classical time-series forecasting  
- **Prophet** – trend + seasonality modeling  
- **Ensemble ML Models**:
  - XGBoost  
  - LightGBM  
  - Random Forest  

👉 Outputs:
- Price predictions  
- Directional accuracy  
- Final **BUY / SELL / HOLD signal**

---

### 📉 Advanced Technical Indicators
Includes:
- RSI, MACD, Bollinger Bands  
- ATR, OBV, Stochastic Oscillator  
- Rolling statistics & volatility metrics  

---

### 🧠 Sentiment Analysis
- TextBlob for baseline sentiment  
- FinBERT for financial sentiment  
- News sources:
  - NewsData.io  
  - GNews  

---

### 🔍 Screener.in Data Integration
Automatically extracts:
- Company overview  
- Key financial ratios  
- Pros & cons  
- Quarterly sales  

Also auto-fetches:
- 📄 Annual Report PDFs  

---

### 📄 AI-Powered Annual Report Analysis
- Extracts text from PDFs  
- Summarizes using LLM (Groq API)  
- Outputs:
  - Financial performance  
  - Risks  
  - Outlook  

---

### 🤖 RAG Chatbot
Built using:
- FAISS (vector search)  
- SentenceTransformers (embeddings)  
- Groq LLM  

Ask questions like:
- “What are the risks?”  
- “Is the company financially strong?”  
- “What do recent news trends indicate?”  

---

### 📊 Interactive Dashboard
- Real-time charts (Plotly)  
- Model comparison graphs  
- Risk metrics (Sharpe, Volatility, Drawdown)  
- Confidence scoring  

---

##  Tech Stack

| Category | Tools |
|--------|------|
| Frontend | Streamlit |
| Data | yfinance, Screener.in |
| ML Models | XGBoost, LightGBM, Random Forest |
| Time Series | ARIMA, SARIMA, Prophet |
| NLP | TextBlob, FinBERT |
| RAG | FAISS, SentenceTransformers |
| Visualization | Plotly |
| LLM | Groq API |

---

## ⚙️ Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/stock-analysis-rag.git
cd stock-analysis-rag
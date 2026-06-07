\# 📈 FinSight AI – AI-Powered Financial Analysis Platform



\## Overview



FinSight AI is an end-to-end financial analytics platform developed using Python, PySpark, SQLite, Machine Learning, Streamlit, and Ollama.



The platform collects stock market data, performs feature engineering using PySpark, stores processed data in SQLite, trains machine learning models for forecasting and investment classification, provides an AI-powered chatbot, and visualizes insights through an interactive dashboard.



\---



\# 🎯 Project Objectives



\* Collect historical stock market data

\* Perform feature engineering using PySpark

\* Store processed data in SQLite

\* Forecast stock prices using Machine Learning

\* Classify investment opportunities

\* Build an AI-powered chatbot using Llama 3.2

\* Create an interactive Streamlit dashboard

\* Validate the complete pipeline through automated testing



\---



\# ✨ Features



\## 📊 Data Collection



\* Yahoo Finance API integration

\* Historical stock data download

\* Data validation and storage



Supported Stocks:



\* AAPL

\* MSFT

\* GOOGL

\* AMZN

\* TSLA



\---



\## 🔧 Data Preprocessing (PySpark)



Implemented technical indicators:



\* Moving Average (MA7)

\* Moving Average (MA30)

\* Moving Average (MA90)

\* Relative Strength Index (RSI)

\* Volatility

\* Daily Return

\* Sharpe Ratio



Additional processing:



\* Missing value handling

\* Feature engineering

\* Data validation



\---



\## 🗄️ SQLite Database



\* Stores processed stock data

\* Fast querying and retrieval

\* Historical stock lookup

\* Latest price retrieval



\---



\## 🤖 Machine Learning Models



\### Stock Price Forecasting



Model:



\* Spark MLlib Gradient Boosted Trees (GBT)



Features:



\* 150 lag-based features

\* Multi-day stock forecasting

\* Time-series prediction



\### Investment Classification



Model:



\* Random Forest Classifier



Classification Categories:



\* High

\* Medium

\* Low



\---



\## 💬 AI Chatbot



Capabilities:



\* Historical stock data retrieval

\* Stock prediction requests

\* Financial concept explanations

\* Natural language queries



Examples:



```text

Predict AAPL next 7 days

Show TSLA data

What is RSI?

What is Moving Average?

```



Powered By:



\* Ollama

\* Llama 3.2



\---



\## 📈 Interactive Dashboard



Built using Streamlit.



Includes:



\### Tab 1 – Stock Data Viewer



\* Historical data table

\* Closing price chart

\* Stock selector



\### Tab 2 – Technical Indicators



\* MA7

\* MA30

\* MA90

\* RSI

\* Volatility



\### Tab 3 – ML Predictions



\* Forecast table

\* Prediction charts



\### Tab 4 – Investment Classification



\* Classification results

\* Scores and explanations



\### Tab 5 – Model Explanations



\* Forecasting features

\* Classification features

\* Model metrics



\---



\# 🏗️ System Architecture



```text

Yahoo Finance API

\\\&#x20;       ↓

Data Collection

\\\&#x20;       ↓

PySpark Preprocessing

\\\&#x20;       ↓

SQLite Database

\\\&#x20;       ↓

\\\&#x20;┌───────────────┬───────────────┐

\\\&#x20;↓                               ↓

Forecasting Model      Classification Model

(Spark GBT)            (Random Forest)

\\\&#x20;↓                               ↓

\\\&#x20;└───────────────┬───────────────┘

\\\&#x20;                ↓

\\\&#x20;          AI Chatbot

\\\&#x20;       (Ollama Llama 3.2)

\\\&#x20;                ↓

\\\&#x20;       Streamlit Dashboard

```



\---



\# 📁 Project Structure



```text

FinSight\\\\\\\_AI/

│

├── README.md

├── requirements.txt

├── main.py

│

├── config/

│   └── config.py

│

├── data\\\\\\\_collection/

│   └── stock\\\\\\\_downloader.py

│

├── preprocessing/

│   └── spark\\\\\\\_preprocessor.py

│

├── sql\\\\\\\_interface/

│   └── database\\\\\\\_manager.py

│

├── ml\\\\\\\_models/

│   ├── spark\\\\\\\_gbt\\\\\\\_forecaster.py

│   └── investment\\\\\\\_classifier.py

│

├── chatbot/

│   └── ai\\\\\\\_prediction\\\\\\\_chatbot.py

│

├── dashboard/

│   └── dashboard\\\\\\\_app.py

│

└── tests/

\\\&#x20;   └── test\\\\\\\_pipeline.py

```



\---



\# 🛠️ Technology Stack



| Component       | Technology         |

| --------------- | ------------------ |

| Language        | Python             |

| Data Collection | Yahoo Finance      |

| Processing      | PySpark            |

| Database        | SQLite             |

| Forecasting     | Spark GBT          |

| Classification  | Random Forest      |

| Dashboard       | Streamlit          |

| Visualization   | Matplotlib         |

| AI Assistant    | Ollama + Llama 3.2 |

| Testing         | PyTest             |



\---



\# ⚙️ Setup Instructions



\## Create Virtual Environment



```bash

python -m venv ai\\\\\\\_env

```



Activate Environment:



Windows:



```bash

ai\\\\\\\_env\\\\\\\\Scripts\\\\\\\\activate

```



\---



\## Install Dependencies



```bash

pip install -r requirements.txt

```



Or:



```bash

pip install pandas numpy yfinance pyspark scikit-learn matplotlib streamlit ollama pytest

```



\---



\# 🦙 Ollama Setup



Install Ollama from:



https://ollama.com



Verify Installation:



```bash

ollama --version

```



Download Llama 3.2:



```bash

ollama run llama3.2

```



Verify:



```bash

ollama list

```



Expected:



```text

llama3.2

```



\---



\# 🚀 How to Run the Pipeline



\## Data Collection



```bash

python data\\\\\\\_collection/stock\\\\\\\_downloader.py

```



\## Data Preprocessing



```bash

python preprocessing/spark\\\\\\\_preprocessor.py

```



\## Database Setup



```bash

python sql\\\\\\\_interface/database\\\\\\\_manager.py

```



\## Forecasting Model



```bash

python ml\\\\\\\_models/spark\\\\\\\_gbt\\\\\\\_forecaster.py

```



\## Investment Classification



```bash

python ml\\\\\\\_models/investment\\\\\\\_classifier.py

```



\## AI Chatbot



```bash

python -m streamlit run chatbot/ai\\\\\\\_prediction\\\\\\\_chatbot.py

```



\## Dashboard



```bash

python -m streamlit run dashboard/dashboard\\\\\\\_app.py

```



\## Main Pipeline



```bash

python main.py

```



\---



\# 📊 Model Performance



\## Forecasting Model (Spark GBT)



| Metric          | Value   |

| --------------- | ------- |

| Train RMSE      | 6.2507  |

| Validation RMSE | 9.0347  |

| Test RMSE       | 10.1762 |

| R² Score        | 0.9896  |



The model achieved excellent predictive performance with an R² score above 0.98.



\---



\## Classification Model



Classification Categories:



\* High Investment Potential

\* Medium Investment Potential

\* Low Investment Potential



Features Used:



\* Total Return

\* Recent Returns

\* RSI

\* Volatility

\* Sharpe Ratio

\* Moving Average Trends



\---





\# ✅ Testing



Run:



```bash

python -m pytest tests/test\\\\\\\_pipeline.py -v

```



Expected Output:



```text

5 passed

```



\---



\# 🔍 Troubleshooting



\### Streamlit Not Recognized



Use:



```bash

python -m streamlit run dashboard/dashboard\\\\\\\_app.py

```



instead of:



```bash

streamlit run dashboard/dashboard\\\\\\\_app.py

```



\### PyTest Not Recognized



Use:



```bash

python -m pytest tests/test\\\\\\\_pipeline.py -v

```



\### Ollama Not Responding



Verify:



```bash

ollama list

```



Ensure:



```text

llama3.2

```



appears in the model list.



\### Scikit-Learn Not Found



```bash

pip install scikit-learn

```



\### Matplotlib Not Found



```bash

pip install matplotlib

```



\### Forecasting Model Takes Long Time



The Spark GBT model creates 150 lag-based features and may take several minutes to complete training.



\---



\# 🚀 Future Enhancements



\* Real-time stock data streaming

\* Portfolio optimization

\* Deep learning forecasting models

\* Cloud deployment

\* Multi-stock comparison

\* Advanced conversational AI



\---



\# 👩‍💻 Author



\*\*Hitisha Soni\*\*



Internship Capstone Project



FinSight AI – AI-Powered Financial Analysis Platform


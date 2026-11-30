<h1 align="center">Sirincha Meshack Wambura</h1>
<h3 align="center">Data Science & Machine Learning · Finance ML · Korean NLP · Production-ready pipelines</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/sirincha-meshack-wambura"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:wambura@v.kduniv.ac.kr"><img src="https://img.shields.io/badge/Email-Contact-EA4335?logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Based%20in-South%20Korea-CD2E3A" alt="Based in South Korea">
  <img src="https://img.shields.io/badge/Open%20to-Data%20%2F%20ML%20roles-2EA44F" alt="Open to work">
</p>

---

I build machine-learning systems **end to end**: I collect and clean the data, train and honestly evaluate
the model, then serve the results through an API or dashboard that people can actually use. Most of my work
is in **finance**: market prediction from news, customer churn and lifetime value, risk metrics. A lot of it
involves **Korean-language data**.

- 🎓 B.S. Smart Computing, **Kyungdong University** (Sept 2023 – Aug 2027)
- 🔎 **Looking for:** Data Science / ML / Data Engineering roles
- 🧪 **How I work:** leakage-free validation, honest baselines, and reproducible code with a README you can run

---

## ⭐ Featured projects

| Project | What it does | Stack | Highlight |
|---|---|---|---|
| **[Can Korean News Predict Swiss Markets?](https://github.com/Wambura001/lstm-vs-finbert-algorithmic-trading)**<br><sub>Bachelor's thesis</sub> | Scores Korean financial news with FinBERT and tests whether it predicts next day moves of the Swiss market | PyTorch · KR-FinBERT · FastAPI · Next.js | 5,356 articles; sentiment lifted LSTM accuracy **57.9% → 63.2%** in walk forward tests, reported against a naive baseline |
| **[Bank Churn & Lifetime Value Engine](https://github.com/Wambura001/TensorFlow-Banking-Customer-Churn-Lifetime-Value-CLV-Prediction)** | One multi task neural network predicts churn risk **and** 12-month customer value, then ranks customers by revenue at risk | TensorFlow / Keras · FastAPI · Docker · Google Cloud Run · Power BI | ROC-AUC **0.857**; live API on Google Cloud Run with health checks (~85 ms median inference) feeding a 4-tier retention matrix in Power BI |
| **[Poisoning Attacks on NLP Trading Pipelines](https://github.com/Wambura001/Adversarial-Poisoning-Attacks-on-NLP-Driven-Quant-Pipelines)** | Shows how hidden characters and Korean forum slang fool a FinBERT → LSTM trading system, and builds a defence | FinBERT · LSTM · Streamlit | Embedding-distance guardrail quarantines poisoned text and recovers most of the lost returns in backtests |
| **[TrustShield AI: LLM Hallucination Guardrail](https://github.com/Wambura001/llm-ensemble-calibration)** | Three local LLMs answer each question; their disagreement triggers an impartial judge model that checks answers against live RAG sources and exact Python checks | Ollama · Llama · Phi-3 · Gemma · Qwen · RAG · Streamlit | Flags low-consensus answers before users see them; evaluated on 100 TruthfulQA questions (best worker 85.1% judged truthful) |
| **[US & Korea Market Data Pipeline](https://github.com/Wambura001/fin-market-pipeline)** | Daily ELT pipeline: prices + macro data → tested warehouse → risk dashboard (volatility, drawdown, Sharpe, USD correlations) | DuckDB · dbt · Prefect · Streamlit · GitHub Actions | 30 automated data tests; runs every weekday |
| **[Korean Fintech Funnel Analytics](https://github.com/Wambura001/GA4-BigQuerySQL-Trading-Funnel-Optimization)** | Analyses user drop-off on a simulated Korean trading platform using GA4 event data | BigQuery SQL · Power BI · DAX | Bilingual (EN/KO) report; funnel, device and regional analysis |

<sub>More: [house-price valuation (linear vs. XGBoost)](https://github.com/Wambura001/real-estate-price-prediction) · [inventory stock-out alert system (SQL Server + Power BI)](https://github.com/Wambura001/automatic_logistic_restock_system) · [network security assessment](https://github.com/Wambura001/security-assessment-)</sub>

---

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| **Languages** | Python, SQL, TypeScript, C++, Java |
| **Data** | pandas, NumPy, BigQuery, SQL Server, DuckDB, dbt, BeautifulSoup, REST APIs |
| **Machine learning** | scikit-learn, XGBoost, PyTorch, TensorFlow / Keras, multi-task neural networks, LSTM, ensembles (bagging / boosting) |
| **NLP & LLMs** | Hugging Face Transformers, FinBERT / KR-FinBERT, Retrieval-Augmented Generation (RAG), multi-LLM ensembles, LLM-as-a-judge, local LLM inference (Ollama), LLM evaluation & hallucination detection, prompt engineering |
| **Serving & deployment** | FastAPI, Docker, Google Cloud Run (GCP), Streamlit, Next.js |
| **Orchestration & CI** | Prefect, GitHub Actions |
| **BI & visualisation** | Power BI (DAX), Tableau, Matplotlib, Seaborn, Plotly |
| **Also** | OpenCV, ROS 2, Unity |

---

## 📫 Let's talk

I'm happy to walk through any of these projects: the design choices, what didn't work, and what I'd do next.
The fastest way to reach me is **[LinkedIn](https://www.linkedin.com/in/sirincha-meshack-wambura)** or **wambura@v.kduniv.ac.kr**.

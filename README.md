<div align="center">

# Rajnish Panwar

**ML Engineer · Production Systems · MSc Business Analytics (Bayes Business School) · Bank of England Research**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rajnish-panwar05)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:rajnishpanwar05@gmail.com)
[![Profile Views](https://komarev.com/ghpvc/?username=rajnishpanwar05&style=flat-square&color=2E4057)](https://github.com/rajnishpanwar05)

</div>

---

## About

I build ML systems that run in production — not just notebooks.

At **IDCG** I shipped **TenderRadar** end-to-end: a live intelligence platform scraping 23 international procurement portals (World Bank, UNDP, USAID, GeM, GIZ), indexing **86,000+ tenders**, ranking them with a GBM classifier (21-dim features, StratifiedKFold), deduplicating cross-portal matches at **98% accuracy**, and serving everything through a FastAPI backend + Next.js dashboard with a RAG chatbot (GPT-4o / Gemini / Ollama fallback chain).

My **MSc dissertation at Bayes Business School** was conducted in collaboration with the **Bank of England** — researching whether Bitcoin capital flight signals can predict FX movements. I deployed 20+ models across four paradigms (GARCH, VAR, XGBoost, PatchTST, TFT), built a novel **EM Capital Flight Index**, ran formal Diebold-Mariano tests (HLN-corrected), Model Confidence Sets, and identified a structural break at the Bitcoin ETF approval date (January 2024).

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### [TenderRadar](https://github.com/rajnishpanwar05/tenderradar)
**Production ML · Procurement Intelligence**

- 23 portal scrapers running concurrently (`ThreadPoolExecutor`)
- 86,693 tenders indexed · 98% cross-portal dedup accuracy
- GBM Classifier · 21 features · nDCG@K / Precision@K / Recall@K from scratch
- RAG chatbot (GPT-4o → Gemini → Ollama fallback)
- FastAPI (9 routes) · Next.js · MySQL · ChromaDB · Docker · Redis/Celery
- **CI/CD: GitHub Actions passing ✅**

`Python` `FastAPI` `scikit-learn` `ChromaDB` `Docker` `Next.js`

</td>
<td width="50%" valign="top">

### [BTC-FX Research](https://github.com/rajnishpanwar05/btc-fx-research)
**MSc Dissertation · Bank of England Collaboration**

- Do FX markets predict Bitcoin returns? 2017–2025 daily data, 24 assets
- Novel **EM Capital Flight Index** (6 EM FX pairs)
- 20+ models: ARIMA, GARCH, XGBoost, LightGBM, LSTM, GRU, PatchTST, TFT, N-HiTS
- Diebold-Mariano test (HLN-corrected) · Model Confidence Set · Chow test at ETF date
- RF return RMSE: **0.0249** · XGBoost vol RMSE: **0.1055**
- 91 unit tests · Optuna HPO · MLflow · Streamlit dashboard

`PyTorch` `XGBoost` `statsmodels` `arch` `Optuna` `MLflow`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Causal Analytics](https://github.com/rajnishpanwar05/causal-analytics)
**Causal Inference · Campaign Impact**

- Causal impact of promotions on 2.5M grocery transactions
- DiD / TWFE with parallel pre-trend validation
- Propensity score matching + uplift modelling
- Power BI-ready output pipeline

`Python` `SQL` `scikit-learn` `Power BI`

</td>
<td width="50%" valign="top">

### [Funnel Optimisation](https://github.com/rajnishpanwar05/funnel-optimization-project)
**E-commerce ML · Conversion Prediction**

- 2.7M+ RetailRocket events · View → Cart → Purchase funnel
- Leak-safe feature engineering with time-causal validation
- CatBoost / XGBoost conversion models
- A/B testing framework + uplift modelling

`Python` `SQL` `CatBoost` `XGBoost` `Power BI`

</td>
</tr>
</table>

---

## Tech Stack

```
ML / DL         PyTorch · XGBoost · LightGBM · CatBoost · scikit-learn · SHAP · Optuna
Time Series     statsmodels · arch (GARCH) · pytorch-forecasting (TFT) · neuralforecast (N-HiTS)
MLOps           MLflow · Docker · FastAPI · Redis · Celery · GitHub Actions CI
Search / RAG    ChromaDB · sentence-transformers · OpenAI GPT-4o · Gemini · Ollama
Backend         FastAPI · MySQL · Pydantic · SQLAlchemy
Frontend        Next.js · TypeScript · Tailwind CSS
Languages       Python · SQL · TypeScript
```

---

## Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=rajnishpanwar05&show_icons=true&theme=default&hide_border=true&count_private=true&include_all_commits=true&hide=issues&rank_icon=github)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=rajnishpanwar05&layout=compact&theme=default&hide_border=true&langs_count=8&hide=html,css,javascript)

</div>

---

## Background

| | |
|---|---|
| 🎓 | **MSc Business Analytics** — Bayes Business School, City University of London |
| 🏦 | **Research Collaboration** — Bank of England (MSc Dissertation) |
| 💼 | **ML Engineer Intern** — IDCG · Built TenderRadar from scratch |
| 📍 | Delhi, India · Open to relocate (Dubai · Netherlands · UK · Remote) |
| 📬 | rajnishpanwar05@gmail.com |

---

<div align="center">

*Open to ML Engineer · Data Scientist · Applied Scientist roles*

</div>

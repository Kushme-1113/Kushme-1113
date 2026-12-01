# Hi, I'm Kush Kumar 👋

**Data Science, Machine Learning & Applied AI Engineering | B.Tech @ NIT Raipur (2024–2028, CPI 8.19/10)**

I build reproducible, end-to-end Machine Learning, Deep Learning, Computer Vision, NLP, and Agentic AI systems grounded in verified real-world datasets, automated testing, and honest engineering trade-off analysis.

- 🎓 **Education:** National Institute of Technology, Raipur — B.Tech (Academic Elective: Data Science)
- 🛠️ **Core Stack:** Python, SQL (DuckDB, SQLite), PyTorch, Transformers, LightGBM, XGBoost, SHAP, FAISS, BM25, LangGraph, FastAPI, Streamlit, Docker, MLflow, Pytest, n8n
- 📫 **Connect:** [LinkedIn](https://www.linkedin.com/in/kush-kumar-43a2b03b9/) · `kushme1113@gmail.com`

---

## Featured 2027 Data Science & Applied AI Projects

### 1. [GridSense AI — Energy Load Forecasting & Anomaly Intelligence](https://github.com/Kushme-1113/gridsense-ai-energy-intelligence) | [**Live Demo**](https://gridsense-ai-energy-intelligence-vdkxh9b2nztnro6rbdegtv.streamlit.app/)
> **UCI ElectricityLoadDiagrams20112014 (CC BY 4.0) · PyTorch LSTM · LightGBM · Conformal PI · SHAP · DuckDB · FastAPI · n8n**
- Aggregated `140,256` 15-minute utility records (`370` clients) into `35,064` hourly kWh observations (`2012–2014` leak-free chronological split, resolving 2011 meter onboarding ramp-up bias).
- **2-layer PyTorch LSTM (1-Step-Ahead Hourly Holdout, MPS):** `RMSE = 5,546.69` kWh, `MAE = 3,472.66` kWh, `sMAPE = 1.74%`, **`WAPE = 1.64%`** (`73.8%` RMSE reduction in 1-step-ahead forecasting vs. 168h Seasonal Naive), and **`94.47%`** empirical coverage on `90%` conformal prediction intervals.
- **Multi-Horizon Walk-Forward (LightGBM):** `24h` WAPE `4.34%`, `7d` WAPE `6.60%`, TreeSHAP peak drivers (`lag_24h`, `lag_168h`), and synthetic fault benchmark (`Robust MAD PR-AUC = 0.9603` vs. PyTorch Autoencoder `0.9237`).

### 2. [TerraVision AI — Explainable Satellite Land-Cover Classification](https://github.com/Kushme-1113/terravision-ai-satellite-intelligence) | [**Live Demo**](https://terravision-ai-satellite-intelligence-a5vnbesxyscjpdas5c6rcz.streamlit.app/)
> **EuroSAT RGB Sentinel-2 (27,000 patches, 10 classes) · PyTorch · EfficientNet-B0 · ResNet-18 · Grad-CAM · ECE Calibration · FastAPI**
- Audited `27,000` patches (`0` corrupt, `294` perceptual dHash collisions) with GPU-batched MPS preprocessing over MD5-grouped `70/15/15` splits (transparently disclosing missing EuroSAT tile coordinates).
- **EfficientNet-B0 (`15.6 MB`):** **`98.59%` Test Accuracy**, `0.9855` Macro F1, `ECE = 0.0042` (`+13.11 pp` vs. `85.48%` custom 3-block CNN).
- **ResNet-18 SLA Finding:** Matched accuracy (**`98.62%`**, `ECE = 0.0019`) at **`16.3×` faster CPU latency (`5.60 ms/img` vs. `91.55 ms/img`)** alongside spatial Grad-CAM overlays and entropy flagging.

### 3. [ResolveAI — Agentic RAG & Consumer Complaint Intelligence](https://github.com/Kushme-1113/resolveai-agentic-rag-intelligence) | [**Live Demo**](https://resolveai-agentic-rag-intelligence-fuyawxugpbofmy6ezpdrba.streamlit.app/)
> **CFPB Consumer Complaints (CC0 1.0) · Qwen2.5-0.5B-Instruct LLM · OpenAI API Support · Fine-Tuned `all-MiniLM-L6-v2` · Hybrid FAISS + BM25 · Cyclic 6-Node LangGraph · DuckDB · n8n**
- Queried CC0 CFPB Parquet archives via DuckDB HTTPFS into `7,500` PII-redacted records (`0` residual emails) across `5` products (`>= 2023-10-19` future test split `n = 1,500`; Chi-Square timely-response $p = 1.123\times 10^{-8}$, Kruskal-Wallis narrative length $H = 377.22$).
- **NLP Classification:** Fine-tuned `all-MiniLM-L6-v2` (`82.27%` Accuracy, `0.8223` Macro F1) vs. `30×` faster `TF-IDF + LogReg` (`82.00%`, `116.76 ms`).
- **55-Q Generative LLM & Cyclic Agent Benchmark:** **`97.37%` Recall@5**, **`1.000` MRR**, **`100%` citation correctness**, **`100%` prompt-injection block rate**, `90.0%` unsupported refusal rate, **`78.95%` local `Qwen2.5-0.5B-Instruct` generative faithfulness (`975 ms`) vs. `97.37%` extractive (`16.23 ms`)**, and `5` human-gated n8n workflows.

---

## Earlier Food-Tech & Operations Analytics Portfolio

- [Food Delivery Demand Forecasting & Operations Analytics](https://github.com/Kushme-1113/food-delivery-demand-forecasting) ([Live Demo](https://food-delivery-demand-forecasting-3unfftxyx4nujebcdxgwgm.streamlit.app/)) — Weekly demand forecasting (`456,548` records; XGBoost Test `MAE 67.64`, `R2 0.7827`).
- [Customer Segmentation & Retention Intelligence](https://github.com/Kushme-1113/customer-retention-intelligence) ([Live Demo](https://customer-retention-intelligence-ce9epdqkrx2s4hlzfezjk4.streamlit.app/)) — UCI Online Retail RFM segmentation (`K-Means Silhouette 0.3373`, Logistic Regression churn `ROC-AUC 0.7385`).
- [Smart Food Recommendation & Price Optimization](https://github.com/Kushme-1113/smart-food-recommendation-system) ([Live Demo](https://smart-food-recommendation-system-glnbqhetdx7s5lykzpgrrx.streamlit.app/)) — `132,440` menu items TF-IDF recommender & pricing intelligence.

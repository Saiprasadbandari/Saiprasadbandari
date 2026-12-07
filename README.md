# 👋 Hi, I'm Sai Prasad Bandari

<p align="center">
<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=26&duration=3000&pause=800&color=00F7FF&center=true&vCenter=true&width=700&lines=AI%2FML+Engineer+Intern;MSc+AI+Systems+%40+EPITA+Paris;RAG+%7C+Agents+%7C+RecSys+%7C+MLOps;Available+January+2027" />
</p>

<p align="center">
<img src="https://img.shields.io/badge/Location-Paris%2C%20France-blue?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Open%20to-6--month%20internship%20from%20Jan%202027-success?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Focus-AI%2FML%20Engineering%20%7C%20MLOps-orange?style=for-the-badge"/>
</p>

---

## About Me

- 🎓 **MSc Artificial Intelligence Systems** student at **EPITA (Paris)**
- 🛠️ I build end-to-end AI systems: **RAG assistants and tool-calling agents**, a **two-stage recommender**, and **production MLOps pipelines** (MLflow, Airflow, drift-triggered retraining)
- 💼 2.5 years of professional data processing and data quality work at **Genpact**
- 🔎 Looking for a **6-month AI/ML engineering internship (stage de fin d'études) from January 2027**, anywhere in France

---

## 🚀 Featured Projects

### 🔹 [Agentic RAG Assistant for the EU AI Act](https://github.com/Saiprasadbandari/independent-RAG) · team project, EPITA
- Built the retrieval layer: FAISS + OpenAI embeddings, hybrid search with BM25 and cross-encoder re-ranking: **Recall@1 0.38 → 0.79, MRR 0.56 → 0.85**, with page-level citations
- Tool-calling agent with human-approved actions (GPT-4o-mini or fully local Qwen2.5-3B), prompt-injection defences (**10/10 attacks resisted**), Gradio UI

### 🔹 [Steam Game Recommender System](https://github.com/ribbzz/rec_sys_steam) · team of 4, EPITA
- Two-stage recommender on 751K Steam reviews: two-tower model + FAISS retrieval, LightGBM LambdaRank ranker, served by FastAPI in **68 ms**
- My part: user and user–game cross features, retrieval-model comparison, cold-start analysis, ranker tuning/evaluation with an ablation study, analysis report (**13 merged PRs**)
- Served model: **Recall@20 0.147 vs 0.083 for MF-BPR**; the ranker adds **+37% NDCG@10**

### 🔹 [F1 Race Prediction – Production MLOps Pipeline](https://github.com/ribbzz/dsp2-f1-race-prediction) · team project, EPITA
- Dockerized stack: Airflow DAGs, Great Expectations, MLflow registry, FastAPI, PostgreSQL, Grafana
- My part: **drift-triggered retraining** DAG (drift + enough new labelled data, cooldown, Teams alerts, unit tests), API serving the MLflow **@champion** model with hot reload, and a **GitHub Actions CD** workflow that auto-versions every CI-green build

### 🔹 [Beijing PM2.5 Time Series – Anomaly Detection](https://github.com/ebyumezude/beijing-pm25-time-series) · team project, EPITA
- Rolling robust z-score + Isolation Forest on 2010–2014 air-quality data; checked 43 flagged days against the weather (37 kept, 6 interpolated) to build the cleaned training set for forecasting

---

## 🧠 Tech Stack

<p align="center">
<img src="https://skillicons.dev/icons?i=python,postgres,docker,pytorch,sklearn,fastapi,githubactions,git" />
</p>

- **Languages & Data:** Python, SQL, C, Pandas, NumPy, PostgreSQL, ETL, data validation
- **ML:** scikit-learn, PyTorch, LightGBM, Transformers (BERT), cross-encoder re-ranking, feature engineering
- **GenAI & LLMs:** RAG, AI agents, tool calling, prompt engineering, OpenAI API, Hugging Face, FAISS, BM25
- **RecSys & Time Series:** two-tower retrieval, learning to rank (LambdaRank), MF-BPR, Isolation Forest
- **MLOps:** MLflow, Airflow, Docker, FastAPI, GitHub Actions (CI/CD), Pytest, Great Expectations, Grafana

---

## 🎓 Education

- 🎓 **MSc Artificial Intelligence Systems (Bac+5)**, EPITA, Paris · Feb 2026 – Feb 2027 (expected)
- 🎓 **Bachelor's in Electronics and Communication Engineering**, Christu Jyothi Institute of Technology and Sciences (CJITS), India · 2018 – 2022

## 💼 Experience

- **Process Associate, Genpact** (India) · Oct 2023 – Feb 2026: processed 20K+ records/month (SAP, Excel), rule-based data quality checks (98%+ accuracy), automated reporting (10+ hours saved per week)
- **Data Science Intern, DHAPPS Edutech** (India) · Jan 2023 – Jul 2023: data cleaning, EDA and visual reports with Python and Pandas

---

## 📊 GitHub Stats

<p align="center">
<img src="https://github-readme-stats.vercel.app/api?username=Saiprasadbandari&show_icons=true&theme=tokyonight" height="160"/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=Saiprasadbandari&theme=tokyonight" height="160"/>
</p>

---

## 🌐 Connect With Me

<p align="center">
<a href="https://saiprasadbandari.github.io/">
<img src="https://img.shields.io/badge/Portfolio-00F7FF?style=for-the-badge&logo=vercel&logoColor=black" />
</a>
<a href="https://www.linkedin.com/in/bandari-sai-prasad-676115385/">
<img src="https://img.shields.io/badge/LinkedIn-blue?style=for-the-badge&logo=linkedin" />
</a>
<a href="mailto:saiprasadbandari7@gmail.com">
<img src="https://img.shields.io/badge/Email-red?style=for-the-badge&logo=gmail" />
</a>
</p>

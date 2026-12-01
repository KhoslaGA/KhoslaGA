<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f5257,100:2dd4bf&height=190&section=header&text=Gautam%20Khosla&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Insurance%20broker%20%E2%86%92%20ML%20engineer&descSize=18&descAlignY=58" width="100%" alt="Gautam Khosla, insurance broker turned ML engineer"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=0F766E&center=true&vCenter=true&width=660&lines=8+years+pricing+risk+as+a+licensed+P%26C+broker;Now+building+the+models+behind+the+price;Poisson+GLMs+%C2%B7+XGBoost+%C2%B7+MLflow+%C2%B7+FastAPI" alt="8 years pricing risk as a licensed P&C broker. Now building the models behind the price."/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gautam-khosla-b53605130/"><img src="https://img.shields.io/badge/LinkedIn-Gautam%20Khosla-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Based%20in-Greater%20Toronto%20Area-0f5257?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Based in the Greater Toronto Area"/>
  <img src="https://img.shields.io/badge/Focus-Insurance%20%26%20Banking%20ML-2dd4bf?style=for-the-badge" alt="Focus: insurance and banking ML"/>
</p>

---

## 👋 About me

I spent **8 years as a licensed P&C insurance broker** in Ontario, quoting, placing and explaining risk to real clients. Now I build the machine-learning side of insurance and banking: models that price risk, score credit, and stay honest once they're in production.

I've sat on the other side of the model. I know what an underwriter will ask, why six months of cover isn't twelve, and what a client does when a "probability" turns out to be anything but.

- 🛡️ **Insurance insider:** RIBO-licensed P&C broker; LLQP-licensed (life & health) since 2019
- 🎓 **Machine Learning & AI:** PG program, IIIT-Bangalore · MSc, Liverpool John Moores University (thesis in progress, 2027)
- ⚙️ **I ship to production:** I run a small web-development company, so deployment, CI/CD and uptime are day-to-day work, not theory
- 🔭 **Building now:** a motor-insurance pricing model on 678,000 real policies: GLM vs GBM, severity, and what a new rate does to customers
- 💬 **Ask me about:** insurance pricing, claims data, and why your model's probabilities need calibrating

## 🧭 Broker brain, engineer hands

| As a broker I learned… | …so as an ML engineer I |
|---|---|
| 🧾 A premium is a promise about the future | calibrate probabilities, not just rank risks |
| 📅 Six months of cover isn't twelve | model claim frequency with an exposure offset |
| 🔍 Underwriters distrust black boxes | start from an explainable GLM, then earn the right to boost |
| 🚨 Clients notice the day something breaks | ship with tests, CI and drift monitoring |
| 📜 Regulators always ask "how do you know?" | document every model the way a validator will read it |

## 🚀 Featured project

### 🏥 [MLOps reference implementation: hospital readmission risk](https://github.com/KhoslaGA/-Hospital-readmissions-mlops-capstone)

Predicts whether a diabetic patient will be readmitted within 30 days. The point is the pipeline around the model: tracked, served, calibrated, monitored and retrained.

<p align="center">
  <b>📥 Patient records</b> → <b>🌲 XGBoost + calibration</b> → <b>🚀 FastAPI on Docker</b> → <b>📈 Drift check (PSI)</b> → <b>🔁 Retrain + MLflow registry</b>
</p>

| What it shows | Result |
|---|---|
| 🎯 **Ranking** | ROC-AUC 0.64 on 13,995 held-out patients |
| 📏 **Calibration** | Expected calibration error 0.31 → 0.01 after isotonic calibration |
| 🔁 **Monitoring** | A drifted month (prediction PSI 0.27) triggers a retrain and a new registry version |
| 🧪 **Engineering** | Unit tests, GitHub Actions CI, a Docker image and a one-click Colab run |
| 💼 **Decision** | A cost-based threshold, not the default 0.5, decides which patients get a follow-up call |

## 🔬 On the workbench

| | Project | The question it answers | Stack |
|---|---|---|---|
| 🚗 | **Motor insurance pricing** (flagship) | Does a GBM price motor risk better than a GLM, and is the rate disruption worth it? | SQL · GLM · GBM · SHAP |
| 🏦 | **Credit PD scorecard** | Would a bank still choose a scorecard over XGBoost, and how would a validator sign it off? | Databricks · MLflow · XGBoost |
| 💬 | **Complaint triage** | Which team should get each complaint, and when does an embedding model earn its cost? | scikit-learn · sentence embeddings |

<sub>Built on public data: freMTPL2 (678k French motor policies), Freddie Mac loan-level data and the CFPB complaint archive. Each project ships with a decision log and model-risk documentation. Releasing from January 2027.</sub>

## 🧰 Toolbox

**ML & data**

<p>
  <img src="https://img.shields.io/badge/Python-1B3A6B?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/SQL-1B3A6B?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL"/>
  <img src="https://img.shields.io/badge/pandas-1B3A6B?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/>
  <img src="https://img.shields.io/badge/scikit--learn-1B3A6B?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/XGBoost-1B3A6B?style=for-the-badge" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/DuckDB-1B3A6B?style=for-the-badge&logo=duckdb&logoColor=white" alt="DuckDB"/>
  <img src="https://img.shields.io/badge/Jupyter-1B3A6B?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
</p>

**MLOps**

<p>
  <img src="https://img.shields.io/badge/MLflow-0F7B5F?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow"/>
  <img src="https://img.shields.io/badge/FastAPI-0F7B5F?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Docker-0F7B5F?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-0F7B5F?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/Evidently-0F7B5F?style=for-the-badge" alt="Evidently"/>
  <img src="https://img.shields.io/badge/Git-0F7B5F?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
</p>

**Web (my production side)**

<p>
  <img src="https://img.shields.io/badge/JavaScript-0F5257?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/TypeScript-0F5257?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/React-0F5257?style=for-the-badge&logo=react&logoColor=white" alt="React"/>
  <img src="https://img.shields.io/badge/Next.js-0F5257?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/Node.js-0F5257?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/MongoDB-0F5257?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
</p>

**Learning now:** 🧱 Databricks · 🏦 Credit-risk scorecards · ☁️ AWS Machine Learning Engineer – Associate

---

<p align="center"><i>"A model is only as good as the decision it improves."</i></p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2dd4bf,100:0f5257&height=110&section=footer" width="100%" alt=""/>
</p>

[README (1).md](https://github.com/user-attachments/files/35644386/README.1.md)
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,12,24&height=220&section=header&text=Hi,%20I%27m%20Aziz&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=Data%20Science%20Engineer%20%7C%20Building%20AI%20systems%20that%20are%20measured%20before%20they%20are%20trusted&descSize=18&descAlignY=58" alt="Hi, I'm Aziz" width="100%"/>

<a href="https://github.com/azizkadri1">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=4F8EF7&center=true&vCenter=true&width=760&height=40&lines=Medical+imaging+%C2%B7+LLM+systems+%C2%B7+Evaluation;RAG+%C2%B7+Agents+%C2%B7+QLoRA+fine-tuning;Always+measuring%2C+always+learning" alt="Typing animation" />
</a>

<br/><br/>

<a href="https://github.com/azizkadri1"><img src="https://img.shields.io/badge/GITHUB-PROFILE-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=555555" alt="GitHub"/></a>
<a href="https://linkedin.com/in/aziz-kadri-51b3a03a0"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=555555" alt="LinkedIn"/></a>
<a href="mailto:mohamedaziz.kadri@esprit.tn"><img src="https://img.shields.io/badge/EMAIL-CONTACT-D14836?style=for-the-badge&logo=gmail&logoColor=white&labelColor=555555" alt="Email"/></a>

<p><b>Data Science Engineering Student | Machine Learning, Computer Vision, LLM Applications</b></p>

<p>I build AI systems that are measured before they are trusted: from medical-imaging models to LLM-powered agents.</p>

</div>

---

## 👋 About Me

I'm a final-year Data Science engineering student at **ESPRIT, Tunisia**. Most of my work is in **medical imaging** and **LLM systems** (RAG, agents, fine-tuning), with a strong focus on **evaluation**: baselines, calibration and confidence intervals.

- 🩻 **Computer vision:** CNNs, transfer learning, Grad-CAM explainability, segmentation
- 🤖 **AI & GenAI:** RAG, tool-using agents, QLoRA fine-tuning, LLM evaluation
- 📊 **Machine learning:** forecasting, anomaly detection, calibration, leakage checks
- ⚙️ **MLOps & deployment:** FastAPI, Docker, MLflow, GitHub Actions, testing
- 🎓 **Currently:** looking for a **6-month end-of-studies internship (PFE)** in ML / AI from early 2027
- 🌍 Based in Tunis · Arabic (native), French (B2), English (B2)

---

## 💼 Experience

**Data Science / ML Intern, Vermeg** · Jun 2026 – Aug 2026
*PulmoSense, chest X-ray analysis*
- Trained a **DenseNet121** for 14 thoracic findings on NIH ChestX-ray14 with patient-disjoint splits: mean test **AUROC 0.817** (95% CI 0.813–0.821), Platt-calibrated, one threshold per finding.
- Built a pneumonia-type model (EfficientNet-B2; bacterial / viral / COVID-19; 5,938 images): **83.1% accuracy** vs a 50.5% majority baseline. A control model using only acquisition features already reached macro-F1 0.71, so the source shortcut was reported in the model card.
- Deployed with **FastAPI and Next.js**: Grad-CAM heatmaps, a lung-masked severity estimate and an LLM-written report; **50 pytest tests** replay saved logits to check the served outputs.

**Data Science / ML Intern, Capgemini** · Jun 2025 – Aug 2025
*Skin cancer detection module of a diagnosis app*
- Built a **CNN classifier** on dermoscopic images with Grad-CAM explanations, image fusion and filtering, ArUco markers for lesion size, and a check that rejects non-medical images.
- Wrote the React front end to upload images and read results.

**Intern, Banque de l'Habitat (BH Bank)** · Jul 2024 – Aug 2024
*Observation internship, banking operations*

---

## 🚀 Featured Projects

### 1. CallVerse: Call Center Digital Twin
[Repository →](https://github.com/azizkadri1/callverse-digital-twin)

A digital twin of an e-commerce customer-service center, used to **test scenarios without risk** (for example a Black Friday peak). Four AI agents collaborate: a simulated customer, an advisor, a quality analyst and a workforce manager.

**Highlights**
- Dataset built from public Olist data (**99,441 orders**): cleaning, quality checks, **77 features** per order and daily tracking over 774 days, with no data leakage.
- Contact-volume forecasting validated with a rolling-origin backtest; SimPy simulation compared to an Erlang C baseline.
- Agents with **tool calling**, an **MCP server**, voice, talking avatars and phone calls; LLM via OpenRouter with local models as backup; RAG advisor (bge-m3, FAISS).
- React interface: **follow a simulated call between agents or join it yourself**, a live contact-center page and a **full animated simulation** of the agents.

`Python` `SimPy` `LangGraph` `MCP` `RAG` `FAISS` `React` `Docker`

### 2. AI Recruitment Automation: CV Screening
[Repository →](https://github.com/azizkadri1/ai_recrutement_cv)

A screening pipeline orchestrated with **n8n**: OCR, structured extraction, then a LangGraph agent that retrieves evidence for each job requirement and writes a report backed by code-verified evidence. **The recruiter always makes the final decision.**

**Highlights**
- **Qwen2.5-7B fine-tuned with QLoRA** on 873 CVs (2× T4 on Kaggle, 0.5% of weights trained). On 71 held-out CVs, mostly scans: extraction F1 **78.9% → 81.2%**, skills F1 56% → 62%.
- **LangGraph + RAG** (BGE-M3, reranker, Qdrant) over CV evidence and HR rules; fit graded within one grade in 95.5% of 22 labelled pairs.
- Agent evaluated by automated tests: 8-tool assistant tested on 20 scripted questions (30+ pytest files), correct tool chosen first in **83%** of cases, invented identity details cut from 12 to 5.

`Python` `Qwen2.5` `QLoRA` `LangGraph` `RAG` `Qdrant` `FastAPI` `PostgreSQL` `React` `n8n` `MLflow` `Docker`

### 3. QoS: Network Anomaly Detection and Diagnosis Platform
Team project · [Repository →](https://github.com/azizkadri1/qosbuddy)

No public dataset fit, so I generated labelled traffic with **NS-3** across several network scenarios. The platform chains QoS-violation forecasting, anomaly detection, severity scoring, root-cause analysis and an RL agent into one pipeline with a generated report, served as a live web app.

`Python` `NS-3` `Anomaly Detection` `Reinforcement Learning` `Time-Series`

### 4. Other projects
- 🖼️ Image captioning model deployed as a web app
- 🛠️ Automated code repair pipeline (AST filtering, CodeBERT, LLM-generated patches)

---

## 🧰 Technical Skills

| Area | Technologies |
|---|---|
| Languages | Python, SQL, R, Java, C++ |
| ML / DL | PyTorch, TensorFlow / Keras, scikit-learn, XGBoost, LightGBM, time-series forecasting, anomaly detection |
| Computer vision | CNNs (DenseNet, EfficientNet), transfer learning, OpenCV, Grad-CAM, image segmentation |
| LLMs / NLP | RAG, LangGraph, Hugging Face Transformers, QLoRA fine-tuning, FAISS, Qdrant, rerankers, LLM evaluation |
| Evaluation | Baselines, bootstrap confidence intervals, probability calibration, Cohen's kappa, leakage checks |
| RL / optimization | Stable-Baselines3 (PPO), Gymnasium, OR-Tools CP-SAT, SimPy |
| MLOps / cloud / web | FastAPI, Docker, MLflow, Airflow, GitHub Actions, Git, n8n, AWS, Azure ML, React, Next.js |
| Data | Pandas, NumPy, PostgreSQL, MySQL, SQLite, MongoDB, Power BI, Tableau |

---

## 🧪 How I Approach AI Projects

- **Measure first:** compare against a baseline, with confidence intervals and calibration where they matter.
- **Check for shortcuts and leakage:** and report them instead of hiding them.
- **Make outputs explainable:** Grad-CAM for images, evidence-backed answers for LLMs.
- **Keep humans in the loop:** the AI assists, the expert decides.
- **Engineer for delivery:** test components, containerize services and automate checks.

---

## 🎓 Education & Certifications

- **ESPRIT**, École Supérieure Privée d'Ingénierie et de Technologie: Engineering Degree, Data Science (2022 – 2027, expected)
- **NVIDIA DLI:** Fundamentals of Deep Learning, Accelerated Computing, AI for Anomaly Detection, NLP
- **Hedera:** Certified Developer Associate (HCDA), Certified Foundation (HCF), Business Foundation (HBF)
- **AWS:** Fundamentals

---

## 🤝 Let's Connect

I'm looking for a **6-month end-of-studies internship (PFE)** in ML / AI from early 2027, and I'm happy to talk about medical imaging, LLM applications and evaluation.

💼 [LinkedIn](https://linkedin.com/in/aziz-kadri-51b3a03a0) · 🐙 [GitHub repositories](https://github.com/azizkadri1?tab=repositories) · ✉️ [mohamedaziz.kadri@esprit.tn](mailto:mohamedaziz.kadri@esprit.tn)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,12,24&height=120&section=footer" alt="" width="100%"/>

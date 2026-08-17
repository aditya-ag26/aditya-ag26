<div align="center">

# Aditya Agarwal

**AI/ML Engineer** &nbsp;·&nbsp; LLM Serving &nbsp;·&nbsp; RAG &nbsp;·&nbsp; Graph Learning

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-agarwal26)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aditya.smcs@gmail.com)
[![Resume](https://img.shields.io/badge/Résumé-2F2F2F?style=for-the-badge&logo=readdotcv&logoColor=white)](https://github.com/aditya-ag26/aditya-ag26/blob/main/aditya%20resume%20august%2026.pdf)

</div>

```
🔬  AI Research Intern @ SBILab, IIIT Delhi — LLMs for clinical docs, GNNs for drug repurposing
🎓  B.Tech CSE, minor in AI/ML — GGSIPU Delhi
⚡  I like the part after the notebook: serving, latency, cost
📬  Open to AI/ML engineering roles
```

## Things I've built

| | Highlight |
|:--|:--|
| **[Meridian](https://github.com/aditya-ag26/KOL-influence-scoring-system)** — KOL influence platform<br><sub>Resolves researcher identity across 4 scholarly APIs, scores 14 influence indicators. Human-in-the-loop LangGraph runs that pause and resume mid-pipeline.</sub><br><sub>`FastAPI` `LangGraph` `pgvector` `AWS`</sub> | Same-field similarity **0.65**<br>vs cross-field **0.14** |
| **[AI Consciousness Assistant](https://github.com/aditya-ag26/ai-consciousness-project)** — cited RAG over 158 papers<br><sub>A calibrated guardrail (F1 0.939) declines out-of-scope questions before any model call. Two autoscaling Cloud Run services behind CI/CD.</sub><br><sub>`FastAPI` `FAISS` `ONNX` `GCP`</sub> | Cold start **110s → 19s**<br>via PyTorch → ONNX |
| **[Smart Stock Predictor](https://github.com/aditya-ag26/Smart-Stock-Prediction)** — LSTM + Transformer forecasts<br><sub>Deploys gate on tests, Trivy scans, and CodeQL. Squeezed onto a 512 MB tier with an LRU model cache and worker recycling.</sub><br><sub>`Django` `TensorFlow` `React` `Docker`</sub> | **MAPE 3.41%** |
| **[Weak Signals in CV](https://github.com/sidsharmaa/weak-signals-new)** — research trend forecasting<br><sub>Temporal keyword pipeline building Emergence and Impact Maps to surface research frontiers.</sub><br><sub>`Python` `Pandas` `NLP`</sub> | 13 years of arXiv data |

## At SBILab

**Clinical documentation** — Entity-aware generation via SciSpacy NER set differences. LLaMA-3-8B, Mistral-7B and Qwen3-4B served through vLLM batched inference, hierarchical RAG on Qdrant. &nbsp;→&nbsp; **Rouge-1 F1 0.543**

**Drug repurposing** — GATv2 over gene PPI networks with a BPR reversal prior, LangGraph agents fusing multi-source evidence. &nbsp;→&nbsp; **Recall@10 +23%** across 5 cancers

## Stack

| | |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) |
| **ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![PyG](https://img.shields.io/badge/PyG-3C2179?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) |
| **LLM & Retrieval** | ![vLLM](https://img.shields.io/badge/vLLM-FF6B6B?style=flat-square) ![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) |
| **Cloud & Ops** | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

## What I care about

> **Models are only half the job.**

| **Build** | **Measure** | **Ship** |
|:--|:--|:--|
| RAG pipelines that actually retrieve the right context | Retrieval quality, model accuracy & hallucination | Containerized services with CI/CD |
| LLM inference & serving | Latency, throughput & cold starts | Cloud deployments that survive real traffic |
| Graph-based ML systems | Ranking, recall & calibration | Systems that are observable and maintainable |

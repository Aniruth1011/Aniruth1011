<h2 align="center">Hi, I'm Aniruth. I take hard problems and come back with measured fixes.</h2>

<p align="center">
  Software &amp; ML engineer · M.S. Computer Science at USC · Research Assistant at LINCS
</p>

<p align="center">
  <a href="https://aniruths.vercel.app"><img src="https://img.shields.io/badge/Portfolio-aniruths.vercel.app-c2410c?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/aniruth1011"><img src="https://img.shields.io/badge/LinkedIn-aniruth1011-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:aniruths10@gmail.com"><img src="https://img.shields.io/badge/Email-aniruths10%40gmail.com-17150f?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://aniruths.vercel.app/assets/resumes/Aniruth_Sundararajan_Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF-555555?style=for-the-badge" alt="Résumé"></a>
</p>

---

I go after whatever is **too slow, too costly or too fragile**: LLM inference, streaming data pipelines, AI agents and computer vision. My loop is always the same: reproduce it, measure it, fix the cause, and prove it with a number.

- 🔭 **Currently learning:** GPU kernel engineering and ML systems
- 🔬 **Research:** video person re-identification and multi-person tracking at LINCS, USC
- 📄 **Published:** two papers on image restoration (Springer, IEEE TENCON)

### Recent fixes

| Project | Problem | Result |
| --- | --- | --- |
| [**HeteroServe**](https://github.com/Aniruth1011/HeteroServe) | Round-robin routing wastes mixed A100/V100 GPU pools | **−29%** p95 time-to-first-token, **−17.6%** p99 inter-token latency |
| [**Task-Aware LLM Council**](https://github.com/Task-Aware-LLM-Council/Task-Aware-LLM-Council) | Every model voting on every query is slow and expensive | Score **0.51 → 0.81** with **1.25** calls per query instead of 7, **~8×** fewer tokens |
| [**BlueSkuPulse**](https://github.com/Aniruth1011/BlueSkuPulse) | Spark streaming job hit 22 out-of-memory restarts | **0** restarts and **0** duplicate rows over **9.32M** deliveries, **20.2K** events/s |
| [**Hybrid AI Agent**](https://github.com/Aniruth1011/personal-assistant-agent) | A personal assistant must keep private data private | **228/228** private decisions kept local, **3/3** prompt-injection attacks contained |
| [**Temporal Graph Fraud Detection**](https://github.com/Aniruth1011/Fraud_Detection) | Fraud is only 0.05% of transactions | **0.991** ROC-AUC, scoring **2,644** transactions/s |
| [**Restaurant Recommender**](https://github.com/Aniruth1011/Restaurent_Recommender) | Recommendations over 80K+ restaurants felt slow | Mean latency **1.8 s → 316 ms** (5.8× faster) |
| [**PreReqGraph**](https://github.com/Aniruth1011/PreReqGraph) | Which older papers should you read first to understand a new one? | GNN search over a **169K**-node citation graph, **+15%** relevance |

More detail on each one: **[aniruths.vercel.app](https://aniruths.vercel.app/#work)**

### Toolbox

<p>
  <img src="https://skillicons.dev/icons?i=py,ts,js,cpp,pytorch,tensorflow,sklearn,opencv&perline=8" alt="Python, TypeScript, JavaScript, C++, PyTorch, TensorFlow, scikit-learn, OpenCV">
  <br>
  <img src="https://skillicons.dev/icons?i=fastapi,nodejs,react,kafka,sqlite,docker,aws,gcp,githubactions,linux,git&perline=11" alt="FastAPI, Node.js, React, Kafka, SQLite, Docker, AWS, Google Cloud, GitHub Actions, Linux, Git">
</p>

<p>
  <img src="https://img.shields.io/badge/vLLM-30A2FF?style=for-the-badge&logo=vllm&logoColor=white" alt="vLLM">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama">
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="Apache Spark">
  <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Apache Airflow">
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB">
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
</p>

Also: GPTQ / AWQ quantization, FAISS, Redpanda, XGBoost, Slurm.

### Publications

- **UDC-Mamba: Deep State Space Model for Under-Display Camera Image Restoration**. Springer Nature, 2024. [Paper](https://link.springer.com/chapter/10.1007/978-3-031-93703-3_6)
- **Uf-PromptGAN: A Nighttime Flare Removal Network Using Learnable Prompts**. IEEE TENCON 2024. [Paper](https://doi.org/10.1109/TENCON61640.2024.10902969)

---

<p align="center"><sub>Got a problem worth solving? <a href="mailto:aniruths10@gmail.com">Send me the hard one.</a></sub></p>

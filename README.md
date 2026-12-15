<p align="center">
  <img src="./assets/alexandria.svg" width="100%" alt="Youssef El Far · AI and Data Science Engineer · Alexandria, Egypt · NLP, Retrieval and AI Agents">
</p>

<p align="center">
  <strong><a href="https://www.linkedin.com/in/youssef-elfar/">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:elfaryoussef915@gmail.com">Email me</a> &nbsp; · &nbsp; <a href="https://bsky.app/profile/youssef38.bsky.social">Bluesky</a> &nbsp; · &nbsp; <a href="https://github.com/youssef-ali-elfar?tab=repositories">All repositories ↗</a></strong>
</p>

Hi, I’m **Youssef**. I study Computer Science and Artificial Intelligence at Pharos University in Alexandria. I build search tools and AI agents, and I’m interested in how we test the answers they give us.

## Selected work

<p align="center">
  <a href="https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant"><img width="49%" src="./assets/stacklens.svg" alt="StackLens AI · Stack Overflow search"></a>
  <a href="https://github.com/youssef-ali-elfar/YA-DOK"><img width="49%" src="./assets/medtwin.svg" alt="MedTwin AI · Clinical simulation"></a>
</p>

**[StackLens AI](https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant#evaluation)** · My team compared eight search methods on 200 questions. The expanded index returned a shared tag for 185 of them. That still leaves a harder question. If you ask how to keep every customer in a table, does the answer explain a left join or just mention `merge`?

**[MedTwin AI](https://github.com/youssef-ali-elfar/YA-DOK)** · I work on the backend for a virtual patient simulator. One challenge is keeping each practice session tied to the same case version, even when an instructor edits the case.

## AI agents

| From one tool to a research workflow | What to look for |
| --- | --- |
| **01** &nbsp; [Calculator Router](https://github.com/youssef-ali-elfar/AI-Tools-Agent) | How a model turns “multiply five by five, add twenty, then divide by five” into ordered function calls. |
| **02** &nbsp; [Agentic AI Assistant](https://github.com/youssef-ali-elfar/Single-AI-Agent-System-using-LangChain) | How one agent chooses between web search and weather tools and streams results to a CLI or Streamlit. |
| **03** &nbsp; [Research agents](https://github.com/youssef-ali-elfar/Multi-Agent-Research-System) | How separate agents divide research, writing and review. |

## On my desk

I’m exploring **LangChain v1** middleware and **Pydantic** structured outputs. My current question is where to catch an invalid tool request and when to ask a person to review it.

**Daily tools** &nbsp; `Python` `SQL` `PyTorch` `scikit-learn` `LangChain` `FastAPI` `Docker`

<details>
<summary><strong>Skills and tools by area</strong></summary>

| Area | Tools and techniques |
| --- | --- |
| Python and data | `Python` `SQL` `NumPy` `pandas` `Jupyter` |
| Machine learning | `scikit-learn` `SVM` `Logistic Regression` `Multi-label classification` |
| NLP and search | `NLTK` `Gensim` `TF-IDF` `Word2Vec` `BM25` `SQLite FTS5` `Reranking` |
| Deep learning | `PyTorch` `TensorFlow` `OpenCV` `CNNs` `BiLSTM` `Attention` `Transformers` |
| LLM applications | `LangChain` `Tool calling` `OpenRouter` `OpenAI API` `Gemini` `Ollama` |
| Apps and testing | `FastAPI` `Flask` `Streamlit` `Gradio` `Pydantic` `pytest` |
| Infrastructure | `PostgreSQL` `MySQL` `Docker` `Linux` `Git` `GitHub` `n8n` |

</details>

<details>
<summary><strong>📚 More projects and study notebooks</strong></summary>

- [Hugging Face Tasks](https://github.com/youssef-ali-elfar/huggingface-tasks-portfolio) — Run pretrained models on text, images and audio, then try the Gradio demos.
- [NLP Fundamentals](https://github.com/youssef-ali-elfar/NLP-Fundamentals) — Follow a sentence from tokenization to vector representation and cosine similarity.
- [Face Mask Detection](https://github.com/youssef-ali-elfar/Face-Mask-Detection) — Train a CNN to classify faces with and without masks.
- **Brain Tumor Detection** — An MRI classification experiment using wavelet features and an SVM.
- **AI Football Dashboard** — An n8n workflow that turns match data into scheduled Telegram updates using Gemini and HTML rendering.
- **Resume Classification** — A text classification pipeline using TF-IDF and logistic regression.

</details>

<details>
<summary><strong>🗺️ My full AI engineering roadmap · foundations to production</strong></summary>

This is my study plan. It includes topics I revisit, work in progress and future projects. The repositories above show what I’ve built so far.

### Foundations I keep practicing

| Stage | Study topics | Practical goal |
| --- | --- | --- |
| 01 · Math | Linear algebra, calculus, optimization, probability and statistics | Derive a gradient and explain uncertainty in an experiment. |
| 02 · Data | Python, virtual environments, SQL, NumPy, pandas, Matplotlib, Seaborn, Git and GitHub | Turn raw data into a reproducible analysis. |
| 03 · Machine learning | scikit-learn, regression, classification, SVMs, decision trees, random forests, XGBoost, feature engineering, cross-validation, leakage, tuning and explainability | Compare models on held-out data and explain their errors. |
| 04 · Deep learning | PyTorch, backpropagation, CNNs, OpenCV, RNNs, LSTM, BiLSTM, GRU, BPTT, encoder–decoder models and attention | Trace how an input becomes a prediction. |
| 05 · Language models | Transformers, BERT, GPT, Hugging Face, Sentence Transformers, Ollama, Gradio and Streamlit | Compare pretrained models on the same examples. |

### Generative AI and agents

| Stage | Study topics | Practical goal |
| --- | --- | --- |
| 06 · LLM applications | Prompt design, OpenAI and Gemini APIs, LangChain, Pydantic, structured outputs, tool calling and middleware | Validate a model response before a tool acts on it. |
| 07 · Retrieval | Embeddings, vector databases, ChromaDB, advanced RAG, hybrid search, reranking and vectorless retrieval | Test whether each cited passage supports the answer. |
| 08 · Agent workflows | LangGraph, state, checkpoints, human review, CrewAI, multi-agent systems, Deep Agents and MCP | Resume a paused workflow without repeating a completed action. |
| 09 · Evaluation and adaptation | LLM evaluation, guardrails, fine-tuning and LoRA | Compare prompting, retrieval and fine-tuning against a fixed test set. |

### Production engineering and system design

| Stage | Study topics | Practical goal |
| --- | --- | --- |
| 10 · Serving | Linux, advanced FastAPI, Docker, Compose, Redis, caching and ONNX Runtime | Package an inference API and measure latency under load. |
| 11 · Model routing | LiteLLM, gateways, provider fallbacks, load balancing, cost tracking and observability | Simulate an outage and trace the fallback request. |
| 12 · MLOps | MLflow, automated tests, GitHub Actions, CI/CD, monitoring and model versioning | Reproduce a run and roll back a regression. |
| 13 · Cloud and AI system design | AWS, SageMaker, Azure, cloud GenAI services and end-to-end deployment | Design and deploy a service with explicit quality, latency and budget targets. |

**Optional extensions** · PySpark for distributed data processing and Kubernetes for container orchestration.

</details>

---

<p align="center">
  Working on search quality or agent evaluation? <a href="mailto:elfaryoussef915@gmail.com"><strong>Tell me about a test case that surprised you.</strong></a>
</p>
<p align="center">
  <a href="https://github.com/youssef-ali-elfar?tab=repositories&amp;sort=updated">Recently updated repositories</a> &nbsp; · &nbsp; <a href="https://github.com/youssef-ali-elfar?tab=stars">Stars</a> &nbsp; · &nbsp; <a href="https://github.com/youssef-ali-elfar?tab=followers">Followers</a>
</p>

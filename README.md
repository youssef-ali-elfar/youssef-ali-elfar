<p align="center">
  <img src="./assets/profile-header.svg" width="100%" alt="Youssef El Far · AI and Data Science Engineer · Alexandria, Egypt · NLP, Retrieval and AI Agents">
</p>

<p align="center">
  <strong><a href="https://www.linkedin.com/in/youssef-elfar/">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:elfaryoussef915@gmail.com">Email me</a> &nbsp; · &nbsp; <a href="https://bsky.app/profile/youssef38.bsky.social">Bluesky</a> &nbsp; · &nbsp; <a href="https://github.com/youssef-ali-elfar?tab=repositories">All repositories ↗</a></strong>
</p>

## Hey, I’m Youssef 👋

I build tools that help people search technical answers, practice clinical interviews and automate research. I’m a final-year Computer Science and Artificial Intelligence student at **Pharos University in Alexandria, Egypt**.

I’m especially interested in what happens when a model gets *part* of a task right. A search engine can find five Python answers and still miss the one line of code you need.

## 🔎 Featured work

### [StackLens AI ↗](https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant) &nbsp; · &nbsp; Search and evaluation

A developer asks how to merge two tables **without losing customers who have no orders**. Matching the word `merge` is easy. Finding an answer that explains a **left join** is the harder part.

My team and I compared **eight search methods on 200 questions**. The expanded index found a shared tag in the top five for **185 of 200** queries. Hybrid search ranked the first match highest on average (**0.822 MRR**). Those scores measure topic overlap. Checking whether an answer solves the problem still takes human review.

[Explore the rankings](https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant#evaluation) · [Read the hybrid search code](https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant/blob/main/hybrid.py) · [Inspect the test results](https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant/blob/main/results/test.csv)

### [MedTwin AI ↗](https://github.com/youssef-ali-elfar/YA-DOK) &nbsp; · &nbsp; Clinical simulation

A practice environment for medical students to interview virtual patients. I work on the Python and FastAPI backend, including how a simulated patient responds to questions and how a session stays tied to one case version.

### [Multi-Agent Research System ↗](https://github.com/youssef-ali-elfar/Multi-Agent-Research-System) &nbsp; · &nbsp; LangChain

A research workflow that gathers information, drafts a report and evaluates the draft. To see how the pieces fit together, start with the smaller examples below.

| From one tool to a research workflow | What to look for |
| --- | --- |
| **01** &nbsp; [Calculator Router](https://github.com/youssef-ali-elfar/AI-Tools-Agent) | How a model turns “multiply five by five, add twenty, then divide by five” into ordered function calls. |
| **02** &nbsp; [Agentic AI Assistant](https://github.com/youssef-ali-elfar/Single-AI-Agent-System-using-LangChain) | How one agent chooses between web search and weather tools and streams results to a CLI or Streamlit. |
| **03** &nbsp; [Research agents](https://github.com/youssef-ali-elfar/Multi-Agent-Research-System) | How separate agents divide research, writing and review. |

## 🧪 What I’m learning

I’m working through **LangChain v1** with two questions in mind.

- **Structured output** — How can a Pydantic schema catch an invalid value before it reaches another tool?
- **Middleware** — Where should an agent check a request, retry a failed call or ask for human review?

Next, I’m exploring **LangGraph** for stateful workflows, **MCP** for tool integration and **RAG evaluation** for checking whether retrieved sources support an answer.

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

## 🛠️ Skills and tools

| Area | Tools and techniques |
| --- | --- |
| Python and data | `Python` `SQL` `NumPy` `pandas` `Jupyter` |
| Machine learning | `scikit-learn` `SVM` `Logistic Regression` `Multi-label classification` |
| NLP and search | `NLTK` `Gensim` `TF-IDF` `Word2Vec` `BM25` `SQLite FTS5` `Reranking` |
| Deep learning | `PyTorch` `TensorFlow` `OpenCV` `CNNs` `BiLSTM` `Attention` `Transformers` |
| LLM applications | `LangChain` `Tool calling` `OpenRouter` `OpenAI API` `Gemini` `Ollama` |
| Apps and testing | `FastAPI` `Flask` `Streamlit` `Gradio` `Pydantic` `pytest` |
| Infrastructure | `PostgreSQL` `MySQL` `Docker` `Linux` `Git` `GitHub` `n8n` |

<details>
<summary><strong>📚 More projects and study notebooks</strong></summary>

- [Hugging Face Tasks](https://github.com/youssef-ali-elfar/huggingface-tasks-portfolio) — Run pretrained models on text, images and audio, then try the Gradio demos.
- [NLP Fundamentals](https://github.com/youssef-ali-elfar/NLP-Fundamentals) — Follow a sentence from tokenization to vector representation and cosine similarity.
- [Face Mask Detection](https://github.com/youssef-ali-elfar/Face-Mask-Detection) — Train a CNN to classify faces with and without masks.
- **Brain Tumor Detection** — An MRI classification experiment using wavelet features and an SVM.
- **AI Football Dashboard** — An n8n workflow that turns match data into scheduled Telegram updates using Gemini and HTML rendering.
- **Resume Classification** — A text classification pipeline using TF-IDF and logistic regression.

</details>

---

<p align="center">
  Working on search quality or agent evaluation? <a href="mailto:elfaryoussef915@gmail.com"><strong>Tell me about a test case that surprised you.</strong></a>
</p>
<p align="center">
  <a href="https://github.com/youssef-ali-elfar?tab=repositories&amp;sort=updated">Recently updated repositories</a> &nbsp; · &nbsp; <a href="https://github.com/youssef-ali-elfar?tab=stars">Stars</a> &nbsp; · &nbsp; <a href="https://github.com/youssef-ali-elfar?tab=followers">Followers</a>
</p>

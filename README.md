<p align="center">
  <a href="https://youssef-elfar-ai.verbalcoyote32.chatgpt.site"><img src="./assets/alexandria.svg" width="100%" alt="Youssef El Far · AI and Data Science Engineer · Alexandria, Egypt"></a>
</p>

<p align="center">
  <strong><a href="https://youssef-elfar-ai.verbalcoyote32.chatgpt.site">Portfolio ↗</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/youssef-elfar/">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:elfaryoussef915@gmail.com">Email</a> &nbsp; · &nbsp; <a href="https://bsky.app/profile/youssef38.bsky.social">Bluesky</a> &nbsp; · &nbsp; <a href="https://github.com/youssef-ali-elfar?tab=repositories">Repositories</a></strong>
</p>

I’m **Youssef**, a Computer Science and Artificial Intelligence student at **Pharos University in Alexandria**. I build search tools and AI agents. Lately I’ve been working on a question that comes up when I code with agents.

**The tests passed, but the agent edited another file. Which test should I run first?**

<a href="https://youssef-ali-elfar.github.io/suitedrift/#demo"><img src="./assets/suitedrift-handoff.svg" width="100%" alt="SuiteDrift example. Changing the price from 10 to 12 makes the previous result stale. Try test_price.py first."></a>

I built **[SuiteDrift](https://github.com/youssef-ali-elfar/suitedrift)** to compare the files in a Git worktree with the last passing run. It follows imports to suggest tests for Python, JavaScript and TypeScript. I’m also experimenting with [detecting coverage drift](https://github.com/youssef-ali-elfar/suitedrift/pull/41) when a Python test still passes but stops reaching a line it used to execute.

<p align="center">
  <strong><a href="https://youssef-ali-elfar.github.io/suitedrift/#demo">Try the browser demo →</a> &nbsp; · &nbsp; <a href="https://marketplace.visualstudio.com/items?itemName=youssef-ali-elfar.suitedrift">Install for VS Code</a> &nbsp; · &nbsp; <a href="https://github.com/youssef-ali-elfar/suitedrift/blob/main/CONTRIBUTORS.md">Meet the contributors</a></strong>
</p>

## Search and simulation

<p align="center">
  <a href="https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant"><img width="49%" src="./assets/stacklens.svg" alt="StackLens AI · Stack Overflow search"></a>
  <a href="https://github.com/youssef-ali-elfar/YA-DOK"><img width="49%" src="./assets/medtwin.svg" alt="MedTwin AI · Clinical simulation"></a>
</p>

**[StackLens AI](https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant)** · I worked on tag prediction, retrieval and the web app. Our team compared **8 search methods on 200 questions**. The expanded index found a tag match in the top five for **185 of 200** questions. Hybrid search had the highest mean reciprocal rank (**0.822**). We measured tag overlap, so a hit can still be an incorrect answer.

[Explore the benchmark](https://youssef-elfar-ai.verbalcoyote32.chatgpt.site/#demo) · [Read the evaluation](https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant#evaluation)

<details>
<summary>See how StackLens extracts API names from code</summary>

![Three examples of API term extraction from Python, Java and JavaScript](./assets/api-demo.svg)

These are outputs from [requirements() in smart_rerank.py](https://github.com/youssef-ali-elfar/-StackLens-AI-Stack-Overflow-Tag-Answer-Assistant/blob/main/smart_rerank.py). The function recognizes identifiers but can also pick up a file extension like `csv`. This is one reason to evaluate the ranked answers separately.

</details>

**[MedTwin AI](https://github.com/youssef-ali-elfar/YA-DOK)** · I work on the Python and FastAPI backend for a virtual patient simulator. Each practice session stays tied to one case version, so an instructor’s edits don’t change a student’s case mid-interview.

| More projects | What to explore |
| --- | --- |
| [Research agents](https://github.com/youssef-ali-elfar/Multi-Agent-Research-System) | Divide research, drafting and review among LangChain agents. |
| [Agentic assistant](https://github.com/youssef-ali-elfar/Single-AI-Agent-System-using-LangChain) | Stream web search and weather results in a CLI or Streamlit. |
| [Calculator router](https://github.com/youssef-ali-elfar/AI-Tools-Agent) | Turn a natural language calculation into ordered tool calls. |
| [Face mask detection](https://github.com/youssef-ali-elfar/Face-Mask-Detection) | Train a CNN to distinguish faces with and without masks. |

## What I’m learning

I’m exploring LangGraph and structured outputs with Pydantic. I’m especially interested in how an agent should handle an invalid tool request and when to ask a person for review.

**My toolkit** &nbsp; `Python` `SQL` `PyTorch` `scikit-learn` `LangChain` `FastAPI` `Docker`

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
<summary><strong>More projects and notebooks</strong></summary>

- [Hugging Face Tasks](https://github.com/youssef-ali-elfar/huggingface-tasks-portfolio) — Run pretrained models on text, images and audio, then try the Gradio demos.
- [NLP Fundamentals](https://github.com/youssef-ali-elfar/NLP-Fundamentals) — Follow a sentence from tokenization to vector representation and cosine similarity.

</details>

<details>
<summary><strong>Study plan · 13 stages</strong></summary>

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

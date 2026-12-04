<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,20&height=230&section=header&text=Disease%20Handbook%20RAG&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Ask%20your%20handbook.%20Get%20grounded%20answers%20with%20sources.&descSize=18&descAlignY=60&animation=fadeIn" alt="banner" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=620&lines=Semantic+search+over+medical+PDFs;Answers+grounded+in+your+document;Every+claim+comes+with+a+page+number" alt="typing" />
</a>

<br/>

![Python](https://img.shields.io/badge/Python-3.10+-1e1e2e?style=for-the-badge&logo=python&logoColor=89b4fa)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-1e1e2e?style=for-the-badge&logo=streamlit&logoColor=f38ba8)
![Qdrant](https://img.shields.io/badge/Qdrant-Vector_DB-1e1e2e?style=for-the-badge&logo=qdrant&logoColor=f38ba8)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Qwen2.5--7B-1e1e2e?style=for-the-badge&logo=huggingface&logoColor=f9e2af)
![LangChain](https://img.shields.io/badge/LangChain-RAG-1e1e2e?style=for-the-badge&logo=langchain&logoColor=a6e3a1)

<br/>

[**Live Demo**](#) &nbsp;·&nbsp; [**Screenshots**](#-gallery) &nbsp;·&nbsp; [**How it works**](#-how-it-works) &nbsp;·&nbsp; [**Roadmap**](#-roadmap)

</div>

<br/>

<!-- 📸 HERO IMAGE: replace the URL below with assets/demo.gif -->
<p align="center">
  <img src="https://placehold.co/900x480/1e1e2e/cba6f7?text=Add+your+demo+GIF+here&font=montserrat" alt="Demo" width="85%"/>
</p>

<br/>

## ✦ About

> Handbooks are long. LLMs make things up. This project fixes both.

Disease Handbook RAG splits a PDF into chunks, stores them as vectors in **Qdrant**, and for every question retrieves the most relevant passages. A language model then answers **only from those passages** and points to the source file and page.

If the answer isn't in the document, it says so instead of guessing.

<br/>

## ✦ Features

<table>
<tr>
<td width="50%" valign="top">

### 🔎 Semantic Search
Finds passages by meaning, not just matching keywords.

### 🎯 MMR Retrieval
Diverse, non-repetitive context instead of five near-duplicate chunks.

### 📚 Source Citations
Every answer lists the file name and page number.

### 🛡️ Grounded Answers
The model is instructed to use the retrieved context only.

</td>
<td width="50%" valign="top">

### 💬 Chat Memory
Remembers the last 6 messages for natural follow-ups.

### 🔁 Smart Retries
Exponential backoff with jitter for rate limits and server errors.

### ⚡ Cached Resources
Embedding model and DB connection load once per session.

### 🔐 Safe Secrets
Reads keys from environment variables or `st.secrets`.

</td>
</tr>
</table>

<br/>

## ✦ How It Works

```mermaid
%%{init: {'theme':'dark', 'themeVariables': {'primaryColor':'#313244','primaryTextColor':'#cdd6f4','primaryBorderColor':'#cba6f7','lineColor':'#89b4fa','secondaryColor':'#1e1e2e','tertiaryColor':'#181825'}}}%%
flowchart LR
    subgraph INDEX["① Indexing · run once"]
        A[📄 PDF] --> B[✂️ Chunk] --> C[🧮 MiniLM<br/>Embeddings]
    end
    C --> D[(🗄️ Qdrant<br/>my_rag)]

    subgraph QUERY["② Every question"]
        E[🙋 Question] --> F[🧮 Embed] --> G[🔍 MMR Search<br/>k=5 · fetch_k=20]
        G --> H[🧩 Context<br/>+ Citations]
        H --> I[🧠 Qwen2.5-7B]
        I --> J[✅ Answer<br/>+ Sources]
    end
    D --> G
```

<details>
<summary><b>📋 Step-by-step breakdown</b></summary>

<br/>

| Step | What happens |
|:---:|---|
| **1** | The PDF is loaded, split into chunks, embedded with MiniLM, and saved to the Qdrant collection `my_rag`. |
| **2** | The user's question is turned into a 384-dimension vector with the same model. |
| **3** | MMR fetches 20 candidates and keeps the 5 that are both relevant and different from each other. |
| **4** | Duplicates are removed, page numbers are added (PyMuPDF is zero-indexed, so +1), and context is capped at 12,000 characters. |
| **5** | System prompt + last 6 messages + question go to the LLM at `temperature = 0.2`. |
| **6** | The answer is shown with an expandable list of retrieved sources. |

</details>

<br/>

## ✦ Gallery

### 🖥️ App Interface

<p align="center">
  <img src="assets/home.png" alt="Home screen" width="90%"/>
  <br/><sub><b>Chat interface with system status, embedding model, and collection info in the sidebar</b></sub>
</p>

### 🔍 Retrieval Test

Testing the Qdrant retrieval layer on its own, before connecting the LLM.

<table>
<tr>
<td align="center" width="50%">
  <img src="assets/retrieval-test.png" alt="Retrieval test"/>
  <br/><sub><b>Top-k results with content, source file, and page number</b></sub>
</td>
<td align="center" width="50%">
  <img src="assets/retrieval-test-cropped.png" alt="Retrieval test close-up"/>
  <br/><sub><b>Close-up of the query and result format</b></sub>
</td>
</tr>
</table>

### 💬 Answers

<!-- 📸 Replace these two placeholders once you capture a full answer -->
<table>
<tr>
<td align="center" width="50%">
  <img src="https://placehold.co/600x360/1e1e2e/a6e3a1?text=Question+%26+Answer&font=montserrat" alt="Q&A"/>
  <br/><sub><b>Question and answer with sources</b></sub>
</td>
<td align="center" width="50%">
  <img src="https://placehold.co/600x360/1e1e2e/f38ba8?text=Not+Found+Reply&font=montserrat" alt="Not found"/>
  <br/><sub><b>Out-of-scope question handled honestly</b></sub>
</td>
</tr>
</table>

<br/>

## ✦ Tech Stack

| Layer | Tool | Why |
|:---|:---|:---|
| 🖥️ **Frontend** | Streamlit | Fast chat UI in pure Python |
| 🧮 **Embeddings** | `all-MiniLM-L6-v2` | Small, fast on CPU, 384-dim, normalized |
| 🗄️ **Vector DB** | Qdrant Cloud | Managed, fast, free tier |
| 🧠 **LLM** | `Qwen2.5-7B-Instruct` | Strong open model via Hugging Face Inference |
| 🔗 **Orchestration** | LangChain | `langchain-huggingface`, `langchain-qdrant` |
| 📄 **PDF loading** | PyMuPDF | Reliable text and page metadata |
| 🔐 **Config** | `python-dotenv`, `st.secrets` | Works locally and on Streamlit Cloud |

<br/>

## ✦ Getting Started

### Prerequisites

- Python **3.10+**
- A [Hugging Face token](https://huggingface.co/settings/tokens)
- A [Qdrant Cloud](https://cloud.qdrant.io/) URL and API key

### Installation

```bash
# 1 · Clone
git clone https://github.com/<your-username>/disease-handbook-rag.git
cd disease-handbook-rag

# 2 · Virtual environment
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

# 3 · Dependencies
pip install -r requirements.txt
```

### Configure

Create a `.env` file in the project root:

```env
HF_TOKEN=your_huggingface_token
QDRANT_URL=https://your-cluster-url.qdrant.io
QDRANT_API_KEY=your_qdrant_api_key
```

<details>
<summary><b>☁️ Deploying on Streamlit Cloud?</b></summary>

<br/>

Add the same keys under **App settings → Secrets**:

```toml
HF_TOKEN = "your_huggingface_token"
QDRANT_URL = "https://your-cluster-url.qdrant.io"
QDRANT_API_KEY = "your_qdrant_api_key"
```

</details>

### Run

```bash
# Index the PDF once
python index_pdf.py

# Start the app
streamlit run app.py
```

Then open **http://localhost:8501**

> [!NOTE]
> The app stops with a clear error if the `my_rag` collection doesn't exist, so run the indexing script first.

<br/>

## ✦ Tunable Settings

| Setting | Default | What it does |
|:---|:---:|:---|
| `k` | `5` | Chunks sent to the LLM |
| `fetch_k` | `20` | Candidates MMR chooses from |
| `lambda_mult` | `0.7` | `1.0` = pure relevance · `0.0` = pure diversity |
| `temperature` | `0.2` | Lower = more factual and consistent |
| `max_tokens` | `1200` | Maximum answer length |
| `MAX_RETRIES` | `5` | Retries on transient API errors |
| Context cap | `12,000` chars | Keeps token usage under control |

<br/>

## ✦ Try Asking

```text
❯ What are the common symptoms of dengue?
❯ How is tuberculosis transmitted?
❯ What preventive measures are listed for malaria?
❯ Compare the symptoms of typhoid and cholera.
```

<!-- 📸 OPTIONAL: add a short usage GIF here -->

<br/>

## ✦ Design Decisions

<details>
<summary><b>Why RAG instead of fine-tuning?</b></summary>
<br/>
Documents can be swapped without retraining, answers can cite their source, and hallucination is easier to control.
</details>

<details>
<summary><b>Why MMR instead of plain top-k?</b></summary>
<br/>
Plain similarity search often returns several near-identical chunks. MMR spreads the context across different parts of the document.
</details>

<details>
<summary><b>Why normalized MiniLM embeddings?</b></summary>
<br/>
They are small and fast on CPU, and normalization makes cosine similarity and dot product equivalent.
</details>

<details>
<summary><b>Why retries with jitter?</b></summary>
<br/>
Hosted APIs return 429 and 5xx errors under load. Exponential backoff with random jitter stops many clients from retrying at the same instant.
</details>

<details>
<summary><b>Why a low temperature?</b></summary>
<br/>
Factual question answering needs consistency, not creativity.
</details>

<br/>

## ✦ Roadmap

```text
 NOW ───────────────▶ NEXT ───────────────▶ LATER
 quality              experience             scale
```

### 🎯 Retrieval Quality
- [ ] Hybrid search (BM25 + vectors) for exact drug and disease names
- [ ] Cross-encoder reranker after retrieval
- [ ] Relevance threshold so weak matches become "not found"
- [ ] Query rewriting for follow-up questions
- [ ] Try BGE, E5, or a biomedical embedding model
- [ ] Heading-aware and table-aware chunking

### 🧠 Generation
- [ ] Streaming responses
- [ ] Show only the sources the answer actually used
- [ ] Second-pass answer verification against the context
- [ ] Model selector in the UI
- [ ] Prompt-injection defence for retrieved text

### 📊 Evaluation
- [ ] Test set of questions with expected answers
- [ ] Retrieval metrics: hit rate, recall@k, MRR
- [ ] Answer metrics: faithfulness and relevance (e.g. RAGAS)
- [ ] Log failed queries to find weak spots

### ✨ User Experience
- [ ] Upload your own PDF from the UI
- [ ] Multiple documents with a filter
- [ ] Click a citation to preview the original page
- [ ] 👍 / 👎 feedback on answers
- [ ] Export chat as PDF or Markdown
- [ ] Multilingual support (Hindi, Bengali)

### 🏗️ Engineering
- [ ] Docker setup
- [ ] FastAPI backend separated from the UI
- [ ] Caching for frequent questions
- [ ] Unit tests for context building and retry logic
- [ ] GitHub Actions CI/CD
- [ ] Tracing with LangSmith or Langfuse

<!-- 📸 OPTIONAL: add a roadmap or architecture-v2 mockup here -->
<p align="center">
  <img src="https://placehold.co/800x260/1e1e2e/94e2d5?text=Future+Architecture+Mockup+%28optional%29&font=montserrat" alt="Roadmap" width="70%"/>
</p>

<br/>

## ✦ Disclaimer

> [!WARNING]
> This project is for **educational purposes only**. It is not a medical device and must not be used for diagnosis or treatment decisions. Always consult a qualified healthcare professional.

<br/>

## ✦ Author

<div align="center">

**Priyanshu**

[![GitHub](https://img.shields.io/badge/GitHub-your--username-1e1e2e?style=for-the-badge&logo=github&logoColor=cdd6f4)](https://github.com/your-username)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-your--profile-1e1e2e?style=for-the-badge&logo=linkedin&logoColor=89b4fa)](https://linkedin.com/in/your-profile)

<sub>If this project helped you, a ⭐ would mean a lot.</sub>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,20&height=120&section=footer" alt="footer" width="100%"/>

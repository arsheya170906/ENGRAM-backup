# Cognitive Memory Controller

**A persistent, graph-based AI memory system enabling long-term coherent conversations.**

![ENGRAM architecture showing the chat pipeline, three memory tiers, and background memory maintenance](docs/engram-architecture.png)

---

## 1. Running the Demo

### Quick Demo (No Models Required)

Try Engram instantly with no downloads needed:

```bash
python -m src.demo_offline
```

This runs a **pre-recorded simulation** of the Engram pipeline. It demonstrates how the system classifies, stores, retrieves, and responds using real outputs captured from a live session.

### Full Demo (Requires Models)

To run the **real pipeline** with live LLM inference:

```bash
# 1. Download models (see Model Setup section for links)
# 2. Configure paths in .env
# 3. Run:
python -m src.demo_script
```

**Both demos showcase:**
1. **Fact Extraction:** Storing "I work as a Quantum Physicist."
2. **Noise Filtering:** Discarding "The weather is nice today."
3. **Relational Memory:** Linking entities ("John is my boss").
4. **Contextual Recall:** Answering "Who am I?" using stored memory.

---

## 2. Core Components

The platform consists of five distinct components working in unison:

### **1. Cognitive Pipeline (`src/pipeline.py`)**
The central nervous system orchestrating every interaction. It manages the data flow between the user, the memory systems, and the LLMs. It ensures operations occur in the strict order of Analysis > Retrieval > Generation > Storage.

### **2. Memory Analyzer (`src/memory_analyzer.py`)**
**Model:** Dolphin 3.0 Llama 3.1 8B (SLM)
The "Gatekeeper of Storage."
* **Architecture Choice:** We use a larger and more capable 8B model for analysis rather than for chat. A knowledge graph is only as good as its underlying data. We leverage the 8B model's reasoning to perfectly extract entities and classify intent.
* **Noise Filtration:** It aggressively filters out roughly 60% of chit-chat before it can reach storage.

### **3. Retrieval Gatekeeper (`src/retrieval_gatekeeper.py`)**
The "Librarian" that decides *if* and *what* to retrieve.
* **Intent Detection:** Determines if the user is asking a question or just stating a fact.
* **Budgeting:** Allocates a specific token budget (e.g., 500 tokens) for context.
* **Quality Control:** Enforces a **0.7 Similarity Threshold**. If the best cache hit falls below 70% relevance, it automatically triggers a deep Graph Search.

### **4. Graph Engine (`src/graph_engine.py`)**
**Tech:** NetworkX + NumPy Vector Index
The "Long-Term Memory." It features a **Hybrid In-Memory Storage** architecture with JSON persistence:
* **NetworkX Graph:** Stores the entire knowledge graph structure in memory for lightning-fast traversal.
* **Vector Index:** A high-performance dictionary of 1024-dimensional NumPy arrays dedicated to semantic search.
* **BM25 Index:** Uses `rank_bm25` for keyword-based lexical search.
* **Persistence:** Automatically saves the graph state to `data/memory_graph.json` upon any changes.

### **5. Local LLM (`src/llm_client.py`)**
**Model:** Llama 3.2 3B Instruct
The "Voice."
* **Optimization:** We utilize a lightweight **3B model** for final response generation. Because the Graph and the Analyzer handle the heavy lifting of retrieval and reasoning, the chat model can remain small and fast.
* **Context-Aware:** It formats a natural answer based entirely on the rich context provided by the pipeline.

---

## 3. Key Differentiators

### 1. Biology-Inspired "Use-It-or-Lose-It" Decay
Most RAG systems are static data dumps, but ours is **alive**. We implemented a mathematical decay formula where memories fade over time unless reinforced. This naturally solves the "context clutter" problem by pruning irrelevant data while keeping core facts (like your name) permanently.

### 2. Hybrid "Tri-Brid" Retrieval
We bypass the limitations of standalone Vector Search (which fails at exact keywords) or Keyword Search (which fails at contextual meaning) by using **Three Layers**:
1. **Vector (NumPy):** For semantic meaning ("fast car" to "Ferrari").
2. **Lexical (BM25):** For exact IDs and names ("Project X-1").
3. **Graph Walk (NetworkX):** For 2nd-order connections (user > knows > John > who is > Boss).

### 3. Structure-Aware Local Intelligence
* **100% Privacy:** Runs entirely on `llama.cpp` (Llama 3.2) with no Cloud or OpenAI dependencies.
* **SLM Gatekeeper:** A dedicated 1B model acts as a preliminary filter to keep the graph pristine.

### 4. Self-Healing Knowledge Graph
A **Reflection Loop** runs silently in the background to:
* Detect duplicates via Vector Similarity greater than 0.95.
* Merge conflicting facts automatically.
* Auto-Correct confidence scores based directly on user feedback.

---

## 4. System Management

### Memory Lifecycle
1. **Ingestion:** User speaks > SLM Analyzes > Extraction Object created.
2. **Storage:** Extraction > Embedding Service (mxbai-large) > NetworkX Node & Vector Index.
3. **Maintenance:** Background tasks monitor overall memory health.
4. **Death:** Decay Manager removes memories that fade below a Confidence score of 0.1.

### Context Management
* **Tier 0 (Pinned):** Always-on memories (User name, core rules) stored in `pinned_memory.json` with O(1) access.
* **Tier 1 (Cache):** RAM-based LRU cache holding the last 50 to 100 active memories.
* **Tier 2 (Graph):** The full NetworkX graph containing thousands of nodes, safely persisted to disk.

### Session Persistence
Conversations are meticulously logged to `logs/conversation_<timestamp>.txt` with rich debug metadata (Intent, Budget, Decisions) kept hidden from the UI but fully available for audits.

---

## 5. Results Summary

| Metric | Value |
| --- | --- |
| **Total Turns** | 1100 |
| **Final Accuracy after 1100 turns** | **84.62%** |

---

## 6. Model Setup

Download the following models and place them in the `data/models/` directory:

### 1. Classifier: Dolphin 3.0 Llama 3.1 8B (Q4_K_S)
* **File:** `Dolphin3.0-Llama3.1-8B-Q4_K_S.gguf`
* **Source:** [dphn/Dolphin3.0-Llama3.1-8B-GGUF](https://huggingface.co/dphn/Dolphin3.0-Llama3.1-8B-GGUF)
* **Download:** [Direct Link](https://huggingface.co/dphn/Dolphin3.0-Llama3.1-8B-GGUF/blob/main/Dolphin3.0-Llama3.1-8B-Q4_K_S.gguf)
* **Role:** Memory Analyzer and Gatekeeper that classifies inputs into 6 distinct memory categories.

### 2. Chat LLM: Llama 3.2 3B Instruct (Q6_K_L)
* **File:** `Llama-3.2-3B-Instruct-uncensored-Q6_K_L.gguf`
* **Source:** [bartowski/Llama-3.2-3B-Instruct-uncensored-GGUF](https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-uncensored-GGUF)
* **Download:** [Direct Link](https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-uncensored-GGUF/blob/main/Llama-3.2-3B-Instruct-uncensored-Q6_K_L.gguf)
* **Role:** Generates natural language responses using the retrieved context.

### 3. Embedding Model: mxbai-embed-large-v1
* **Source:** [mixedbread-ai/mxbai-embed-large-v1](https://huggingface.co/mixedbread-ai/mxbai-embed-large-v1)
* **Download:** [HuggingFace Page](https://huggingface.co/mixedbread-ai/mxbai-embed-large-v1)
* **Role:** Creates vector embeddings for semantic search within the knowledge graph.

### Directory Structure:
```
data/
└── models/
    ├── Dolphin3.0-Llama3.1-8B-Q4_K_S.gguf
    ├── Llama-3.2-3B-Instruct-uncensored-Q6_K_L.gguf
    └── mxbai-embed-large-v1_fp32.gguf
```

> **Note:** Update the model paths in your `.env` file after downloading.

# **DOF-RAG**

**Scalable Retrieval-Augmented Generation (RAG) System for the Official Gazette of the Federation (Mexico).**

⚠️ **Notice:** This project is a complete re-engineering focused on stability, scalability, and modern data practices, inspired by the original work at [CodeandoGuadalajara/dof-rag](https://github.com/CodeandoGuadalajara/dof-rag).

## **🎯 Objective**

To build a robust, production-ready legal search engine that enables natural language querying, precise citation, and semantic navigation of the *Diario Oficial de la Federación* (DOF).

Unlike traditional chat-with-pdf tools, **DOF-RAG** is architected to handle the specific complexities of Mexican legal documents, including hierarchy detection, historical document processing (OCR/Text), and precise temporal validity.

## **🏗 System Architecture**

The project is designed with a **"Local-First, Cloud-Ready"** approach. It decouples the ingestion logic from the storage layer, allowing for seamless transitions between development and production environments.

### **Data Pipeline**

1. **Ingestion:** Robust ETL pipeline converting historical documents (Word/PDF) to clean Markdown using Pandoc and Polars.  
2. **Hybrid Storage Strategy:**  
   * **Development (Local):** DuckDB (High-performance OLAP). Zero-setup, single-file database for rapid iteration.  
   * **Production (Server):** PostgreSQL \+ pgvector. Handles massive concurrency and vector scaling.

### **Embeddings & Retrieval**

* **Text Processing:** Advanced chunking strategies respectful of legal article boundaries.  
* **Embeddings:** Modular support for SOTA models (e.g., Voyage AI for cloud, Qwen for local CPU inference).  
* **Experiments:** Ongoing research into **Visual Tokens** (ColPali/Qwen-VL) vs. Text Embeddings for complex table parsing.

## **📂 Project Structure**

dof-rag/  
├── config/              \# Configuration files (YAML/JSON)  
├── data/  
│   ├── raw/             \# Raw downloaded documents (.doc, .docx, .pdf)  
│   ├── processed/       \# Normalized Markdown documents  
│   └── local\_db/        \# Local DuckDB persistence file  
├── notebooks/           \# Jupyter notebooks for experiments (Visual Tokens vs Text)  
├── src/  
│   ├── database/        \# Database abstraction layer (SQLModel, AsyncPG)  
│   ├── ingestion/       \# ETL pipelines (Pandoc wrapper, downloaders)  
│   ├── retrieval/       \# Vector search and RAG logic  
│   └── utils/           \# Shared utilities (logging, text helpers)  
├── tests/               \# Unit and integration tests  
├── .python-version      \# Pinned Python version (3.13)  
├── pyproject.toml       \# Dependency management via uv  
└── uv.lock              \# Lockfile for reproducible builds

## **🛠 Tech Stack**

We utilize a modern, high-performance stack optimized for data throughput and stability.

* **Runtime:** **Python 3.13** (Stable).  
  * *Rationale:* We explicitly pin version 3.13 to ensure native compatibility with **PyTorch** and **DuckDB** pre-compiled wheels, avoiding the instability of bleeding-edge versions like 3.14.  
* **Package Manager:** **uv** (Fast Rust-based installer).  
* **Data Processing:** **Polars**, DuckDB, PyArrow.  
  * *Rationale:* We chose **Polars** over Pandas for its multi-threaded query engine and lazy evaluation, which significantly speeds up the ETL process for massive legal text corpora.  
* **AI/ML:** PyTorch, SentenceTransformers, Accelerate.  
* **Backend & DB:** SQLModel, AsyncPG, SQLAlchemy, pgvector.

## **🚀 Getting Started**

We use **uv** for blazing fast dependency management and environment isolation.

### **Prerequisites**

1. **Install uv:**  
   curl \-LsSf \[https://astral.sh/uv/install.sh\](https://astral.sh/uv/install.sh) | sh

2. **Install Pandoc** (Required for document conversion):  
   * **Ubuntu/Debian:** sudo apt-get install pandoc  
   * **MacOS:** brew install pandoc

### **Installation**

1. **Clone the repository:**  
   git clone \[https://github.com/Ricardo1232/dof-rag.git\](https://github.com/Ricardo1232/dof-rag.git)  
   cd dof-rag

2. **Sync Environment:**  
   uv will automatically create the virtual environment and install dependencies defined in pyproject.toml.  
   uv sync

3. **Activate Environment:**  
   source .venv/bin/activate  
   \# On Windows: .venv\\Scripts\\activate
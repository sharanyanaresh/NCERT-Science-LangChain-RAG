# NCERT Science LangChain RAG

An end-to-end Retrieval-Augmented Generation (RAG) project built using LangChain, Chroma Vector Database, HuggingFace Embeddings, and Groq LLM.

This system reads the NCERT Class 9 Science textbook PDF and answers natural language questions using grounded textbook context.

---

# Project Objective

Build an AI assistant that can answer textbook questions accurately by retrieving relevant textbook content before generating answers.

Instead of relying only on LLM memory, this project uses retrieval + generation.

---

# Tech Stack

- Python
- LangChain
- Chroma Vector Database
- HuggingFace Embeddings
- Groq API
- Llama 3.1 8B Instant
- PyPDF
- Jupyter Notebook

---

# Workflow

PDF Textbook
→ Load Pages  
→ Chunk Text  
→ Convert Chunks to Embeddings  
→ Store in Chroma Vector DB  
→ Retrieve Relevant Chunks  
→ Send Context to Groq LLM  
→ Generate Final Answer

---

# Folder Structure

```text
NCERT-Science-LangChain-RAG/
│── data/
│   └── ncert_science_class9.pdf
│── notebooks/
│   └── langchain_rag.ipynb
│── outputs/
│   └── chroma_db/
│── requirements.txt
│── README.md

Core Components
1. PDF Loading

Used PyPDFLoader to convert textbook PDF into LangChain documents.

2. Chunking

Used RecursiveCharacterTextSplitter

chunk_size = 800
chunk_overlap = 150

Helps preserve context while retrieving.

3. Embeddings

Used:

sentence-transformers/all-MiniLM-L6-v2

Why?

Fast
Lightweight
Strong semantic similarity performance
Ideal for RAG systems
4. Vector Database

Used Chroma

Why?

Free
Local storage
Fast similarity search
LangChain integration
5. LLM

Used Groq API with:

llama-3.1-8b-instant

Why?

Very fast inference
Good quality answers
Cost efficient
Example Questions
What is Newton's second law?
What is photosynthesis?
What is DNA?
What is force?
How do plants make food?
How To Run
1. Clone Repo
git clone https://github.com/sharanyanaresh/NCERT-Science-LangChain-RAG.git
cd NCERT-Science-LangChain-RAG
2. Install Dependencies
pip install -r requirements.txt
3. Add Groq Key

Inside notebook:

import os
os.environ["GROQ_API_KEY"] = "your_key_here"
4. Run Notebook

Open:

notebooks/langchain_rag.ipynb

Run cells in order.

Why This Project Matters

This project demonstrates:

Retrieval-Augmented Generation
Semantic Search
Vector Databases
Embeddings
LangChain Pipelines
LLM Integration
Real-world AI system design

Author

Sharanya Naresh


---

# PART 3 — requirements.txt

```txt
langchain==0.2.16
langchain-community==0.2.16
langchain-core==0.2.38
langchain-text-splitters==0.2.4
langchain-groq
chromadb
sentence-transformers
pypdf
jupyter
ipykernel
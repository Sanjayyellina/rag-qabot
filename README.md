# rag-qabot
# 📚 Quest Analytics — RAG QA Bot

This project implements a **Retrieval-Augmented Generation (RAG) Question-Answering Bot** that allows users to upload a research paper (PDF) and ask questions in natural language. The bot retrieves relevant document segments and generates accurate, contextual answers using **LangChain**, **IBM Watsonx LLMs**, **ChromaDB**, and **Gradio**.

It was built as part of the *Generative AI Applications with RAG and LangChain* course, but has been extended and documented here as a portfolio-quality project.

---

## ✨ Highlights
- **End-to-End RAG Pipeline**: From document ingestion to LLM-powered answers.
- **Multi-step workflow**:
  - Load & parse PDF documents (`PyPDFLoader`)
  - Split into manageable chunks (`RecursiveCharacterTextSplitter`)
  - Generate embeddings with **Watsonx Embeddings**
  - Store vectors in **ChromaDB**
  - Retrieve relevant segments with similarity search
  - Answer queries with **IBM Watsonx LLMs** (Granite/Mistral models)
- **Interactive UI** with **Gradio** for easy use.  
- Modular design: each step (loader, splitter, embedding, retriever, QA chain) is cleanly separated for reuse.  

---

## 🧩 Architecture

flowchart TD
    A[Upload PDF] --> B[PyPDFLoader]
    B --> C[Text Splitter]
    C --> D[Watsonx Embeddings]
    D --> E[ChromaDB Vector Store]
    E --> F[Retriever]
    F --> G[Watsonx LLM via LangChain]
    G --> H[Answer Displayed in Gradio UI]
🚀 Getting Started
1. Clone the repo
git clone https://github.com/Sanjayyellina/rag-qabot.git
cd rag-qabot
2. Create and activate a virtual environment
python3 -m venv my_env
source my_env/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Set environment variables
export IBM_CLOUD_API_KEY="<your_api_key>"
export WATSONX_PROJECT_ID="skills-network"   # or your own project id
export WATSONX_URL="https://us-south.ml.cloud.ibm.com"
▶️ Run the Application
python3 qabot.py
Local URL: http://127.0.0.1:7860
For a public link, set share=True in qabot.py:
rag_application.launch(server_name="0.0.0.0", server_port=7860, share=True)
📷 Demo
Upload a PDF & Ask Questions
Below are sample screenshots from the running app:

<img width="1340" height="698" alt="QA_bot" src="https://github.com/user-attachments/assets/04dd5af7-5a4f-4f71-9017-f8f56a4b2f5c" />

<img width="1340" height="698" alt="QA_bot" src="https://github.com/user-attachments/assets/994a575b-18f6-47ee-9784-5a32817d914d" />




## Tech Stack
LangChain: Orchestrates loaders, embeddings, retrievers, and LLMs
IBM Watsonx.ai: Provides LLMs (Granite, Mistral) and embeddings
ChromaDB: Vector store for efficient similarity search
Gradio: Lightweight web UI for interaction
PyPDF: PDF parsing and text extraction
🌟 Why this project is impressive
Demonstrates practical LLM application beyond simple chatbots
Showcases retrieval-augmented generation (RAG), a critical skill for AI/ML engineers today
Integrates multiple modern tools (LangChain, IBM Watsonx, ChromaDB, Gradio)
Portfolio-ready: shows employers your ability to design, code, and deploy an end-to-end AI solution
---
##  Author
Abhinav Sanja (sanjayyellina)
Graduate Student · Business Analytics / Computer Science · Gen AI & Cybersecurity Enthusiast
---

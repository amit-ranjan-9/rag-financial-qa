Financial Document Q&A with RAG

A question-answering system for Apple and Tesla's annual reports using retrieval-augmented generation.

What This Does

This project answers questions about Apple's 2024 10-K filing and Tesla's 2023 10-K filing. It retrieves relevant information from these documents and generates accurate answers with source citations.

Try It Out

Open in Colab: https://colab.research.google.com/drive/1ZBKaSOuIRsJuEwcn498riqe_b53fN1zC?usp=sharing

Just click the link above and run all cells. You'll need a free Groq API key (get one at https://console.groq.com).

How It Works

The system loads and chunks the PDF documents, creates embeddings for semantic search, finds relevant sections for each question, and uses an LLM to generate answers with citations.

Files

RAG_Financial_QA.ipynb - Main notebook with complete code
answers.json - Results from 13 test questions
design_report.md - Technical decisions explained
requirements.txt - Python dependencies

Tech Stack

PyPDF for document processing
Sentence Transformers for embeddings
FAISS for vector search
Llama 3.1 via Groq API

Running Locally

Install dependencies:
pip install -r requirements.txt

Then open the notebook and run the cells in order.

Results

The system correctly handles 10 answerable questions and properly identifies 3 questions that cannot be answered from the documents. Check answers.json for full results.

Notes

Some questions like stock price forecasts or current executive positions cannot be answered because that information isn't in historical SEC filings. The system correctly identifies these as unanswerable.
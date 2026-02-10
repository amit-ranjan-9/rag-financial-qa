Design Report

Overview

This document explains the key technical decisions made while building the RAG system for financial document question answering.

Chunking Strategy

Settings:
Chunk size: 800 characters
Overlap: 100 characters

Why these choices:

I chose 800 characters because it's long enough to capture complete thoughts and financial figures with their context, but short enough to stay focused on specific topics. Going larger often mixed unrelated information, while going smaller lost important context.

The 100-character overlap helps ensure we don't split important information at chunk boundaries. This is especially important for financial data where numbers need to stay connected to what they describe.

Embedding Model

Model: all-MiniLM-L6-v2

Why this model:

This model is lightweight and fast while still understanding financial language well. It produces 384-dimensional embeddings which is a good balance. Enough dimensions to capture meaning but not so many that it becomes slow or memory-intensive.

It's also freely available and works well in Colab's free tier, making the solution accessible to anyone.

LLM Selection

Model: Llama 3.1 8B Instruct via Groq
Temperature: 0.1

Why Llama 3.1:

Llama 3.1 follows instructions well and is good at staying factual. The 8B size is small enough to run fast on Groq's free API but large enough to understand financial documents and generate accurate answers.

I set the temperature to 0.1 because we want consistent, factual answers, not creative responses. Financial information needs to be accurate and deterministic.

Why Groq:

Groq provides free API access with very fast inference. This makes the notebook quick to run and keeps it accessible without requiring paid API keys.

Handling Out-of-Scope Questions

Strategy:

The system handles questions it can't answer through the prompt instructions. I explicitly tell the LLM to respond with "This question cannot be answered based on the provided documents" when the information isn't in the retrieved context.

Examples of out-of-scope questions:
- Future predictions like stock forecasts
- Current information beyond document dates like who is CFO in 2025
- Information not in financial filings like building colors

The system correctly identifies questions 11, 12, and 13 as unanswerable because this information simply isn't in 10-K documents.

Retrieval Approach

Method: Top-5 semantic search with FAISS

I retrieve the 5 most similar chunks for each question. This number works well because 5 chunks provide good coverage without overwhelming the LLM with too much text. Multiple chunks help when the answer needs information from different sections. It's enough to find the answer even if the top result isn't perfect.

I used FAISS with exact L2 distance search rather than approximate methods because accuracy matters more than speed for financial data, and the dataset is small enough that exact search is still fast.

Trade-offs

What I optimized for:
- Accuracy over speed
- Simplicity over complexity
- Accessibility using free tools and APIs

What I gave up:
- A larger LLM would be more capable but slower and require paid APIs
- Approximate vector search would be faster but less accurate
- Larger chunks would have more context but less precision

Known limitations:
- Only works for the two specific 10-K documents provided
- Cannot answer questions requiring calculations across multiple sections
- Depends on the quality of PDF text extraction

Source Citations

The system extracts page numbers and document names from chunk metadata and formats them as readable citations. I limit to the top 3 unique sources to keep citations focused and avoid redundancy.

Why This Approach Works

This design prioritizes getting correct answers from the documents while being honest about what it doesn't know. The combination of good chunking, semantic search, and a well-prompted LLM creates a system that's both accurate and reliable for financial document QA.
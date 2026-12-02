# Indian-Tax-RAG-Assistant-What is TAXITIQ?
TAXITIQ is a fully local Retrieval-Augmented Generation (RAG) system. Retrieval-Augmented Generation means the AI does not try to answer questions from its memory. Instead, it acts like an open-book student: it searches a database of legal documents, finds the correct laws, and uses them to write its answer.

The Simple Idea
The project began with a simple question: Can a fully local RAG system answer legal questions while showing exactly where its evidence came from?

Why This Project Exists
In high-stakes domains like tax law, AIs cannot be allowed to make mistakes ("hallucinate"). TAXITIQ was created to build a strictly grounded, fully local pipeline where every answer can be traced back to a specific legal provision, running entirely on consumer hardware without sending private data to cloud services.

The Research Question
As the project evolved, our central research question became: When retrieval, reranking, context, and prompts are kept identical, how much does the choice of local LLM change the final answer?

What Makes TAXITIQ Different?
Unlike standard AI systems, TAXITIQ separates searching from writing. It freezes the search components so that both evaluated models get the exact same text contexts and prompts, letting us isolate the generator model's answer behavior.

Key Concepts Explained for Beginners
Retrieval-Augmented Generation (RAG): An "open-book" system where the AI searches a custom database of files first, retrieves the relevant laws, and feeds them to the LLM to write the answer.
Why Hybrid Search (Vector + BM25) is used: Vector search finds general semantic concepts, while BM25 keyword search matches exact terms, codes, and numerical section numbers. Combining them ensures we do not miss exact legal citations.
What Reranker does: The reranker re-evaluates the search results and puts the most relevant chunks at the very top of the context window.
Percentage Points vs Percentages: A percentage point is the simple difference between two percentages (e.g., Qwen3's 71.67% success rate minus Qwen2.5's 43.33% success rate equals an absolute gain of 28.33 percentage points).
McNemar's Test: A statistical test used to verify if the performance gap between Qwen2.5 and Qwen3 is statistically significant or if it could have happened by random chance.
CORPUS_GROUNDED: This status means the evaluation benchmark only uses questions whose answers are fully grounded in the Income-tax Act 2025 corpus.
AUTO_GROUNDED: This status means the answers are scored using automatic, deterministic code rules rather than manual validation by human legal experts.
Pipeline Step-by-Step
Parsing: Layout text is read page-by-page from the PDF.
Chunking: The text is split into 4,123 small section chunks.
Ingestion: Chunks are embedded and stored in a persistent local vector database.
Hybrid Retrieval: Queries vector and keyword indices to fetch the top 30 candidate chunks.
Reranking: Uses a cross-encoder to sort the candidate chunks by relevance.
Context Builder: Combines the top 8 chunks to build the prompt context.
Generation: The local LLM writes the answer referencing the context.
Technology Stack
Languages: Python, PowerShell
Database: ChromaDB (local vector storage)
Deep Learning: PyTorch, Transformers, SentenceTransformers
Inference: Ollama (local model server)
Visualizations: Matplotlib

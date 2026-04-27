# RAG-Based Legal Chatbot

## Overview

This project is a simple implementation of a Retrieval-Augmented Generation (RAG) chatbot. The chatbot answers user queries based only on a given set of legal documents instead of relying on general knowledge.

The idea is to first retrieve the most relevant parts of the documents and then generate an answer using that context.

---

## Features

- Loads legal documents (PDF and TXT)
- Splits documents into smaller chunks
- Converts text into embeddings using Sentence Transformers
- Uses FAISS for similarity search
- Retrieves top relevant chunks for a query
- Generates answers using a language model
- Displays source text used for answering

---

## Tech Stack

- Python
- FAISS (for vector search)
- Sentence Transformers (for embeddings)
- HuggingFace Transformers (for text generation)
- PyPDF (for reading PDF files)

---

## Project Structure

```
Legal_Chat_Bot/
│── docs/
│   ├── policy.pdf
│   ├── rules.txt
│── main.py
│── README.md
```

---

## How It Works

1. Documents are loaded from the `docs` folder.
2. The text is split into smaller chunks.
3. Each chunk is converted into a vector embedding.
4. All embeddings are stored in a FAISS index.
5. When a user asks a question:
   - The query is converted into an embedding
   - Similar chunks are retrieved using FAISS
   - These chunks are passed to the language model

6. The model generates an answer based only on retrieved context.

---

## How to Run

### 1. Install dependencies

```
pip install sentence-transformers faiss-cpu transformers pypdf
```

### 2. Add documents

Place your files inside the `docs/` folder.

### 3. Run the chatbot

```
python main.py
```

---

## Example

**Question:** What is a contract?
**Answer:** A contract is a legally binding agreement between two or more parties.

---

## Limitations

- Uses a basic language model, so responses may not always be perfectly structured
- Works best with small datasets
- No persistent storage for embeddings (recomputed every run)

---

## Future Improvements

- Use a better LLM for more accurate answers
- Add support for more file formats
- Improve retrieval with reranking
- Build a simple UI (Streamlit)

---

## Notes

Initially tried using LangChain, but faced dependency issues in the environment, so implemented the RAG pipeline manually using FAISS and Sentence Transformers.

---

## Author

Created as part of an interview task.

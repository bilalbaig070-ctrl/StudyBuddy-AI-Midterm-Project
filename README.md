# StudyBuddy AI — Generative AI Midterm Project

**Selected project:** Project 9 — Study Buddy / Quiz Generator

StudyBuddy AI is an interactive learning assistant that turns a learner's PDF or TXT notes into a searchable knowledge base. It supports material-grounded question answering, structured summaries, flashcards, and multiple-choice quizzes through a Gradio web interface.

## Features

- Upload one or more text-based PDF or TXT files.
- Extract text while retaining source filename and page number.
- Split notes into searchable chunks.
- Create Gemini embeddings with `gemini-embedding-001` (768 dimensions).
- Store and retrieve chunks with ChromaDB.
- Answer questions using Retrieval-Augmented Generation (RAG), with source references.
- Generate study summaries from uploaded material.
- Generate flashcards from uploaded material.
- Generate interactive MCQ quizzes with answer feedback and score tracking.
- Use a Gradio interface with separate tabs for the main features.

## Project structure

```text
StudyBuddy_AI_Midterm_Project/
├── StudyBuddy_AI_Midterm_Project.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── sample_notes.txt
├── evaluation_checklist.md
└── docs/
    ├── TESTING.md
    └── screenshots/
```

## Run the project in Google Colab

1. Upload `StudyBuddy_AI_Midterm_Project.ipynb` to [Google Colab](https://colab.research.google.com/).
2. In Colab, open **Secrets** and add a secret named `GEMINI_API_KEY`.
3. Paste your own Gemini API key into that secret and enable notebook access. Never put the key in a code cell or GitHub.
4. Run the first installation cell.
5. Restart the runtime once when prompted by the notebook, then run the remaining cells in order.
6. In the Gradio app, upload a text-based PDF or TXT file and select **Build Knowledge Base**.
7. Try the Q&A, Summary, Flashcards, and Quiz tabs.

The notebook is the tested primary implementation. It is designed for Google Colab; it is not a one-click local desktop installation.

## Architecture

```text
PDF / TXT
   ↓
Text extraction (retain page metadata)
   ↓
Text chunking
   ↓
Gemini embeddings
   ↓
ChromaDB vector store
   ↓
Semantic retrieval (RAG)
   ↓
Gemini response generation
   ↓
Gradio UI: Q&A | Summary | Flashcards | Quiz
```

## Requirements / technology

- Python 3
- Google Colab (recommended runtime)
- Google Gemini API key
- Google Gen AI Python SDK
- ChromaDB
- pypdf
- Gradio

See `requirements.txt` for package dependencies. The notebook includes a Colab-oriented installation cell with compatible version constraints.

## Important notes

- Text-based PDFs are supported. Scanned/image-only PDFs may not yield extractable text.
- A Gemini API key is required for embeddings and text generation. API usage may be subject to the account's quota and pricing limits.
- Uploaded text is sent to the Gemini API for embedding and generation. Do not upload confidential or sensitive documents.
- The Gradio share URL created by a Colab session is temporary. The GitHub repository is the project submission; the temporary demo URL is not permanent hosting.
- Generated answers and study material should be checked against the original notes.

## Manual demo status

The project owner reported successfully running the notebook and testing PDF ingestion, source-grounded Q&A, summary generation, flashcard generation, and MCQ quiz generation in the live Gradio app. The observed ingestion test indexed one PDF, extracted text from 10 pages, stored 13 chunks, and used 768-dimensional embeddings. See `docs/TESTING.md` for the test notes.

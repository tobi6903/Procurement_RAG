# Procurement RAG

Ask questions about procurement documents (currently the **Defence Procurement Manual 2025,
Vol. I**) and get answers built only from retrieved text.

- **Cited:** every claim points to a source as `[n]`
- **Honest:** refuses when the documents don't cover the question
- **Hybrid search:** dense and BM25 retrieval, then cross-encoder reranking
- **Two interfaces:** command line and Streamlit web app

## Contents

- [Quick start](#quick-start)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Project layout](#project-layout)
- [Design choices](#design-choices)
- [Unanswerable questions and citations](#unanswerable-questions-and-citations)
- [Limitations](#limitations)
- [Future work](#future-work)

## Quick start

Requires Python 3.11. Commands are for PowerShell.

**1. Create a virtual environment**

```powershell
py -3.11 -m venv .venv
```

**2. Install dependencies**

```powershell
.\.venv\Scripts\python -m pip install -r requirements.txt
```

**3. Add your Gemini key**

Copy the example file (skip this if you already have a `.env`), then put your key in `.env`.

```powershell
Copy-Item .env.example .env
```

**4. Index the documents**

Run once. It takes about 5 minutes on a laptop CPU, and the first run also downloads the models.

```powershell
.\.venv\Scripts\python -m rag ingest
```

## Usage

### Command line

Ask a single question:

```powershell
.\.venv\Scripts\python -m rag ask "What is the Performance Security rate?" -v
```

Start a chat session:

```powershell
.\.venv\Scripts\python -m rag chat
```

### Web interface

```powershell
.\.venv\Scripts\python -m streamlit run app.py
```

Opens at http://localhost:8501.

> **Note:** local Qdrant allows one process at a time. Stop the app (Ctrl+C) before running
> `ingest`, `ask`, `chat` or the evaluation.

### Evaluation

```powershell
.\.venv\Scripts\python -m eval.run_eval
```

Add `--generate` to also score answers. This sends 13 Gemini requests back to back, so a
free-tier limit can cut the run short. See [EVALUATION.md](EVALUATION.md) for results.

## How it works

**Ingestion**

```
PDF -> clean text -> chunks by numbered paragraph -> dense + BM25 vectors -> Qdrant
```

**Query**

```
question
  -> expand acronyms
  -> dense search + BM25 search
  -> reciprocal rank fusion
  -> cross-encoder rerank
  -> top 8 chunks
  -> Gemini (answers only from these)
  -> citation check
```

Only the 8 retrieved chunks and the question are sent to Google.

## Project layout

| File | Job |
|---|---|
| `rag/config.py` | Every tunable setting |
| `rag/ingest.py` | Parsing, chunking, embedding, indexing |
| `rag/retrieve.py` | Hybrid search and reranking |
| `rag/generate.py` | Prompt, Gemini call, refusal |
| `rag/citations.py` | Moves a citation to the source that actually has the wording |
| `rag/__main__.py` | Command-line interface |
| `app.py` | Streamlit web interface |
| `eval/` | Test questions and metrics |

## Design choices

| Choice | Why |
|---|---|
| **Chunk by numbered paragraph** | A paragraph is the manual's own unit of meaning and the thing people cite. |
| **Max 280 words per chunk** | Stays within the embedding model's 512-token window. Short neighbours in a section are merged, with a 40-word overlap only when a paragraph is split. Result: 616 chunks. |
| **Chapter and section titles in each chunk** | A paragraph saying "this limit" is unclear without its heading. |
| **`BAAI/bge-base-en-v1.5` embeddings** | Free, runs locally on CPU, good English retrieval. |
| **BM25 alongside dense** | Meant for exact terms: thresholds, acronyms, form numbers. |
| **Qdrant, local mode** | Stores dense and sparse vectors together and fuses them in one query. No server or Docker. |
| **Reciprocal rank fusion** | Combines by rank, so cosine and BM25 scores need no calibration. |
| **`ms-marco-MiniLM-L-6-v2` reranker** | Reads question and chunk together over 24 candidates. Improved top-1 accuracy. |
| **k = 8** | Raised from 6 because the right chunk for one real question ranked 8th. Costs a somewhat larger prompt. Not tuned further. |
| **`gemini-3.5-flash-lite`, temperature 0** | Free-tier friendly. Override with the `GEMINI_MODEL` variable. |
| **Strict prompt with JSON output** | Sources only, cite each claim, keep thresholds exact. The `answerable` flag makes refusal something code can check. |
| **Acronym expansion** | Uses the manual's own list, so "IP" matches "Integrity Pact". |
| **Paragraph lookup** | References such as "paragraph 6.11.4" are fetched by metadata, not left to similarity. |

## Unanswerable questions and citations

**Refusal** uses three checks, in order:

1. If the best reranker score is below -9, refuse without calling the LLM. This is a loose
   backstop and has not been calibrated.
2. The prompt tells the model to return `answerable: false` when the sources don't contain the
   answer, even if they are on a related topic. This does most of the work.
3. An answer with no valid `[n]` citation is discarded.

**Citation check:** for each cited sentence, the code counts the word pairs it shares with every
retrieved chunk. If another chunk contains at least half of them and clearly more than the cited
one, the number is moved and the move is shown. No extra LLM call.

## Limitations

- Retrieval is sensitive to wording. For "How long should bidders get to submit offers?" the
  right chunk (paragraph 5.4.4) ranks only 8th, because it is merged with unrelated paragraphs.
- On that question the model cited source [4] for text found in source [8]. The citation check
  now corrects this, but it compares wording only and cannot judge heavily reworded claims.
- Citation checking is word overlap, not proof that a source supports a claim.
- Tables and forms are flattened to plain text.
- Chunking relies on `CHAPTER n` and `n.n.n` numbering; other layouts fall back to page chunks.
- No follow-up questions: each question is independent.

## Future work

- Extract tables as tables.
- Add a second-pass entailment check for citations.
- Build a larger, independently written test set, then tune k, chunk size and the refusal threshold.
- Try a stronger reranker (`bge-reranker-base`): the current one drops one correct chunk.
# Procurement_RAG

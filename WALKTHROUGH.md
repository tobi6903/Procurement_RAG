# Understand it in 15 minutes

## The idea in one line
Don't ask the LLM what it knows. **Find** the relevant paragraphs, then ask it to answer
**only from those**.

## Read in this order

**1. `rag/config.py` (1 min)**: the settings. Know `MAX_WORDS`, `MERGE_WORDS`, `CANDIDATES`, `RERANK_POOL`, `TOP_K`.

**2. `rag/ingest.py` (5 min)**: runs once.
- `read_pages`: get text, drop page headers and footers.
- `parse_blocks`: start a new block at each paragraph number like `6.11.4`.
- `chunk_document`: merge small blocks (up to 120 words), split big ones (over 280).
- `ingest`: turn each chunk into two vectors and store them in Qdrant.

**3. `rag/retrieve.py` (4 min)**: `search` is the heart.
- Expand acronyms.
- Search by meaning (dense) and by words (BM25), 30 results each.
- Merge the two lists (RRF), keep 24.
- Reranker re-scores those 24; its ranking is blended with the hybrid ranking; keep 8.

**4. `rag/generate.py` (3 min)**
- `SYSTEM`: the rules given to the LLM.
- `answer`: number the 8 chunks, call Gemini, refuse or check citations.

**5. `eval/run_eval.py` (2 min)**: compares the four search modes, then scores answers.

## Terms

| Term | Plain meaning |
|---|---|
| Chunk | a small piece of the document |
| Dense embedding | numbers capturing meaning, so "offers" is close to "bids" |
| BM25 | keyword scoring; rare words count more |
| Hybrid | use both |
| RRF | each chunk scores 1/(constant + rank) in each list; add them |
| Cross-encoder (reranker) | reads question and chunk together; more accurate, slower, so only used on 24 |
| hit@6 | share of questions where a right chunk is in the top 6 |
| MRR | average of 1/rank of the first right chunk |

## Questions you may be asked

**Why not send the whole PDF to the LLM?** The task asks for retrieved chunks only; it is also
cheaper, and citations point to a precise paragraph.

**Why chunk by paragraph, not fixed size?** Fixed size cuts rules in half and gives vague citations.

**Why hybrid?** Dense handles rewording, BM25 handles exact terms. On my test set hit@1 was
0.60 dense, 0.33 BM25, 0.67 hybrid.

**Why rerank?** The right chunk comes first more often (hit@1 0.67 to 0.80, hit@3 0.73 to 0.93, MRR 0.73 to 0.88).

**How do you stop hallucination?** Sources-only prompt, temperature 0, `answerable` flag,
citations required, and each citation checked against the source wording.

**Why Qdrant?** Dense and sparse in one store, fusion built in, runs locally for free.

**How are wrong citations handled?** `rag/citations.py` compares the word pairs of each cited
sentence with every retrieved chunk and moves the `[n]` to the chunk that contains the wording.
Example: "How long should bidders get to submit offers?" cited the wrong paragraph until it was moved
to 5.4.4.

## Try these live

In the web app (`.\.venv\Scripts\python -m streamlit run app.py`) or on the command line:

```powershell
.\.venv\Scripts\python -m rag ask "How long should suppliers be given to send in their offers after a tender is advertised?" -v
```
```powershell
.\.venv\Scripts\python -m rag ask "What is the capital of France?" -v
```

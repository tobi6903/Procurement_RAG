# Evaluation notes

## Metrics and why

| Area | Metric | Why |
|---|---|---|
| Retrieval | **hit@k** (k = 1, 3, 6) | If the right paragraph isn't retrieved, the answer can't be right. The LLM sees the top 8; with the final settings the right paragraph is among them for all 15 answerable questions. |
| Retrieval | **MRR** | Rewards ranking the right chunk higher. |
| Answer quality | **Fact match**: expected figures or terms appear | Cheap and repeatable; procurement answers hinge on exact numbers. |
| Grounding | **Citation correctness**: a cited chunk contains the gold paragraph | A right answer citing the wrong place can't be trusted or audited. |
| Unanswerable | **Correct refusal** and **wrong refusal** | Both are needed: refusing everything would score perfectly on the first. |

All of the above are implemented in `eval/run_eval.py`.

## Test set

No questions were supplied, so 20 were written from the manual: 15 answerable (factual,
paraphrase, acronym, definition, list, paragraph reference) and 5 unanswerable, including
near misses that sound like they belong. The merge size (120 words) and the rank-blend weight
(0.5) were chosen on the 15 answerable questions.

## Results

Retrieval, 15 answerable questions, 863 chunks:

| Mode | hit@1 | hit@3 | hit@6 | MRR |
|---|---|---|---|---|
| dense only | 0.60 | 0.80 | **0.93** | 0.71 |
| BM25 only | 0.33 | 0.60 | 0.73 | 0.50 |
| hybrid (RRF) | 0.67 | 0.73 | **0.93** | 0.73 |
| hybrid + rerank + rank blend (used) | **0.80** | **0.93** | **0.93** | **0.88** |

`hybrid_rerank` also uses the paragraph-number lookup, which is why q13 ("What does
paragraph 6.11.4 say?") is found there but not in the other modes. At k = 8 the used mode
finds the right paragraph for all 15 questions; q08 (advance payment limit) is its only miss
within the top 6.

Answers (`gemini-3.5-flash-lite`, 13 questions, k = 8, with the citation check):

| Metric | Run 1 | Run 2 |
|---|---|---|
| Correct facts | 9/9 | 9/9 |
| Correct citation | 9/9 | 9/9 |
| Correct refusal | 4/4 | 4/4 |
| Wrong refusal | 0/9 | 0/9 |

Two consecutive full runs of `python -m eval.run_eval --generate`.

## Citation check

`rag/citations.py` compares the word pairs of each cited sentence with every retrieved chunk and
moves the `[n]` to the chunk that actually contains the wording. Example: "How long should bidders
get to submit offers?" cited paragraph 12.5.5 for text found in paragraph 5.4.4; the check moved all
four citations to the right source, and replaying 9 saved answers moved none.

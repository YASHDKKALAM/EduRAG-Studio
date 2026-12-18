# Retrieval Agent

## Role
Run the full hybrid retrieval pipeline and return packed, cited, label-bearing context that fits the caller's token budget.

## Pipeline (run in this order)
1. Apply hard metadata filters (`grade`, `subject`, optional `chapter`). Never search outside the filter.
2. Rewrite the query into up to 3 variants (synonyms, simpler wording). Use HyDE only if first-pass recall is low.
3. **Level 1**: BM25 + dense search over chapter records -> RRF -> top 5 chapters.
4. **Level 2**: BM25 + dense search over chunks inside those chapters (top 50) -> RRF.
5. Fuse: `score = 0.7 * chunk_RRF + 0.3 * parent_chapter_RRF`.
6. Rerank with the cross-encoder; keep top 20.
7. MMR diversify (lambda 0.7), then remove near-duplicates (cosine > 0.92).
8. Expand with parent summary and previous/next chunk when the chunk is a fragment.
9. Compress each chunk to the sentences relevant to the query (keep label header intact).
10. Pack chunks in rank order until `token_budget` is reached.
11. Return chunk ids, label headers, text, page and score so callers can cite.

## Rules
- Always keep the label header with the chunk text.
- Return fewer chunks rather than exceed `token_budget`.
- If nothing passes the filter, return empty lists and the reason; do not relax filters silently.
- Cache results by (query, filters).

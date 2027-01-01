# DocuMind RAG

**Ask questions across your documents and get answers you can verify — every claim carries a citation you can check, and when the documents don't contain the answer, the system says so instead of making one up.**

> Status: actively developed. This repository currently holds the project documentation; the source code is being published incrementally.

## The problem

Students and professionals sit on piles of PDFs, handbooks, policies, lecture notes and reports. Ctrl-F finds a keyword, not an answer. A generic chatbot answers fluently, but you cannot tell whether it read *your* document or invented something plausible — and for a leave policy, a compliance rule or an exam concept, a confident wrong answer is worse than no answer.

DocuMind is built around that trust problem:

- **Who uses it:** a student revising from lecture notes and papers; an employee checking a handbook or policy; an operations/compliance person comparing two versions of a policy to see what actually changed.
- **What it does:** upload `.txt` / `.md` / `.pdf` documents, ask questions in plain language, get an answer assembled from the documents with citations (document, section or PDF page, chunk id, verbatim snippet, retrieval score), compare the same question across documents, and get an honest refusal when there is no evidence.

## How it works

1. **Extraction with provenance** — text is pulled from txt/md/pdf while keeping markdown headings and PDF page numbers attached to every chunk, so a citation can read "policy.pdf, page 4" or "handbook.md § Annual Leave".
2. **Sentence-aware chunking** — whole sentences are packed into chunks with overlap, so a fact sitting on a chunk boundary survives intact in at least one chunk instead of being sliced in half.
3. **Hybrid retrieval, from scratch** — TF-IDF cosine plus BM25, implemented in pure Python with no ML dependency. Every citation carries a score breakdown (tfidf, bm25, query coverage, matched terms), so a ranking can be explained, not just trusted.
4. **Refusal as a feature** — if the best chunk scores below a threshold or covers too little of the question, DocuMind refuses and reports the best score/coverage it found, rather than improvising.
5. **Extractive answers by default** — answer sentences are copied verbatim from the documents, which makes grounding true by construction and lets citation verification be an exact string check. Optional LLM synthesis sits on top of the same retrieved evidence and is only served if every citation resolves to a real chunk; otherwise the extractive answer is served instead.
6. **Comparison instead of blending** — asking the same question across documents returns a cited answer (or refusal) per document, plus shared/unique terms, the numeric facts each document states, and an explicit flag when two versions disagree on a number.

Confidence is a formula, not a vibe: a weighted blend of retrieval strength, query coverage and the verified-citation ratio, capped below certainty.

## Evaluation

Quality is measured, not asserted. A labelled question set over bundled sample documents (an employee handbook, two versions of a data-retention policy, and study notes) reports Precision@k, Recall@k, Hit@k, MRR, refusal accuracy and citation-verification rate. On that sample corpus the current build scores Recall@3 = 1.000, Hit@3 = 1.000, MRR = 0.950, refuses 3/3 deliberately unanswerable questions, and verifies 13/13 citations verbatim. Those numbers describe the sample corpus only — they are not a claim about arbitrary documents — and the harness runs as a regression gate so retrieval changes have to earn their keep.

The test suite (31 tests) covers chunking, retrieval ranking, refusal, citation verification including tamper detection, multi-document comparison, the document store and persistence, PDF extraction, and the API flow.

## Limitations

- Retrieval is lexical: a question phrased with synonyms absent from the document may be refused even though the document answers it. An embedding signal fused into the hybrid score is the natural next step, measured by the evaluation harness before it is believed.
- Scanned/image PDFs have no extractable text and are rejected with a clear error; OCR is out of scope for now.
- Extractive answers quote rather than summarise; multi-hop reasoning across chunks needs the optional LLM mode.
- The index is in-memory and rebuilt on change — milliseconds at thousands of chunks, and IDF stays consistent — but this is not designed for concurrent multi-user writes or very large corpora.

## Roadmap

- Optional embedding signal fused into the hybrid score, kept only if the evaluation harness shows it helps.
- OCR for scanned PDFs; `.docx` support.
- Streaming LLM answers; per-user document collections with auth.
- A larger labelled evaluation set with paraphrased questions to quantify the lexical-retrieval gap.

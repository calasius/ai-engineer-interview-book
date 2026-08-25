# 04 — RAG

*The standard opener, and where most candidates come apart, because the baseline moved: knowing what a vector database is no longer scores.*

---

## Before you start

RAG is the most common pattern in production and the most asked about. The trap is that it's easy to build badly and still look fine.

The mental model: RAG is two systems chained together. First a search engine finds relevant fragments, then a generator writes an answer using them. If the search fails, the generator has no way to fix it — at best it can invent. That's the rule running through this whole chapter: **measure the two stages separately**, because when quality drops you need to know which one broke.

The order in which decisions appear is always the same: how do I split the documents, how do I search them, how do I order what I found, what do I pass to the model, and how do I verify the answer came from that. Answer in that order and the answer organizes itself.

The most common mistake in interviews is treating every quality problem as a prompt problem. It almost never is.

---

### How would you build a RAG for X? (the opening question)

Structure the answer as a pipeline and say the decisions out loud: ingestion and parsing (what do I do with tables, scanned PDFs, headers), chunking with its justification, index strategy (dense plus lexical), query understanding (rewriting, expansion, decomposition), hybrid retrieval with fusion, cross-encoder reranking, context assembly with citations, generation, and evaluation of each stage separately.

The typical error is jumping straight to embeddings and a vector DB. Start with what real queries look like and how you'll measure.

> **In plain terms:** don't start with the vector database. Start with what the real questions look like and how you'll know whether the system answered them well. The architecture falls out of that.

> **What they're looking for:** that you separate retrieval evaluation from generation evaluation. It's the strongest single signal.

---

### What trade-offs exist when designing a RAG?

Latency vs accuracy: every extra stage (rewriting, reranking, verification) adds hundreds of milliseconds. Chunk size vs context: small chunks give retrieval precision but fragment meaning; large chunks preserve context but dilute signal and cost more. Cost vs quality: reranking, agentic chunking, and contextual retrieval multiply either indexing or query cost.

Agentic chunking, where an LLM decides each boundary, gives the best retrieval quality at 10–50x the indexing cost of fixed-size. That's a business decision, not a technical one.

> **In plain terms:** every quality improvement costs time or money. Searching better, reordering, verifying — all of it adds milliseconds and cents. The good answer isn't the most accurate one, it's the one that makes explicit what's being traded for what.

> **What they're looking for:** numbers or orders of magnitude, not adjectives.

---

### The retriever returns a document that contradicts what the user meant. What do you do?

First I separate the two cases, because there are two different problems hiding here.

If it's an intent mismatch: the problem is upstream, in query understanding. Intent classification, query rewriting against the conversation history, or asking the user back instead of guessing.

If the documents genuinely contradict each other: that isn't the retriever's job to resolve. I retrieve both, present them with source metadata for date and authority, and have the model surface the conflict explicitly rather than silently picking one. In a regulated domain, silently resolving a contradiction is worse than not answering.

> **In plain terms:** two different problems are hiding in this question. One is that you misunderstood the question, and that gets fixed before searching. The other is that your documents contradict each other, and the retriever can't fix that — you have to show the conflict rather than paper over one side.

> **What they're looking for:** that you do *not* say "I'd tune the prompt." That's the answer that eliminates candidates.

---

### What are the failure modes of naive RAG?

1. Chunking destroys context: cutting at 512 tokens separates the question from the answer and breaks document structure.
2. Embedding similarity isn't relevance: "how do I reset my password" and "password reset policy" have very high similarity and different intent.
3. Top-K is a blunt instrument — fixed k for queries of varying difficulty.
4. Bi-encoders are lossy by design: they compress a paragraph into a single point in ~1536 dimensions.
5. There's no fallback when retrieval confidence is low.

> **In plain terms:** the five typical ways a quickly-built RAG falls over. Worth memorizing, because they're the vocabulary people use to argue about retrieval quality.

> **What they're looking for:** that you name them, not that you list them generically.

---

### Chunking strategies, and when to use each.

Fixed-size with overlap is the reasonable baseline: recursive at ~512 tokens, counted with the real tokenizer. Semantic chunking splits at topic shifts. Hierarchical or parent-child embeds small leaves and retrieves the parent, which resolves much of the precision/context trade-off. Late chunking embeds the whole document with a long-context model and then splits the token embeddings, so each chunk carries long-range signal. Contextual retrieval (Anthropic) prepends a generated summary of each chunk's place in the document.

The direct comparative study says: contextual retrieval better preserves semantic coherence but demands more compute; late chunking is more efficient but sacrifices relevance and completeness. Anthropic reports up to ~67% reduction in top-20 retrieval failures combining contextual retrieval with reranking — treat that as directional.

> **In plain terms:** splitting documents seems trivial and decides much of the quality. Cut too small and you find the right line but lose the thread; cut too large and you have context but find things worse. The modern techniques try to get both by paying more at indexing time.

> **What they're looking for:** that you cite the cost/quality trade-off and don't sell one technique as universal.

---

### The defaults most teams inherit without knowing.

LlamaIndex's `SentenceSplitter` ships with 1024-token chunks and 20 overlap. Its `HierarchicalNodeParser` uses three levels: 2048, 512, 128. LangChain's `RecursiveCharacterTextSplitter` applies separators in order — paragraph, line, space, character — trying to preserve large semantic units before cutting mid-word.

Knowing them matters because most teams inherit them unreviewed and then blame poor recall on the embedding model.

> **In plain terms:** the most-used libraries ship with factory settings almost nobody reviews. Knowing them by heart is a very cheap signal that you've actually worked with this.

> **What they're looking for:** concrete detail. It's worth more than three paragraphs of theory.

---

### When semantic, when BM25, when hybrid?

Hybrid by default, but the decision is per query segment, not global. BM25 wins where exact matching of rare tokens matters: SKUs, error codes, regulatory citations, proper nouns, internal jargon the embedding model never saw. Dense wins on vocabulary mismatch: conversational natural language against documents written differently, synonyms, paraphrase, cross-lingual.

The key point: **hybrid only helps if the two legs fail on different queries.** If they fail on the same ones, fusion adds nothing and you're maintaining two indexes for nothing. That gets measured, not assumed.

> **In plain terms:** classic word search is unbeatable when the user types an exact code or name. Meaning-based search is unbeatable when the user asks using different words than the document. Combining them only helps if each one fails on different cases.

> **What they're looking for:** the complementarity condition. Almost nobody mentions it.

---

### How do you fuse the results?

RRF as the default: you fuse by rank rather than by score, which sidesteps normalizing two incomparable score distributions. k around 60 is the reference value and is robust without tuning.

Convex combination (alpha × dense + (1−alpha) × sparse) performs better *if* you have judgments to calibrate alpha, and worse if you hardcode it to 0.5 because you saw that in a blog post. The optimal alpha depends on the corpus and even on the query segment, and it can be learned per query.

> **In plain terms:** you have two ranked lists and no obvious way to merge them, because their scores aren't comparable. The standard solution ignores the scores and uses only the positions.

> **What they're looking for:** that you know why RRF avoids the normalization problem.

---

### What is reranking and why does it matter so much?

A cross-encoder processes query and document together in a single forward pass, so it can model interaction between them — something a bi-encoder can't do because it encodes each separately. It gives far better ordering precision at the cost of latency, since it's O(n) forward passes over the candidates.

The real architecture is: cheap hybrid retrieval brings the top 100, the reranker orders and keeps the top 10, that goes to the LLM. Discussing retrieval without mentioning reranking sounds like having read about RAG without operating one.

> **In plain terms:** vector search is fast and approximate. The reranker is slow and precise. So you use the first to bring back a hundred candidates and the second to pick the best ten. Almost all the precision gain of a serious RAG comes from this step.

> **What they're looking for:** the two-stage recall-then-precision pattern.

---

### What are query rewriting, HyDE, and decomposition?

Query rewriting restates the user's question in indexable form, resolving anaphora from conversation history ("that one," "the previous one"). HyDE generates a hypothetical answer and embeds *that* instead of the question, because answers resemble documents more than questions do. Decomposition splits a multi-hop question into sub-questions solved separately and synthesized.

All of them add latency and an extra LLM call. They're justified when error analysis shows failures are in the query, not the index.

> **In plain terms:** three tricks for fixing the question before searching. Rewrite it so it stands alone, invent a fake answer and search with that, or split it into smaller questions.

> **What they're looking for:** that you tie them to error analysis evidence rather than stacking them by default.

---

### When GraphRAG?

When questions require multi-hop reasoning or global aggregation that no individual chunk contains: who are all the suppliers connected to this entity, or what's the common theme across these 400 documents. Flat chunk retrieval can't answer that, because the answer doesn't live in a chunk.

The cost is high: building and maintaining the graph, and entity and relation extraction is error-prone. I wouldn't use it as a default; I'd use it when error analysis shows a cluster of multi-hop questions failing.

> **In plain terms:** when the answer isn't in any single fragment but in the relationship between several, searching for similar fragments doesn't work. A graph of entities and relations can answer that, at a high cost to build and maintain.

> **What they're looking for:** that you don't sell it as a universal upgrade.

---

### RAG or long context, now that windows are 1M?

Latency and cost scale with context length, so stuffing 500K tokens into every request is economically unviable at scale. Quality also degrades from lost-in-the-middle before the hard limit. And you have no attribution: without retrieval you can't say where the answer came from, which in a regulated domain is disqualifying.

Long context does change one thing in the design: it lets you be more generous with top-k and with larger chunks, and it lowers the pressure on perfect chunking. It's a relaxation of constraints, not a replacement.

> **In plain terms:** even though a whole book now fits in the prompt, sending all of it with every question is extremely expensive, slower, and leaves you unable to say where the answer came from. Long context makes RAG easier, not unnecessary.

> **What they're looking for:** that you give the economic and auditability arguments, not just the quality one.

---

[← Embeddings and vector search](03-embeddings-and-vector-search.md) · [Contents](README.md) · [Next: Agents →](05-agents.md)

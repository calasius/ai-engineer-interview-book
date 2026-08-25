# 03 — Embeddings and vector search

*A short chapter with high return: almost nobody prepares it past tutorial level.*

---

## Before you start

Searching by meaning sounds magical until you have 50 million vectors and a 100-millisecond budget. That's when indexes appear, and index decisions are what determine whether the system scales.

The mental model: an embedding turns text into a point in a high-dimensional space, where proximity means similarity of meaning. Finding the nearest point by comparing against all of them is exact but impossible at scale, so you use structures that search approximately: they're right almost always and thousands of times faster. All the craft is in choosing how much exactness to sacrifice.

The three indexes that come up in interviews are HNSW (graph-based, fast and accurate, memory-hungry), IVF+PQ (compresses, scales to billions, loses recall), and DiskANN (lives on disk, for when RAM isn't enough). If you remember that one line, you have 70% of what gets asked.

The detail almost nobody prepares and that impresses most: what happens when you combine vector search with metadata filters. It's the real problem in every multi-tenant system.

---

### What's the difference between the LLM's internal embeddings and the retrieval embedding model?

They're different things. The LLM has a token embedding table specific to its vocabulary, trained to predict the next token. The retrieval embedding model is typically a compact bidirectional encoder trained with a contrastive objective so that semantically close texts land close together in vector space.

Practical consequence: you can't mix spaces. Changing the embedding model forces you to reindex the entire corpus.

> **In plain terms:** two different things share a name. One is internal to the model that generates text; the other is a separate model whose only job is turning texts into comparable vectors. Swapping the second forces you to reprocess your whole corpus, so it isn't a config change.

> **What they're looking for:** that you know changing embedding models is a migration, not a setting.

---

### Explain HNSW and its parameters.

A hierarchical navigable small-world graph. Upper layers are sparse and serve for long jumps; you descend through denser layers until you're doing local greedy search.

`M` controls connections per node: higher means better recall and more memory. `efConstruction` is the candidate list size at build time: higher means a better graph and slower builds. `efSearch` is the query-time equivalent — the dial you turn at runtime to trade recall against latency without reindexing.

> **In plain terms:** it's a road map between vectors. You start anywhere and hop toward neighbors that look more and more like what you're after, with long shortcuts at the top and short steps at the bottom. The parameters decide how many roads exist and how much you explore before settling.

> **What they're looking for:** that you know which parameter is tunable at runtime (efSearch) and which forces a rebuild.

---

### IVF and product quantization.

IVF partitions the space with k-means into cells, and at query time you only visit the `nprobe` nearest cells. PQ compresses: it splits each embedding into *m* subspaces, runs k-means in each producing 2^b centroids, and stores *m* codes of *b* bits per vector. That lets you reconstruct approximate embeddings from centroids and reduces memory massively.

IVF+PQ is what lets you fit billions of vectors in reasonable RAM, at the cost of recall. HNSW gives better recall/latency but far more memory.

> **In plain terms:** two tricks for shrinking things. The first splits the space into neighborhoods and only searches the nearest ones. The second stores a compressed version of each vector, like a JPEG: much smaller and close enough to the original.

> **What they're looking for:** the explicit memory/recall trade-off, and that you know PQ is lossy approximation.

---

### When would you use DiskANN?

When the index doesn't fit in RAM and you don't want to pay for the cluster that would make it fit. DiskANN is the de facto standard for graph-based ANN that exploits storage; it was adopted as the baseline for the NeurIPS Big-ANN track and sits underneath services like Weaviate and Zilliz. It enables billion-scale search with high recall and low memory, paying in I/O.

> **In plain terms:** when the vectors won't fit in RAM, this index leaves them on disk and still works well. You pay in disk read time what you save in memory.

> **What they're looking for:** that you tie index choice to infrastructure budget rather than to fashion.

---

### Why does metadata filtering break vector search?

Because HNSW recall guarantees assume you can navigate freely. If you post-filter, you request top-k and then discard, and with selective filters you end up with nothing. If you pre-filter, the subgraph of nodes passing the filter may be disconnected and greedy search never reaches them.

Real solutions: separate indexes per partition when the filter is low-cardinality (tenant, for example), filtering during traversal if the engine supports it, or over-retrieving and filtering after while accepting the cost. For multi-tenant, partitioning by tenant is usually the correct answer and gives you isolation as a bonus.

> **In plain terms:** vector search works by hopping between neighbors. If you also require results to satisfy a condition (this customer, this product), the hopping path can get cut and the search never reaches the good stuff even though it exists. This is the real problem in any system with multiple customers sharing an index.

> **What they're looking for:** this question separates people who read about vector DBs from people who operated one.

---

### How do you handle frequent updates and deletes in a vector index?

HNSW graphs don't support cheap real deletion: you tombstone, meaning the node stays in the graph marked deleted, still occupying memory and degrading traversal. With enough churn, recall drops and you need compaction or a rebuild.

Production pattern: a large immutable base index plus a small, fresh delta index queried in parallel, with periodic merges. It's the same LSM pattern search engines have always used.

> **In plain terms:** deleting from a vector index doesn't really delete, it marks. Over time the index fills with marks and gets worse, and you have to rebuild. That's why people keep one big old index plus one small fresh one.

> **What they're looking for:** that you recognize the tombstoning problem.

---

### What embedding dimensionality do you choose?

More dimensions aren't free: memory and latency costs are linear. Many modern models support Matryoshka representations, where you can truncate the vector to fewer dimensions with controlled degradation — which lets you do a cheap first pass with truncated vectors and rerank with the full one.

The decision is made by measuring recall on your corpus, not by reading the model card.

> **In plain terms:** bigger vectors cost more memory and time. Some models let you cut them shorter without losing much, so you can do a cheap first pass and refine after.

> **What they're looking for:** that you mention truncation as an optimization option.

---

### What is a vulnerability in embeddings and vector stores?

OWASP added it as its own category (LLM08) in the 2025 edition. Vectors aren't opaque: they can be partially inverted to recover information from the original text. On top of that, in multi-tenant RAG an isolation failure in the index is cross-customer data leakage, and corpus poisoning enables indirect injection.

Controls: hard partitioning per tenant, encryption at rest, treating the index as a data store with the same access controls as the source database, and validating the provenance of what you index.

> **In plain terms:** vectors look like anonymous numbers and aren't entirely. Part of the original text can be recovered from them. Treat the index as a database holding sensitive information, not as a disposable cache.

> **What they're looking for:** that you treat the vector store as a sensitive database rather than a cache.

---

[← LLM fundamentals](02-llm-fundamentals.md) · [Contents](README.md) · [Next: RAG →](04-rag.md)

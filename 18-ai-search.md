# 18 — AI-assisted search

*A self-contained tour of how search stopped meaning "match the keywords" — from embeddings and vector indexes, through hybrid retrieval and reranking, to agents that search iteratively and cite what they find.*

---

## What "AI-assisted search" means now

Search used to be one operation: tokenize a query, match it against an inverted index, rank by term frequency, return a page of links. That model is still alive and still correct for a large class of queries — exact product codes, error messages, names — but it's no longer the whole story, and the phrase "AI-assisted search" now spans a spectrum rather than a single technique.

At one end is **semantic search**: instead of matching words, you match meaning, by turning both the query and the documents into vectors and finding the nearest ones. In the middle is **hybrid search**, which stopped treating lexical and semantic matching as competitors and started combining them, because they fail on different queries. Layered on top of retrieval is **retrieval-augmented generation (RAG)**, where the search results aren't shown to a person as a list of links but fed into a language model that reads them and writes an answer — search as an input to generation rather than an end product. And at the far end is **agentic search**: instead of one retrieval call, the model runs a loop — it searches, reads what came back, decides whether that's enough, reformulates, searches again, sometimes across several different tools and sources, and only then answers.

None of these replace the previous one. A production system built today typically has all four layers available and routes between them depending on the query: a SKU lookup should still hit an exact index; a "what's our refund policy for enterprise customers who signed before 2024" question needs semantic retrieval plus generation; and "compare our Q2 numbers against the two competitors mentioned in this filing" needs an agent that can decide to look in more than one place before answering. The craft in AI-assisted search is knowing which layer a given query needs, not defaulting every query to the most expensive one.

A question worth answering explicitly before building any of this: why search at all, instead of simply putting the whole corpus in the model's context window? Context windows have grown large enough that a genuinely small corpus — a handful of documents, a single codebase, one customer's history — often doesn't need retrieval at all; feeding it all in directly avoids retrieval errors entirely, since there's no ranking step that can miss something relevant. That stops being viable for three reasons that tend to show up together. First, cost and latency scale with how much context is sent on *every single query*, so re-sending a multi-million-token corpus on every request is wasteful even when it fits — retrieval's entire value proposition is sending only the few thousand tokens a specific query actually needs. Second, models don't attend to a long context uniformly; retrieval quality tends to degrade for information placed in the middle of a very long input relative to the beginning or end, so a fact is not equally *findable* just because it's technically present in the window. Third, and most simply, most real corpora — a company's full document set, the open web, a codebase beyond a small project — never fit in any context window regardless of how large windows get, since corpus size grows at least as fast as window sizes do. The practical rule: reach for long-context-only when the corpus is small, bounded, and doesn't change per query; reach for retrieval the moment the corpus is large, growing, or shared across many different queries that each need a different slice of it — which describes most production search systems, and is why retrieval remains the default architecture even as context windows keep growing.

---

## Representing meaning: embeddings

The foundation under every semantic layer is the **embedding**: a function that maps a piece of text (or an image, or audio) to a point in a high-dimensional vector space, trained so that texts with similar meaning land close together and unrelated texts land far apart. Distance in that space — usually cosine similarity or dot product — becomes a proxy for semantic similarity, which is what lets you ask "find me things like this" instead of "find me things containing these words."

```mermaid
flowchart LR
    subgraph Offline["Offline, once per document"]
        D["Document text"] --> EncD["Encoder model"] --> VD["Document vector<br/>(e.g. 768 numbers)"]
        VD --> IDX[("Vector index")]
    end
    subgraph Online["Online, per query"]
        Q["Query text"] --> EncQ["Same encoder model"] --> VQ["Query vector"]
        VQ --> CMP["Compare against<br/>every stored vector"]
        IDX --> CMP
        CMP --> R["Ranked results<br/>by similarity"]
    end
```

**Cosine similarity**, the most common way to compare two embeddings $\vec{a}$ and $\vec{b}$, is the cosine of the angle between them — it measures whether they point in the same direction, ignoring how long each vector is:

$$
\text{cosine}(\vec{a}, \vec{b}) = \frac{\vec{a} \cdot \vec{b}}{\lVert \vec{a} \rVert \, \lVert \vec{b} \rVert} = \frac{\sum_{i=1}^{n} a_i b_i}{\sqrt{\sum_{i=1}^{n} a_i^2} \sqrt{\sum_{i=1}^{n} b_i^2}}
$$

The numerator is the dot product (multiply matching positions, sum them); the denominator normalizes by each vector's length, so the result always falls between $-1$ (opposite meaning) and $1$ (identical direction, i.e. same meaning), with $0$ meaning unrelated. A tiny worked example with 3-dimensional toy vectors — real embeddings run to hundreds or thousands of dimensions, but the arithmetic is identical: say $\vec{a} = (1, 2, 0)$ for "the cat sat on the mat" and $\vec{b} = (1, 3, 0)$ for "a cat sits on a rug." The dot product is $(1)(1) + (2)(3) + (0)(0) = 7$. The lengths are $\lVert \vec{a} \rVert = \sqrt{1^2+2^2+0^2} = \sqrt{5} \approx 2.236$ and $\lVert \vec{b} \rVert = \sqrt{1^2+3^2+0^2} = \sqrt{10} \approx 3.162$. So the cosine similarity is $7 / (2.236 \times 3.162) \approx 7 / 7.07 \approx 0.99$ — very close to 1, correctly reflecting that the two sentences mean almost the same thing despite sharing only some of the same words. A third, unrelated vector like $\vec{c} = (0, 0, 5)$ for "the stock market fell today" would score close to $0$ against either sentence, since it points in a completely different direction in the space. This is exactly the computation a vector index runs, at scale, against every stored vector — the entire engineering problem in the next section is how to avoid running it against *all* of them.

Retrieval embedding models are almost always **bi-encoders**: the query and each document are encoded independently, entirely separately, into fixed-size vectors, and similarity is computed afterward with a cheap vector operation. That independence is what makes them usable at scale — you encode your whole corpus once, offline, and at query time you only encode the query and compare it against precomputed vectors. The alternative architecture, a **cross-encoder**, feeds the query and a candidate document into the model together so the model can attend across both, which produces much better relevance judgments but costs one full forward pass per candidate — too slow to run against millions of documents, but exactly right for a smaller shortlist. That split — cheap bi-encoder for the first pass, expensive cross-encoder for a second pass over a shortlist — is the shape of nearly every real search pipeline, and it reappears below as reranking.

Embedding models are trained with a **contrastive objective**: pull embeddings of texts that are semantically equivalent or relevant to each other close together, and push unrelated texts apart, over huge numbers of positive and negative pairs. This has a consequence people underestimate operationally: the resulting vector space is specific to the model that produced it. Two different embedding models don't share a coordinate system, so you cannot compare a vector from one model against a vector from another, and swapping your embedding model is a full reindex of the entire corpus, not a config change. This is a distinct thing from the token embeddings inside the language model that eventually reads your search results — those exist only to let the model predict the next token in its own vocabulary and have nothing to do with the retrieval embedding space.

One practical refinement worth knowing: many current embedding models are trained to support **Matryoshka representations**, meaning the first *k* dimensions of the full vector are themselves a valid, if slightly lower-quality, embedding for any *k* you choose. That lets you store a short, cheap vector for a fast first pass over the whole corpus and only use the full-length vector to rerank a small shortlist — trading a little recall for a lot of memory and latency.

Choosing dimensionality is also not free even before truncation enters the picture: bigger vectors cost more memory and more comparison time per query, and the only reliable way to choose is measuring recall on your own corpus and query distribution, not reading a model card's benchmark number, because benchmark corpora rarely resemble any specific production corpus closely enough to transfer.

Self-hosting an open-weight embedding or reranking model, rather than calling an API, brings its own serving considerations worth planning for rather than discovering under load. **Batching** matters more here than it might seem: embedding a corpus during ingestion is an inherently batchable, throughput-bound job, so serving one document at a time instead of grouping many into a single forward pass wastes most of the hardware's actual capacity. **Quantized inference** — running the model itself at int8 or lower precision, not to be confused with quantizing the resulting vectors for storage, covered earlier in this chapter — trades a small amount of embedding quality for substantially cheaper and faster inference, and is commonly enough of a good trade that it's worth benchmarking before assuming full precision is necessary. And **hardware choice** is a real fork: a GPU dramatically speeds up embedding a large corpus in bulk, but a well-optimized CPU deployment (often via a runtime like ONNX) can be perfectly adequate for lower-volume, latency-tolerant query-time embedding, making GPU provisioning a cost decision tied to ingestion volume rather than a default requirement for every embedding workload.

Embeddings aren't limited to text, either. Image encoders and multimodal encoders (models trained so that an image and a caption describing it land near each other in a shared space) extend the same mechanism to visual search — "find products that look like this photo" — and to cross-modal search, where a text query retrieves images or a spoken query retrieves transcribed audio segments, without ever converting one modality into the other as an intermediate step. The index and retrieval machinery underneath is identical to text retrieval; only the encoder changes.

---

## Choosing and adapting an embedding model

**MTEB** (the Massive Text Embedding Benchmark) is the standard reference point for comparing embedding models, scoring them across several task categories at once — retrieval, classification, clustering, semantic textual similarity, reranking, and a few others — rather than on retrieval alone, since the same embedding is often reused for more than one of these jobs in a real system. Its retrieval subset descends directly from **BEIR**, an earlier zero-shot retrieval benchmark spanning heterogeneous domains (biomedical, legal, financial, scientific); MTEB absorbed it wholesale, so a model's "BEIR score" and its "MTEB retrieval score," on the overlapping datasets, are the same number under two names.

Treat the leaderboard as a starting filter, not a verdict, for reasons worth knowing rather than taking on faith. **Contamination** is a real risk: some models are trained on data overlapping MTEB's public sets, or close paraphrases of them, which inflates their leaderboard score without necessarily improving how well they'll work on a corpus that looks nothing like MTEB's — a large score drop when you evaluate a leaderboard-topping model on your own labeled data is itself informative, and is sometimes described as a contamination "tell." Leaderboard rankings are also **unstable**: with hundreds of models separated by small margins, and datasets and weightings periodically revised, a model in the top five one year is routinely displaced within months, not because it got worse but because the measuring stick moved. And a leaderboard score can hide a **binary-versus-graded mismatch** — a model can reliably retrieve the technically-correct document (a binary hit, which is what many MTEB retrieval metrics reward) while still ranking it far below where a graded-relevance metric like nDCG would put it, meaning two models with similar MTEB scores can behave quite differently once you look at where the right answer lands, not just whether it appears. None of this means the benchmark is useless — it's the fastest way to shortlist a handful of candidates worth testing — but the same discipline this book applies everywhere else applies here too: benchmark the shortlist on your own labeled data and your own corpus before committing, because a benchmark corpus's transfer to your specific domain is exactly the thing MTEB can't tell you.

The current landscape splits into proprietary API models and open-weight models you host yourself, and the choice between them is mostly an operational one rather than a pure quality question. Proprietary options (OpenAI's `text-embedding-3` family, Cohere's `embed` models, Google's Gemini embedding, Voyage AI's models — Voyage, notably, was acquired by MongoDB in 2025 and its models are being folded directly into MongoDB Atlas as a built-in embedding and reranking service, worth remembering given Atlas Vector Search is already covered earlier in this chapter) require no hosting and stay current without you doing anything, at a per-token cost and a dependency on an external API being available. Open-weight options (the Qwen3-Embedding family, BAAI's BGE family including the multilingual `BGE-M3`, Microsoft's E5 family, GTE, Nomic Embed, Jina's embedding models) require you to host and serve the model yourself, which becomes cost-favorable over API pricing at meaningful volume — a commonly cited crossover point is somewhere around ten million embedding calls a month — and matters independently of cost whenever data residency or privacy constraints mean embeddings (which, recall from the security section later in this chapter, can partially leak the original text) can't leave your own infrastructure at all.

One convention worth knowing before it causes a confusing production bug: many current embedding models are **instruction-tuned and asymmetric** — trained to encode a query differently from how they encode a document, using a task-describing prefix or instruction on the query side only. The exact mechanism varies by model family: E5 models expect literal fixed prefixes (`"query: "` and `"passage: "`) prepended to inputs and degrade if you omit them; BGE models expect a natural-language instruction prefix on the query only (something like "Represent this sentence for searching relevant passages:"), with documents left as plain text; other families accept more freeform instruction text. The common thread is that query-side and document-side text are *not* meant to be embedded the same way, which means copying an embedding call from one model's documentation to another's, or embedding queries and documents inconsistently within your own pipeline, is a realistic and easy way to silently degrade retrieval quality without any error being raised — the vectors are still produced, they're just miscalibrated relative to how the model was actually trained.

When an off-the-shelf model's recall on your own corpus isn't good enough, the standard fix is **contrastive fine-tuning on top of an existing open-weight base model** rather than training an embedding model from scratch. The training data is pairs or triplets — a query with a known relevant passage, ideally paired with a **hard negative**: a passage that's superficially similar to the query but not actually relevant. Hard negatives are what make this work; random negatives are too easy to distinguish from a true positive to teach the model anything it doesn't already know, while hard negatives — commonly mined by running your queries through a first-pass retriever (BM25, or the very embedding model you're about to fine-tune) and taking its highest-scoring *wrong* answers — force the model to sharpen exactly the confusions it's actually making. A subtlety worth knowing: naive mining can accidentally select a genuinely relevant passage as a "hard negative" simply because it wasn't labeled as positive, so more careful mining approaches use the known positive's own relevance score as a threshold to filter out these false negatives before training on them. Roughly a double-digit number of well-mined hard negatives per query tends to be a reasonable starting point rather than an enormous negative set, and the standard tooling for this whole workflow is the Sentence Transformers library, which provides both the training loop and hard-negative-mining utilities. As with the dimensionality question earlier in this section, there's no universal answer for how much labeled data a domain fine-tune needs — a few hundred to a few thousand labeled query-positive pairs is a realistic starting point, but the only trustworthy answer is measuring recall on your own held-out queries before and after, the same empirical discipline this chapter keeps returning to.

---

## When semantic search wins, and when exact terms win

Deciding between semantic and lexical retrieval isn't a matter of taste or of one being generally "smarter" — it's a bet with a predictable, mechanical payoff that follows directly from how each is built. A dense embedding model is trained contrastively to place *paraphrases* close together: its entire objective rewards collapsing different wordings of the same meaning into nearby points. That objective is exactly what makes it strong on some query shapes and exactly what makes it structurally blind on others, and knowing which is which — before a query fails in production — is the actual skill being tested when someone asks "when would you use semantic search."

**Semantic search wins when the user's words and the document's words diverge but the meaning doesn't.** Concretely:

- **Vocabulary mismatch between the searcher and the source.** A customer typing "my payment didn't go through" needs to find a document titled "Troubleshooting declined transactions" — zero words in common, same meaning. This is the single most common reason naive keyword search fails in support and knowledge-base search, and it's the case semantic search was built to solve.
- **Domain-jargon gaps.** A user asking "why is my app crashing on startup" should retrieve an engineering doc about "unhandled exceptions during initialization" — the user doesn't know, and shouldn't need to know, the internal terminology the document was written in.
- **Long, descriptive, or exploratory queries.** "A laptop that's good for video editing but still light enough to carry around campus" has no single exact phrase to match against; it's a bundle of intent that only a representation of *meaning* can compare against product descriptions written in entirely different words.
- **Conceptual similarity across otherwise unrelated phrasing.** "Books like Dune" needs to retrieve science fiction with political intrigue and desert planets, not books that happen to contain the word "Dune."
- **Reasonable cross-lingual retrieval**, when the embedding model was trained multilingually: a query in Spanish can land near a semantically equivalent English document, something no lexical index can do without a separate translation step.

**Exact-term (lexical) search wins when the specific string matters more than what it means.** Concretely:

- **Identifiers**: SKUs, order numbers, error codes, part numbers, ticket IDs, IP addresses — strings where "close in meaning" is meaningless and only an exact or near-exact character match is a correct answer. "ERR_429" and "ERR_430" are semantically adjacent (both are error codes, both start the same way) but are completely different, unrelated answers, and an embedding trained to reward semantic closeness has no mechanism that forces it to separate them the way an exact-match index trivially does.
- **Rare or out-of-vocabulary terms.** A newly launched product name, an uncommon person's name, or a niche technical term is underrepresented in whatever general corpus the embedding model was trained on, so its embedding is often a poorly-calibrated, roughly-averaged point rather than a sharp, distinctive one — meaning a rare term can fail to stand out from superficially related text the way it would in an exact-match index, where rarity is exactly what makes IDF-weighted lexical scoring reward it *more*, not less.
- **Negation and exclusion.** "Laptops without a touchscreen" and "laptops with a touchscreen" are nearly identical strings and, worse, nearly identical *embeddings* — the words "laptop" and "touchscreen" dominate the vector in both cases, and the two-letter difference that reverses the entire meaning barely moves the point in embedding space. A lexical index doesn't solve this cleanly either, but a system built to *exclude* an exact matched term based on structured logic handles it far more reliably than hoping an embedding "understood" the negation. This isn't a training-data gap that a better embedding model eventually fixes — it's closer to a structural limit: a bi-encoder scores relevance with a single dot product between two fixed vectors, and a dot product is a linear operation, which makes certain logical patterns provably unrepresentable no matter how the vectors are trained. "Has attribute A but not attribute B" is exactly such a pattern (the XOR case): a document with *both* A and B and a document with *neither* end up scoring similarly against a query for "A but not B," while the two documents that actually differ on the query's real condition — one matching, one not — can score closer to each other than either does to the true answer. A newer line of work called **hypencoders** addresses this directly by changing what the query becomes: instead of encoding the query into a fixed vector, it encodes the query into the *weights of a small neural network*, and scoring a document means running that little network, unique per query, against the document's vector — a tiny compiled scoring program rather than a static point in space. Because a small neural net (even one or two layers) can represent non-linear decision boundaries a dot product can't, it can correctly express "A but not B" style conditions and has been shown to specifically outperform standard bi-encoders on exactly this exclusionary query shape — worth knowing not because it's yet a mainstream production default, but because it's the clearest illustration available of *why* negation is a structural weakness of embedding search rather than an incidental one.
- **Auditability and explainability requirements.** In legal, compliance, or any setting where a match needs to be justified to a human ("why did this document come back?"), a lexical match has a trivial, literal explanation — the term is right there, highlighted — while a semantic match's justification is a cosine similarity number nobody outside the model can meaningfully interpret.

A concrete, worked illustration of the failure mode ties this back to the cosine similarity math from earlier in this section. Take the query "error code E204" against two candidate documents: Document A, "Restart the modem if you see error E204 on the display," and Document B, "This guide covers troubleshooting steps for various error codes across our device line." A dense embedding model tends to represent both documents as being *about* error codes and troubleshooting in a fairly similar general direction in the vector space — illustratively, cosine similarities might land around $0.71$ for Document A and $0.68$ for Document B against the query — while a BM25-style lexical score treats the literal, rare token "E204" as carrying enormous weight (a high inverse-document-frequency term that appears in exactly one of the two documents), scoring Document A far above Document B, not narrowly above it. The dense model isn't "wrong" in any deep sense — both documents genuinely are about the same general topic — but the query needed the *specific* code, and a retrieval system relying on semantic similarity alone offers only a thin, unreliable margin between the document that actually answers the question and one that merely resembles it topically.

| Query or content shape | Favors | Why |
|---|---|---|
| "How do I get a refund" → doc titled "Return policy" | Semantic | No shared words, same meaning |
| `SKU-88213-BLK` | Lexical | Exact identifier; "close" is meaningless |
| "laptops under $500 that aren't for gaming" | Lexical / structured filter | Negation embeddings don't reliably encode |
| "explain why my deploy keeps failing" | Semantic | Vocabulary mismatch (user vs. engineering jargon) |
| Rare part number or newly coined product name | Lexical | Underrepresented in the embedding model's training data |
| "books with a similar vibe to Dune" | Semantic | Conceptual similarity, not shared vocabulary |
| Legal clause lookup requiring a human-auditable match | Lexical | Match must be literally explainable |
| Query mixing a product name with a descriptive need | Hybrid | Needs both the exact name and the conceptual intent |

That last row is the common case in practice, and it's why the hybrid search covered next isn't a compromise — a query like "wireless keyboard like the Logitech MX Keys but cheaper" needs both an exact anchor (the specific product being compared against) and a conceptual one (cheaper, similar category), and neither retrieval mode alone reliably serves it.

---

## Vector databases and ANN indexes

Once you have embeddings, the naive way to search is to compare the query vector against every vector in the corpus and keep the closest ones — exact nearest-neighbor search. That's correct and simple, and it's also the first thing you have to abandon once the corpus passes a few hundred thousand vectors, because comparing against everything doesn't scale to production latency budgets. Vector databases exist to answer the same question approximately, thousands of times faster, by building an index that lets you avoid looking at most of the data.

Three index families come up constantly in practice, and each makes a different trade between recall, latency, and memory.

**HNSW** (hierarchical navigable small-world graphs) builds a multi-layer graph where the top layers are sparse and let you take long jumps across the space, and lower layers are dense and let you refine locally — search starts at the top and greedily descends, hopping toward whichever neighbor looks closer to the query, until it settles at the bottom layer. It gives excellent recall and latency but is memory-hungry, because it keeps the graph and (usually) the full vectors in RAM. Its key tuning knobs are `M` (connections per node — higher means better recall at the cost of memory), `efConstruction` (how thorough the search is while building the graph — higher means a better graph but slower builds), and `efSearch` (how thorough the search is at query time — the one knob you can turn live, without rebuilding, to trade recall against latency).

```mermaid
flowchart TD
    subgraph L2["Layer 2 (sparse — long jumps)"]
        A2((A)) --- B2((D))
    end
    subgraph L1["Layer 1 (medium density)"]
        A1((A)) --- C1((C))
        C1 --- B1((D))
        C1 --- E1((F))
    end
    subgraph L0["Layer 0 (dense — every point, local refinement)"]
        A0((A)) --- G0((B))
        G0 --- C0((C))
        C0 --- H0((E))
        H0 --- B0((D))
        C0 --- I0((F))
        I0 --- B0
    end
    Q["Query vector enters here"] -.-> A2
    A2 -. "descend" .-> A1
    A1 -. "descend" .-> A0
    A0 -. "greedy hop toward query" .-> G0
    G0 -.-> C0
    C0 -.-> H0
    H0 -.-> B0
    B0 -.-> Result["Closest node found"]
```

The intuition worth being able to say out loud: it's a highway system. Layer 2 is the interstate — few on-ramps, but each hop covers a lot of ground. Layer 0 is neighborhood streets — every address exists there, but you only want to drive on them once you're already close to your destination. A search that started at street level would need far more hops to cross the same distance; starting at the highway and descending is what makes HNSW's search cost scale roughly with $\log N$ rather than with $N$, the same logarithmic behavior that makes any hierarchical structure — a binary search tree, a skip list — fast over large $N$.

**IVF+PQ** takes a different approach aimed at scale rather than raw speed. Inverted-file indexing (IVF) partitions the vector space into clusters with k-means and, at query time, only searches the `nprobe` clusters closest to the query — most of the corpus is never touched. Product quantization (PQ) then compresses each vector by splitting it into sub-vectors, quantizing each sub-vector against a small codebook, and storing compact codes instead of full floating-point vectors, cutting memory dramatically at the cost of some precision.

```mermaid
flowchart LR
    subgraph Step1["1. IVF: partition the space"]
        direction LR
        V["All vectors"] --> KM["k-means clustering<br/>into nlist cells"]
        KM --> P1(("Cell 1"))
        KM --> P2(("Cell 2"))
        KM --> P3(("Cell 3"))
        KM --> Pdots(("..."))
    end
    Query["Query vector"] --> Nearest["Find nprobe<br/>nearest cells"]
    Nearest --> P2
    Nearest --> P3
    subgraph Step2["2. PQ: compress vectors inside the visited cells"]
        direction LR
        FullVec["Full vector<br/>768 floats (3072 bytes)"] --> Split["Split into m<br/>sub-vectors"]
        Split --> Code["Look up nearest<br/>codebook centroid<br/>per sub-vector"]
        Code --> Compressed["Compact code<br/>e.g. 96 bytes"]
    end
    P2 --> Compressed
    P3 --> Compressed
```

The compression math behind PQ is worth being able to derive, not just cite, because "cutting memory dramatically" means something specific and computable. Say each vector has $d = 768$ dimensions stored as 32-bit floats: the uncompressed size is $768 \times 4 = 3{,}072$ bytes per vector. PQ splits each vector into $m$ sub-vectors (a common choice is $m = 96$, so each sub-vector covers $768/96 = 8$ dimensions) and replaces each sub-vector with the ID of its nearest codebook centroid, using $b$ bits per code (commonly $b = 8$, i.e. a codebook of $2^8 = 256$ centroids per sub-vector). The compressed size per vector is:

$$
\text{compressed bytes} = \frac{m \times b}{8} = \frac{96 \times 8}{8} = 96 \text{ bytes}
$$

That's a compression ratio of $3{,}072 / 96 = 32\times$ — a corpus that needed 3TB of RAM to hold uncompressed now fits in roughly 96GB, which is the concrete reason IVF+PQ is what lets a single machine hold billions of vectors, at the price of lower recall than HNSW for the same latency, since reconstructing an approximate vector from centroid codes necessarily loses information the exact float values carried.

**DiskANN** targets the case where the index simply doesn't fit in RAM and you don't want to pay for a cluster big enough to hold it. It's a graph-based structure like HNSW but engineered to live mostly on disk, trading some latency for a much smaller memory footprint, and it's the reason billion-scale, high-recall vector search is achievable on modest hardware.

Two operational problems sit underneath all three and are what separate people who've read about vector databases from people who've run one in production. The first is **metadata filtering**: as soon as a query also has to satisfy a hard condition (this tenant, this product category, this date range), the graph-traversal assumption behind ANN recall guarantees breaks.

```mermaid
flowchart TB
    subgraph PostFilter["Post-filtering — retrieve then discard"]
        direction TB
        A1["ANN search returns<br/>top 10 nearest vectors"] --> B1["Apply filter:<br/>tenant = 'acme'"]
        B1 --> C1["Only 1 of 10 matches<br/>→ starved result set"]
    end
    subgraph PreFilter["Pre-filtering — restrict then search"]
        direction TB
        A2["Restrict graph to vectors<br/>where tenant = 'acme'"] --> B2["Try to traverse HNSW<br/>within that subset"]
        B2 --> C2["Matching subgraph may be<br/>disconnected → search stalls,<br/>never reaches the good nodes"]
    end
```

Post-filtering top-k results can leave you with too few after discarding non-matches, as shown on the left — you asked for 10 and a selective filter leaves you with 1. Pre-filtering, on the right, can leave the traversal unable to reach the matching subgraph at all, because HNSW's greedy search relies on a connected path through the *whole* graph, and restricting to a filtered subset can sever that path even when matching points genuinely exist. The practical fixes are partitioning by the filter when it's low-cardinality (per-tenant indexes, for instance, which also give you isolation as a side benefit), filtering during traversal when the engine supports it natively (visiting the full graph but skipping non-matching candidates without breaking the path — the same idea Weaviate's ACORN and Qdrant's filterable HNSW apply, described in more detail below), or deliberately over-retrieving and filtering after while accepting the extra cost.

Beyond that mechanical failure mode, a handful of concrete precautions separate a metadata-filtering design that holds up in production from one that quietly loses recall as soon as real traffic hits it:

- **Recall is a function of filter selectivity, not a fixed property of the index.** An index that measures 95% recall in an unfiltered benchmark can drop far below that the moment queries carry a selective filter, because the effective search space shrinks in exactly the way the diagram above shows. This means offline evaluation (recall@k, nDCG, covered later in this chapter) has to be measured *under the same filter distribution production traffic will actually carry* — a benchmark run without filters tells you almost nothing about filtered performance, and the gap between the two is easy to miss until it shows up as a live incident.
- **A starved result set needs explicit handling, not silent failure.** When a filter is selective enough that fewer than $k$ results survive, the system needs a defined behavior — retry with a wider search budget (a higher `efSearch`/`ef`, or pgvector's iterative index scans, which automate exactly this), fall back to an exact brute-force scan over the filtered subset when that subset is small enough to make brute force cheap, or explicitly return fewer results rather than silently padding with irrelevant ones. Treating a starved result as a normal-looking response that merely has fewer items is how this failure mode goes unnoticed until a user reports "search stopped finding things."
- **Filter cardinality should drive the architecture decision, not an afterthought.** Low-cardinality filters (tenant ID, a handful of fixed categories) are cheap to solve by partitioning into separate indexes or shards, one per value, which sidesteps the filtered-ANN problem entirely by never mixing non-matching vectors into the same graph. High-cardinality or continuous filters (arbitrary date ranges, free-text tags, price ranges) can't be partitioned that way, since you'd need a near-infinite number of partitions — those need genuine traversal-aware filtering (Weaviate's ACORN, Qdrant's filterable HNSW) or have to accept the over-fetch-and-discard cost.
- **Adding a filterable field after the index is built is not free.** Retrofitting filter-awareness onto an already-built HNSW graph typically means a full rebuild — measured at several times the original build time in Qdrant's own published benchmarks — so which fields need to be filterable is a decision worth making at design time, not something to patch in once a product requirement appears.
- **Metadata freshness has to track the source of truth independently of the vector's own freshness.** A stale *vector* (the document changed, the embedding didn't) is a relevance-quality problem. A stale metadata field feeding a *security* filter — a revoked permission, a tenant reassignment — is a security incident the moment it's stale, and needs its own propagation guarantee that's at least as fast as the filter is enforced, regardless of how often the surrounding content gets fully re-embedded and re-indexed.
- **Hard filters and soft ranking signals must never share a code path.** A tenant or permission filter has to be an unconditional gate enforced at the index or retrieval layer — never a ranking boost that a sufficiently confident relevance score could override, for exactly the reason the permission-aware retrieval diagram later in this chapter makes explicit. A business-driven filter like "in stock" can reasonably be a *soft* signal folded into ranking (via the learning-to-rank approach covered later) instead of a hard exclude, since showing a slightly-stale result there is a quality issue, not a breach. Conflating the two — implementing a security boundary with the same soft, overridable mechanism you'd use to nudge a ranking — is the single most common mistake in systems that treat "filtering" as one undifferentiated feature instead of two different problems that happen to share a query parameter.

The second problem is **updates and deletes**: HNSW graphs don't support cheap real deletion, so deleted vectors are typically tombstoned — marked but left in place, still consuming memory and still degrading traversal quality as churn accumulates — which is why production systems commonly run a large, mostly-static base index alongside a small, frequently-rebuilt delta index for recent changes, merging periodically. It's the same pattern log-structured merge trees have used for decades, applied to vectors instead of key-value pairs.

---

## The vector database landscape

The theory above is implemented by a genuinely varied set of products, and picking among them is a real architectural decision, not a formality — the options fall into three distinct categories that trade off differently.

**Purpose-built vector databases** are systems designed from the ground up around vector search as the primary workload, with metadata filtering, multi-tenancy, and horizontal scaling built in rather than bolted on. **Pinecone** is a fully managed, serverless-by-default option that trades control for near-zero operational burden — you don't choose or tune the index algorithm at all, since Pinecone manages it internally; its older pod-based architecture, which exposed more manual control, is now legacy and no longer offered to new customers. **Weaviate** and **Qdrant** are open-source vector databases (each also offered as a managed cloud service) that expose more control over index parameters, support hybrid search natively, and are common choices when a team wants to self-host or avoid vendor lock-in. **Milvus**, and **Zilliz Cloud** as its managed counterpart, is built specifically for very large scale — billions of vectors — with a distributed architecture that separates storage from compute, and shows up most often in search infrastructure that outgrew a single-node setup. **Chroma** targets the other end of the spectrum: a lightweight, developer-friendly store aimed at prototyping and small-to-medium applications, often the first vector store a team reaches for before deciding whether they need something heavier.

**Vector search bolted onto general-purpose databases** is the second category, and it's grown fast because it lets a team avoid adding a new system to their stack at all. **pgvector** adds a vector column type and ANN indexing (both IVF-style and HNSW) directly to Postgres, which means vectors live next to your relational data and can be joined and filtered with ordinary SQL — the appeal is operational simplicity for teams already running Postgres, at some cost in raw ANN performance compared to a purpose-built engine at very large scale. **Elasticsearch** and **OpenSearch** added dense-vector fields and k-NN search on top of their existing inverted-index infrastructure, which makes them a natural fit when a team already runs one for lexical search and text analytics and wants hybrid search without operating a second system. **MongoDB Atlas Vector Search** and **Redis** (via its vector similarity module) follow the same logic for teams already standardized on those stores. The trade-off across this whole category is consistent: less new infrastructure to operate, at the cost of ANN performance and feature depth compared to a database built around vector search from day one.

**Vector search libraries**, as distinct from either category above, aren't databases at all — **FAISS** (from Meta) and **ScaNN** (from Google) are libraries you embed directly into your own service to build and query an in-process index, with no server, no network hop, and no built-in persistence, filtering, or multi-tenancy layer; you build that yourself around the library. They're the right choice when the corpus is static or rebuilt in batch, fits in the memory of the process that's serving queries, and doesn't need concurrent writers — common in offline pipelines, research, and single-tenant applications with modest scale — and the wrong choice the moment you need live updates, metadata filtering, or multiple services querying the same index concurrently.

The selection question worth asking before the technology question: do vectors need to live next to data you're already querying relationally (favor the bolt-on category), does the corpus genuinely reach a scale where distributed, purpose-built infrastructure pays for itself (favor Milvus/Zilliz or a managed serverless option), does the team want the fastest path to a working hybrid-search prototype with minimal operational surface (favor Weaviate, Qdrant, or Chroma depending on how much self-hosting the team wants), or is this an embedded, single-process, batch-rebuilt use case that doesn't need a database at all (favor FAISS or a library like it). Interviewers who ask "which vector database would you use" are almost always really asking which of these four questions you'd ask first — naming a product without naming the trade-off it resolves is the answer that sounds memorized rather than reasoned.

---

## Configuration knobs, database by database

Choosing a vector database is only the first decision; the parameters you set on it are what actually determine whether you get the recall and latency you designed for. What follows is deliberately specific — parameter names, current defaults, and version-gated features — because vague guidance like "tune the HNSW parameters" is exactly what separates someone who's read a comparison post from someone who's operated one of these systems in production. This entire landscape moves fast, faster than almost anything else in this book: treat every specific number and every "as of version X" claim below as something to re-verify against current docs before it goes into a production config or an interview answer, not as a fact to memorize and repeat.

**Pinecone** made serverless the default and, as of a 2025 change, the only option offered to new Standard and Enterprise customers — pod-based indexes, which exposed more manual control, still run for existing customers but aren't offered on new signups. The architectural consequence is that Pinecone doesn't expose HNSW-style knobs like `M` or `efSearch` at all: the index algorithm is managed internally, and the trade-off you're accepting is zero index tuning in exchange for zero index operations. What you configure instead is the request shape: metadata filters (`$eq`, `$gt`, `$in`, `$and`, `$or`, auto-indexed on upsert with no schema declaration needed, though nested JSON objects aren't supported and each record's metadata is capped around 40KB), and increasingly, retrieval composition rather than index internals — a single index can hold dense, sparse, and full-text (BM25-syntax) fields together, and a built-in cascading-retrieval pipeline can run dense retrieval, sparse retrieval, and reranking (via Cohere's rerank models or Pinecone's own reranker) as one call instead of three separately orchestrated ones. Multi-tenancy is handled through namespaces, created automatically on first upsert and documented to scale to millions of them. For workloads with predictable, high query volume, a newer option provisions dedicated hardware for the read path instead of relying on fully elastic serverless — the knob being turned there is cost predictability, not recall.

**Weaviate** exposes the HNSW parameters directly: `maxConnections` (default 64) and `efConstruction` (default 128) are fixed at build time — raising them later means reindexing — while `ef` is a live, per-query knob that can also be left on automatic rather than set as a fixed number. Weaviate also ships a **flat index**, brute-force with no graph, as a deliberate alternative to HNSW specifically meant to pair with quantization for collections with many small tenants, where building a full HNSW graph per tenant wastes memory on graph structure a small tenant doesn't need. On compression it supports four methods with genuinely different trade-offs: PQ (segment-based, roughly 24× compression, HNSW-only), BQ (roughly 32×, works on both HNSW and the flat index), SQ (needs a training set, HNSW-only), and the newest, RQ — rotational quantization — which needs no training phase at all and is the combination Weaviate now explicitly recommends for the many-small-tenants case, on both HNSW and flat. None of these are applied by default; compression is opt-in. For filtered search, Weaviate's current default strategy skips distance computation for non-matching points during graph traversal and multi-hops to reach the relevant part of the graph instead of pre-building filter-aware edges, aimed specifically at filters that don't correlate with vector similarity. Multi-tenancy is native and structurally different from most competitors: each tenant gets its own dedicated HNSW shard, so isolation comes from routing to the right shard rather than from a filter evaluated on every query.

**Qdrant** tunes the same three HNSW parameters under its own names — `m`, `ef_construct` (build-time, default 100), and query-time `ef` (defaults to `ef_construct` if left unset) — with a documented rule of thumb: keep all three low for speed, raise all three for recall. The gotcha worth knowing before it surprises you in production: Qdrant only builds an HNSW graph for a segment once that segment passes a size threshold (20,000 vectors by default), so a collection deliberately split into many small segments can silently fall back to brute-force search on every one of them without any error being raised. Qdrant supports four compression methods, and the newest applies a random-rotation pre-transform before compressing and defaults to roughly 8× compression with automatic rescoring against fuller-precision vectors — alongside older scalar (roughly 4×), product (k-means codebooks, up to 64×), and binary (roughly 32×, with newer sub-2-bit variants for distributions that don't compress cleanly to a single bit per component) methods. Its answer to filtered search is building the payload index *before* the vector index, which embeds extra graph edges connecting points that share a filter value directly into the HNSW graph — effective, but retrofitting it onto an already-built collection means a full reindex, measured at several times the original build time in Qdrant's own published benchmarks. Multi-tenancy is a single collection partitioned by a payload field marked as the tenant key, with a tiered variant for scale: small tenants share shards, large ones get promoted to dedicated shards.

**Milvus**, and Zilliz Cloud as its managed form, runs on an internal engine that combines FAISS-style index construction with a modified HNSW implementation, and exposes by far the largest index selection of any system here: exact flat search, IVF variants tuned via `nlist`/`nprobe` (plain, scalar-quantized, and product-quantized), HNSW with its usual `M`/`efConstruction`/`ef`, quantized HNSW variants that layer compression onto the graph and add a re-ranking pass against higher-precision vectors to recover accuracy lost to compression, dedicated binary and sparse-vector index types, and GPU-backed indexes for workloads where the extra hardware is worth the throughput. Two things distinguish Milvus operationally from the rest of this list. First, **partitions** let you split a collection along a business key — tenant, date range — to prune the search space structurally, similar in spirit to per-tenant sharding elsewhere. Second, and unusual among vector databases, Milvus exposes **tunable consistency levels** — from strongest (always the latest write visible) to eventual (no ordering guarantee, lowest latency) — a distributed-systems knob most vector databases don't surface at all, letting you trade how quickly a write becomes visible to reads against query latency, per collection or even per query. Recent versions also added a native BM25-scored sparse-vector field, so hybrid dense-plus-lexical search no longer requires bolting on a separate lexical search engine alongside it.

**Chroma** keeps configuration deliberately minimal. Single-node deployments run HNSW through a forked implementation of the standard hnswlib library, tunable via collection metadata (`ef_construction`, `ef_search`, and `max_neighbors` for `M`, all defaulting to modest values suited to prototyping scale), while Chroma's distributed and cloud offering switches to a different graph algorithm entirely, with parameters that aren't exposed for customization at all. The more consequential choice with Chroma is usually the client mode rather than index tuning: an ephemeral in-memory client for testing, a persistent single-process client, an HTTP client that talks to a separately run server (the shape you actually want once more than one process needs to query the same collection), and a managed cloud client — a progression that tracks a project's path from notebook to production more closely than it tracks index sophistication.

**FAISS**, as a library rather than a database, hands you index types directly — exact flat search, IVF-based indexes (optionally with product quantization layered on top), and HNSW — but also hands you the operational responsibility a managed database would otherwise absorb. The detail that catches people who've only used FAISS in a notebook: any IVF-based index has to be **trained** before vectors are added, meaning a representative sample runs through k-means, or through codebook training for the quantized variants, to fix the cluster centroids the index will route new vectors against. Those centroids don't update as more data arrives, so a corpus whose distribution drifts meaningfully from what it was trained on doesn't degrade gracefully — it needs periodic retraining and a rebuild, not just continued inserts, which is exactly the kind of maintenance a purpose-built vector database would normally handle for you invisibly. **ScaNN**, Google's comparable library, takes a different mathematical approach to the same compression problem: rather than product quantization's objective of minimizing quantization error uniformly in every direction, it uses **anisotropic vector quantization**, which penalizes error in the direction parallel to the original vector more heavily than error orthogonal to it — because for inner-product-based similarity, parallel error distorts the similarity score far more than orthogonal error does, so at the same compression ratio ScaNN preserves ranking quality better for exactly the similarity metric most embedding-based search relies on.

**pgvector** supports both IVFFlat and HNSW as index types on a vector column (or a half-precision variant of it for roughly half the memory), with the now-familiar HNSW parameters — `m` (default 16), `ef_construction` (default 64) at build time, and a session-settable `ef_search` (default 40) at query time — alongside IVFFlat's `lists` (build-time; a common rule of thumb is roughly rows divided by a thousand) and `probes` (query-time). Because it lives inside Postgres, distance is just an operator — one for Euclidean distance, one for inner product, one for cosine, plus operators for L1 distance and for Hamming and Jaccard distance on bit vectors — which is what makes joining a vector similarity condition against ordinary relational filters syntactically trivial, the appeal of the whole bolt-on category distilled into one line of SQL. Its most useful recent addition directly targets the filtered-ANN problem covered earlier in this chapter: **iterative index scans** automatically widen the scan when a filter has left too few results, rather than requiring the application to over-fetch and retry manually — a direct, built-in answer to a problem most systems still leave to the application layer.

**Elasticsearch** configures vector fields through mapping options — a similarity function (cosine by default, or Euclidean, or dot product) and an index-options type that has been the fastest-moving part of this whole landscape: plain HNSW (`m: 16`, `ef_construction: 100` by default), scalar-quantized variants, and newer binary-quantization variants that cut disk overhead for the quantized copy from roughly a quarter of the original size down to a few percent, at the cost of needing to keep a higher-precision copy alongside it for reordering. The recommended default index type has changed release over release as these quantization schemes matured, which is exactly the kind of specific version detail this book warns you to re-verify rather than memorize. Hybrid search runs through a retriever composition: a lexical (BM25) retriever and a vector retriever combined under an RRF retriever, tuned by how large a window of candidates from each side to fuse and how much weight rank position carries, with no manual score normalization needed since RRF works on rank rather than raw score. **OpenSearch**, which forked from the same lineage, offers a genuine choice of underlying engine for its vector search — one built on Faiss (recommended for most new workloads, and the only one of the three offering built-in quantization), one built on Lucene (tightest integration with OpenSearch's own filtering and segment merging), and an older one built on NMSLIB (HNSW-only, now deprecated) — an engine choice that doesn't exist as a decision point in Elasticsearch itself. One subtlety worth knowing if you're debugging recall: OpenSearch's Lucene-backed engine ignores a configured query-time candidate-list size entirely and dynamically sets it equal to the number of results requested, while the other engines respect it as set. OpenSearch's hybrid search also offers a real choice Elasticsearch's RRF-only approach doesn't: score normalization (min-max scaling that preserves the margin between scores) as an alternative to RRF's purely rank-based fusion, chosen depending on whether the actual size of the score gaps between results carries information worth keeping.

**MongoDB Atlas Vector Search** runs HNSW under the hood via Lucene, configured mostly through the index definition — dimensionality, a similarity function, and an optional quantization mode — rather than through low-level graph parameters; Atlas doesn't expose the graph's connectivity or build-time search breadth directly. The query-time knob that matters is how many candidates the ANN search evaluates before returning the top results — the same recall/latency trade-off as `ef` elsewhere, just named and exposed differently — plus a flag that, when set, discards approximate search entirely and forces brute-force exact nearest-neighbor search, useful for small collections or for generating ground truth to measure the approximate path's recall against.

**Redis**, through its current query engine (the successor to the older RediSearch module), supports an exact flat index (recommended only below roughly 50,000 vectors), HNSW with the standard `M` (default 16) and `EF_CONSTRUCTION` (default 200) at build time and `EF_RUNTIME` (default 10) at query time, and a newer index type built on a different graph-construction algorithm than HNSW. That newer index's real draw is a pair of compression schemes reporting substantial memory savings, roughly a quarter to seven-eighths depending on configuration, at comparable recall to standard HNSW — with an important caveat for anyone reading marketing material rather than the fine print: those specific compression optimizations are tied to a particular hardware platform and aren't available in every deployment configuration, which is exactly the kind of detail worth confirming against your actual deployment target before it becomes a design assumption.

---

## Chunking: preparing documents for retrieval

Every section above assumes documents already exist as retrievable units, but almost nothing you index is naturally the right size — a legal contract, a wiki page, or a codebase file is too large to embed as one vector without losing precision (a single embedding for a 20-page document is a blurry average of everything in it), and too large to hand a language model in full for every query. **Chunking** is the step that splits source documents into smaller, retrievable pieces before indexing, and it is one of the highest-leverage decisions in the whole pipeline, because a bad chunk boundary can make a technically correct retriever fail: cut a table in half, split a claim from the sentence that qualifies it, or separate a heading from the paragraph it introduces, and no amount of downstream ranking sophistication recovers what was lost.

**Fixed-size chunking** — splitting every *n* tokens or characters, usually with some overlap between consecutive chunks so a fact sitting on a boundary still appears whole in at least one chunk — is the simplest approach and a reasonable default when the corpus has no reliable structure to exploit. **Structure-aware chunking** splits along the document's own boundaries instead — headings, paragraphs, list items, function or class definitions in code — which keeps semantically coherent units intact at the cost of producing chunks of uneven size. **Semantic chunking** goes further and uses embedding similarity between adjacent sentences to decide where topic shifts actually occur, placing boundaries at those shifts rather than at a fixed token count, which produces the most coherent chunks but costs an embedding pass over the document just to decide how to cut it.

A separate and often more consequential decision than the splitting method itself is **what context a chunk retains when it's retrieved in isolation**. A chunk that reads "it increased by 12% year over year" is useless without knowing what "it" refers to or which year, so production systems commonly prepend a short summary of the parent document, the section heading, or a one-line auto-generated context statement to each chunk before embedding it — sometimes called contextual retrieval — specifically so a chunk still makes sense stripped of its surrounding document. The chunk size itself is a real trade-off, not a fixed best practice: smaller chunks retrieve more precisely (less irrelevant material dilutes the match) but lose surrounding context that a bigger chunk would have preserved, and the right size is a property of the corpus and the query distribution, tuned by measuring retrieval quality directly rather than copied from a tutorial's default.

A concrete example of the boundary problem, and of contextual retrieval fixing it, makes this easier to hold onto. Take a section of a company's Q3 earnings document:

```
Revenue reached $42M in the quarter, driven primarily by expansion
in the enterprise segment. Operating margin held at 18%. This
represented a 12% increase year over year, ahead of guidance.
```

A naive fixed-size splitter cutting every 20 words with no regard for sentence boundaries might produce:

```
Chunk A: "Revenue reached $42M in the quarter, driven primarily by
          expansion in the enterprise segment. Operating margin held
          at 18%. This represented a 12%"
Chunk B: "increase year over year, ahead of guidance."
```

A query asking "what was the year-over-year increase" embeds closest to chunk B — and chunk B, alone, says only "increase year over year, ahead of guidance," with no number and no subject. The fact the user wanted is split across the boundary. Contextual retrieval addresses exactly this by prepending a short generated statement to chunk B before it's embedded and stored — something like *"This chunk is from Acme Corp's Q3 earnings report, discussing revenue growth."* — which doesn't fix the missing number, but a structure-aware or overlap-based split that kept the full sentence ("This represented a 12% increase year over year") intact in one chunk would have. This is why the splitting method and the context-retention step are described as two separate decisions above: one prevents the fact from being severed in the first place, the other makes a chunk interpretable even when some severing is unavoidable.

---

## Hybrid search: combining lexical and semantic

The previous section laid out why semantic and lexical retrieval fail on opposite, predictable query shapes — semantic search blind to exact identifiers and negation, lexical search blind to paraphrase and vocabulary mismatch. **Hybrid search** exists because most real query distributions contain both shapes, often within the same session and sometimes within the same query, so picking one mode as "the" retrieval strategy means accepting a fixed, known category of misses. Classic lexical retrieval is typified by **BM25**: excellent at exact term matches, indifferent to synonyms and paraphrase.

BM25 scores a document $D$ against a query $Q$ by summing, over each query term $q_i$, how much that term's frequency in this specific document is worth, adjusted for how rare the term is overall and how long the document is:

$$
\text{BM25}(D, Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot \left(1 - b + b \cdot \dfrac{|D|}{\text{avgdl}}\right)}
$$

Reading each piece: $f(q_i, D)$ is how many times term $q_i$ appears in document $D$; $\text{IDF}(q_i)$ (inverse document frequency) is large for rare terms and small for common ones, so matching "furosemide" counts for far more than matching "the"; $|D|/\text{avgdl}$ compares this document's length to the corpus average, so a long document doesn't win purely by containing more words; and $k_1$ (commonly around 1.2–2.0) and $b$ (commonly around 0.75) control, respectively, how quickly additional occurrences of a term stop adding score (saturation — the fifth occurrence of a word barely adds more than the fourth did) and how strongly document length is penalized. The saturation behavior is the detail worth being able to explain: a document that says "return policy" once is judged nearly as relevant, for that term, as one that repeats it ten times — the score curve flattens quickly, which is exactly the intended behavior, since ten repetitions of a term rarely means a document is ten times more relevant to it, and without that saturation term BM25's ancestor (plain term frequency scoring) was easy to game by repetition.

**Hybrid search** runs both retrieval methods against the same query and combines their results, because their failure modes barely overlap. A common way to combine them without needing to calibrate two different, incomparable similarity scores against each other is **Reciprocal Rank Fusion (RRF)**: rather than blending raw scores, RRF looks at each document's *rank* in each result list and gives it a score of

$$
\text{RRF}(d) = \sum_{r \in \text{rankings}} \frac{1}{k + \text{rank}_r(d)}
$$

summed across every ranked list $d$ appears in, where $\text{rank}_r(d)$ is $d$'s position in ranking $r$ (1st, 2nd, 3rd...) and $k$ is a small constant (commonly 60) that softens the impact of very top ranks so one list can't dominate purely by putting something at position 1. A document that ranks well in either list contributes meaningfully, and a document that ranks well in both dominates, with no need to normalize scores onto a common scale — which is the whole point, since a BM25 score and a cosine similarity score aren't measured in comparable units to begin with.

A worked example makes the fusion concrete. Say a query returns these two independently-ranked lists:

| Rank | Dense (vector) results | Lexical (BM25) results |
|---|---|---|
| 1 | Doc B | Doc A |
| 2 | Doc A | Doc C |
| 3 | Doc D | Doc B |

With $k = 60$, Doc A's RRF score is its contribution from each list it appears in: rank 2 in dense ($1/(60+2) = 1/62 \approx 0.0161$) plus rank 1 in lexical ($1/(60+1) = 1/61 \approx 0.0164$), for a total of about $0.0325$. Doc B scores rank 1 in dense ($1/61 \approx 0.0164$) plus rank 3 in lexical ($1/63 \approx 0.0159$), for about $0.0323$ — essentially tied with Doc A, because each ranked highly in one list and reasonably in the other. Doc C, appearing only in the lexical list at rank 2, scores just $1/62 \approx 0.0161$ — roughly half of A or B's combined score, correctly reflecting that a single moderate placement is weaker evidence than two independent, converging signals. Doc D, appearing only in dense at rank 3, scores similarly low. The fused ranking becomes A, B, C, D (A and B essentially tied, both far ahead of documents that only one retriever found) — which is exactly the property that makes RRF useful: agreement between two independent, differently-biased retrievers is treated as stronger evidence than either retriever's raw confidence.

```mermaid
flowchart LR
    Q["User query"] --> Dense["Dense retriever<br/>(embeddings + ANN index)"]
    Q --> Sparse["Lexical retriever<br/>(BM25 / inverted index)"]
    Dense --> RankD["Ranked list A<br/>(by cosine similarity)"]
    Sparse --> RankS["Ranked list B<br/>(by BM25 score)"]
    RankD --> Fuse["Reciprocal Rank Fusion<br/>combine by rank, not raw score"]
    RankS --> Fuse
    Fuse --> Top["Fused top-k candidates"]
    Top --> Rerank["Cross-encoder reranker<br/>(see next section)"]
    Rerank --> Final["Final ranked results"]
```

RRF is the standard fusion mechanism, but it isn't the only shape this combination can take, and a lesser-known alternative — called a **wormhole vector** — is worth knowing because it solves a problem RRF structurally can't: connecting retrieval spaces that don't produce comparable rankings for the same query at all. RRF fuses two *rankings of the same query*; a wormhole vector instead uses the *documents* one space retrieves to construct a brand-new query in a completely different space. The general recipe is four steps: query a source space, take its top-K retrieved documents, look up those same documents' representations in a target space and pool them (typically a normalized average) into a single "wormhole vector," then use that pooled vector as the query against the target space. Querying in the lexical space and wormholing into the dense space is the easy direction — average the embeddings of the keyword-matched documents to get a "concept centroid" in embedding space — while going the other way, deriving a keyword query that explains a given dense vector, is a genuinely harder inverse problem, since it means turning a float array back into words rather than the reverse.

What makes this more than a hybrid-search variant is that the technique isn't limited to two spaces. A **behavioral space** — the same collaborative-filtering / matrix-factorization latent space behind the personalization mechanics covered later in this chapter, built from user clicks and purchases rather than from text at all — can serve as a source or target space exactly like the lexical and dense ones, and the traversal is explicitly **composable across all three**: a dense → behavioral → sparse chain, for instance, starts from a semantically-similar set of documents, pools their behavioral embeddings to find what users who engaged with *those* documents also tended to engage with, and surfaces keyword concepts describing that behaviorally-adjacent cluster — a path RRF has no mechanism to express at all, since it was never designed to fuse a ranking against a signal that isn't itself a per-query ranking. This is also where the earlier explainability point actually comes from: because each hop's intermediate result is a cluster of real, inspectable documents rather than an opaque score, a system built this way can extract the keywords or attributes that define any given cluster along the chain, offering a human-readable account of *why* a result surfaced that a raw similarity number never provides. It's a niche technique next to RRF's ubiquity, but a genuinely different tool — worth reaching for specifically when a corpus has more than text, and the connections worth surfacing live in how users behaved rather than in what any document says.

```mermaid
flowchart LR
    Q["Query:\n'wireless keyboard'"] --> S1

    subgraph Sparse["Sparse space (BM25)"]
        S1(("keyword-matched\ndocs"))
    end
    subgraph Dense["Dense space (embeddings)"]
        D1(("pooled\nwormhole vector"))
        D2(("semantically similar\ndocs"))
    end
    subgraph Behavioral["Behavioral space\n(collaborative filtering)"]
        B1(("pooled\nwormhole vector"))
        B2(("behaviorally adjacent\ndocs"))
    end

    S1 -->|"pool top-K docs'\ndense embeddings"| D1
    D1 --> D2
    D2 -->|"pool top-K docs'\nbehavioral vectors"| B1
    B1 --> B2
    B2 --> R["Result: a product with no\ntextual overlap with the query,\nsurfaced because users who\nengaged with the dense-space\nmatches also engaged with it"]
```

Each arrow into a new subgraph is one hop — pool, then re-query — and the chain only needs to stop when the last space queried is the one you actually want results from; nothing requires visiting all three, and nothing requires stopping at three.

Everything above describes a fixed, designer-chosen traversal. There's nothing stopping the same mechanism from being exposed as tools an **agent** calls mid-reasoning instead, choosing when and where to hop the way it already chooses when to search at all in the agentic search section below. A few concrete tools this unlocks:

- **`explore_neighbors(doc_ids, target_space)`** — the hop itself, exposed directly: "here are some documents, show me what's nearby in a different space." An agent whose text search came back thin or off-topic gets a fourth reformulation option beyond rewriting, expanding, or decomposing the query, covered earlier in this chapter — pivoting to an entirely different signal space instead of rephrasing the same one.
- **`explain_cluster(vector_or_docs)`** — since every hop's intermediate result is a cluster of real documents, an agent can extract the keywords or attributes that define it and use that as a human-readable justification instead of a cosine similarity number, feeding directly into the retrieve-and-revise attribution pattern covered in the agentic search section: a citation trail that says *why* a result is connected, hop by hop, rather than just that it scored well.
- **`bridge_to_behavioral(doc_ids)`** — a discovery tool specifically for surfacing what's behaviorally adjacent rather than textually similar, useful for a research agent that suspects the answer isn't in what the corpus *says* but in how people actually engaged with it.
- **Seeding graph traversal from a wormhole hop** — combined with the knowledge-graph retrieval covered earlier, a behavioral-space hop can surface candidate entities to seed a graph traversal from, which matters whenever the agent has a vague intent but no explicit entity name to start a graph walk from.

The same design discipline that applies to any agentic loop applies here without exception: letting an agent chain hops freely is exactly the unbounded-loop risk covered in the failure-modes section later in this chapter, so a tool like this needs the same hard iteration cap and the same explicit "give up and say so" path as any other tool call in the loop, not a special exemption because the underlying mechanism is elegant.

A middle path between pure sparse and pure dense retrieval is **learned sparse retrieval** (the SPLADE family is the usual reference point), which uses a language model to expand a document into a weighted bag of vocabulary terms — including terms that don't literally appear in the text but are strongly implied by it — and then searches that expanded representation with the same inverted-index machinery BM25 uses. It captures some of the "meaning beyond exact words" benefit of dense embeddings while staying inside an infrastructure stack that's cheap, mature, and easy to filter and update.

The rule of thumb worth carrying into any design conversation: if your query distribution includes both natural-language questions and exact-identifier lookups — which almost every real product does — plan for hybrid from the start rather than treating it as an optimization to bolt on later, because it changes your indexing pipeline, not just your ranking.

---

## Knowledge graphs and GraphRAG: retrieval beyond vectors

Everything covered so far treats a corpus as an unstructured pile of chunks, connected only by whatever similarity a vector index or a lexical index can compute between them at query time. **Knowledge graphs** start from a different premise: extract entities (people, products, companies, concepts) and the relationships between them from the corpus ahead of time, and store that structure explicitly as a graph — nodes for entities, edges for relationships — instead of relying on an embedding to implicitly capture that a document is *about* a particular entity connected to other entities.

```mermaid
flowchart LR
    subgraph Corpus["Corpus (ingestion time)"]
        Doc1["'Acme acquired\nBrightCo in 2023'"]
        Doc2["'BrightCo's CEO\nis Jane Kim'"]
    end
    Doc1 -->|"LLM entity/relationship\nextraction"| G
    Doc2 -->|"LLM entity/relationship\nextraction"| G
    subgraph G["Knowledge graph"]
        Acme((Acme)) -- "acquired (2023)" --> BrightCo((BrightCo))
        BrightCo -- "has CEO" --> Jane((Jane Kim))
    end
    Q["Query: 'who leads the company\nAcme acquired in 2023?'"] --> T["Traverse: Acme --acquired--> BrightCo\n--has CEO--> Jane Kim"]
    G -.-> T
    T --> A["Answer: Jane Kim\n(two-hop traversal, no separate\nvector searches needed)"]
```

**GraphRAG** is retrieval built on top of that structure instead of, or alongside, a vector index. Rather than embedding a query and finding nearby chunks, a graph-based retrieval step traverses explicit edges — starting from an entity mentioned in the query, walking to directly connected entities, and pulling in whatever facts or documents are attached to nodes along that path. This is a natural fit for exactly the multi-hop questions covered in the agentic search section below: "who currently leads the company that acquired our biggest 2023 competitor" is, in graph terms, a two-hop traversal (competitor → acquirer → acquirer's current CEO), and a graph that already has those relationships extracted and stored answers it with a direct traversal instead of needing an agent to reason through and issue two separate, independently-planned vector searches. The trade-off is upfront cost: building the graph requires an entity-and-relationship extraction pass over the whole corpus (commonly an LLM call per document at ingestion time), which is expensive and has to be kept in sync as the corpus changes, in exchange for retrieval that can answer relational questions vector similarity structurally can't, since "how are these two entities connected" isn't a question embedding proximity was ever designed to answer.

A related, older idea worth knowing under its own name is the **semantic knowledge graph**: instead of extracting relationships with an LLM, build the graph directly from co-occurrence statistics already present in the search index itself — two terms that appear together in the same documents far more often than chance would predict get an edge between them, weighted by that excess co-occurrence. This gives a cheap, corpus-derived way to do query expansion and disambiguation — surfacing that "jaguar" co-occurs heavily with rainforest and wildlife terms in one cluster of documents and separately with engine and dealership terms in another, letting a system detect that the query is ambiguous between two senses — without needing an LLM extraction pass, at the cost of the relationships being statistical associations rather than the explicit, labeled semantic relationships an LLM-extracted graph produces.

In practice, GraphRAG and vector-based retrieval aren't mutually exclusive: a common architecture uses vector or hybrid search for the broad "what's roughly relevant here" pass and graph traversal for the specific relational hops a question requires, choosing between them — or combining both in the same answer — based on whether the query's structure reads as relational (how do two things connect) or purely topical (what does the corpus say about one thing).

---

## Making retrieval smarter before you search

A large share of retrieval failures never make it to the ranking stage — they happen because the query handed to the retriever wasn't the right query. **Query understanding** is the layer that fixes this before search runs at all.

**Query rewriting** takes the user's raw input and reformulates it into something more retrievable — expanding an abbreviation, resolving a pronoun against conversation history ("what about the enterprise tier?" needs to become a self-contained query once you know what "enterprise tier" refers to), or simplifying a rambling question into its retrievable core. **Query expansion** adds related terms or phrasings to increase the chance of matching relevant documents that use different words for the same concept. **HyDE** (Hypothetical Document Embeddings) is a specific and slightly counterintuitive trick worth knowing: instead of embedding the user's question directly, you ask a language model to write a hypothetical answer to it, and embed *that* — the reasoning being that an answer-shaped piece of text is closer, in embedding space, to the answer-shaped documents you're trying to retrieve than a question-shaped query is.

```mermaid
flowchart LR
    Q["User query:<br/>'why does chunking<br/>hurt retrieval?'"] --> LLM["LLM writes a plausible-looking<br/>hypothetical answer<br/>(not fact-checked, never shown<br/>to the user)"]
    LLM --> H["Hypothetical answer text:<br/>'Chunking hurts retrieval<br/>when a boundary splits a<br/>fact from its context...'"]
    H --> Enc["Embed the hypothetical<br/>answer, not the question"]
    Enc --> Search["Search the index with<br/>that embedding"]
    Search --> Real["Real documents retrieved —<br/>closer in embedding space to an<br/>answer-shaped hypothetical text<br/>than to a question-shaped query"]
```

The reason this works despite the hypothetical answer being potentially wrong in its specifics: retrieval only needs the *embedding* of the hypothetical answer to land near the right real documents, not the answer's content to be true. A question ("why does chunking hurt retrieval?") and its answer live in different regions of embedding space almost by construction — questions are phrased as questions, answers as statements — while two answers to the same question, even an invented one and a real one, tend to use similar vocabulary and phrasing and land close together.

Before any of rewriting, expansion, or decomposition runs, some systems first classify what *kind* of query they're looking at. **Query intent classification** routes a navigational query ("acme support login page") differently from an informational one ("how does acme handle refunds") or a transactional one ("cancel my acme subscription"), since each benefits from a different retrieval strategy and sometimes a different downstream action entirely, not just different search terms. A related but distinct problem is **disambiguation**: a single term can refer to entirely different things depending on context — "jaguar" the animal, the car brand, or an old operating system release — and a query that doesn't specify which meaning it wants is inherently ambiguous until the system either infers the intended sense from context (the user's session history, previously viewed documents) or asks a clarifying question rather than guessing. Both are variants of query understanding, but worth naming separately from rewriting and expansion because the fix is different in kind: rewriting and expansion assume the query's *meaning* is already clear and only its *wording* is a poor match for the corpus, while disambiguation exists precisely because the meaning itself hasn't been resolved yet.

Classifying a query against a real taxonomy runs into a practical wall once that taxonomy gets large: a category tree with thousands of leaf nodes doesn't fit in a prompt, so asking a model to pick "the correct category from this list" stops being feasible well before the taxonomy is large enough to matter. A workable pattern for exactly this case is to let the model **hallucinate first, then resolve**: ask it to freely generate its best-guess category label in natural language without ever seeing the real taxonomy, then take that hallucinated label, embed it, and look up its nearest neighbor among the real taxonomy's embedded category names. The hallucinated label doesn't need to be a real category — it only needs to be semantically close to whichever real category actually applies, which a language model is good at even when it can't be shown the full option list to choose from directly, turning an intractable large-taxonomy classification problem into an ordinary nearest-neighbor lookup over a small, precomputed set of category embeddings.

A further step past classifying intent is **semantic parsing**: converting the query into a structured representation — a set of typed slots ("brand: Acme," "category: laptops," "price: under $500") or a formal query against a structured source, rather than free text handed to a retriever at all. This matters whenever part of the answer lives in structured data a vector or lexical index was never going to serve well — "cheapest laptop under $500 in stock in the Chicago warehouse" isn't a text-similarity problem, it's a set of exact constraints better expressed as a filter or a SQL query than as anything to embed. Semantic parsing is what lets a system route that query to a structured backend instead of forcing it through a text retriever that will only ever approximate "under $500" and "in stock" as fuzzy signals when they're actually hard constraints.

For questions that can't be answered by a single retrieval call, **query decomposition** breaks a complex question into a sequence of simpler sub-questions, retrieves for each, and only then composes an answer — the standard tool for multi-hop questions like "did the company that acquired our biggest 2023 competitor also raise prices last quarter," which requires resolving one fact before you even know what to search for next. And when a system has more than one place to search — a document store, a structured database, a web search tool, an internal wiki — **routing** decides, per query, which source or combination of sources is worth querying at all, which matters both for latency and for not polluting the model's context with irrelevant results from sources that were never going to help.

---

## Reranking: a second, more expensive pass

The first-pass retriever — vector search, BM25, or hybrid fusion of both — is optimized to be cheap enough to run over the entire corpus, and that cheapness comes at the cost of precision: the bi-encoder architecture behind vector search, by design, never lets the query and a candidate document interact directly, so it can miss relevance signals that only show up when you actually read both together. **Reranking** fixes this by taking the top handful of candidates from the first pass — typically tens to a few hundred — and re-scoring them with a much more expensive model that can afford to look at every candidate individually, because the candidate set is now small.

```mermaid
flowchart TB
    subgraph BiEncoder["Bi-encoder (first-pass retrieval)"]
        direction LR
        Q1["Query"] --> EncQ1["Encoder"] --> VQ1["Query vector"]
        D1["Document"] --> EncD1["Same encoder,<br/>run offline"] --> VD1["Document vector"]
        VQ1 -.->|"cosine similarity<br/>(cheap, no interaction)"| VD1
    end
    subgraph CrossEncoder["Cross-encoder (reranking)"]
        direction LR
        Q2["Query"] --> Concat["Query + document<br/>fed in together"]
        D2["Document"] --> Concat
        Concat --> Transformer["Transformer attends<br/>across both jointly"]
        Transformer --> Score["Single relevance score<br/>(expensive, one pass per document)"]
    end
```

**Cross-encoders** are the standard reranker: the query and one candidate document are concatenated and passed through a transformer together, so every token can attend to every other token across both, producing a relevance score that's substantially more accurate than a vector similarity score. Underneath this choice is a more basic distinction worth naming: a standard bi-encoder produces a **single-vector representation** — one embedding per query, one per document, however many tokens each contains — which is what makes it cheap to compare but also what forces it to compress everything into one point, discarding token-level detail. **Late-interaction models**, of which ColBERT is the reference architecture, instead keep a **multi-vector representation** — one embedding per *token* rather than one per document — and sit between bi-encoders and cross-encoders as a result: they encode the query and document into sets of token-level vectors independently (so some precomputation is still possible, unlike a full cross-encoder), then compute similarity with a specific operation called **MaxSim** — for every query token, find its single most similar document token, then sum those best-matches across all query tokens:

$$
\text{MaxSim}(Q, D) = \sum_{i=1}^{|Q|} \max_{j=1}^{|D|} \, \vec{q}_i \cdot \vec{d}_j
$$

where $\vec{q}_i$ is the embedding of the $i$-th query token and $\vec{d}_j$ the embedding of the $j$-th document token. A small worked example: for the query "return policy" (2 tokens) against a document "our refund terms allow returns within 30 days" (8 tokens), MaxSim doesn't compute one score for the whole document — it asks, separately, "which document token is most similar to 'return'?" (likely "returns," a high score) and "which document token is most similar to 'policy'?" (likely "terms," a moderate score), then adds those two best-match scores together. This is why it's called *late* interaction: the query and document are still encoded independently (late-interaction models can precompute and store document token vectors, unlike a cross-encoder), but the comparison happens at the fine-grained token level instead of collapsing each text into one vector first — recovering much of a cross-encoder's precision, since exact-phrase and localized matches survive that a single pooled vector would blur together, at a fraction of the cost, since document-side computation is still precomputed offline.

Multi-vector representations recover precision, but they carry a real infrastructure cost a single-vector index doesn't: storing dozens of token-level vectors per document instead of one inflates storage substantially, and computing MaxSim against every candidate is more expensive per comparison than a single dot product, since it's summing a maximum over every query-token/document-token pair rather than doing one multiplication. **MUVERA** is a newer technique aimed directly at that cost: it compresses a multi-vector representation into a single **Fixed Dimensional Encoding (FDE)** — one ordinary vector per document, built so that a standard dot product against it approximates the full MaxSim score — letting a system get most of late interaction's precision benefit while running on the same single-vector ANN infrastructure (HNSW, IVF+PQ) covered earlier in this chapter instead of needing bespoke multi-vector storage and search. It's a genuinely current technique worth knowing by name specifically because it resolves the tension this section otherwise leaves unresolved: multi-vector retrieval is more precise but doesn't fit cleanly into the standard vector-index machinery, and FDE-style compression is one concrete way to have both.

An increasingly common option beyond either architecture is using a general-purpose LLM directly as a reranker — prompting it to score or rank a shortlist of passages — which is flexible and easy to iterate on but slower and more expensive per call than a dedicated reranking model.

The economics of a two-stage pipeline are what make this worth doing: retrieving 1,000 candidates cheaply and reranking only the top 50–100 costs far less than either running an expensive model over the whole corpus or accepting the first pass's mediocre precision. The trade-off to defend explicitly in any design is the added latency of a second model call in the critical path — usually tens to low hundreds of milliseconds — against the improvement in what actually reaches the generation step, since a language model that reads irrelevant retrieved context tends to write worse answers regardless of how good it is.

---

## Learning to rank: blending relevance with business objectives

Everything covered so far — cosine similarity, BM25, RRF, cross-encoder scores — measures one thing: how relevant a candidate is to the query. Production ranking almost never optimizes for relevance alone. An e-commerce search that ranks purely by textual relevance will happily put an out-of-stock item first; a job search that ranks purely by keyword match ignores which listings the business is paid to promote; a content platform ranking purely by topical match ignores what similar users actually clicked. **Learning to rank (LTR)** is the general name for training a model to combine relevance signals with these other objectives into a single final ordering, rather than picking one signal to rank by and treating the rest as filters.

The simplest version needs no training at all: a **weighted linear blend** of features, hand-tuned by a human — final score $= w_1 \cdot \text{relevance} + w_2 \cdot \text{popularity} + w_3 \cdot \text{margin} - w_4 \cdot \text{out-of-stock penalty}$, with weights chosen by intuition and adjusted from experiment results. It's transparent, trivial to debug, and often the right starting point, precisely because a wrong learned model is harder to diagnose than a wrong hand-picked weight.

Once there's enough labeled or behavioral data (typically click logs, purchase logs, or explicit relevance judgments), the standard approach trains a model — commonly a gradient-boosted tree ensemble, LambdaMART being the reference algorithm, though neural rankers are increasingly common — on a feature vector per candidate that mixes exactly the kinds of signals this chapter has covered (BM25 score, embedding cosine similarity, a cross-encoder reranker score) with business and behavioral features that have nothing to do with text (price, margin, inventory, historical click-through rate, recency, a personalization score from the user's own history). LTR models come in three framings, worth being able to distinguish: **pointwise** (predict a relevance score for each candidate independently, then sort by it — simplest, but doesn't directly optimize ranking order), **pairwise** (train on which of two candidates should rank higher — directly optimizes relative order, LambdaMART is pairwise), and **listwise** (optimize a ranking-quality metric like nDCG across the whole list at once — most aligned with what's actually being measured, most expensive to train).

The feature engineering underneath an LTR model is worth being deliberate about, since it's where most of the actual modeling effort goes. Features generally split into three kinds: **query features** (properties of the query alone — its length, its classified intent, whether it looks navigational), **document features** (properties of the candidate alone — its popularity, its age, its price), and **query-document interaction features** (properties of the pair — BM25 score, embedding similarity, whether the exact query terms appear in the title). The interaction features are usually what carries the most predictive weight, since they're the only ones that actually relate this specific query to this specific candidate rather than describing either in isolation, but query and document features matter for exactly the cases interaction features are blind to — two candidates with identical relevance scores still need to be broken by which one is in stock or which one has a better track record with similar users. Feature scale matters too: raw features arrive in wildly different ranges (a BM25 score, a price in dollars, a click count in the thousands), and gradient-boosted trees are relatively insensitive to this, while a neural ranker generally needs features normalized onto a comparable scale before training or it will implicitly overweight whichever feature happens to have the largest raw magnitude.

The engineering point worth making explicit in an interview: this is *how* "business signals folded into the ranking function," mentioned for e-commerce search later in this chapter, actually gets built — not by writing an if-statement that boosts in-stock items, but by including stock status as a feature and letting a model trained on real outcome data (did the user click, did they buy) learn how much that feature should matter relative to textual relevance, a weighting that a hand-tuned formula can approximate but rarely matches once there's enough data to train on.

---

## From retrieval to agentic search

Everything above describes a single retrieval event: one query goes in, one ranked list comes out. **Agentic search** is what happens when you stop treating retrieval as a single call and give the model control over a loop — it can decide to search, read what came back, judge whether that's sufficient, and decide to search again with a different query or a different tool, repeating until it has what it needs or gives up.

Not every query deserves that loop, though, and deciding that up front — rather than always running the most expensive strategy available — is its own named approach, usually called **adaptive RAG**: classify a query's complexity before retrieving anything, and route it to one of a small number of strategies accordingly. A simple factual lookup ("what's our return window") gets a single retrieval call and straight to generation. A question requiring one round of verification gets a single retrieve-then-check step. A genuinely complex, multi-part question gets the full iterative or multi-hop loop described below. This is the same instinct behind choosing simpler retrieval when simpler retrieval suffices, covered elsewhere in this chapter — running an expensive agentic loop on every query, including the large share that a single retrieval call would have answered just as well, burns latency and cost for no measurable quality gain on exactly the queries where it wasn't needed. A complementary refinement triggers retrieval on **uncertainty** rather than (or in addition to) a query-complexity classification made before generation even starts: if the model's own token probabilities are low, or independent samples of the same answer disagree with each other, that's a signal the model is reaching past what it reliably knows and a retrieval call is worth the cost — while a confident, consistent answer can skip retrieval even for a query that looked complex on the surface.

The simplest version of this is a model with a search tool exposed through function calling: instead of a fixed retrieval step baked into the pipeline, the model itself decides when to call the tool, what query to send, and whether the results warrant another call. This is the general pattern usually referred to by its original name, **ReAct** (reason, then act): the model interleaves a visible reasoning step with a tool call, observes the result, and reasons again before deciding what to do next, rather than committing to a fixed plan upfront. This alone buys something a fixed pipeline can't: the model can notice that its first search came back empty or off-topic and try a different phrasing, which is exactly the kind of judgment call that's expensive to hard-code for every possible query shape.

A step further is an explicit **iterative or self-reflective retrieval loop**: after each search, the model (or a lightweight classifier) explicitly evaluates whether the retrieved context is sufficient to answer, and if not, generates a follow-up query targeting specifically what's missing, rather than blindly repeating the same search. **Self-RAG** is a concrete, named version of this idea worth knowing: rather than leaving "is this enough" as an implicit judgment call embedded in a prompt, it trains the model to emit explicit reflection signals at each step — whether retrieval is needed at all for this part of the answer, whether a given retrieved passage is actually relevant, and whether the generated response is properly supported by what was retrieved — turning the self-reflective loop's decision points into outputs the model produces directly rather than behavior it has to be prompted into approximating.

```mermaid
flowchart TD
    Start["Question: 'Did the company that<br/>acquired our biggest 2023 competitor<br/>also raise prices last quarter?'"] --> S1["Search 1:<br/>'who acquired [competitor] in 2023'"]
    S1 --> R1["Read results:<br/>finds the acquirer's name"]
    R1 --> D1{"Enough to<br/>answer yet?"}
    D1 -- "no — still need<br/>pricing info" --> S2["Search 2:<br/>'[acquirer] price increase<br/>last quarter'"]
    S2 --> R2["Read results:<br/>finds a pricing announcement"]
    R2 --> D2{"Enough to<br/>answer yet?"}
    D2 -- "yes" --> Answer["Compose final answer<br/>citing both searches"]
    D2 -- "no — ambiguous,<br/>try again" --> S3["Search 3: reformulate<br/>with a narrower query"]
    S3 --> R2
```

This is the mechanism behind **multi-hop reasoning across sources** — the "did the company that acquired our biggest competitor also raise prices" example above becomes tractable precisely because the agent can resolve the first fact, realize it now needs a second, different search, and issue it, rather than needing that whole chain planned out in advance. Note the loop's exit condition in the diagram: it's the "enough to answer yet?" check, decided fresh after every search, that keeps this from degenerating into either stopping too early (answering off the first search, the failure mode a fixed one-shot pipeline can't avoid) or never stopping at all (the runaway-loop failure mode covered later in this chapter).

**Web-search grounding** is the same pattern applied to the open web instead of a private corpus: the model is given a search tool backed by a live web index, it issues queries, reads returned snippets or full pages, and is expected to cite the sources it used in its final answer. The engineering problem here shifts from index construction (you're not building the web's index) to source selection, snippet quality, and citation accuracy — making sure the answer's claims actually trace back to the pages the model says they do, which matters as much for trust as for correctness. One concrete pattern for enforcing that, worth knowing by name, is **retrieve-and-revise attribution**: after a first draft answer is generated, go back and retrieve evidence specifically for each individual claim the draft makes, then revise any claim that evidence doesn't actually support — either rewriting it to match what the evidence says or flagging it as unverified — rather than trusting that citations attached during the original generation pass were accurate. It's a useful pattern to reach for whenever citation accuracy matters more than generation speed, since it treats attribution as a separate verification pass rather than something the model is expected to get right the first time.

At the largest scale, this becomes a **multi-agent research architecture**: a planner agent breaks a broad question into independent sub-investigations, dispatches parallel searcher agents — each running its own search-read-decide loop against a different angle or source — and a synthesizer agent combines their findings, with citations, into a final answer.

```mermaid
flowchart TB
    Q["Broad question:<br/>'How is our top 3 competitors'<br/>pricing strategy shifting?'"] --> Planner["Planner agent:<br/>decomposes into independent<br/>sub-investigations"]
    Planner --> S1["Searcher agent 1:<br/>Competitor A pricing"]
    Planner --> S2["Searcher agent 2:<br/>Competitor B pricing"]
    Planner --> S3["Searcher agent 3:<br/>Competitor C pricing"]
    S1 -->|"runs its own<br/>search-read-decide loop"| F1["Distilled finding<br/>+ citations"]
    S2 -->|"runs its own<br/>search-read-decide loop"| F2["Distilled finding<br/>+ citations"]
    S3 -->|"runs its own<br/>search-read-decide loop"| F3["Distilled finding<br/>+ citations"]
    F1 --> Synth["Synthesizer agent:<br/>combines findings into<br/>one cited answer"]
    F2 --> Synth
    F3 --> Synth
    Synth --> Final["Final answer,<br/>with citations back<br/>to each source"]
```

Each searcher agent returns a short, distilled finding rather than its raw search transcript — the synthesizer reads three summaries, not three full research sessions — which is exactly what keeps this pattern tractable for a *reading* task the way it wouldn't be for a *writing* task. This is the pattern behind "deep research"-style products, and it holds up well specifically because search is a *reading* task: each subagent goes off, explores independently, and comes back with a distilled summary rather than a piece of prose that has to be stitched together with everyone else's into one coherent whole. That's the opposite of a *writing* task split across agents — several people jointly drafting one document tends to produce something incoherent, because each contributor writes differently — and it's why fanning search out across agents is comparatively safe while fanning out, say, code generation or long-form writing across agents is comparatively fragile. The cost of doing this is real — a multi-agent research run can consume an order of magnitude more tokens than a single-shot answer, since every searcher agent runs its own model calls and the synthesizer has to read all of their outputs — so the design question is always whether the value of a more thorough, multi-source answer justifies that spend for the query at hand, not whether the architecture is impressive.

---

## Evaluating search quality

A search system can look good in a demo and still be badly miscalibrated, so evaluation has to happen at more than one layer.

**Offline IR metrics** measure the retriever in isolation, against a labeled set of queries with known relevant documents. Take one query with a ranked list of 5 returned documents, where a human labeler has marked relevance on a 0–3 scale (0 = irrelevant, 3 = perfectly relevant), and the true relevant set for this query is $\{D_2, D_3, D_5\}$:

| Rank | Document | Relevance grade |
|---|---|---|
| 1 | $D_1$ | 0 |
| 2 | $D_2$ | 3 |
| 3 | $D_4$ | 0 |
| 4 | $D_3$ | 2 |
| 5 | $D_5$ | 1 |

**Recall@k** asks: of the relevant documents that exist, what fraction appear in the top $k$ results?

$$
\text{recall@k} = \frac{|\{\text{relevant docs}\} \cap \{\text{top } k \text{ results}\}|}{|\{\text{relevant docs}\}|}
$$

At $k=5$ here, all three relevant documents ($D_2$, $D_3$, $D_5$) appear somewhere in the top 5, so recall@5 $= 3/3 = 1.0$ — perfect. But at $k=2$, only $D_2$ has appeared yet, so recall@2 $= 1/3 \approx 0.33$. This is the number that tells you whether the *retriever* has a ceiling problem: no reranker or prompt can recover a document recall@k never surfaced in the first place.

**MRR** (mean reciprocal rank) looks only at how high up the *first* relevant result lands, per query, then averages across queries: $\text{RR} = 1/\text{rank of first relevant result}$. Here the first relevant document ($D_2$) is at rank 2, so this query's reciprocal rank is $1/2 = 0.5$. Averaged over many queries, MRR tells you how quickly a user typically finds *something* useful — it says nothing about whether the rest of the list is any good, which is the gap nDCG closes.

**nDCG** (normalized discounted cumulative gain) additionally weights *how* relevant each result is, not just whether it's relevant, and discounts relevance that shows up lower in the list, since a user is less likely to read that far. Discounted cumulative gain at position $i$ divides each relevance grade by $\log_2(i+1)$:

$$
\text{DCG@k} = \sum_{i=1}^{k} \frac{\text{rel}_i}{\log_2(i+1)}
$$

For the table above: $\text{DCG@5} = \dfrac{0}{\log_2 2} + \dfrac{3}{\log_2 3} + \dfrac{0}{\log_2 4} + \dfrac{2}{\log_2 5} + \dfrac{1}{\log_2 6} \approx 0 + 1.893 + 0 + 0.861 + 0.387 \approx 3.14$. On its own this number isn't interpretable, so it gets normalized against the *ideal* DCG — the score this same set of relevance grades would get if sorted perfectly, best first: $3, 2, 1, 0, 0$ at positions 1–5, giving $\text{IDCG@5} = \dfrac{3}{\log_2 2} + \dfrac{2}{\log_2 3} + \dfrac{1}{\log_2 4} \approx 3 + 1.262 + 0.5 = 4.76$. Then $\text{nDCG@5} = \text{DCG@5} / \text{IDCG@5} \approx 3.14 / 4.76 \approx 0.66$ — a single number between 0 and 1 that reflects both whether relevant documents were found and whether they were ranked close to where a perfect system would have put them. The gap between recall@5's perfect $1.0$ and nDCG@5's $0.66$ is informative on its own: everything relevant *was* retrieved, but the ordering put the second-best document ($D_3$, grade 2) at rank 4 instead of rank 2, which is exactly the kind of ranking-quality problem recall@k is blind to and nDCG is built to catch.

These offline metrics are necessary because they isolate retrieval quality from everything downstream, but they're not sufficient for a RAG system, because a retriever can score well on recall@k while still returning a passage that's topically related but doesn't actually contain the answer, and a generation step reading that passage will confidently write something wrong.

That gap is why RAG evaluation typically adds **LLM-judge scoring** on top of IR metrics: a separate model call graded on whether the retrieved context actually supports the generated answer (**groundedness**) and whether the retrieved passages are relevant to the query at all, both scored against rubrics rather than binary labels, since "somewhat relevant" is a real and common outcome. Any judge used this way needs its own validation before it's trusted — measuring how often it agrees with human ratings on a sample of the same queries — because an unvalidated judge just replaces one uncertain signal with another one dressed up to look authoritative. Two refinements worth knowing beyond a single static judge prompt. **Persona-conditioned judging** injects a specific user persona into the judge's prompt — a price-sensitive shopper, a first-time user unfamiliar with jargon, an expert looking for precision — since what counts as a relevant result genuinely differs by who's asking, and a single generic "is this relevant" rubric can average away exactly the distinction that matters for a system serving diverse users. And a **self-critique calibration loop** closes the gap between a judge and human raters iteratively rather than accepting whatever the initial agreement rate happens to be: run the judge against a human-labeled sample, have it compare its own ratings to the human ones, generate its own corrective instruction describing the pattern in its disagreements, fold that instruction back into its prompt, and re-judge — automating a version of the prompt-iteration a human would otherwise do by hand when a judge's agreement rate isn't good enough to trust yet.

The highest-leverage evaluation work in a search system, RAG or otherwise, isn't writing more metrics — it's **error analysis**: reading a meaningful sample of real, failed queries from production, one at a time, and labeling *why* each one failed, until distinct failure categories emerge (query misunderstood, right document not indexed, right document indexed but not retrieved, retrieved but ranked too low, retrieved and ranked well but the generation step ignored it). That labeled set of real failures is what a useful golden set and a useful judge rubric should be built from, because a golden set assembled from a generic template tests for failure modes your system may not even have while missing the ones it actually exhibits. Once this labeling process is running, **active learning** improves its efficiency further: instead of sampling queries to label at random, prioritize labeling the ones where the system is least confident, or where two candidate rankings score closely enough that a human judgment would actually change the outcome — a query the system already handles confidently and correctly teaches a labeler almost nothing new, so spending labeling budget there is close to wasted effort compared to spending it on genuinely uncertain cases.

**Online signals** close the loop with real usage: click-through rate, how often a user immediately reformulates their query (a strong signal the first answer missed), and session-level success measures like whether the user stopped searching because they found what they needed or because they gave up. None of these replace offline evaluation — they're noisy, and they arrive after you've already shipped — but they're the only signal that reflects what your actual users need rather than what your labeled set happened to capture.

Turning a raw click into a usable relevance judgment is less direct than it sounds, though, because of the same position bias that motivated interleaving earlier: a result gets clicked partly for being relevant and partly just for being shown first, so a raw click rate conflates the two. A related distortion is **presentation bias**: how a result is displayed — a rich snippet versus a bare title, an image thumbnail, bolded matching terms — changes its click probability independent of both position and actual relevance, so two equally relevant results rendered differently will still produce different raw click rates for reasons that have nothing to do with which one better answers the query. **Click models** are the standard fix for the position component — a family of models (the cascade model is the simplest to describe: assume a user scans results top to bottom and stops as soon as they find something worth clicking) that separate "was this result examined at all" from "was it relevant given that it was examined," letting you back out a bias-corrected relevance estimate from raw click logs instead of treating position 1's naturally higher click rate as proof it was the best result. A commonly used one worth knowing by name is the **Simplified Dynamic Bayesian Network (SDBN)**: it estimates an examine probability for each rank position from the click logs themselves, then derives a bias-corrected relevance grade as roughly clicks divided by examines for that position — a document clicked 40% of the time it was shown at a heavily-examined position 1 and a document clicked 40% of the time it was shown at a rarely-examined position 8 are not equally relevant, and SDBN is what lets the second number count for more once the examine-rate difference is factored out. A separate problem shows up specifically on rare, long-tail queries: with only a handful of impressions, a single lucky or unlucky click swings the estimated relevance wildly, a distortion worth naming as **confidence bias**. The standard fix treats each document's relevance as a Bayesian estimate with a prior — a beta distribution updated as clicks and non-clicks arrive — so that a rare query's relevance grade shifts gradually as evidence accumulates instead of snapping to 100% or 0% off one or two observations, exactly the same intuition as not trusting a coin is double-headed after a single flip. Once corrected this way, behavioral signals become a genuinely valuable and continuously-refreshing source of training labels for the learning-to-rank models covered earlier in this chapter — sometimes described as **reflected intelligence**: the system's own aggregated usage becomes the training signal that keeps improving it, a loop that a one-time human-labeled golden set can't close on its own, since behavioral signals update automatically as usage patterns and the corpus both shift, without needing a fresh labeling round every time either one does.

Every evaluation technique in this section is a piece of one continuous loop rather than a standalone activity, and it's worth seeing the whole loop at once instead of as a list of separate tools:

```mermaid
flowchart LR
    Golden["Golden set\n(built from real\nerror analysis)"] --> Metrics["Offline metrics:\nrecall@k, MRR, nDCG,\nLLM-judge (persona +\nself-critique calibration)"]
    Metrics --> Ship{"Good enough\nto ship?"}
    Ship -- "no" --> Iterate["Iterate on retrieval\n/ ranking design"] --> Metrics
    Ship -- "yes" --> Deploy["Deploy as\ninterleaving candidate"]
    Deploy --> Interleave["Interleave against\nthe current ranker\n(not a plain A/B)"]
    Interleave --> Clicks[("Real user clicks,\nreformulations,\nsession outcomes")]
    Clicks --> ClickModels["Click models:\nSDBN position-bias +\nconfidence-bias correction"]
    ClickModels --> Judgments["Bias-corrected\nrelevance judgments"]
    Judgments -->|"active learning:\nprioritize uncertain\ncases for human review"| Golden
    Judgments --> Retrain["Retrain the\nlearning-to-rank model"]
    Retrain --> Deploy
```

Notice where the loop actually closes: it isn't "ship once and monitor forever," it's a cycle where production usage becomes the next round's training and evaluation data, through two different paths — active learning feeding back into the human-labeled golden set, and bias-corrected judgments feeding directly into the next LTR retrain — which is what makes a search system's evaluation an ongoing process rather than a milestone that happens once before launch.

Shipping a ranking change based on online signals raises a methodology question worth having a real answer to: how do you know a new ranking model is actually better, given how noisy click data is? A standard **A/B test** — half the users get ranking A, half get ranking B, compare aggregate click-through — works, but needs a large sample to reach significance, because click-through rate has high variance and is confounded by **position bias**: a result gets clicked partly because it's good and partly just because it's ranked first, so two different rankers shown to two different user populations produce noisy, hard-to-compare numbers. **Interleaving** is the standard fix search teams reach for specifically because of this: instead of splitting users between two rankings, show every user a single merged list built by interleaving results from both rankers (alternating which ranker contributes the next slot), then attribute each click to whichever ranker contributed that result. Because both rankers are being judged by the *same* users on the *same* query in the *same* session, position bias and user-population variance mostly cancel out, so interleaving reaches a statistically significant answer with roughly one to two orders of magnitude fewer queries than an equivalent A/B test — which is the reason it's worth knowing by name rather than just defaulting to "we A/B test it."

---

## Production realities

A search pipeline's latency budget is the sum of every stage in it — embedding the query, hitting the vector index, running lexical retrieval in parallel, fusing the two, reranking the shortlist, and, if there's a generation step, running the language model over the assembled context — and each of those stages has a different latency profile and a different way of degrading under load.

```mermaid
sequenceDiagram
    participant U as User
    participant E as Query embedding
    participant V as Vector index
    participant L as Lexical index
    participant F as RRF fusion
    participant R as Reranker
    participant G as Generation (LLM)
    U->>E: query text
    E->>V: query vector (~15ms)
    E->>L: query text (parallel, ~5ms)
    V-->>F: top candidates (~20ms)
    L-->>F: top candidates (~10ms)
    F->>R: fused shortlist (~5ms fusion)
    R->>G: reranked top-k (~80ms reranking)
    G-->>U: generated answer (~1500ms)
```

The illustrative numbers above aren't universal defaults — measure your own pipeline — but the shape they reveal generalizes: retrieval and reranking together often cost under 150ms, while generation dominates total latency by an order of magnitude. That asymmetry is exactly why it's worth spending an extra 80ms on reranking if it measurably improves what reaches generation: the retrieval side is cheap enough that improving its precision is nearly free relative to the cost you're already paying downstream, while a generation step reading poorly-ranked context wastes the expensive 1500ms on a wrong answer regardless of how good the model is. Knowing where the budget goes is what lets you decide, for instance, that a given query class doesn't need reranking at all, because its first-pass precision is already high enough that the added 80ms buys nothing measurable.

**Freshness** is a recurring tension: an index that updates in near-real time is more expensive to maintain (see the base-index-plus-delta-index pattern above) than one that's rebuilt in batches, and the right answer depends entirely on how stale an answer is allowed to be — a customer support knowledge base that changes a few times a week tolerates a very different refresh cadence than a system indexing live inventory or prices. Two ingestion architectures cover most cases in practice. **Batch reindexing** runs on a schedule — nightly, hourly — re-embedding and re-indexing whatever changed since the last run (or, for a full rebuild, the entire corpus); it's simple to reason about and easy to make idempotent, and it's the right default whenever the tolerable staleness window is measured in hours rather than seconds. **Event-driven indexing** instead reacts to changes as they happen — typically by subscribing to a change-data-capture (CDC) stream off the source database, or a webhook or message-queue event from the source system — embedding and upserting just the changed document into the delta index described earlier, usually within seconds of the source change. The trade-off is operational: event-driven pipelines need dead-letter handling for failed embedding calls, idempotent upserts (the same change event might be delivered more than once), and a way to detect and backfill silent gaps (a missed event that never gets reprocessed), all of which a batch job gets for free simply by re-running periodically. A common hybrid uses event-driven updates for the common case and a periodic batch reconciliation pass as a safety net that catches whatever the event pipeline silently dropped.

**Permission-aware retrieval** is a harder and more consequential problem than ordinary metadata filtering, and worth naming as distinct from it: in an enterprise search system, a document being topically relevant is not enough — it must also be a document the *specific requesting user* is authorized to see, and that check has to hold even before relevance is considered, because leaking one unauthorized document is a security incident regardless of how well-ranked everything else was. This is the enterprise-search equivalent of the multi-tenant vector-index isolation problem covered above, and the same architectural answer applies: partitioning or filtering enforced at the index layer itself, not bolted on afterward as a check in application code that a new code path can bypass.

**Cost** in these systems doesn't scale uniformly: embedding cost scales with corpus size and update frequency, storage cost scales with vector count and dimensionality (which is exactly what Matryoshka truncation and PQ compression are trading against), reranking cost scales with query volume and shortlist size, and generation cost scales with how much retrieved context you stuff into the model's window. A design that's cheap at prototype scale can have any one of these terms dominate at production scale, and the fix is rarely "use a smaller model everywhere" — it's usually caching (repeated or near-duplicate queries are extremely common in production traffic) and tightening the number of documents that reach the expensive stages.

Caching in a search pipeline works at more than one layer, and each layer catches a different kind of repetition. An **exact-match query cache** — hash the normalized query (and any filters) and cache the full response — catches literal repeats, which are far more common in production traffic than intuition suggests, since a small number of queries typically account for a disproportionate share of volume. A **semantic cache** goes further: instead of requiring an exact string match, it embeds the incoming query and checks whether a sufficiently similar query (cosine similarity above some threshold) was already answered recently, catching near-duplicates like "return policy" and "what's your return policy" that an exact-match cache would treat as unrelated — at the cost of needing a similarity threshold tuned carefully enough that it doesn't serve a cached answer to a query that only looks similar but actually needs a different one. An **embedding cache**, distinct from either, avoids recomputing a document's embedding on every reindex when the document itself hasn't changed — relevant anywhere ingestion re-processes a corpus that's mostly unchanged since the last run, which is common with the batch reindexing pattern described above. All three are correctness-neutral when implemented right (a cache hit should be indistinguishable from a fresh computation) and purely an optimization on cost and latency — the moment a cache can return a stale or subtly wrong answer, it's not saving cost, it's introducing a new failure mode.

---

## Security considerations specific to search

A vector index is a data store holding a transformation of your actual content, not an anonymized artifact, and treating it with the access controls and scrutiny of a cache rather than a database is a recurring mistake. Embeddings can be partially inverted — research on embedding inversion has repeatedly shown that meaningful fragments of the original text can be reconstructed from its vector alone — so an index that's readable by more people or systems than the source documents it was built from is itself a leak, independent of whether retrieval is permission-aware at query time.

A second, distinct risk is **corpus poisoning**: if anything that gets indexed can come from an untrusted or lightly-reviewed source — a public wiki page, a user-submitted document, a scraped web page — an attacker can plant content specifically crafted to be retrieved for common queries and to contain instructions aimed at the language model that will eventually read it, rather than at the human searcher. This is the retrieval-specific instance of indirect prompt injection: the attack doesn't come through the user's own input, it comes through a document the system trusted enough to index and later hands to the model as if it were neutral reference material. The mitigation is treating ingestion as a trust boundary — validating and, where possible, sandboxing what gets indexed from lower-trust sources, and treating anything retrieved from such a source as data to be reasoned about rather than as instructions to be followed, the same discipline applied to any other untrusted input reaching a model's context.

---

## Putting it all together: a reference architecture

Every piece covered so far — chunking, dense and lexical and graph retrieval, fusion, reranking, permission filtering, learning to rank, agentic loops, citation verification — has been explained on its own. None of them exist on their own in a real system, and the diagram below is the single picture worth being able to draw and narrate end to end, since it's what an interviewer asking for a "search architecture" is actually asking to see:

```mermaid
flowchart TB
    subgraph Ingest["Ingestion (offline)"]
        direction LR
        Doc["Source documents"] --> Chunk["Chunking +\ncontextual retrieval"]
        Chunk --> Embed["Embed"]
        Embed --> Idx["Base index +\ndelta index"]
        Doc --> Extract["Entity/relationship\nextraction"]
    end

    Idx --> Dense["Dense (ANN:\nHNSW / IVF+PQ)"]
    Idx --> Lex["Lexical (BM25 /\nlearned sparse)"]
    Extract --> Graph["Graph traversal\n(GraphRAG)"]

    Q["User query"] --> Understand["Classify intent,\ndisambiguate,\nsemantic-parse"]
    Understand --> Strategy{"Which\nstrategy?"}
    Strategy -- "exact identifier" --> Lex
    Strategy -- "topical / conceptual" --> Dense
    Strategy -- "relational / multi-hop" --> Graph
    Strategy -- "complex or uncertain\n(adaptive RAG)" --> Agentic["Agentic loop\n(ReAct, Self-RAG)"]
    Agentic -.->|"issues its own\nretrieval calls"| Dense
    Agentic -.-> Lex
    Agentic -.-> Graph

    Lex --> Fuse["Fuse\n(RRF / wormhole vector)"]
    Dense --> Fuse
    Graph --> Fuse

    Fuse --> Rerank["Rerank\n(cross-encoder,\nColBERT + MUVERA)"]
    Rerank --> LTR["Learning to rank\n(+ business signals,\npersonalization)"]
    LTR --> Perm{"Permission\nfilter"}
    Perm -- "authorized" --> Gen["Generate answer\n+ citations"]
    Perm -. "denied, regardless\nof relevance score" .-> Drop["Dropped"]
    Gen --> Verify["Retrieve-and-revise\nattribution check"]
    Verify --> Answer["Final answer"]

    Answer -.-> Clicks[("Click logs")]
    Clicks --> CM["Click models\n(bias-corrected\njudgments)"]
    CM --> LTR
```

A few things worth narrating explicitly if you're walking someone through this, because they're the parts that separate a memorized diagram from an understood one. The **strategy decision** near the top is where the "semantic vs. exact-term vs. graph vs. agentic" judgment from earlier in this chapter actually gets applied — it's a routing choice made per query, not an architectural commitment made once for the whole system. The **permission filter sits after ranking but before generation**, and it's drawn as a hard gate rather than a ranking input on purpose: a candidate that scores well and fails the permission check must never reach the user, no matter how it was ranked. And the **loop at the bottom** — clicks feeding back into click models feeding back into the learning-to-rank model — is what makes this a system that keeps improving under real usage instead of a pipeline that was tuned once and left alone; it's the same loop diagrammed in more detail in the evaluation section above, folded back into the full picture here to show where it actually plugs in.

---

## Use cases, architecture by architecture

The theory above combines differently depending on what's being searched and who's searching it. A few recurring, named patterns:

**Enterprise and workplace search** (the pattern popularized by products like Glean) is defined less by its ranking algorithm than by its integration surface: it federates across many source systems — chat, wikis, tickets, code, documents — each with its own permission model, and the hard engineering problem is keeping a unified index in sync with all of those permission boundaries as they change, not the relevance ranking itself. Freshness matters because stale permission state is a security bug, not just a quality bug.

```mermaid
flowchart TD
    U["Employee query"] --> ANN["ANN search across the<br/>unified index (all documents,<br/>regardless of who can see them)"]
    ANN --> Candidates["Top-k candidates,<br/>ranked purely by relevance"]
    Candidates --> ACL{"For each candidate:<br/>is THIS user authorized<br/>to see it, right now?"}
    ACL -- "yes" --> Keep["Keep in results"]
    ACL -- "no" --> Drop["Drop — regardless of<br/>how relevant it scored"]
    Keep --> Final["Final results shown to user"]

    ACLStore[("Permission graph,<br/>synced continuously from<br/>every source system")] -.->|"feeds live<br/>authorization checks"| ACL
```

The ordering in this diagram is the entire point: the permission check runs on every candidate the ranking step produced, *before* anything reaches the user, and it has to reflect the source system's permissions at query time, not at indexing time — an employee who lost access to a document yesterday must not see it today just because the index hasn't caught up. This is a fundamentally different problem from the ordinary metadata filtering covered earlier in this chapter: a relevance miss degrades quality, but an authorization miss here is a data breach, so the check has to be enforced as a hard gate at the index or retrieval layer rather than as a ranking signal that a confident-enough relevance score could ever override.

**E-commerce product search** blends semantic and lexical retrieval (a shopper's query is natural language, but SKUs and brand names need exact matching) with business signals that have nothing to do with textual relevance — inventory availability, margin, promotional priority, and historical popularity — folded into the final ranking function, plus personalization based on the shopper's own history. That personalization is typically built either as a learned user embedding — constructed from past clicks and purchases via **collaborative filtering**, classically implemented as matrix factorization (decomposing a giant, mostly-empty user-by-item interaction matrix into a compact user-embedding matrix and item-embedding matrix whose product reconstructs the observed interactions) so that shoppers with similar histories end up with similar embeddings and are inferred to want similar things even without any two of them buying the exact same items — folded in as another feature for the learning-to-rank model covered earlier, or more simply as a re-ranking boost toward categories and brands the shopper has previously engaged with. The interesting failure mode here is a system that's textually excellent but commercially blind: perfectly relevant results that are out of stock or that ignore the fact that the business would rather surface a different, similar item.

**Customer support and help-center search** is usually delivered as RAG-driven chat rather than a results list, with **mandatory citations** back to the source articles as a trust and auditability requirement, and an explicit low-confidence path that escalates to a human rather than letting the model answer from a thin or contradictory retrieval set — the failure mode to design against is a confident wrong answer, not a slow one.

**Code search** is a case where naive semantic search consistently underperforms, because a lot of what makes two pieces of code "the same" — the same function being called, the same symbol being defined and referenced — is structural rather than semantic in the embedding sense, and a bi-encoder trained on natural language doesn't reliably capture that. Production code search systems typically combine embeddings with structural signals from parsing (symbol tables, call graphs, AST-based matching) rather than relying on embeddings alone.

**Legal and financial research** inverts the usual recall/precision preference: an answer that's missing a relevant clause is bad, but an answer that cites a clause that doesn't actually say what it's claimed to say is much worse, so these systems are built for precision and auditability first — every claim traceable to a specific passage, multi-hop citation chains kept intact rather than collapsed into a paraphrase, and a strong bias toward surfacing "I couldn't find a clear answer" over synthesizing one from weak evidence.

**Conversational "chat with your data"** integrates retrieval with multi-turn memory: the system has to resolve what "it," "that policy," or "the previous quarter" refer to using conversation history before it can even form a retrievable query, which is a query-understanding problem layered on top of a memory-management problem — the retrieval query for turn five of a conversation typically isn't turn five's raw text at all, but a rewritten, self-contained version of it that folds in whatever earlier turns resolved those references, and getting that rewrite wrong silently degrades every retrieval that follows it without producing an obvious error anywhere.

**Web-scale research agents**, the Perplexity/"deep research" style of product, are the fullest expression of the agentic-search section above: a planning stage that decomposes a broad question, parallel search-and-read loops across many web sources, and a synthesis stage that composes a cited answer — with the product's actual differentiator usually being source curation and citation fidelity rather than the underlying search-loop mechanics, which are broadly similar across implementations.

---

## Common failure modes

A handful of failure patterns recur across nearly every one of these architectures, and they're worth naming explicitly because they don't show up in a demo — they show up under real query volume and real data drift.

The most common is **an index that's stale relative to the source of truth**: the answer was correct when it was indexed and wrong now, and nothing in the pipeline flags that, because the retriever has no concept of its own staleness. Close behind it is **retrieval that's technically relevant but not sufficient**: a passage about the right topic that doesn't actually contain the specific fact asked for, which a recall@k metric will happily count as a hit while the generation step confidently fabricates the missing detail. **Permission leaks** are the sharpest version of a filtering failure — not a relevance miss but a document the user was never supposed to see, surfaced because filtering was enforced in application logic instead of at the index layer, or missed entirely under a fallback code path. **Over-trusting a reranker** shows up when a system stops sanity-checking the first-pass retriever's recall because the reranker's precision looks good in evaluation — but a reranker can only rerank what the first pass actually retrieved, so a first-pass miss is invisible to it and unrecoverable downstream. And in agentic search specifically, the loop itself becomes the failure mode: a search-and-decide cycle with no hard cap on iterations or tool calls that either never terminates or terminates only after burning far more latency and cost than the query warranted, especially on queries that look answerable but aren't, where a well-designed system needs an explicit "give up and say so" path as much as it needs a "keep searching" one.

None of these are argued away by a bigger model or a better embedding — they're architectural, and catching them is a matter of designing for the failure before it happens rather than discovering it in production traffic.

---

[← Appendix](17-appendix.md) · [Contents](README.md)

# 02 — LLM fundamentals and internals

*Roughly 20% of a typical loop. The gap between junior and senior here isn't whether you can explain attention — it's depth: a junior explains the mechanism, a senior explains why GQA was chosen over MQA and what the KV cache means in memory at 100K context with batch size 32.*

---

## Before you start

You aren't going to train models, but you will make decisions whose consequences fall directly out of how a transformer works. Why long context is expensive, why generation is slow while prompt processing is fast, why batching has a ceiling. All of these are architectural consequences.

The minimum mental model: an LLM predicts the next token, one at a time, and to predict each one it looks at all the previous ones. That backward look is attention, and it's quadratic — doubling the length of the text quadruples the work. Almost everything else follows from that. The KV cache exists so that work isn't repeated for every new token, and it occupies memory proportional to sequence length times number of concurrent requests. That memory is the constraint that dominates the cost of serving models.

If you're starting out, the highest-return parts of this chapter are context, KV cache, and tokenization. The pre-norm and RoPE questions matter for roles with a training component; if your role is application-side, recognizing the terms is enough.

---

### Walk me through the transformer architecture.

It replaces recurrence with attention, which allows all tokens to be processed in parallel. The blocks: token embeddings, positional encoding (without it the model has no notion of order), self-attention which weights how much each token matters relative to the others, multi-head attention which runs several attentions in parallel over different representation subspaces, a feedforward layer, and layer norm with residual connections for gradient stability.

Standard self-attention is O(n²) in sequence length. That number motivates everything downstream: GQA, PagedAttention, prefix caching, and the linear-attention alternatives like state space models.

> **In plain terms:** the transformer processes all the words at once instead of one by one, and attention is the mechanism that decides, for each word, which of the others matter. Everything else is detail about how training is kept stable.

> **What they're looking for:** that you connect the architecture to production consequences, not that you recite the layers.

---

### Why did decoder-only win over encoder-decoder?

One architecture, one objective, one stream of tokens: pretraining scales cleanly over raw text with no per-task formatting, the same model handles any task framed as continuation, and the KV cache makes autoregressive serving efficient. On top of that, in-context learning ended up substituting for much of what the encoder-decoder's task structure provided.

But encoder-only didn't die. In a production RAG stack, the embedding model and the reranker are usually compact bidirectional transformers, because when you need a vector or a relevance score for a whole passage, seeing it in both directions beats causal masking.

> **In plain terms:** there are two ways to build a transformer. One reads the whole text at once (encoder); the other reads left to right predicting what comes next (decoder). The second won for generation, but the first is still better at turning a text into a vector — which is exactly what RAG needs.

> **What they're looking for:** the encoder-only survival in RAG. Almost nobody mentions it, and it shows you've worked with the real stack.

---

### How does the KV cache work and why does it matter?

In autoregressive generation, each new token needs the keys and values of every preceding token. Without a cache you recompute them each step, giving quadratic cost. With a cache, you store K and V per token and per layer, and generation latency grows close to linearly.

The price is memory. The KV cache grows linearly with sequence length *and* with batch size. That's the constraint that dominates serving. Standard multi-head attention uses separate K and V projections for each of the h heads, multiplying cache size by h. Grouped-query attention shares K and V across groups of heads and cuts the cache without the quality loss of multi-query attention. Multi-head latent attention goes further by compressing latently.

> **In plain terms:** to write token number 500, the model needs to have looked at the previous 499. Recomputing that every time makes cost explode. The KV cache saves that work. The price is memory, and that memory is why you can't serve unlimited users from one GPU.

> **What they're looking for:** that you say explicitly that the KV cache is what limits achievable batch size.

---

### What is the context window and what happens when you exceed it?

It's the maximum number of tokens the model processes in one request, input plus output. Exceed it and the API returns an error, not a degraded answer.

The important part is that quality degrades well before the hard limit: models attend worse to tokens in the middle of long contexts, the problem known as *lost in the middle*. That's why RAG beats stuffing everything into the window when the corpus is large, even with 200K or 1M windows. And it's why chunking still matters regardless of window size: latency and cost both scale with context length.

> **In plain terms:** it's how much text you can hand over at once. Going past it throws an error, but the important thing is that well before you hit the limit, quality has already dropped, because the model pays less attention to whatever landed in the middle.

> **What they're looking for:** that you know about the pre-limit degradation, not just the token count.

---

### You're serving a 70B model and doubling the batch size barely improves throughput. Why?

You're in the memory-bandwidth-bound regime. During decoding, each new token requires reading all model weights from HBM, and arithmetic intensity is very low — on the order of O(1) FLOPs per byte loaded. Doubling the batch amortizes the cost of loading weights, but only until you saturate compute or hit the memory ceiling, since the KV cache grows linearly with batch size.

The levers: quantization to shrink the weights, vLLM-style paged attention to handle KV memory fragmentation, or tensor parallelism to add aggregate bandwidth across GPUs.

> **In plain terms:** the GPU is waiting for data to arrive, not doing math. Adding users helps because each trip to memory serves more people, but at some point memory fills with KV cache and nobody else fits.

> **What they're looking for:** the regime diagnosis (memory-bound vs compute-bound) before proposing solutions.

---

### Sinusoidal positional encoding or RoPE for 32K sequences?

RoPE. Instead of adding a positional vector to the embedding, it applies rotation matrices directly to the query and key vectors, so attention depends on relative rather than absolute position. That extrapolates far better to lengths not seen during training, and it's what enables the context extension techniques (position interpolation, YaRN).

It's the de facto default in modern autoregressive models.

> **In plain terms:** a transformer has no idea what order the words are in unless you tell it. There are two ways to tell it, and the modern one works better with texts longer than what it saw in training.

> **What they're looking for:** that you name relative vs absolute position as the reason, not just that RoPE is what everyone uses.

---

### Pre-norm or post-norm for a 70B model?

Pre-norm. It places LayerNorm before the attention and feedforward sub-blocks, which leaves the residual stream as a clean identity path and makes gradient magnitudes more uniform across depth. It dramatically improves training stability at scale and usually removes the need for the careful learning-rate warmup that post-norm demands.

Post-norm can give slightly better final performance on small models, but at 70B the instability risk makes it impractical without significant additional engineering.

> **In plain terms:** it's about where a normalization step sits inside each block. Sounds minor, and it decides whether a large model can be trained without blowing up. If your role doesn't touch training, recognizing the term is enough.

> **What they're looking for:** that you separate final quality from training stability. They're different axes.

---

### What is tokenization and why does it matter to you as an AI engineer?

BPE or variants: text is split into subwords by statistical frequency. It matters for three practical reasons. First, cost is billed per token and non-English languages consume more tokens per character, so the same prompt in Spanish can cost meaningfully more. Second, identifiers, codes, and numbers fragment in odd ways, which degrades exact matching and arithmetic. Third, your chunking token counts have to be computed with the model's actual tokenizer, not approximated by characters.

> **In plain terms:** the model doesn't see letters or words, it sees fragments. That explains why it charges you differently in Spanish than in English, and why it sometimes stumbles on numbers and codes — it sees them chopped up strangely.

> **What they're looking for:** the economic angle and the chunking angle. That's what separates the textbook answer from someone who pays a token bill.

---

### What are temperature and top-p, and when do you touch them?

Temperature scales the logits before the softmax: higher flattens the distribution and increases diversity. Top-p (nucleus sampling) truncates to the smallest set of tokens whose cumulative probability exceeds p.

In production systems with tools, the right answer is almost always temperature at or near zero for decision steps and structured extraction, raising it only for generative steps where variety adds value. And even at temperature zero you don't get guaranteed determinism: non-invariant batching can change the output depending on who you shared a batch with.

> **In plain terms:** these are the dials for how creative or predictable the model is. For tasks where you always want the same thing, they go to the minimum. Just don't assume the minimum guarantees identical outputs — it doesn't.

> **What they're looking for:** that you mention temperature zero isn't determinism. It's a detail only someone who got burned by it knows.

---

### How do you mitigate hallucinations?

There's no single fix. In layers: grounding with retrieval and mandatory citations with verifiable spans; prompting that explicitly permits saying "I don't know"; structured output validation against a schema; post-hoc verification with a faithfulness judge against the retrieved context; and at the product level, showing the source so a human can verify cheaply.

What does *not* work reliably: fine-tuning to inject knowledge, or asking the model to self-assess confidence without external evidence.

> **In plain terms:** hallucinating means confidently answering something that isn't in any source. There's no single solution. You attack it by giving it the sources, letting it say it doesn't know, and verifying afterward that what it said is actually in those sources.

> **What they're looking for:** that you treat hallucination as a systems problem, not a prompting problem.

---

[← Glossary](01-glossary.md) · [Contents](README.md) · [Next: Embeddings and vector search →](03-embeddings-and-vector-search.md)

# 01 — Glossary

*The vocabulary the rest of the book assumes.*

If any of these terms doesn't feel obvious, read it here first. The rest of the book uses them without redefining them — which is exactly what will happen in an interview.

---

## Model and generation

**Token** — The unit a model reads and writes in. Not a word: a subword fragment. "Retrieval" might be two or three tokens, and a code like AX-4471 might be five. Everything is billed and limited in tokens, so it's simultaneously the unit of cost, of context, and of latency.

**Tokenizer** — The component that turns text into tokens. Each model family has its own, which is why the same text costs differently across models. Non-English languages consume more tokens per character.

**Context / context window** — Everything the model sees in one call: system prompt, history, retrieved documents, and the question. The window is the maximum that fits. The model remembers nothing between calls — if it isn't in the context, it doesn't exist.

**Parameters** — The trained weights. A 70B model has seventy billion of them. This determines how much GPU memory it needs to run.

**Parametric knowledge** — What the model "knows" from training, as opposed to what you pass it in context. It's the source of hallucination when retrieval returns nothing useful and the model answers anyway.

**Inference** — Running the model to get an answer, as opposed to training it. Nearly all AI engineering work is about inference.

**Prefill and decode** — The two phases of a generation. Prefill processes the entire input prompt at once (fast, compute-heavy). Decode generates output tokens one at a time (slow, memory-bound). They have opposite performance profiles, which is why they're optimized differently.

**TTFT / ITL** — Time To First Token: how long before the first character appears. Inter-Token Latency: the gap between tokens. With streaming, users perceive TTFT, not total time.

**Temperature** — How much randomness is in the generation. Zero is as deterministic as it gets; higher values give more variety. Decision steps and structured extraction use zero.

**Streaming** — Returning tokens as they're generated instead of waiting for the full response. It speeds up nothing, but it radically changes perceived latency.

---

## Retrieval and RAG

**RAG** — Retrieval-Augmented Generation. Find relevant information in your corpus and pass it to the model in context so it answers from that. It's the standard way to make a model answer questions about data it never saw in training.

**Embedding** — A vector of numbers representing the meaning of a piece of text. Similar texts produce nearby vectors. This is what makes search by meaning possible rather than search by words.

**Embedding model** — The model that produces those vectors. It's a different thing from the LLM that generates text, and switching it forces you to reprocess your entire corpus.

**Chunk** — A fragment of a document. Documents get split because they don't fit whole in context and because searching over smaller fragments is more precise. How you split them is one of the most consequential decisions in the system.

**Vector index / vector DB** — The data structure that finds the vectors most similar to a given one without comparing against all of them. Milvus, Qdrant, Weaviate, and pgvector are implementations.

**ANN** — Approximate Nearest Neighbor. You accept some loss of exactness in exchange for search that's thousands of times faster. Every production vector index is approximate.

**Recall (in retrieval)** — Of everything relevant that existed, what fraction did you retrieve. It's the metric that matters most in the first stage: what you didn't retrieve, the model cannot use.

**BM25 / lexical search** — Search by word matching, weighted by how rare each word is. It's "classic" search. It wins wherever the exact term matters.

**Hybrid search** — Combining lexical and semantic search and fusing the two rankings. It's the reasonable default, but it only helps if each leg fails on different queries.

**Reranking / cross-encoder** — A second model that takes the query and each candidate together and orders them by actual relevance. Far more precise than vector search and far more expensive, which is why it's applied only to the top 50–100 results.

**Bi-encoder** — The embedding model: it encodes query and document separately, which is what lets you precompute the index. Fast but lossy. A cross-encoder sees them together: precise, but nothing can be precomputed.

**Grounding / faithfulness** — Whether the answer is actually supported by the retrieved context rather than invented. It's the central quality metric in RAG.

---

## Agents

**Agent** — An LLM using tools in a loop: it thinks, calls a tool, sees the result, thinks again. The difference from a pipeline is that the sequence of steps isn't defined in advance.

**Workflow** — A predefined sequence of steps with LLMs inside. If you can draw the graph, it's a workflow. Cheaper, faster, and more testable than an agent, and in most cases it's enough.

**Tool / function calling** — A function the model can request. The model doesn't execute anything: it returns a function name and arguments, and your code decides whether to run it. That detail is the foundation of all agent security.

**Trajectory** — The full sequence of steps, tool calls, and results in one agent run. It's what you inspect to understand why something failed.

**Multi-agent** — Several coordinated agents, typically a lead that decomposes work and subagents that solve parts. Costs roughly 15x a chat interaction and is justified only in specific cases.

**Context engineering** — Deciding what information enters the context at each step. The evolution of prompt engineering: the problem is no longer writing the perfect instruction but managing a limited attention budget.

**Compaction** — Summarizing completed work and storing it externally to free up context and continue. It's what makes hours-long tasks possible.

**Harness / scaffold** — The code around the model: how tools are exposed, how errors are handled and surfaced, how many retries there are, how context is assembled. It moves results more than the model does.

**MCP** — Model Context Protocol. A standard for connecting models to tools and data, so each integration is written once and works with any compatible client.

**ReAct** — The foundational agent pattern: alternate reasoning and action, observing the result of each action before deciding the next.

---

## Evaluation and operations

**Eval** — A test for an AI system. Like a unit test, but over outputs that aren't exactly reproducible, so it's measured against criteria rather than equality.

**Offline vs online evals** — Offline runs against a fixed dataset in CI and catches regressions reproducibly. Online scores real production traffic and catches what you didn't anticipate. You need both.

**Error analysis** — Reading real traces by hand, labeling how they failed, and grouping the patterns. It comes before writing any eval, and it's the step most people skip.

**LLM-as-judge** — Using a model to score another model's output against a rubric. Useful for criteria that require judgment, dangerous if you never measure how much it agrees with humans.

**Ground truth** — The known correct answer you compare against. In some domains it exists (tests that pass, historical analyst decisions) and in others you have to build it.

**Benchmark** — A standardized task set for comparing systems. SWE-bench, GAIA, tau-bench. Useful for orientation, not as a guarantee of behavior on your case.

**pass^k** — Success rate requiring the system to get it right across k runs, not one. It reflects real reliability, because in production the same task gets retried.

**Trace and span** — A trace is the full record of one request. A span is each step inside it: a model call, a tool, a retrieval. Nested, they form the tree that lets you reconstruct what happened.

**Observability** — Being able to answer new questions about system behavior without deploying new code. It's more than monitoring: monitoring tells you something is wrong, observability lets you find out why.

**OpenTelemetry / OTel** — The open telemetry standard. Its GenAI Semantic Conventions define how to name spans and attributes for model calls, tools, and agents, so you aren't locked into one vendor's format.

**Drift** — The system getting worse over time without anyone changing anything, because the model, the data, or the kinds of questions people ask changed.

**SLO** — Service Level Objective. The stated target for service quality, for example p95 latency under two seconds. It tells you when to act.

---

## Serving and adaptation

**KV cache** — The intermediate computations for already-processed tokens, stored so they don't get recomputed for every new token. It's what makes generation viable, and its size is the primary constraint in serving.

**Batching** — Processing multiple requests together on the GPU. It's what makes inference economical, because a GPU serving one request is mostly idle.

**Continuous batching** — Adding new requests to the in-flight batch as soon as a slot frees up, instead of waiting for the whole batch to finish. Eliminates GPU dead time.

**PagedAttention** — Managing KV cache memory in blocks with a page table, like an operating system's virtual memory. Eliminates waste from fragmentation.

**Quantization** — Storing weights at lower precision (4 bits instead of 16, say) so the model takes less memory. You lose some quality and gain a lot on cost.

**Prompt caching** — The provider caches the processing of the beginning of your prompt for reuse. It lowers cost and latency, and forces you to order your prompt from most stable to most variable.

**Fine-tuning** — Continuing to train a model on your data to change how it behaves. It's for form (format, style, vocabulary), not for injecting facts that change.

**LoRA / QLoRA** — Techniques for fine-tuning by training only 0.1–1% new parameters instead of all of them. QLoRA additionally compresses the base model to 4 bits. This is what made fine-tuning accessible.

**Distillation** — Training a small model to imitate a large one on a specific task. Done at the end, once you have evals to verify the small one didn't break.

**Open-weight model** — A model whose weights you can download and run yourself. Gives you control and data residency, at the cost of operating it.

---

## Security

**Prompt injection** — Getting the model to follow an attacker's instructions instead of yours. It happens because instructions and data travel on the same channel and the model can't distinguish them.

**Indirect injection** — The dangerous variant: instructions hidden in content the system reads (a document, a ticket, a web page) rather than in what the user typed.

**Guardrail** — A control that filters or blocks dangerous inputs and outputs. A layer of defense, never the only one.

**Excessive agency** — Giving the agent more permissions or more tools than it needs. It's what turns a successful injection into an actual incident.

**Blast radius** — How much damage the system can do when something goes wrong. Reducing it is more effective than trying to ensure nothing ever goes wrong.

**Sandboxing** — Running code or actions in an isolated environment, without credentials and without network access, so an error or an attack can't escape.

---

[← Back to contents](README.md) · [Next: LLM fundamentals →](02-llm-fundamentals.md)

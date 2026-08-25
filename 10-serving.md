# 10 — Serving, latency, and cost

*Mandatory chapter: Anthropic asks about inference batching design recurrently, in more than one variant.*

---

## Before you start

Even if you're never going to operate GPUs, you'll be asked. And understanding why inference is expensive makes you take better architectural decisions even when you only use an API.

The mental model: generating text is slow because tokens come out one at a time and each one requires reading all the model's weights from GPU memory. Reading weights is expensive; doing the math is cheap. So the only way a GPU pays off is by serving many users at once while it reads those weights a single time. That's batching, and it's the central idea of all modern serving.

The problem is that requests don't arrive at the same time or run for the same length. Static batching waits for everyone to finish and wastes GPU. Continuous batching admits new people as soon as a slot frees up. That single difference explains most of the throughput gain of modern engines.

If your role is application-side, the level you need is being able to explain continuous batching, KV cache, and prompt caching. The rest is context.

---

### Design an end-to-end batching system for LLM queries, with users waiting synchronously and up to 100 inputs per batch.

Structure: input queue with priority, a scheduler that assembles batches, an admission policy, execution, and output streaming. The decisions they want to hear are three: how long I wait to fill a batch, what I do with requests of very different lengths, and how I stop a long prompt from blocking everyone.

The modern answer is **continuous batching**, not static: the scheduler adds new requests to the in-flight batch after each forward pass, as soon as a sequence finishes, instead of waiting for the whole batch. That eliminates the GPU idle time caused by trailing sequences. The Orca paper called this *iteration-level scheduling*, and it's the main reason for vLLM's throughput jump over a naive PyTorch loop.

Close with: an explicit TTFT SLO, backpressure when the queue grows, timeouts, and observability on queue depth and GPU utilization.

> **In plain terms:** the GPU only pays off if it serves several people at once. The real question is how long you wait to gather people before starting, knowing whoever is already waiting wants their answer now.

> **What they're looking for:** that you reach continuous batching on your own and explain why static wastes.

---

### What is PagedAttention?

KV cache memory management in fixed-size blocks, with a page table per sequence, analogous to virtual memory in an operating system. It solves fragmentation: without paging you have to reserve contiguous memory for each sequence's maximum possible length and waste most of it.

The additional benefit is sharing blocks between sequences with a common prefix, which is what makes prefix caching and parallel sampling cheap.

> **In plain terms:** the same idea as a computer's virtual memory, applied to the model's memory. Instead of reserving a big block just in case for each user, it's split into small pieces and only what's needed gets used.

> **What they're looking for:** the virtual memory analogy and the prefix-sharing benefit.

---

### What is chunked prefill and what problem does it solve?

Continuous batching introduces a scheduling conflict when a new request arrives while others are decoding. Processing the new request's whole prompt in one prefill minimizes its TTFT, but a long prefill delays the next token for everyone currently decoding. In a streaming application, the user sees output pause while someone else's prompt is processed.

Chunked prefill splits the prompt into smaller token ranges and schedules them across several iterations, interleaved with decode steps. It trades a little TTFT for the new request against ITL stability for everyone.

> **In plain terms:** if someone shows up with an enormous text and you process it all at once, everyone currently receiving their answer sees a pause. Splitting it into pieces spreads the inconvenience.

> **What they're looking for:** that you explain the conflict between one request's TTFT and everyone's ITL.

---

### When does batching stop helping?

When the model doesn't fit in GPU memory with enough headroom for the KV cache. No batching strategy helps there: batching optimizes available compute and memory, it doesn't create them. The exits are quantizing — INT4/INT8 cuts memory 2 to 4 times with small quality loss — or moving to a larger GPU.

And an architectural precision: if you route requests to different models by complexity, the batching configuration is per model, not global.

> **In plain terms:** if the model barely fits on the GPU, no organizational strategy helps. There you shrink the model or buy a bigger GPU.

> **What they're looking for:** that you can identify the hard limit instead of proposing more tuning.

---

### What other inference optimization techniques do you know?

Prefix caching for system prompts and shared context. Speculative decoding: a small model proposes several tokens and the large one verifies them in a single forward pass, cutting latency when the acceptance rate is high. Prefill/decode disaggregation into separate pools, because they're workloads with opposite profiles (prefill is compute-bound, decode is memory-bound). Quantization of weights and of the KV cache. Tensor and pipeline parallelism.

At the application layer, which usually returns more than kernel tuning: semantic response caching, model routing by complexity, prompt compression, and a per-request token budget in agents.

> **In plain terms:** there are GPU-level tricks and application-level tricks. The second kind — caching repeated answers, using a small model when it suffices — usually saves more and is far easier.

> **What they're looking for:** that the application layer shows up. Many candidates stop at the GPU.

---

### How do you get determinism for auditing or compliance?

Temperature zero isn't enough: non-invariant batching means the result depends on who you shared a batch with. vLLM exposes `VLLM_BATCH_INVARIANT=1`, which forces identical results regardless of batch size, with a small throughput penalty.

For a regulated domain that's worth it in the evaluation pipeline and in auditable flows. Complementarily: version prompts, pin the model version, and store the full trace with inputs and parameters so the decision can be reconstructed.

> **In plain terms:** even with randomness set to zero, the answer can change depending on who you shared the GPU with. If you need strict reproducibility, you have to ask for it explicitly and pay a little performance.

> **What they're looking for:** that you know temperature zero doesn't give determinism. Almost nobody has this detail.

---

### How do you calculate the cost of an agent?

Per step, not per request. You decompose: input tokens per step (which grow if you drag context), output tokens, number of steps, and calls to auxiliary models (judge, rewriter, embeddings). Multiply by each model's price per token. That gives you cost per completed task, which is the unit that matters — not cost per call.

Levers ordered by typical return: reduce the number of steps, prompt-cache the stable prefix, route to a small model whatever doesn't need the large one, and only then compress prompts.

> **In plain terms:** count per step, not per conversation. Context accumulates and grows, so step ten costs much more than step one.

> **What they're looking for:** cost per completed task, not per call.

---

### When is a self-hosted open-weight model worth it?

When volume is high and stable, when data residency or regulatory constraints prevent sending data to a third party, when you need predictable latency without depending on a provider's queue, or when you'll serve many fine-tuned adapters.

The real cost isn't the GPU: it's the operation. Sizing, upgrades, on-call, and falling behind the quality frontier. For low or medium volumes, the API usually wins by a wide margin.

> **In plain terms:** downloading the model and running it yourself gives you control and lets you meet data requirements, but the real cost isn't the GPU — it's that now someone has to operate and maintain it.

> **What they're looking for:** that you mention operational cost, not just price per token.

---

### How do you reduce perceived latency without changing the model?

Token streaming to cut perceived TTFT. Parallelize whatever isn't sequentially dependent (retrieval and independent tool calls). Speculative response: start showing work while it's verified. Precompute the predictable. And in agents, show step progress, which dramatically lowers the perception of waiting even when total time is unchanged.

And the boring lever that returns most: take steps off the critical path.

> **In plain terms:** it doesn't always need to be faster. Often it's enough that it starts showing something sooner, and that you do in parallel whatever doesn't depend on anything.

> **What they're looking for:** that you separate real latency from perceived latency.

---

[← Observability](09-observability.md) · [Contents](README.md) · [Next: Fine-tuning →](11-finetuning.md)

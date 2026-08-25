# 11 — Fine-tuning and adaptation

---

## Before you start

This is the chapter where most people propose the wrong solution, because fine-tuning sounds like the serious answer and almost never is.

The mental model, in one line: **fine-tuning changes how the model behaves, RAG changes what information it has.** If the problem is that it doesn't know something, fine-tuning is the wrong tool — you'll make it sound more confident without knowing more. If the problem is that it doesn't respect your format, tone, or vocabulary, then it helps.

The correct order is prompt, then RAG, then fine-tuning, then distillation. Each rung is more expensive and less reversible than the last. The question "should we fine-tune?" almost always arrives before the previous rung has been exhausted.

And what decides the outcome isn't hyperparameters: it's the dataset. Five hundred clean examples beat five thousand noisy ones, consistently.

---

### RAG or fine-tuning?

Fine-tuning is for form, not facts. It shapes behavior, style, structured output, and refusal patterns — not for injecting knowledge that changes weekly. RAG injects updatable knowledge at query time.

The correct sequence is prompt, then RAG, then fine-tune, then distillation. The question "should we fine-tune" almost always arrives before the prior work is done, and the honest answer is usually "not yet." Most production systems end up combining both: a light adapter over a strong base, paired with retrieval rather than replacing it.

> **In plain terms:** if the problem is that the model doesn't know something, give it the information. If the problem is that it knows but answers in the wrong format or tone, then you train.

> **What they're looking for:** form vs facts. It's the cleanest formulation.

---

### What does fine-tuning fix that prompting and RAG can't?

Three concrete things with current frontier models: exact adherence to an output schema, very narrow domain vocabulary, and consistent brand voice or style. Plus: when the required prompt has grown so long it's expensive, when you need lower latency, or when you want a small model to imitate a large one (distillation).

> **In plain terms:** the concrete cases where it's worth it. Exact format, very specific jargon, and consistent voice. Not "so it answers better."

> **What they're looking for:** concrete cases, not the generic claim that it improves performance.

---

### LoRA, QLoRA, full fine-tuning.

Full updates all weights: maximum memory and maximum risk of catastrophic forgetting. LoRA freezes the base and inserts low-rank adaptation matrices into the attention and MLP layers, training roughly 0.1% to 1% of parameters, with adapters of 50 to 500 MB. QLoRA adds 4-bit NF4 quantization over the frozen base plus paged optimizers, which is what made fine-tuning 70B-class models on a single GPU viable.

2026 practice: QLoRA is the default for single-GPU; LoRA without quantization when you have multi-GPU and want maximum throughput. Both target the same rank-r delta and are compatible with merging at inference. Typical starting hyperparameters: r=16, alpha=16, target modules all-linear.

> **In plain terms:** training the whole model is very expensive. LoRA trains only a small accessory that clips onto the model and achieves nearly the same. QLoRA additionally compresses the original model so it fits on a single card.

> **What they're looking for:** that you know QLoRA is the default because of a memory constraint, not because of quality.

---

### How much data do you need, and of what quality?

Typical orders of magnitude: 500 to 2000 hand-curated examples for most adaptation tasks. Quality beats quantity consistently: 500 clean examples beat 5000 noisy ones.

What kills first attempts isn't hyperparameters, it's the dataset: examples inconsistent with each other, contamination between train and validation, and missing negative or refusal cases.

> **In plain terms:** less than people think, but much cleaner than what people have. The real work is assembling the dataset, not choosing the parameters.

> **What they're looking for:** that you put the focus on the dataset, where the real work is.

---

### SFT, DPO, RLHF: when each?

SFT when you have examples of the desired output. DPO when you have paired preference data and want a single supervised-style training pass without a reward model. Full RLHF with PPO when you need an explicit reward model and an optimization loop, which is more expensive and more fragile. ORPO and KTO are variants that simplify parts of the pipeline.

For the vast majority of product cases, SFT is enough, and DPO is the next rung when the problem is preference rather than correctness.

> **In plain terms:** three ways to train depending on what data you have. Examples of what you want, comparisons between two answers, or a reward system. The first is almost always enough.

> **What they're looking for:** that you tie each method to the type of data available.

---

### How do you know your fine-tune worked?

A held-out set with task metrics plus LLM-as-judge on faithfulness, tool-call correctness, and instruction following. And crucially: score the fine-tuned model and the base model on exactly the same prompts, and ship only if the delta is real.

Watch for regressions outside the target task: a fine-tune that improves format and degrades general reasoning is a net negative change even when the target metric goes up.

> **In plain terms:** compare the trained model against the original on the same questions. And check whether it improved at what you wanted while getting worse at something else, which is what usually happens.

> **What they're looking for:** the base vs fine-tuned comparison on identical prompts, and collateral regressions.

---

### What is distillation and when do you use it?

Training a small model on a large model's outputs so it imitates it on a bounded task. It's used at the end of the road, when you already have a working system with the large model, you already have evals to verify the small one doesn't degrade, and volume justifies the cost and latency savings.

The prerequisite is having evals. Without them you can't know whether the distilled model broke on the cases that matter.

> **In plain terms:** teaching a small model to imitate a large one on a specific task. Done at the end, when you already have a way to verify the small one didn't break anything.

> **What they're looking for:** that you place it at the end of the sequence, not as a shortcut.

---

### How do you serve many fine-tuned adapters?

Adapter hot-swapping: a shared base in memory with LoRA adapters loaded per request, letting you serve dozens of variants without replicating the base. vLLM and other engines support it. The alternative is merging the adapter into the base and serving separate models, which gives better per-request latency but multiplies memory.

The decision depends on how many variants there are and how uniform traffic is across them.

> **In plain terms:** if you have twenty trained versions, don't load twenty models. Load one and clip on the right accessory for each request.

> **What they're looking for:** that you know the multi-LoRA pattern.

---

[← Serving](10-serving.md) · [Contents](README.md) · [Next: Security →](12-security.md)

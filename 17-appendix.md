# 17 — Appendix: numbers and phrases

*Concrete data is what makes an answer sound like experience rather than reading. These are the ones with the highest return.*

---

## Numbers

Verify before citing — several of these move quarterly.

- Multi-agent systems consume roughly **15x more tokens** than a standard chat interaction.
- Anthropic: an Opus lead with Sonnet subagents outperformed the single-agent setup by **more than 90%** on their internal research eval.
- An agent that tests tools and rewrites their descriptions cut task completion time by roughly **40%**.
- Contextual retrieval plus reranking: up to **~67% fewer** top-20 retrieval failures (Anthropic's number — treat it as directional).
- **pass^4 typically lands 15 to 25 points below pass^1** on agent benchmarks.
- **0 of 15** major agent benchmarks integrate cost or safety into their headline rubric; **13 of 15** use binary metrics.
- Top agent benchmark scores are inflated by **5 to 15 points** through contamination, scaffolding, and single-run reporting.
- MAST taxonomy: **System Design Issues ~44%** of failures (step repetition ~16%, termination conditions ~12%), **Inter-Agent Misalignment ~32%**.
- Agentic chunking costs **10 to 50x** the indexing cost of fixed-size.
- LoRA trains **0.1% to 1%** of parameters; adapters are **50 to 500 MB**.
- Typical fine-tuning: **500 to 2000** curated examples. 500 clean beat 5000 noisy.
- INT4/INT8 quantization: **2x to 4x** less memory with small quality loss.
- Indirect injection in agentic coding (Claude Opus 4.5 system card): **4.7%** at 1 attempt, **33.6%** at 10, **63.0%** at 100.
- Retrieval with governed metadata: **~82.5%** precision versus **~73.3%** with content alone (IEEE study).
- OTel GenAI semantic conventions: **v1.41**; native Datadog support since **v1.37+**.
- Inherited defaults: LlamaIndex `SentenceSplitter` 1024/20; `HierarchicalNodeParser` 2048/512/128.
- In voice, silence beyond roughly **800 ms** reads as the system having failed.
- pgvector is comfortable into the **tens of millions** of vectors; beyond that HNSW rebuild times become the constraint.

---

## Phrases that reposition the conversation

- An agent is an LLM using tools in a loop. If you can draw the graph of steps, it's a workflow and it should be one.
- Context engineering is finding the smallest set of high-signal tokens that maximizes the probability of the desired outcome.
- The prompt is a suggestion; the harness is a guarantee.
- LLM output is untrusted input.
- Analytics tells you what users did; evals tell you whether the AI did its job well.
- Hybrid search only helps if the two legs fail on different queries.
- Fine-tuning is for form, not for facts.
- Tool-calling reliability beats benchmark score.
- Error analysis first, eval infrastructure second.
- Cost per completed task, not per call.
- The optimal stack your team can't operate performs worse than the mediocre one they know cold.
- Reduce the blast radius on the assumption the preventive control will fail at some point.

---

## Mistakes that eliminate candidates

- Answering "I'd tune the prompt" to a retrieval or architecture problem.
- Proposing multi-agent without being able to say when you wouldn't use it.
- Describing a RAG pipeline without mentioning how you'd evaluate it.
- Measuring only an agent's final answer.
- Using LLM-as-judge without having measured agreement with humans.
- Citing a benchmark score as though it were an SLA.
- Talking about cost only in price per token, without counting steps or accumulated context.
- Saying that with 1M context RAG is no longer needed.
- Having no answer for what goes between the LLM and the production database.
- Describing an architecture without knowing how you'd deploy it or roll it back.

---

## How to package what you already have

Your advantage isn't having read this book — it's having operated these systems. This material exists so you can *name* what you already do using the vocabulary the market uses.

Direct translations worth having ready:

- Synthetic generation for a regulated domain → **eval data generation and a data flywheel** when you don't have production logs.
- Writer/judge pipelines → **LLM-as-judge with error analysis**, including the judge's own failure modes.
- Multi-agent in a production domain → **context isolation** and the criterion for when a subtask justifies a subagent.
- Classical optimization plus agents → this one is rare and it's yours: knowing when the problem has an exact solution and the LLM is unnecessary. In a market where everyone puts an agent everywhere, being the person who says "this needs a solver, not an agent" reads as seniority, not resistance.

Prepare five STAR stories where the axis is **a failure you caught by measuring**, not a feature you delivered. That's what this loop rewards.

---

[← Stack and deployment](16-stack-and-deployment.md) · [Contents](README.md) · [Next: AI-assisted search →](18-ai-search.md)

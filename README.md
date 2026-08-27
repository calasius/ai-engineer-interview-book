# The AI Engineer Interview Book

**Production agents, RAG, evals, observability, serving, and security — questions, answers, and the reasoning behind them.**

A preparation guide for senior AI engineering roles. Around 125 questions with answers written at the level expected of someone who has shipped these systems, fifteen full system design cases, a monitoring and evaluation playbook for ten use case archetypes, and a stack and deployment reference.

---

## Table of contents

| # | Chapter | What it covers |
|---|---------|----------------|
| — | [How to use this book](#how-to-use-this-book) | Reading strategies, what the loop actually looks like |
| 01 | [Glossary](01-glossary.md) | The 60 terms the rest of the book assumes |
| 02 | [LLM fundamentals and internals](02-llm-fundamentals.md) | Transformers, KV cache, context, tokenization, sampling |
| 03 | [Embeddings and vector search](03-embeddings-and-vector-search.md) | HNSW, IVF+PQ, DiskANN, filtered search, index operations |
| 04 | [RAG](04-rag.md) | Chunking, hybrid search, reranking, failure modes, long context |
| 05 | [Agents and orchestration](05-agents.md) | When not to, multi-agent, loops, tools, harnesses |
| 06 | [Context engineering and memory](06-context-engineering.md) | Attention budget, compaction, memory design, prompt caching |
| 07 | [Tools, function calling, and MCP](07-tools-and-mcp.md) | Schema design, error handling, structured output, testing |
| 08 | [Evals](08-evals.md) | Error analysis, judges, agent metrics, benchmarks, pass^k |
| 09 | [Observability and monitoring](09-observability.md) | OTel GenAI conventions, tracing, cost attribution, drift |
| 10 | [Serving, latency, and cost](10-serving.md) | Continuous batching, PagedAttention, chunked prefill, budgets |
| 11 | [Fine-tuning and adaptation](11-finetuning.md) | RAG vs fine-tuning, LoRA/QLoRA, datasets, distillation |
| 12 | [Security and guardrails](12-security.md) | Prompt injection, the lethal trifecta, excessive agency |
| 13 | [System design: fifteen cases](13-system-design-cases.md) | Full worked cases with follow-up questions |
| 14 | [Behavioral](14-behavioral.md) | The stories that land in AI roles |
| 15 | [Monitoring and evaluation by use case](15-monitoring-by-use-case.md) | What to put on the dashboard, per archetype |
| 16 | [Stack, cloud services, and deployment](16-stack-and-deployment.md) | Layer-by-layer options, cloud equivalents, rollout |
| 17 | [Appendix: numbers and phrases](17-appendix.md) | What to memorize |
| 18 | [AI-assisted search](18-ai-search.md) | Embeddings and model selection, semantic vs. exact-term retrieval (incl. hypencoders), vector DB landscape and per-DB config, chunking, hybrid search, GraphRAG, query understanding, reranking (incl. MUVERA), learning to rank, click models and judge calibration, adaptive/agentic search, and a unified reference architecture — with worked equations and architecture diagrams |

---

## How to use this book

### The three parts, and who each is for

**Chapters 01–12 are the question bank.** Each question has an answer at senior level, a plain-language restatement, and a line called *What they're looking for* — the specific point the interviewer is actually evaluating. That line often matters more than the full answer. It's what you need to say even if you say everything else differently.

**Chapters 13–15 are the applied part.** Design cases and monitoring playbooks. This is where you practice out loud rather than read.

**Chapters 16–17 are reference.** Open them when you need them.

### Don't memorize the answers

Memorize the decision axes and the numbers in the appendix. The goal is to defend a position under follow-up questions, not to recite. Every question in chapters 13 and 15 comes with the follow-ups that typically arrive, because the first diagram is almost always fine — what separates candidates is what happens when the interviewer pushes.

### What the loop actually looks like

Based on candidate reports from Anthropic, OpenAI, Scale AI, Sierra, xAI, Databricks, Perplexity, and Glean through 2026: it's the same SWE and ML loop as always, with retrieval, serving, and agents layered on top. A rough mix is 40% RAG/evals/agents, 30% production systems, 20% LLM internals, 10% behavioral, though this varies significantly by company.

The baseline moved. Knowing what a vector database is no longer scores points — it's the price of entry. The interview starts one level above that, in system design that assumes the fundamentals.

Two questions show up often enough to prepare specifically: designing an inference batching system for a single GPU with users waiting synchronously (Anthropic), and designing a claims agent with RAG while controlling token cost (Scale AI). Both are worked as full cases in chapter 13.

### If you have two weeks

1. Chapter 08 (evals) — the highest-return chapter in the book. If you prepare one, prepare this one.
2. Chapter 05 (agents) plus the four Anthropic engineering posts and the Cognition post referenced there. They're free, short, and the most-cited material in these conversations.
3. Chapter 04 (RAG) and chapter 03 (vector search).
4. Chapter 10 (serving) — enough to answer the batching question.
5. Chapters 13 and 15, out loud and timed.

### If you're learning rather than reviewing

Start with chapter 01, and read the *Before you start* section that opens every chapter. Those sections give you the mental model that makes the rest make sense — they're not summaries. The *In plain terms* callouts under each answer translate the technical version without metaphor.

### A note on shelf life

The reasoning in this book ages well. The specific numbers, benchmark scores, product names, and service capabilities do not. Anything cited here should be verified before you repeat it in an interview — and saying "let me check the current number" is a better answer than confidently citing a stale one. Chapter 16 in particular describes a landscape that reshapes every few months.

---

## Practicing with this book

The most effective use isn't reading. It's these three exercises:

**Error analysis on your own work.** Take anything you've built, read fifty real conversations or traces, and label how each one failed. Count the distinct failure types. That exercise alone produces material for an entire interview.

**Write six system design answers.** Pick six cases from chapter 13, write the answer, then say it out loud with a timer. Something that takes ninety seconds in your head takes three and a half minutes spoken.

**Build one small eval suite.** Documented error analysis, one versioned judge with measured human agreement, and a CI gate. This is literally what a take-home will ask for.

---

*Last substantive revision: August 2026.*

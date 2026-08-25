# 06 — Context engineering and memory

*The term was coined in 2025 and is already mandatory interview vocabulary.*

---

## Before you start

When an agent runs twenty steps, the context fills with garbage — results from tools already consumed, stale reasoning, documents that turned out useless. Managing that is the difference between an agent that works for ten steps and one that works for two hundred.

The mental model: think of context as a budget that depletes, not a space that fills. Even if a million tokens fit, the model's attention is distributed across everything present, and putting irrelevant things in takes attention away from what matters. So the goal isn't to fill the window but to curate the smallest set of information that resolves the current step.

The three techniques worth being able to name: compaction (summarize what's done and free space), external memory (store outside and retrieve when needed), and just-in-time exploration (let the agent fetch what it needs rather than preloading everything just in case).

And a side effect that's worth money: ordering the prompt from stable to variable lets the provider cache the beginning. Putting the current date above the system prompt invalidates that cache on every call.

---

### What is context engineering and how does it differ from prompt engineering?

Prompt engineering is writing the instruction in the ideal format. Context engineering is the prior question: what configuration of context maximizes the probability of the desired behavior, given that the model's attention is a limited budget that depletes.

Anthropic's operational principle: find the smallest set of high-signal tokens that maximizes the probability of the desired outcome. It isn't about filling the window, it's about curating.

> **In plain terms:** prompt engineering is how you word the instruction. Context engineering is what information you let in and what you take out. When the agent takes twenty steps, the second matters far more than the first.

> **What they're looking for:** the phrase *attention budget*. It encapsulates the whole idea.

---

### What context engineering techniques do you know?

Compaction for long-horizon tasks. Token-efficient tools that return the minimum useful payload rather than raw dumps. Just-in-time exploration: letting the agent discover its environment rather than preloading it. Structuring context into stable versus volatile sections to exploit prompt caching. And pruning: removing already-consumed tool results from context.

Anthropic notes that a hybrid strategy (some preloading, some exploration) fits better where content is less dynamic, such as legal or financial work.

> **In plain terms:** ways of keeping the context clean. Summarize what's done, make tools return only what's useful, let the agent look things up instead of preloading, and throw out what's already been used.

> **What they're looking for:** that you mention the effect on prompt caching. That's the cost angle.

---

### How do you design memory for an agent?

I separate by horizon. **Working memory:** the current session's context, managed with compaction. **Episodic memory:** what happened in previous sessions, stored externally and retrieved by relevance. **Semantic memory:** stable facts about the user or domain, with controlled writes.

The hard decisions aren't about storage but about policy: what gets written (not everything), when it's invalidated, how contradictions between what's remembered and what's current get resolved, and how the user deletes it. Plus privacy: persistent memory about users is personal data, with everything that implies.

> **In plain terms:** the hard part isn't where to store it, it's deciding what deserves storing, when it stops being valid, and what happens when what you stored contradicts what the user just said.

> **What they're looking for:** that you talk about write and invalidation policy, not about which database you'd use.

---

### What is *lost in the middle* and how do you mitigate it?

Models attend worse to tokens in the middle of a long context than to those at the edges. Mitigations: put the most important material at the beginning or the end, limit top-k rather than dumping everything retrieved, reorder retrieved documents so the most relevant land at the boundaries, and reduce context with aggressive reranking.

It's also the technical argument against "with 1M context, RAG is unnecessary."

> **In plain terms:** if you give it a lot of text, the model pays more attention to the start and the end than to the middle. So put what matters at the edges and don't send more than you need.

> **What they're looking for:** that you use it as a technical argument, not as trivia.

---

### What is prompt caching and how do you exploit it?

Providers cache the prompt prefix, so repeated input tokens cost much less and prefill latency drops. The design consequence is strong: your prompt has to be ordered from most stable to most volatile. System prompt and tool definitions first, retrieved context next, user message last.

If you insert the current date or a request ID at the top of the system prompt, you invalidate the cache on every call. It's a frequent and expensive mistake.

> **In plain terms:** the provider can reuse the work from the beginning of your prompt if it hasn't changed. That cuts cost a lot, but only if you order the prompt from fixed to variable. Putting the timestamp at the top ruins the trick.

> **What they're looking for:** the timestamp example. It's concrete and demonstrates practice.

---

### Shared or isolated context between subagents?

Isolated by default, with an explicit contract for what the subagent returns. The benefit of isolation is precisely that the subtask's noise doesn't contaminate the lead's context. But the cost is inter-agent misalignment, which in the MAST taxonomy is around 32% of failures: the subagent solves something different from what the lead needed.

Mitigation: the lead writes the subtask specification in a self-contained way, with explicit success criteria, and validates the return against a schema.

> **In plain terms:** giving each subagent its own clean context avoids noise but creates a new problem — the subagent may solve something other than what was asked. It's fixed with clear instructions and by validating what comes back.

> **What they're looking for:** that you acknowledge the trade-off rather than declaring one option correct.

---

[← Agents](05-agents.md) · [Contents](README.md) · [Next: Tools and MCP →](07-tools-and-mcp.md)

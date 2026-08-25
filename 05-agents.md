# 05 — Agents and orchestration

*The operational definition that took hold in the field: an agent is an LLM using tools in a loop. Everything else is implementation detail.*

---

## Before you start

This is the chapter where the gap between people who built something and people who read about it shows most, because the questions aren't about how to build an agent — they're about when not to, and what to do when it fails.

The mental model: an agent is a loop. The model receives context, decides to call a tool, your code executes it, the result goes back into context, and it repeats until the model declares it's done. Everything hard lives in that "until": how you guarantee it terminates, doesn't repeat itself, doesn't overspend, and that you find out when it fails.

The distinction to have clear before anything else: if you know the steps in advance, you don't need an agent, you need a pipeline. Agents are for when the sequence depends on what gets discovered along the way. Being able to say that, and saying it first, carries the most weight.

A study tip: read the four Anthropic engineering posts on agents and the Cognition post arguing against multi-agent. They're free, short, and the most-cited material in these conversations.

---

### When would you *not* use an agent?

When the flow is known in advance. If you can draw the graph of steps, it's a workflow, and a workflow is cheaper, faster, more testable, and more debuggable. An agent is justified when the sequence of steps depends on what's discovered at runtime.

Anthropic's position is explicit: most cases are better solved with workflows, and the general advice is to do the simplest thing that works.

> **In plain terms:** if you can write down the list of steps ahead of time, write it down. An agent is for when the steps depend on what you find. It's the answer worth opening any agent conversation with.

> **What they're looking for:** that this is your first answer, not your last. Starting here positions you as someone who has already paid the cost.

---

### When would you *not* use multi-agent?

When the subtasks are interdependent. Anthropic reports that teams invested months in elaborate multi-agent architectures only to discover that improving a single agent's prompting performed just as well.

The most useful distinction to come out of the debate between Cognition's *Don't Build Multi-Agents* post and Anthropic's writing: multi-agent systems for **reading** tasks (research, search, parallel exploration) are manageable, because subagents return distilled findings. For **writing** tasks (code, coherent artifacts) they're far more fragile, because coherence across parts written by different agents breaks down.

And the cost: multi-agent systems consume roughly 15x more tokens than a standard chat interaction. They're justified only when the value of the result exceeds that spend.

> **In plain terms:** several coordinated agents work well when each goes off to find information on its own and comes back with a summary. They work badly when they all have to write something coherent together, because each one writes differently.

> **What they're looking for:** the read/write axis and the token multiplier.

---

### When *is* multi-agent the right call, then?

Two concrete criteria.

**Context isolation:** when the subtask generates a large volume (more than ~1000 tokens) of which most is irrelevant to the main task, and the subtask is well-defined with a clear criterion for what to extract. Lookup and pre-filtering operations fall here.

**Parallel exploration:** running several agents in parallel covers a larger search space than one. Anthropic reports that a system with Opus as lead and Sonnet subagents outperformed the single-agent setup by more than 90% on their internal research eval, attributing the gain to token usage and to distributing reasoning across independent context windows.

> **In plain terms:** the two cases where it's worth it. When a subtask produces a mountain of material of which almost none is useful to the coordinator, and when it pays to search several fronts at once.

> **What they're looking for:** verifiable criteria, not "multi-agent is more powerful."

---

### How do you design an agent loop so that it terminates?

Explicit termination conditions in the prompt and verified in code, not trusted to the model. A hard budget on steps, tokens, and wall-clock time. Repetition detection: if the agent calls the same tool with the same arguments, cut or force a strategy change. And an explicit "I couldn't" exit state, distinct from silent failure.

Berkeley's MAST taxonomy puts numbers on this: within System Design Issues (~44% of failures), step repetition is ~16% and being unaware of termination conditions is ~12%. These are named failures, not accidents.

> **In plain terms:** the model can keep going forever. The fix isn't asking it in the prompt to stop — it's your code counting steps, detecting repetition, and cutting.

> **What they're looking for:** that you name failures using MAST terminology. It buys instant credibility.

---

### Walk me through the taxonomy of multi-agent failures.

MAST (UC Berkeley, 2025) classifies failures across three stages of inter-agent conversation: pre-execution, execution, post-execution. The large categories are **System Design Issues (~44%)**, which includes disobeying task specification (~12%), disobeying role specification, step repetition (~16%), loss of conversation history, and failure to recognize termination conditions (~12%); and **Inter-Agent Misalignment (~32%)**.

The practical value: it gives you a vocabulary for classifying traces during error analysis instead of writing "it broke."

> **In plain terms:** someone already catalogued the typical ways these systems fail and gave each one a name. Having those names lets you say "this is step repetition" instead of "it broke," and that changes how people hear you.

> **What they're looking for:** that you have *a* taxonomy, any taxonomy, and that you use it to classify.

---

### What agent patterns do you know?

The catalogue that standardized: prompt chaining, routing, parallelization, reflection (the agent critiques its own output), tool use, planning, orchestrator-workers, evaluator-optimizer, memory management, and human-in-the-loop.

From the academic side: ReAct (alternating reasoning and action with observation), Reflexion (memory of failed attempts), Tree of Thoughts (search over reasoning branches), and Toolformer for learning tool use.

> **In plain terms:** known recipes for recurring problems, like design patterns in software. What matters isn't the list but knowing what each one is for.

> **What they're looking for:** that for each pattern you can say when you'd use it, not just name it.

---

### Your agent enters a loop in production. How do you detect it and how do you cut it?

**Detection:** step count and loop count metrics per trace, alerts on the p99 of steps, and repeated-signature detection (hash of tool name plus arguments). In online eval, a scorer that flags trajectories with repetition.

**Cutting:** hard step limit with graceful degradation (return what you have with an incomplete flag), a circuit breaker on accumulated cost, and escalation to a human. The cut has to live in the harness, not the prompt: **the prompt is a suggestion, the harness is a guarantee.**

> **In plain terms:** the agent gets stuck repeating and burning money. You need to notice (metrics on steps and repetitions) and to cut it (hard limits), and neither can depend on the prompt.

> **What they're looking for:** the prompt-as-suggestion vs code-as-guarantee distinction.

---

### Design an insurance claims agent with RAG that returns an approval decision while controlling token cost.

This is Scale AI's question, close to verbatim.

**Structure:** claim type classification with a small model or a classifier, routing to a different flow by complexity. Structured extraction of the claim against a schema. Retrieval of the applicable policy, filtered by product and effective date before semantic search. Deterministic rule evaluation first: if the claim violates a hard limit, the decision requires no LLM. Only the ambiguous cases reach the agent.

**Cost control:** model routing by complexity, a token budget per claim, prompt caching of the policy context (which is stable), and semantic caching of similar claims. **Auditability:** every decision carries the policy citations supporting it.

The point that wins the question: most claims don't need an agent. Routing the cheap 80% to rules and reserving the LLM for the ambiguous 20% is simultaneously the cost answer and the quality answer.

> **In plain terms:** the key here is realizing most cases are simple and don't need an expensive model. Getting them out of the way with rules and leaving the agent only for the ambiguous ones solves cost and quality at the same time.

> **What they're looking for:** that you shrink the LLM's surface area before optimizing the LLM.

---

### How do you handle a task that exceeds the context window?

Compaction: the agent summarizes completed phases of work and stores the essentials in external memory before continuing. Anthropic describes exactly this pattern for long-horizon tasks in the tens-of-minutes-to-hours range, such as large codebase migrations.

Complements: writing artifacts to disk or a store instead of dragging them through context, just-in-time exploration (having the agent fetch what it needs when it needs it rather than preloading), and subagents with their own context for branches that generate a lot of irrelevant volume.

> **In plain terms:** when the task is long, the agent has to keep summarizing what it's done and putting it aside to make room — like taking notes and closing the books you've finished with.

> **What they're looking for:** that you say external memory and compaction, not just "I'd summarize."

---

### How do you evaluate whether an agent did its job well?

In three layers. **Final-answer:** score the last message. **Trajectory:** score the sequence of steps and tool calls. **Per-turn:** score every turn in production.

A held-out benchmark covers the first layer; production signal comes from the third. Evaluating only the final result misses trajectory quality, tool-call correctness, looping, and error recovery. An agent that reaches the right answer via a fragmented path is a production liability even when the output looks fine.

> **In plain terms:** looking only at the final answer isn't enough. An agent can arrive at the right result after twelve detours, three badly-called tools, and ten times the budget. That's a problem even though the result looks good.

> **What they're looking for:** the three layers, named. It's the answer almost nobody gives completely.

---

### How do you get the model to choose well among 40 tools?

Descriptions with distinct, non-overlapping purposes: if two tools sound alike in their descriptions, the model will confuse them. Explicit heuristics in the system prompt (review all available tools before starting, prefer the specialized one over the general one). Tool grouping or tool retrieval when the catalogue is large: you retrieve the k relevant tools rather than exposing all of them.

A useful data point: Anthropic built an agent that tests tools, repeatedly exercises a faulty tool, and rewrites its description to avoid the error. That process cut task completion time by roughly 40%. The point: tool descriptions are artifacts you iterate on with evidence, not documentation you write once.

> **In plain terms:** if two tools are described similarly, the model will mix them up. Tool descriptions are code: written, tested, corrected with evidence, and versioned.

> **What they're looking for:** that you treat tool descriptions as versioned, evaluated code.

---

### What is a harness and why does it matter more than the model?

The harness is the scaffolding: how tools are exposed, how errors are handled and surfaced, how many retries there are, how context is assembled at each step. The same model scores very differently under two different harnesses, which is why you can't read an agentic score the way you read a chat score.

In practice, tool-calling reliability beats benchmark score: a model that scores two points higher but botches one file edit in ten costs you more time.

> **In plain terms:** the same model performs very differently depending on the scaffolding around it. That's why agent leaderboards are barely comparable to each other.

> **What they're looking for:** that you know the scaffold moves the number more than the model does.

---

[← RAG](04-rag.md) · [Contents](README.md) · [Next: Context engineering →](06-context-engineering.md)

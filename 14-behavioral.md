# 14 — Behavioral

*In an AI engineering loop, behavioral questions reward one specific thing: failures you caught by measuring. Prepare five STAR stories where that's the axis, not a feature you shipped.*

---

## How to prepare these

The signal interviewers are reading for is subtle and worth naming: **did this person find the problem, or did the problem find them?** A story that starts with "a user complained" tells a different story about how you work than one that starts with "the faithfulness metric dropped four points on Tuesday."

Build five stories with the situation-task-action-result structure, and make sure at least three end with a number and with a process change rather than a point fix. If the story ends with "I fixed it," half is missing; the strong ending is "I fixed it and added the case to the regression suite so it wouldn't come back."

---

### Tell me about an AI system you took to production.

Structure: what business decision the system affected, what constraints it had (regulatory, latency, cost), what architecture you chose and what you discarded and why, how you measured it, what broke, and what you changed as a result.

The closing matters: what number improved, and how you know it was because of what you did.

> **What they're looking for:** a number and a defensible causal attribution.

---

### Tell me about a time your system failed in production.

Pick a failure you discovered by measuring, not one an angry user reported. That alone tells a story about how you work.

Structure: how you detected it (what metric, what alert), how you diagnosed it (trace, error analysis), the immediate fix, and the structural change so that class of failure doesn't return (regression case, CI gate, guardrail).

> **What they're looking for:** that the outcome includes a process change, not just a patch.

---

### Tell me about a time you said no to using AI.

This question appears more and more and is one of the best opportunities in the loop. In a market where everyone puts an agent everywhere, being the person who says "this needs a solver, or a rule, not an agent" signals judgment, not resistance.

Structure: what the proposal was, why the problem had a better deterministic solution (cost, latency, auditability, guarantees), how you demonstrated it with data, and how you handled the conversation with whoever wanted the agent.

> **What they're looking for:** that you evaluate before building.

---

### How do you stay current in a field that moves this fast?

A concrete, verifiable answer, not "I read papers." Name specific sources (lab engineering blogs, particular papers you read this month) and above all: how you decide what to adopt. The strong answer includes a criterion — for example, that you don't adopt a technique without measuring it against your baseline on your corpus.

And an example of something you tried and discarded. That's worth more than a list of what you adopted.

> **What they're looking for:** a case of something you rejected after measuring it.

---

### How do you handle technical disagreement with stakeholders who want a demo now?

The core: the demo and the system are different things, and that has to be said early rather than after. The useful posture is negotiating scope rather than quality — shipping something smaller and measured quickly, instead of something large and unevaluated.

Have a concrete example of how you turned time pressure into a bounded v1 with explicit success criteria.

> **What they're looking for:** that you negotiate scope, not rigor.

---

[← System design cases](13-system-design-cases.md) · [Contents](README.md) · [Next: Monitoring by use case →](15-monitoring-by-use-case.md)

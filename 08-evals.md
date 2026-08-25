# 08 — Evals

*The highest-return chapter and the real differentiator. Recruiters say it plainly: the pool is full of people who can describe a beautiful RAG pipeline and never built one that survived a real corpus. The boring eval script is the signal, not the demo.*

---

## Before you start

If you have time to prepare one chapter, prepare this one.

The mental model: in normal software, a test compares output against an expected value. With LLMs that doesn't work, because there are many correct outputs and none is identical twice. So you measure against criteria: the answer is supported by the sources, it called the right tool, it finished in fewer than N steps, it matches the format. Some criteria are checked with code and others need another model to judge.

The process matters more than the metrics, and it's counterintuitive: **you don't start by writing evals.** You start by reading real conversations by hand, noting how they failed, and grouping the patterns. The metrics come out of those groups. Done the other way around, you end up measuring what's easy to measure instead of what breaks.

A good exercise if you're learning: take anything you've built, read fifty real conversations while noting what went wrong in each, and count how many distinct failure types you found. That exercise alone gives you material for an entire interview.

---

### You have an agent in production with no evals. First five days.

**Day one:** instrument tracing. Without traces there's nothing to analyze. **Days two and three:** manual error analysis over a sample of real traces. Read them by hand, label the failure modes, group them. Don't write a single eval before this.

**Day four:** the evaluators come out of the failure clusters. Whatever can be checked deterministically (format, tool correctness, citations present) goes to code. Whatever requires judgment goes to LLM-as-judge. **Day five:** a regression dataset built from the failing cases, plus a CI gate.

The order matters and is the point of the question: error analysis first, infrastructure second. Reversed, you build metrics that measure what's easy to measure rather than what breaks.

> **In plain terms:** the instinct is to write metrics on day one. The correct order is the opposite: first you look at real conversations by hand until you understand how it fails, and only then do you know what's worth measuring.

> **What they're looking for:** that you start by looking at traces. It's what separates people who did evals from people who read about evals.

---

### What is the Analyze – Measure – Improve cycle?

The framework from Husain and Shankar. **Analyze:** error analysis over real traces to find failure patterns before building infrastructure. **Measure:** data generation (synthetic when you don't have production logs) and custom evaluators, choosing between deterministic code checks and LLM-as-judge by criterion. **Improve:** findings feed back into prompt, retrieval, or model, and the cycle repeats.

The phrase that captures the mindset: well-written evals end up functioning as living PRDs, because they specify what the product should do and test it continuously.

> **In plain terms:** look at how it fails, build a way to measure it, fix it, and start again. It's a cycle, not a project that finishes.

> **What they're looking for:** that you have a named, repeatable process.

---

### When LLM-as-judge and when a deterministic check?

Practical rule: deterministic for exact checks (tool call correctness, citations present, schema validity, format, numeric bounds). Judge for criteria requiring judgment, context, or interpretation of the actual output (faithfulness against retrieved context, helpfulness, adherence to tone or policy).

The cost of a judge isn't just money: it's that you now have a second system that can fail and that has to be evaluated.

> **In plain terms:** if you can check it with an `if`, check it with an `if`. Save the judge model for what genuinely needs judgment, because the judge also gets things wrong and also has to be evaluated.

> **What they're looking for:** that you don't use a judge for what an assertion can check.

---

### Your judge and your humans disagree. What do you do?

The judge is a model that has to be evaluated like any other. I measure agreement against human labels (TPR and TNR, not just accuracy, because classes are usually imbalanced). When it disagrees: almost always the problem is that the judge's criterion is badly specified, not that the model is bad.

Process: refine the rubric with concrete positive and negative examples drawn from the disagreements, version the judge prompt, and re-measure agreement. A judge with no measured human agreement is an invented metric, and worse than having no metric because it generates false confidence.

> **In plain terms:** if the automatic judge doesn't match people, the problem is almost always that the instructions you gave the judge are vague, not that the model is bad. It's fixed with concrete examples of what's right and what's wrong.

> **What they're looking for:** that you treat the judge as an evaluable system with its own ground truth.

---

### What are the failure modes of LLM-as-judge?

Position bias in pairwise comparisons (favoring the first or last option). Verbosity bias: preferring longer answers. Self-preference bias: favoring outputs from the same model or family. Format sensitivity. And the most dangerous one: agreeableness. Hand a trace to a general-purpose model asking whether the assistant did well and it says yes, missing all the nuance.

Mitigations: rubrics with explicit criteria and examples, randomizing order, forcing reasoning before the verdict, and using binary or few-level scales rather than 1-to-10 scores that nobody calibrates the same way.

> **In plain terms:** judge models have known quirks. They prefer long answers, they prefer the first option they see, and if you ask them generically whether something was good they say yes. Fixed with specific rubrics and randomized ordering.

> **What they're looking for:** that you can name at least three concrete biases.

---

### What metrics do you use for RAG?

Separated by stage, which is the point. **Retrieval:** recall@k, precision@k, MRR, NDCG, and context recall (what fraction of what was needed to answer was retrieved). **Generation:** faithfulness or groundedness (the answer is supported by the context), answer relevancy, and citation correctness.

The classic mistake is measuring only final answer quality: when it drops, you don't know whether the retriever or the generator failed, and you end up tuning the prompt to compensate for an index problem.

> **In plain terms:** measure separately whether you found what was needed and whether the answer used it well. If you only measure the second, when quality drops you won't know where to look.

> **What they're looking for:** the stage separation. It's 80% of the answer's value.

---

### What metrics do you use for agents?

Task completion verified against final state, not against what the agent says it did. Tool-call accuracy: right tool, right arguments, reasonable step count. Step count and loop count. Trajectory match against reference trajectories. Cost and latency per task. Groundedness where retrieval is involved.

And the recovery metrics, which are the ones most often forgotten: when the agent called a tool wrong, did it notice and recover? An agent that fails and recovers is better than one that doesn't fail on the benchmark but collapses when something unexpected happens.

> **In plain terms:** verify the result in the destination system rather than believing the agent when it says it did it. And look at the path too: how many steps, how many badly-called tools, how much it cost.

> **What they're looking for:** verification against final state. Asking the agent whether it succeeded isn't evaluation.

---

### What does the closed evaluation loop look like in production?

You instrument every LLM call and every tool with tracing. You score those traces with automated judges. You gate releases in CI against an offline suite. You simulate hard scenarios. You sample live traffic for online scoring. Failures feed back into prompt and model improvements, which re-enter through CI.

Offline runs against a fixed dataset of known tasks and catches regressions reproducibly. Online scores real traffic and catches drift, novel failures, frustrated users, and jailbreaks. You need both: a held-out benchmark tells you nothing about traffic you haven't seen yet.

> **In plain terms:** the tests you run before deploying protect you from breaking what you already knew about. Scoring real traffic shows you what you didn't know yet. You need both, and whatever appears in production has to come back into the suite.

> **What they're looking for:** that you describe a cycle, not a snapshot.

---

### What's the trap in confusing evals with product analytics?

Analytics tells you what users did: sessions, retention, clicks. Evals tell you whether the AI did its job well. They're orthogonal and you need both, but a dashboard of growing usage can coexist perfectly with an agent that answers badly, because users haven't yet found anything to replace it with.

Quality is a separate measurement.

> **In plain terms:** heavy usage doesn't mean the answers are good. It might mean people have no alternative.

> **What they're looking for:** that the distinction is sharp. It's a frequent mistake on real teams.

---

### What agent benchmarks do you know, and how do you critique them?

The ones that matter today: **GAIA** (general assistant, 466 tasks with browsing and multi-step parsing, levels 1–3), **SWE-bench Verified** (real GitHub bugs), **OSWorld** (computer use on a real desktop), **τ²-bench** (tool-agent-user interaction with policy adherence), **WebArena** (multi-step browser), **Terminal-Bench**, and **METR HCAST / time horizons** (the longest task an agent completes 50% of the time).

The critiques: top scores on the easier suites land between 74% and 94%, but are inflated by 5 to 15 points through contamination, scaffolding, and single-run reporting.

> **In plain terms:** they're standardized exams. Useful for rough comparison, not for promising anyone how the system will behave on their data.

> **What they're looking for:** that you can name at least four and say what each measures.

---

### Why can 90% on a benchmark be 70% real reliability?

Run-to-run variance. pass^k scores, which require success across k runs, typically land 15 to 25 points below pass^1. In production the same task gets retried by different sessions, so what matters is pass^k, not pass^1. τ²-bench is one of the few that reports it.

On top of that: no major benchmark integrates cost or safety into its headline rubric (0 of 15 in a recent survey), so an 88% achieved at $50 of inference per task counts the same as one at $0.50. And 13 of 15 use binary metrics, ignoring partial completion or graceful failure.

For purchasing decisions, you compose the cost layer yourself: pass rate divided by dollars per task.

> **In plain terms:** benchmarks usually report the best of one attempt. In production the same task runs many times and sometimes goes wrong. Requiring success across several consecutive runs drops the number considerably.

> **What they're looking for:** pass^k. It's the answer that shows you read past the leaderboard.

---

### How do you generate evaluation data if you have no production traffic?

Synthetic generation driven by dimensions, not randomness. You define the axes that matter (query type, difficulty, document type, language, known domain edge cases) and generate coverage across the cartesian product, rather than asking the model for a hundred varied questions and keeping whatever comes out.

Then you validate a sample by hand. And as soon as real traffic exists, real cases displace the synthetic ones: synthetic data is scaffolding to get started, not the destination. A synthetic dataset that never evolves toward real traffic ends up measuring your imagination.

> **In plain terms:** making up a hundred random questions doesn't work. Define first which types of case matter and generate coverage for each. And as soon as you have real cases, replace the invented ones.

> **What they're looking for:** dimensional coverage and the migration plan to real data.

---

[← Tools and MCP](07-tools-and-mcp.md) · [Contents](README.md) · [Next: Observability →](09-observability.md)

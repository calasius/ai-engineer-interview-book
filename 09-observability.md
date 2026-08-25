# 09 — Observability and monitoring

---

## Before you start

When something fails in production, the difference between fixing it in twenty minutes and three days is whether you saved the exact context of the decision that went wrong.

The mental model: a trace is the complete diary of a request, and spans are the entries in that diary, nested. For an agent: one span per model call, one per tool, one per retrieval. With that you can reconstruct why it chose what it chose at step seven.

What makes this different from traditional monitoring: the same input gives different outputs, cost depends on tokens rather than requests, and prompts carry sensitive data. Those three things break the assumptions of the usual tools.

The practical detail with the highest return: storing prompt text in span attributes is a mistake, because attributes are always indexed and expose personal data. Content goes in span events, which can be filtered before leaving the system.

---

### Why isn't traditional APM enough for LLM systems?

Three reasons. **Non-determinism:** the same prompt gives different outputs, so you can't reproduce an issue without capturing the exact input, parameters, and temperature at the time. **Token-based cost:** latency and cost correlate with token count, not request count, so requests-per-second metrics mislead you. **Prompt sensitivity:** prompts carry PII, confidential data, or medical information, and shipping them to a backend unsanitized creates compliance risk.

On top of that, classic APM traces deterministic code paths. An agent's multi-step reasoning doesn't fit a fixed schema.

> **In plain terms:** the usual monitoring tools assume the same request gives the same response and that cost depends on how many requests there are. With models, neither is true.

> **What they're looking for:** the three reasons, named. It's a memorizable answer that sounds like experience.

---

### What are OpenTelemetry's GenAI Semantic Conventions?

The de facto standard for LLM telemetry, under OTel's Semantic Conventions SIG, backed by CNCF. They define span names, attribute keys (the `gen_ai.*` namespace), metric instruments, and event names for model invocations, tool execution, agent runs, retrieval, and memory operations.

The SIG formed in April 2024 with a scope of LLM call tracing and now covers six layers: LLM client spans, agent spans, orchestration, tool calling via MCP, content capture, and quality evaluation. They're at semconv v1.41. Supported by Datadog (v1.37+), Google Cloud, AWS, Azure, MLflow, and frameworks like LangChain, CrewAI, and AutoGen emit compatible spans natively or through instrumentation.

The value of using them: you aren't locked into a proprietary format and can change backends without rewriting your queries.

> **In plain terms:** an industry agreement on how to name what you record. Follow it and you can switch monitoring tools without rewriting all your dashboards.

> **What they're looking for:** that you know a standard exists and why it's preferable. Many candidates only know the SDK of whatever vendor they used.

---

### What do you instrument in an agent, and what do you *not* send to the backend?

**Instrument:** every model invocation and every tool call as a child span, so the full trace is the chain of reasoning. Attributes: model, input and output tokens, finish reason, latency, cost, session and user ID, prompt version.

**Don't send:** storing full prompt text in span attributes is an anti-pattern. Attributes are always indexed, have size limits, and expose PII in the backend. The conventions put content in span events, which can be filtered or dropped at the Collector level without touching application code.

Instrumentation overhead is sub-millisecond per span, so the performance argument for not instrumenting doesn't exist.

> **In plain terms:** record every model call and every tool as a nested step so you can rebuild the story afterward. And separate prompt content from the rest, because that's where personal data lives and you need to be able to filter it.

> **What they're looking for:** the attributes-vs-events detail. It's specific and shows you implemented it.

---

### How do you debug an agent that chose the wrong tool three turns ago?

A full trace with spans per turn and per tool call, including the arguments and the context the model had at that step. Reconstruction of the exact context at the moment of the decision — which is what almost nobody stores and the only thing that helps.

Then: replay the trace with the same context to reproduce, and if the problem is systematic, group it with similar traces in the error feed and turn it into an eval case. Debugging one case without converting it into a regression is wasted time: it will happen again.

> **In plain terms:** to understand why it decided badly, you need to see exactly what information was in front of it at that moment. That's what almost nobody saves and the only thing that helps.

> **What they're looking for:** that you close the loop back to evals instead of patching the individual case.

---

### How do you attribute cost per tenant or per feature?

Tenant, feature, and prompt-version attributes on every span, plus token metrics aggregated by those dimensions. With that you get cost per request, per session, per tenant, and per feature, and you can detect when a customer or a flow eats the budget.

In multi-agent you need context propagation between subagents so a subagent's cost is attributed to the lead's task. Without it you see a total and don't know where it came from.

> **In plain terms:** tag every step with who asked for it and what for. Otherwise you get a big bill and no idea where it came from.

> **What they're looking for:** context propagation in multi-agent.

---

### What SLOs do you set for an agent?

The classic percentile ones: TTFT and end-to-end latency p95/p99, error rate, availability. The specific ones: task completion rate, human escalation rate, cost per resolved task, and structured-output validation failure rate.

The conceptual point: the same reliability standards you apply to APIs and databases apply to every inference. An agent isn't an experiment with a dashboard, it's infrastructure.

> **In plain terms:** beyond the usual targets (respond fast, don't fail), you need quality targets: what fraction of tasks it completes, how many it hands to a human, how much each resolved one costs.

> **What they're looking for:** that you include at least one quality SLO, not just latency.

---

### How do you detect drift in an LLM system?

I distinguish three sources. **Model drift:** the provider updated, or you changed versions. Detected with a regression suite running periodically against fixed examples. **Data drift:** the indexed corpus changed or went stale, detected via index freshness and falling retrieval metrics. **Traffic drift:** users started asking about something else, detected by clustering incoming queries and comparing the distribution against the eval dataset.

The third is the most ignored and the one that invalidates your offline suite fastest.

> **In plain terms:** the system can get worse without anyone touching it. The model may have changed, your documents may have changed, or the kind of questions people ask may have changed. The third is the one most people overlook.

> **What they're looking for:** the three sources, separated. Most people mention only the first.

---

[← Evals](08-evals.md) · [Contents](README.md) · [Next: Serving →](10-serving.md)

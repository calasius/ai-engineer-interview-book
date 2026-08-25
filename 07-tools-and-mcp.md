# 07 — Tools, function calling, and MCP

---

## Before you start

Tools are where the model touches the real world. Everything that can go expensively wrong passes through here.

The mental model to have burned in: **the model executes nothing.** It returns a request — a function name and some arguments — and your code decides whether to fulfill it. That means all security and all reliability live in your code, not in the prompt. The prompt is a suggestion; the harness is a guarantee.

Designing a tool is designing an API for a consumer that sometimes hallucinates: strict types, closed option sets instead of free text, errors that explain what to do differently, and short outputs — because everything a tool returns is paid for in tokens and occupies attention.

---

### How do you design a tool schema?

Like designing a public API for an untrusted consumer. A name and description that say when to use it and when not to. Minimal parameters with strict types and enums instead of free-form strings. Sensible defaults. Errors that explain what to do differently, not stack traces.

And something specific to agents: the output has to be token-efficient. Returning a 4000-token JSON when the agent needs three fields is a context and cost problem, not a serialization detail.

> **In plain terms:** write the tool assuming it will be used by someone who didn't read the docs and sometimes makes things up. Closed options, strict types, errors that say what to do, and short responses.

> **What they're looking for:** that you mention the token cost of the tool's output.

---

### What is MCP and why does it exist?

Model Context Protocol: an open protocol for connecting models to tools and data sources, with servers exposing capabilities and clients consuming them. It exists to avoid the combinatorial explosion of ad-hoc integrations: each tool is implemented once and works with any compatible client.

Operational impact: by 2026 it's common for an agent to connect to dozens of tools via MCP, with a single task fanning out into hundreds of tool calls across APIs, databases, browsers, and sandboxes. That shifts the problem toward tool selection, permissions, and observability.

> **In plain terms:** a standard plug between models and tools, so you don't rewrite the same integration for every client.

> **What they're looking for:** that you mention the consequence (tool call explosion), not just the definition.

---

### How do you validate a model's structured output?

Structured outputs or constrained decoding when the provider supports it: the schema is enforced during generation rather than after. Otherwise, validation against JSON Schema or Pydantic with a bounded retry that returns the specific validation error to the model.

What matters is that validation is a hard barrier and not best-effort: nothing that fails validation reaches a side effect. And that you count the validation failure rate as a metric, because it's an early indicator of degradation after a model change.

> **In plain terms:** if you need JSON with an exact shape, asking for it isn't enough. Either you use a provider feature that guarantees it, or you validate yourself and reject what doesn't comply. And nothing that failed validation is allowed to trigger an action.

> **What they're looking for:** that validation is a gate, not logging.

---

### How do you handle tool errors?

I distinguish three classes. **Transient** (timeout, 429, 503): retry with backoff in the harness, without spending a model turn. **Permanent** (404, permission denied): returned to the model with an actionable message so it changes strategy. **Contract** (the model sent invalid arguments): explicit validation error and a bounded retry.

The anti-pattern is returning the raw stack trace for all cases: it consumes context and doesn't tell the model what to do differently.

> **In plain terms:** not all errors are the same. If it's a passing problem, retry it yourself without bothering the model. If it's permanent, tell the model in words it can act on. Never hand it the stack trace.

> **What they're looking for:** the three-class taxonomy with who handles each.

---

### How do you test an agent that calls external tools?

Record-and-replay of tool interactions (VCR-style) for deterministic CI tests. Simulators or sandboxes for tools with side effects. Golden traces: known-good trajectories to compare against. And tool-call correctness as a deterministic metric separate from answer quality.

The real integration test against live APIs runs separately and less frequently, because it's slow, expensive, and flaky.

> **In plain terms:** record the tool responses once and replay them so tests are deterministic and fast. Keep the real integration test separate, because hitting live systems is slow and unreliable.

> **What they're looking for:** that you separate the deterministic CI suite from the integration suite.

---

### The agent has a tool that writes to the production database. What do you put in between?

Layers. **Least privilege:** the tool's own credentials, scoped to the tables and operations it needs, never the user's and never admin's. **An allow-list of operations**, not an arbitrary SQL executor. **Payload validation** against a schema before executing. **Human approval** for irreversible actions or above a threshold. **Idempotency and rate limits.** **Dry-run with a diff** beforehand. **An audit log** with the trace that originated the action.

And the underlying principle: **LLM output is untrusted input.** If it reaches a database, it can contain SQL that runs. OWASP has this as its own category (insecure output handling) and it chains directly into prompt injection.

> **In plain terms:** between the model and any consequential action there has to be a layer of code that validates, limits, and logs. Treat whatever the model returns as if a stranger on the internet wrote it — because in the worst case, that's literally what happened.

> **What they're looking for:** that you say explicitly that LLM output is untrusted input.

---

[← Context engineering](06-context-engineering.md) · [Contents](README.md) · [Next: Evals →](08-evals.md)

# 16 — Stack, cloud services, and deployment

---

## Before you start

A warning worth saying out loud in an interview before naming any tool: **this layer ages faster than anything else in this book.** Product names change, services get renamed and consolidated, and what was the default a year ago is in maintenance mode today. Always verify before citing. What doesn't age is the selection criterion, and that's what's actually being evaluated.

**The criterion, condensed:** choose based on the data platform you already have, not on benchmarks. If your team lives in Postgres, the answer to nearly everything starts in Postgres. If it lives in AWS, AWS gravity will win even if another service scores better in a table. An optimal stack your team can't operate performs worse than a mediocre one they know cold.

**Second rule: separate what's reversible from what isn't.** Changing model providers behind a gateway is an afternoon. Changing embedding models forces you to reindex the entire corpus. Changing clouds takes six to twelve months. And one specific detail worth knowing: a model fine-tuned in one cloud doesn't export to another — none of the three majors exports fine-tuning deltas in a format the others can read, so you retrain from base weights. That's a switching cost you accept on day one, not a problem to solve later.

**Third rule, the one that carries most weight in interviews: name the category before the product.** "I need a model gateway, a vector store with per-tenant filter support, and a trace platform compatible with OpenTelemetry" is an architect's answer. "I use LangChain and Pinecone" is a tutorial answer. If you name a product, always add why that one and what would replace it.

---

## Layer by layer: what the options are and when to use each

The tables below are a map, not a recommendation. The column that matters is the third.

### Models and access

| Option | What it is | When |
|---|---|---|
| Lab APIs (Anthropic, OpenAI, Google) | Direct provider access | Default. Maximum quality, zero operations, no guaranteed data residency absent an agreement |
| Amazon Bedrock | Multiple models behind one API in AWS | AWS-first organization; the strong argument is model interchangeability and documented compliance (FedRAMP High in GovCloud, a clear HIPAA path) |
| Azure AI Foundry | Microsoft's platform, with first-party access to OpenAI's frontier line | Microsoft-heavy enterprise: Entra identity, Microsoft 365 integration, approvals inside the same commercial boundary |
| Google Vertex AI | GCP's platform, Gemini-first | GCP-native teams, agents connected to BigQuery, data-heavy workloads |
| Managed inference (Together, Fireworks, Baseten, Groq) | Open-weight models served by third parties | You want open-weight without operating GPUs; a good cost middle ground |
| Self-hosted (vLLM, SGLang, TensorRT-LLM) | You operate the model | Data residency, high stable volume, or many fine-tuned adapters |

### Inference engines (if you serve it yourself)

| Option | What it is | When |
|---|---|---|
| vLLM | The industry default: PagedAttention, continuous batching, OpenAI-compatible API | General case. Broadest hardware coverage (NVIDIA, AMD, Inferentia/Trainium, TPU) and the most mature operator and multi-LoRA ecosystem |
| SGLang | Focus on prefix reuse (RadixAttention) and structured generation | Workloads with shared prefixes: agents, RAG with fixed templates, multi-turn chat. NVIDIA-first |
| TensorRT-LLM | NVIDIA's compiler producing a GPU-specific engine | NVIDIA only, with a platform team able to operate it, and when peak throughput justifies the complexity |
| Triton Inference Server | Multi-model, multi-framework server | When you serve diverse models: LLM plus vision plus classical ML |
| TGI (Hugging Face) | The old HF-ecosystem default | In maintenance mode; HF itself recommends migrating to vLLM or SGLang. If you have it, that's a migration signal |
| llama.cpp / Ollama | Local and CPU inference | Local development, edge, prototypes. Not for serving production with concurrency |

### Vector storage

| Option | What it is | When |
|---|---|---|
| pgvector (Postgres) | Postgres extension with HNSW and IVFFlat indexes | The default if you already use Postgres. Comfortable into the tens of millions of vectors; beyond that HNSW rebuild times become the constraint |
| Qdrant | Dedicated Rust engine | Rich payload filtering, native sparse support (SPLADE, miniCOIL) and ColBERT-style multi-vector. Strong in the 10M–100M band |
| Weaviate | Engine with native hybrid and embedding modules | Hybrid and multi-tenancy with good time-to-value |
| Milvus / Zilliz | Distributed, massive scale | Hundreds of millions to billions. Requires engineering resources to operate |
| Pinecone | Managed service, zero operations | When predictable latency and no infrastructure outweigh cost per query |
| Vespa | Search engine with tensors and learned ranking | Billion scale with hybrid and serious learning to rank |
| Elasticsearch / OpenSearch | Classic search engine with vectors added | You already have the cluster and lexical is half the problem |
| Cloud-native (Vertex Vector Search, Azure AI Search, Bedrock Knowledge Bases) | Vector store integrated into the platform | When integration with the rest of the cloud is worth more than portability |

### Embeddings, rerankers, and parsing

| Layer | Options | Criterion |
|---|---|---|
| Commercial embeddings | OpenAI, Cohere, Voyage, Google | High quality with nothing to operate; check data residency and cost at volume |
| Open-weight embeddings | BGE, E5, the Qwen and Jina families | Self-hosting, multilingual, or when the corpus can't leave |
| Rerankers | Cohere Rerank, Voyage, Jina, BGE-reranker, ColBERT for late interaction | The highest-precision-gain layer; budget for its latency |
| Parsing and OCR | Unstructured, LlamaParse, Docling, AWS Textract, Google Document AI, Azure Document Intelligence | On scanned documents, OCR is the ceiling on the whole system; measure it separately |

### Agent orchestration

| Option | What it is | When |
|---|---|---|
| LangGraph | Graph state machines with checkpointing and durable execution | The open default for production agents needing durable state, conditional branching, and human-in-the-loop |
| Vendor SDKs (OpenAI Agents SDK, Google ADK, Anthropic Agent SDK) | Native runtime for each ecosystem | The shortest path from prototype to production inside one ecosystem; the cost is structural lock-in |
| Pydantic AI | Typed agents, strong testing ergonomics | Python teams valuing type safety and debuggability. Ships configurable usage limits (tokens and tool calls) as a primitive, which is a real cost-control advantage |
| CrewAI | Role-based multi-agent | Prototypes where the flow maps cleanly onto defined roles |
| LlamaIndex Workflows / Haystack | Composable pipelines with a data focus | When the center of gravity is RAG over proprietary data |
| Microsoft Agent Framework / Semantic Kernel | Microsoft's stack, SDKs in several languages | Microsoft estate. AutoGen moved to maintenance in favor of this; AG2 is the community fork |
| Temporal, DBOS, Prefect | Generic durable execution engines | Long tasks that must survive process crashes. Several frameworks document integrating with these rather than solving it themselves |
| No framework | Your own loop over the provider SDK | A legitimate and frequent option. A tool-calling loop is two hundred lines and saves you an abstraction layer that ages |

### Evaluation and observability

| Option | What it is | When |
|---|---|---|
| Langfuse | Traces, datasets, evals; MIT core, self-hostable | You want real self-hosting with no features behind an enterprise license |
| LangSmith | LangChain's platform | If LangGraph anchors the application; the integration is the deepest |
| Braintrust | Eval-first, with playground and CI | When the main bottleneck is regression: did this change break behavior X? |
| Arize Phoenix / Arize AX | OSS tracing plus a paid production product | Phoenix for private OTel deployments; scheduled scoring over live traffic and alerting live in the paid product |
| Opik (Comet) | Apache 2.0, self-hostable | Open alternative with a permissive license |
| W&B Weave | From the Weights & Biases ecosystem | Teams already living there |
| Datadog LLM Observability, Honeycomb, Grafana + Tempo | APM that added LLM tracing | When the model is one more service in an estate you already monitor |
| OpenTelemetry + Collector | The underlying standard | The correct platform decision: instrument with the GenAI semconv and pick a backend later. Nearly all the platforms above accept OTLP |

### Gateway, guardrails, and fine-tuning

| Layer | Options | What for |
|---|---|---|
| Model gateway | LiteLLM, Portkey, Cloudflare AI Gateway, OpenRouter, Helicone, Kong AI Gateway | One interface, many providers. Gives routing, fallback, caching, rate limits, and cost attribution in one place. It's the piece that makes model choice reversible |
| Guardrails | Llama Guard, NeMo Guardrails, LLM Guard, Azure Prompt Shields, Bedrock Guardrails, Lakera | Input and output filtering. Better centralized in the gateway than scattered per application |
| PII detection | Microsoft Presidio, cloud-native services | Redaction before inference and before telemetry; those are two different problems |
| Open fine-tuning | Axolotl, Unsloth, LLaMA-Factory, TRL + PEFT | LoRA and QLoRA on your own infrastructure. Unsloth for memory efficiency, Axolotl for declarative configuration |
| Managed fine-tuning | Together, Fireworks, Bedrock, Vertex, Azure | Without operating GPUs. Remember the result isn't portable across clouds |
| Ephemeral compute | Modal, RunPod, SkyPilot, Ray | GPUs by the hour for training or batch, without a permanent cluster |

---

## Cloud equivalents

A translation table for when the interview is at a company committed to one cloud. Knowing the equivalent service name is worth more than it seems: it shows you can land the architecture in their reality.

| Component | AWS | GCP / Azure |
|---|---|---|
| Model access | Bedrock | Vertex AI / Azure AI Foundry |
| Managed agent runtime | Bedrock AgentCore (GA since October 2025), Strands SDK | Vertex AI Agent Engine with ADK / Azure AI Foundry Agent Service |
| Managed RAG | Bedrock Knowledge Bases | Vertex AI Search / Azure AI Search |
| Guardrails | Bedrock Guardrails | Vertex Safety / Azure Prompt Shields and Content Safety |
| Native vector store | OpenSearch, Aurora pgvector, S3 Vectors | Vertex Vector Search, AlloyDB / Azure AI Search, Cosmos DB |
| Serving your own model | SageMaker endpoints, EKS with vLLM, Inferentia | Vertex Endpoints, GKE / Azure ML endpoints, AKS |
| Workflow orchestration | Step Functions, EventBridge, Lambda | Workflows, Cloud Run, Pub/Sub / Durable Functions, Logic Apps |
| OCR and documents | Textract | Document AI / Document Intelligence |
| Agent identity | IAM and OAuth with token vault in AgentCore | IAM and Workload Identity / Entra ID and Agent 365 |

**How to choose between the three, one line each:**

- **AWS:** the organization already lives in AWS, or you want maximum model interchangeability behind one API. It's also where service-specific compliance documentation is most developed, which matters in regulated domains.
- **Azure:** Microsoft-heavy enterprise, with Entra identity and a need for the system to read Teams, Outlook, or SharePoint and escalate decisions through controls the organization already knows.
- **GCP:** GCP-native teams, agents connected to BigQuery, multimodal workloads with Gemini.
- And the point always worth adding: the real criterion isn't which is best but where autonomy, governance, and operations can coexist. Buying by benchmark screenshots is the wrong way to make this decision.

---

## Deployment: how this actually reaches production

This is the part most skipped in interview prep and the one that fastest distinguishes someone who operated a system. A candidate who describes a beautiful architecture but doesn't know how they deploy it or how they roll it back hasn't finished thinking the problem through.

### The four artifacts that get versioned

- **The application code**, obviously.
- **The prompts**, which are code and not configuration. They live in the repo, go through review, have versions, and that version gets recorded in every trace. If your prompts live in a database editable from a UI with no history, you can't reproduce an incident.
- **The model version**, explicitly pinned. Never point at a moving alias in production: the provider updates and your system changes with nobody having deployed.
- **The evaluation dataset and the judge prompts**, versioned alongside the code, because a metric that silently changes definition is worse than no metric.

### The CI/CD pipeline

- On every pull request: unit tests, tool contract tests with recorded responses, and the offline eval suite over a fast subset.
- On merge to main: the full eval suite, with a threshold gate. The gate starts as a warning and becomes blocking once the team trusts the suite. Imposing it on day one kills adoption.
- Comparison against the version currently in production, not against an absolute value. What matters is the delta.
- Image build and deploy to staging with synthetic or anonymized data.
- And a smoke test in production after deploy: a handful of known cases that actually execute and get verified.

### Rollout strategies, in order of risk

- **Shadow mode:** the new version processes the same traffic and its output never reaches users. Both get scored. It's the only honest way to see behavior over the real distribution before exposure.
- **Percentage canary:** 1%, 5%, 25%, 100%, with advancement criteria defined in advance and automatic metric-based rollback.
- **Feature flags by segment:** enable per customer, per plan, or per query type. In agents it's especially useful because it lets you expose new capabilities to tolerant users first.
- **Blue/green** when the change is infrastructural rather than behavioral.
- And always: one-click rollback, tested. A rollback nobody has ever executed isn't a rollback.

### Environments and data

- Three environments minimum: local with small models or mocks, staging with the real model and anonymized data, production.
- The domain-specific problem: staging almost never has representative data, and a RAG system's quality depends on the corpus. The practical solution is a staging corpus built from production with anonymization, not a toy corpus.
- Environment costs: running the full eval suite with frontier models on every PR gets expensive fast. Solved with a fast cheap suite on PRs and the full one on merge or nightly.

### If you serve your own models

- The consolidated Kubernetes pattern is vLLM as the engine, KServe as the layer adding native autoscaling, canary, and multi-model endpoints, Ray for distributed work, and a GPU scheduler for fair-share across teams. vLLM and KServe don't compete: they're used together.
- Autoscaling with GPUs is different: cold start for a pod that has to load tens of gigabytes of weights is measured in minutes, not seconds. That forces you to keep warm capacity, use memory snapshots, or accept queue latency at peaks.
- For very large open-weight models there are stacks that disaggregate prefill and decode across separate nodes, exploiting that they're phases with opposite compute profiles.
- Multi-LoRA: a shared base with adapters loaded per request, instead of a full model per variant.
- And the metric that organizes GPU cluster operations is utilization. Without fair-share scheduling, typical utilization on a shared cluster is low and cost climbs without throughput following.

### Cost control in deployment

- Per-tenant and per-feature budgets enforced at the gateway, with a hard cut rather than only an alert.
- Batch API for anything that tolerates latency, which is usually far more than assumed.
- Prompt caching exploited by prompt design, not by accident.
- Routing by complexity, with batching configuration per model rather than global.
- And alerts on cost per unit of work, not on total cost: the total rises when the business grows, and that isn't a problem.

---

## Three reference architectures

Use these as a prepared answer when asked what stack you'd use. Pick the one matching the company's context and say why you discarded the other two.

### A. Startup, time-to-market first

- Models via lab APIs, behind a gateway from day one so the choice stays reversible.
- Postgres with pgvector: corpus, metadata, and embeddings in one place queryable with SQL. No new system to operate.
- No agent framework, or LangGraph if the flow has real state. Your own loop if it's simple tool calling.
- Self-hosted Langfuse or a managed platform with a free tier, instrumented with OTel.
- Deploy in containers on whatever serverless runtime the cloud they already use offers. No own GPUs.
- What gets deferred: fine-tuning, self-hosting, a dedicated vector DB, multi-agent.

### B. Regulated enterprise

- The cloud platform that already has contracts and compliance signed. The decision is usually made before you arrive.
- Data residency and an explicit no-training agreement over your data, verified against the contract rather than the marketing page.
- Vector store inside the perimeter, with hard partitioning per tenant or business unit.
- Full trace retention per regulator policy, with content in filterable events and PII redacted before leaving the process.
- Gateway as the single policy point: guardrails, limits, audit, cost attribution.
- Reproducibility as a requirement: pinned model version, versioned prompts, and batch invariance where audit demands it.
- Mandatory human-in-the-loop on every irreversible action, with a record of who approved what.

### C. High volume, cost-dominated

- Open-weight models served with vLLM or SGLang on Kubernetes, with KServe for autoscaling and canary.
- Model cascade: rules, then small model, then large model, with thresholds calibrated on the cost/error curve.
- Dedicated vector store sized to real volume, with the index chosen by memory budget rather than by benchmark.
- Batch for anything tolerating latency; streaming only where a user is waiting.
- Quantization and multi-LoRA to squeeze GPU memory.
- Observability focused on cost per unit of work and GPU utilization, the two metrics that decide viability.

---

## How to talk about stack in an interview

- Name the category before the product, and justify the product by a concrete property, not by popularity.
- Say explicitly what's reversible and what isn't. That shows you thought about the lifecycle and not only the launch.
- Have an alternative prepared for every choice: "I'd use X, and if the team already operates Y, I'd use Y without arguing." Flexibility reads as maturity, not indecision.
- If you don't know a tool the interviewer mentions, say so and ask what category it falls into. Improvising about a product you never used is the fastest way to lose credibility, and the field is too large to know entirely.
- Don't sell self-hosting unless someone asks for it. In most contexts, proposing it with no data residency or volume justification reads as not having calculated the operational cost.
- And close with the same thing this chapter opened with: the optimal stack your team can't operate performs worse than the mediocre one they know cold.

---

[← Monitoring by use case](15-monitoring-by-use-case.md) · [Contents](README.md) · [Next: Appendix →](17-appendix.md)

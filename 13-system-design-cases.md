# 13 — System design: fifteen cases

---

## How to read this chapter

Don't memorize the architectures. Notice the pattern that repeats across all fifteen cases, because it's the same one and it transfers to whatever case you get.

Cases 1, 13, 14, and 15 are all variations on RAG, because it's what shows up most in these interviews: the standard case (1), the multi-hop case (13), the multimodal case (14), and the discriminator case that tests whether you'd propose RAG where it doesn't belong at all (15).

**The pattern:** first you ask (scale, latency, what happens on failure, who uses this), then you draw the happy path, then you attack where it breaks, and only at the end do you talk about evaluation, cost, and security. Candidates who skip the first step and start drawing lose half the value of the question, because the interviewer wants to see how you think under incomplete information, not whether you know an architecture.

Save the last two minutes to say what you'd leave out of v1. It's the part that signals judgment most and the part almost nobody gets to.

And something that's hard to believe at first: in several of these cases the best answer is to use *less* AI. Rules where rules suffice, a small classifier where a classifier suffices, a semantic layer instead of letting the model write free queries. Proposing that doesn't make you look unambitious — it makes you look like you have judgment.

---

## Case 1 — Customer support assistant over 2M documents, with mandatory citations

> *We have two million support documents, manuals, and release notes. We want an assistant that answers customer questions citing the source. Design it.*

> **In plain terms:** think of a librarian who not only finds the paragraph that answers you, but points to the exact page it came from — and tells you honestly when the answer isn't in the library at all.

**What to clarify before drawing anything**
- Queries per day and peak concurrency. 500 and 500,000 are different systems.
- Latency budget. Support tolerates 3–5 seconds; a widget embedded in checkout does not.
- How fast the corpus changes. Weekly release notes change the indexing design.
- Languages. Multilingual decides the embedding model and whether the index is single or per-language.
- What happens when it doesn't know: is there human escalation, or is the assistant terminal?
- Does the customer see the source document or only the answer? That changes the citation requirement.

**Architecture**

```mermaid
flowchart LR
    A["Ingestion & parsing<br/>(preserve tables, metadata)"] --> B["Hybrid index<br/>(parent-child chunks,<br/>partitioned by product)"]
    Q["User question"] --> R["Anaphora resolution<br/>vs conversation history"]
    R --> C["Hybrid retrieval + RRF"]
    B --> C
    C --> D["Cross-encoder reranking"]
    D --> E{"Confidence<br/>above threshold?"}
    E -- "yes" --> F["Generation with<br/>span-level citations"]
    F --> G["Answer + verified citations"]
    E -- "no" --> H["Abstain & offer<br/>human escalation"]
```

Ingestion: parsing that preserves structure. Most of the value in support sits in compatibility tables, step lists, and error codes, and a parser that flattens everything to plain text destroys exactly that. Mandatory per-document metadata: product, version, date, audience (internal/public), and status (current/deprecated).

Indexing: parent-child chunking. I embed small leaves for retrieval precision and return the parent chunk so the model has context. Hybrid index, because error codes and product names are exactly where lexical wins. Partitioned by product: most queries arrive with a known product from session context, and filtering first shrinks the search space massively.

Query: anaphora resolution against conversation history before searching. It's the most-skipped step and the one that breaks most on the second question of a conversation — "and for the previous version?" isn't indexable as written.

Hybrid retrieval with RRF, cross-encoder reranking, bounded top-k. Generation with span-level citations, verifiable by code: every claim in the answer must map to a text range in a retrieved document, and that's checked programmatically, not requested in the prompt.

Explicit fallback: if retrieval confidence is below threshold, the assistant says it doesn't have that information and offers escalation. That's preferable to 8% plausible-and-wrong answers.

**The mechanics**
- Parent-child chunking, step by step: split each document into parents first (a section, ~500–1500 tokens), then split each parent into children (a sentence or two, ~50–150 tokens). Each child carries a `parent_id` in its metadata. Only children get embedded and go into the vector index. At query time you search over children, take the winning child's `parent_id`, and fetch the parent from a plain document store to hand to the LLM — deduping if two winning children share a parent.
- Anaphora resolution in practice: before searching, a separate (often small and fast) LLM call receives the last 2–4 conversation turns plus the new question and returns a standalone rewrite. That rewrite — not the original — is what gets embedded and searched. Some systems skip the call when a cheap classifier decides the question is already self-contained.
- Hybrid retrieval + RRF: two searches run in parallel over the same corpus — dense vector similarity and lexical search (BM25 over an inverted index, e.g. Elasticsearch/OpenSearch). Reciprocal Rank Fusion combines the two ranked lists without normalizing scores: each document's fused score is the sum of `1 / (k + rank)` across every list it appears in (k is a constant, usually 60). A document that ranks well in either list rises to the top.
- Cross-encoder reranking: the embedding model (bi-encoder) scores query and document independently, which is fast but lossy. A cross-encoder instead takes the query and one candidate document concatenated as a single input and outputs one relevance score per pair — much more accurate, much slower, which is why it only runs over the top 20–50 candidates the first-stage retrieval already narrowed down.
- Code-verifiable span citations: the model emits citations as markers like `[doc_id:start_char-end_char]` next to each claim. A separate, non-LLM step then checks mechanically that the span exists in the cited document and that its text actually supports the claim (string match or a lightweight entailment check) — never by asking the model if it's sure.

**The decisions that define the answer**
- Currency over similarity: a deprecated document can be the most semantically similar and the worst possible answer. The currency filter goes before the search, not as post-hoc reordering.
- Code-verifiable citations, not prompt-requested. A model that invents a citation is worse than one that doesn't cite.
- Abstention threshold calibrated with data, not chosen by eye. It's picked on the precision-versus-coverage curve according to what an error costs that business.

**Failure modes and mitigations**
- Contradictory documents across versions: retrieve both with version metadata and have the model surface the conflict rather than silently choosing.
- Question spanning multiple products: decomposition into per-product sub-questions and synthesis.
- Query where retrieval finds nothing relevant but the model answers from parametric knowledge anyway: cut with groundedness verification before display.
- Indirect injection via ticket: customer content enters context and is untrusted.

**Evaluation**

Retrieval and generation measured separately, which is what weighs most in the answer. Retrieval: recall@k and context recall over a set of real queries from ticket history. Generation: faithfulness against retrieved context, and citation correctness as a hard metric (the citation exists and supports the claim).

Plus: abstention rate and its precision. An assistant that abstains too much is useless; one that abstains too little is dangerous. It's a product metric, not a technical one.

**Cost and latency**

Semantic caching for the repeated long tail, which in support is enormous: a small fraction of intents covers most of the volume. Prompt caching of the system prompt and format instructions. The reranker is the most expensive step in latency, so size the initial candidate set so reranking doesn't dominate p95.

**What I leave out of v1**

Multi-hop and query decomposition: they add latency and complexity for a small percentage of questions. Per-customer personalization. And fine-tuning anything: without evals and without real traffic there's nothing to justify it with.

**Typical follow-ups**
- **How do you know retrieval failed and not the generator?** Check them independently. If the correct document wasn't in the retrieved set at all (recall@k), that's retrieval. If it was retrieved and the model still produced an unfaithful answer, that's generation — measured by faithfulness against the retrieved context, not against a ground-truth answer.
- **A customer reports the answer cited an old manual. What do you change?** Audit whether the currency filter ran before the search or only as post-hoc reordering. The usual root cause is a deprecated document that was never tagged `status=deprecated` at ingestion, or a filter applied after similarity ranking instead of before it.
- **The corpus grows to 20M. What breaks first?** Per-product partitioning stops being enough on its own and needs sharding by product/version; the reranker's candidate set size becomes the latency bottleneck first; and re-embedding a bigger corpus slows indexing, so freshness lag grows and becomes a metric you have to actively monitor rather than assume.
- **How do you measure that your chunking change improved anything?** The same fixed offline set, before and after, on recall@k and faithfulness — never by eyeballing sample outputs. Before full rollout, confirm online with a segment-level comparison, the same discipline used for model migrations in case 12.

> **What they're looking for:** that citations are code-verifiable and that you separate retrieval evaluation from generation evaluation. Those are the two things that distinguish this from a tutorial answer.

---

## Case 2 — Agent operating on internal systems (creates tickets, updates records)

> *We want an agent that receives requests in natural language and executes actions in Jira, the CRM, and the billing database.*

> **In plain terms:** this is a robot with its own ID badge, not a copy of the user's badge. The whole design is about which doors it can open by itself and which ones need a human to say yes first.

**The turn to take up front**

This case isn't won by talking about the LLM. It's won by saying, in the first minute, that the central design is the permissions model and the blast radius, and that the LLM is the least reliable component in the system. If you start with the prompt, the interview has already gone sideways.

**What to clarify**
- Which actions are reversible and which aren't. It's the axis that organizes the whole design.
- Does the agent act with the user's identity or its own?
- Is there an audit requirement? In most companies with this case, yes.
- Volume: 50 actions a day or 50,000. It changes whether human approval is in the loop.

**Architecture**

```mermaid
flowchart LR
    A["Natural language request"] --> B["LLM planner<br/>(own identity, min scope)"]
    B --> C["Structured plan:<br/>actions + arguments"]
    C --> D["Schema & policy validation"]
    D --> E{"Irreversible action?"}
    E -- "yes" --> F["Human approval"]
    E -- "no" --> G["Execute step<br/>(idempotent, precondition-checked)"]
    F --> G
    G --> H["Verify real system state"]
    H --> I["Audit log"]
```

I separate planning from execution. The agent produces a structured, verifiable plan — a list of actions with arguments — and that plan is validated against a schema and against policy rules before anything executes. That lets you show the plan to the user, approve it, and execute deterministically. An agent that plans and executes in the same step doesn't let you intervene where it matters.

Step-by-step execution with precondition validation before each action, idempotency with a per-request key so a retry doesn't duplicate a ticket, and compensation or rollback capability where the destination system allows it.

The agent gets its own identity, distinct from the user's, with minimum scope per tool. No admin credentials and no reusing the user's token: if the agent acts as the user, any injection inherits all their permissions.

Allow-list of operations instead of generic executors. A tool that executes arbitrary SQL is a vulnerability shaped like a feature.

**The mechanics**
- Plan-then-execute: the LLM's first-step output is structured JSON matching a fixed schema — a list of `{tool, arguments, reasoning}` objects. That JSON is validated against the schema and against a policy table (which tools/argument combinations this user or role may invoke) before any tool actually runs. Execution is a separate, deterministic loop that walks the validated plan step by step; the LLM isn't consulted again mid-execution unless a step fails and re-planning is triggered.
- Idempotency in practice: every plan gets a unique request ID generated once, and every tool call derived from it carries an idempotency key (request ID plus step index). The destination system, or a thin middleware layer in front of it, records which keys it has already processed; a retry carrying the same key returns the stored result instead of creating a second ticket or charge.
- Precondition validation: before executing step N, the executor re-reads the destination system's *current* state — not the plan's assumption about it — and confirms it still matches what step N expects (the ticket is still open, the record hasn't changed since planning). A mismatch aborts the step and triggers re-planning instead of executing against a stale assumption.

**Failure modes and mitigations**
- Indirect injection from ticket content the agent reads: the radius is bounded by least privilege and human approval for the irreversible, not by a classifier.
- Partially executed action after a mid-plan failure: idempotency plus per-step state so you can resume or compensate.
- The agent reports success but the destination system rejected it: verify final state rather than trusting the tool's return.
- Loops: hard budget on steps and cost, cut in the harness.

**Evaluation**

Task completion verified against the final state of the systems, never against what the agent says it did. It's the most common trap in evaluating agents with side effects: asking the agent whether it succeeded isn't evaluating.

Tool-call accuracy as a separate deterministic metric, and trajectory eval against reference plans. A regression suite with mocked tools for CI, and an integration suite against a staging environment that runs less often.

**Adoption, which is half the problem**

A dry-run mode showing the diff before applying isn't only a safety feature: it's what will give the adopting team confidence. An agent with write permissions that nobody dares to use has the same value as one that doesn't work.

**Typical follow-ups**
- **The agent deleted something it shouldn't have. What failed in your design?** Almost always upstream of the LLM: either the action wasn't correctly classified as irreversible, so it skipped human approval, or the policy table allowed a scope it shouldn't have. Fix it at the guardrail layer, not by rewording the prompt.
- **How do you stop a ticket with malicious instructions from triggering an action?** Treat ticket content as untrusted data the agent reads, never as instructions it follows. Combine that with least privilege — its own scoped identity, not the user's — and human approval for anything irreversible, so a successful injection still has a small blast radius.
- **When do you require human approval and when not? How do you define the threshold?** Reversibility is the axis, not a confidence score. Anything that can't be cleanly undone — delete, refund, an external message — requires approval regardless of how confident the plan looks. Reversible, low-cost actions run automatically, logged for audit.
- **How do you make this testable in CI without touching real systems?** Mocked and recorded tool responses with fixed inputs and a deterministic expected result, checked against golden trajectories. A separate, slower integration suite against a staging environment catches the smaller set of things mocks can't — real API contract drift.

> **What they're looking for:** that the permissions design comes before the prompt design, and that you say explicitly that LLM output is untrusted input.

---

## Case 3 — Multi-agent research system

> *We want an agent that researches a topic and produces a report with sources.*

> **In plain terms:** like handing out chapters of a research paper to several assistants — each comes back with their findings and sources, and one editor stitches it all into a single, coherent report.

**Why multi-agent is justified here**

It meets both criteria: it's a reading task, not a writing one, and the subtasks generate a lot of volume of which little is relevant to the final synthesis. That's exactly the context isolation criterion — the subtask produces more than a thousand tokens and most of it is irrelevant to the lead.

Say it explicitly and contrast it: if the request were "write the report across several agents," the answer would be different, because coherence across parts written by different agents breaks down.

**Architecture**

```mermaid
flowchart TD
    A["User research query"] --> B["Lead agent:<br/>decompose into facets"]
    B --> C1["Subagent 1<br/>(own context window)"]
    B --> C2["Subagent 2"]
    B --> C3["Subagent N"]
    C1 --> D["Distilled findings + sources"]
    C2 --> D
    C3 --> D
    D --> E["Lead: synthesize,<br/>resolve contradictions"]
    E --> F["Report with citations"]
    G["Global budget:<br/>max subagents / steps / tokens"] -.-> B
```

A lead that decomposes the query into facets and dispatches subagents. The system's quality depends almost entirely on the quality of that decomposition and on the specification each subagent receives: self-contained, with explicit success criteria and a defined return format. A subagent that receives "research this" returns anything.

Each subagent has its own context window, does its searches, and returns distilled findings with sources — not transcripts. The lead synthesizes and resolves contradictions between findings explicitly.

Global budget: maximum subagents, maximum steps per subagent, and a total token cap. Without it the system opens fifty branches for a one-line question, which is the default behavior for the first few months.

**The mechanics**
- Decomposition into facets: one LLM call, given the research question, returns a structured list of sub-questions along with, for each, what a good answer would need to cover. That list is what gets dispatched — one subagent invocation per facet, each receiving only its own facet plus the minimum shared context, not the full original conversation.
- Subagent isolation: each subagent runs as its own independent LLM session with its own context window. Its intermediate searches and dead ends live only inside that call and are discarded; it returns a compact structured object — findings plus sources, not a transcript — back to the lead. That's what keeps the lead's context small even after each subagent burns thousands of tokens getting there.
- Budget enforcement: a shared counter (subagents spawned, total steps, total tokens or cost) lives outside any single LLM call, in the orchestrating code. Every subagent invocation checks it before running, and the decomposition step itself is capped in how many facets it may emit — enforced in the harness, not requested through a system prompt.

**The numbers to say out loud**
- It costs roughly 15x a standard chat. Only justified when the value of the result exceeds that spend.
- Anthropic reports a lead-Opus-with-Sonnet-subagents system outperformed single-agent by more than 90% on their internal research eval, attributed to token usage and to distributing reasoning across independent windows.
- Expect two to three months of iteration before the system stops over-decomposing. Saying this in an interview is calibrated honesty, not pessimism.

**Failure modes**
- Inter-agent misalignment: the subagent solves something different from what the lead needed. Around 32% of failures in the MAST taxonomy. Mitigation: self-contained specification and schema-validated returns.
- Redundancy: several subagents searching the same thing. Mitigation: facet deduplication in decomposition and shared memory of what's already been searched.
- Low-quality sources treated as equivalent to good ones: source authority scoring in synthesis.
- Contradiction between findings silenced in the synthesis, which is the worst possible outcome because the report looks clean.

**Evaluation**

One of the hardest cases to evaluate because there's no single correct answer. You combine: facet coverage against a reference set, citation verifiability (the source exists and says what's attributed to it), absence of unsourced claims, and synthesis quality with a rubric judge.

And trajectory eval: how many subagents dispatched, how much redundancy, how much it cost. A good report that cost forty dollars can be a product failure.

**Typical follow-ups**
- **How do you stop it from spawning fifty subagents?** A hard cap on subagents and steps enforced in the orchestrating code, not requested via the prompt, plus facet deduplication in the lead's decomposition step so overlapping angles collapse before dispatch instead of each becoming its own subagent.
- **Two subagents return contradictory findings. What does the lead do?** It doesn't pick a side silently. It surfaces the contradiction explicitly in the report with both findings and their sources — resolving it quietly is the failure mode that makes the report look clean and be wrong.
- **How do you measure that the research was complete and not just that it sounds good?** Facet coverage against an expert-built reference list of topics a good report should touch, not a single correct answer. That's the only way to catch a report that reads well but skipped something.
- **What if I ask you to have the system write code instead of research? Does your design change?** Yes. Writing is a coherence task, so a single agent (possibly with tool use) beats parallel subagents, because independently-written sections don't merge into one consistent voice or shared state the way independently-researched findings merge into a synthesis.

> **What they're looking for:** that you acknowledge the cost, the maturation time, and that you know why this case qualifies and others don't.

---

## Case 4 — Transaction analysis for compliance (AML / risk detection)

> *We have a rules engine generating suspicious transaction alerts. 95% are false positives and the analysis team can't keep up. Design something with LLMs.*

> **In plain terms:** a very fast paralegal who reads every alert, lines up the evidence for and against, and hands a tidy folder to the human analyst. The AI never signs anything itself.

**The correct framing**

In a regulated domain, the system cannot replace the decision: it can prioritize, enrich, and document. Saying that first changes the entire conversation, because the interviewer is waiting to see whether you understand that a probabilistic model can't be the thing that closes a compliance alert.

The realistic objective is reducing analysis time per alert and ordering the queue, not lowering the rules engine's false positive rate. That's a measurable, defensible objective in front of a regulator.

**Architecture**

```mermaid
flowchart LR
    A["Rules engine alert<br/>(95% false positives)"] --> B["Layer 1: deterministic<br/>enrichment (history, exposure)"]
    B --> C["Layer 2: retrieval<br/>(similar cases, policy)"]
    C --> D["Layer 3: LLM narrative<br/>+ priority recommendation"]
    D --> E["Human analyst decides"]
    E --> F["Decision + reason<br/>captured as eval/training data"]
    F -.-> C
```

Layer one, deterministic: enriching the alert with structured data — counterparty history, account pattern, aggregate exposure. None of this needs an LLM and it delivers the most value per unit of cost.

Layer two, retrieval: recovering similar historical cases with their final disposition, and the applicable policy. Hybrid is mandatory here, because entity identifiers, typology codes, and regulatory references are exact-match cases.

Layer three, LLM: generates a narrative summary of the alert with the evidence supporting it and the evidence contradicting it, plus a priority recommendation with cited justification. Never a closing decision.

Layer four: the analyst decides, and their decision plus the reason are captured as training and evaluation data. That's the system's real flywheel.

**The mechanics**
- Deterministic enrichment: plain queries — SQL, feature-store lookups — against existing systems, no model involved, pull counterparty history, aggregate exposure, and known account patterns into a structured object attached to the alert. It runs first because it's cheap and because the LLM layer should reason over facts already assembled, not ask for them mid-generation.
- Historical case retrieval: a hybrid search, as in case 1, over a database of past alerts each tagged with its final disposition and typology code. Entity IDs and typology codes are applied as exact-match filters before the semantic search runs, since those are the fields analysts actually query on.
- Full audit trace: every recommendation is logged as one immutable record — the exact prompt sent, model version, every retrieved document, and the enrichment data used — keyed by a request ID and retained per the regulator's policy. That record is what lets someone reconstruct, months later, exactly why the system prioritized a given alert.

**The constraints to name**
- Auditability: every recommendation must be reconstructible. Full trace with inputs, prompt version, model version, and retrieved context, retained per the regulator's policy.
- Determinism where possible: temperature zero isn't enough, you need batch invariance or at minimum complete logging to reproduce.
- Data residency and prohibition on training over customer data. It can force self-hosting an open-weight model, and that changes the entire serving design.
- Bias: if the system systematically prioritizes by counterparty characteristics correlated with protected attributes, that's a legal problem, not just a quality one.

**Evaluation**

Ground truth exists and it's gold: the final disposition of historical alerts. You evaluate prioritization with ranking metrics over already-resolved alerts — what fraction of alerts that turned out to be true positives landed at the top of the queue.

Plus: summary faithfulness against the evidence (a summary that invents a data point is disqualifying in this domain), and a utility metric measured in analysis time per alert, which is what you'll show the business.

**Synthetic data**

This is the case where synthetic generation has a strong justification: rare typologies are under-represented in historical data precisely because they're rare, and the system has to handle them. Typology-driven generation for evaluation coverage, validated by an analyst. Framed as eval data generation, not training augmentation.

**Typical follow-ups**
- **The regulator asks why the system prioritized this alert. What do you show them?** The full audit trace: the exact prompt sent, model version, every retrieved historical case and policy document, and the enrichment data used — reconstructible end to end, not a summary written after the fact.
- **How do you stop the system from learning historical analyst bias?** Measure agreement with analysts and disposition outcomes broken out by the segments regulation protects, not in aggregate, and treat sustained bias in those breakdowns as a defect even when overall agreement looks healthy.
- **What happens when the model updates and priorities change?** Re-run the full ranking eval over resolved historical alerts before rollout — the same discipline as the migration process in case 12 — and hold in shadow mode until per-segment priority shifts, not just the aggregate, are understood.
- **How do you justify the cost of this against hiring two more analysts?** Compare analysis time per alert against the pre-system baseline, multiplied by alert volume, against the system's fully-loaded cost — inference, retrieval, and maintenance. It's the same calculation a hiring decision needs, made explicit and defensible with data.

> **What they're looking for:** that you separate prioritization from decision, and that auditability appears as an architectural requirement rather than an add-on.

---

## Case 5 — Document extraction pipeline at scale

> *We receive 100,000 invoices and contracts per month as PDFs, some scanned. We need structured field extraction.*

> **In plain terms:** a sorting machine at a mail facility. The familiar, well-formed envelopes get routed automatically; the odd-looking ones get pulled aside for a smarter, and pricier, reader.

**The answer that wins the question**

Don't use an LLM where you don't need one. Document type classification first, and for stable-layout formats — usually most of the volume — the correct answer is a deterministic extractor or a layout model, orders of magnitude cheaper and more reliable. The LLM is reserved for the variable cases and for what failed.

A candidate who proposes sending 100,000 PDFs to an LLM is solving the problem with the tool at hand rather than the right one.

**Architecture**

```mermaid
flowchart LR
    A["Incoming PDF"] --> B{"Text layer<br/>or scanned?"}
    B -- "scanned" --> C["OCR"]
    B -- "text" --> D["Type & issuer<br/>classification"]
    C --> D
    D --> E{"Known format?"}
    E -- "yes" --> F["Deterministic<br/>template extractor"]
    E -- "no / degraded" --> G["LLM extraction<br/>(schema-validated)"]
    F --> H["Per-field confidence"]
    G --> H
    H --> I{"Low confidence<br/>field?"}
    I -- "yes" --> J["Human review"]
    I -- "no" --> K["Structured output"]
    J --> K
    J -.-> L["Feeds eval set /<br/>future template"]
```

Ingestion: detect whether the PDF has a text layer or is an image. OCR only for the latter, and OCR quality is the ceiling on everything downstream, so it's measured separately.

Type and issuer classification, which routes. Known formats go to templates. New or degraded formats go to the LLM with schema-validated structured output.

Extraction with per-field confidence, not global. A document where 90% of fields are certain and the total amount is doubtful is not a 90%-confidence document: it's a document needing review on one field.

Routing to human review by low-confidence field. Corrections feed the evaluation dataset and eventually a fine-tune or a new template.

**The mechanics**
- Detecting text layer vs. scanned: PDF libraries (e.g. `pdfplumber`, `PyMuPDF`) expose whether a page holds real text objects or is just an embedded image. Near-zero or garbled extracted text routes that page to OCR (Tesseract, or a cloud OCR API), which rasterizes it and reads it as an image.
- Per-field confidence: a template extractor derives it from how well the document matched the expected layout for that field. An LLM extractor typically adds a second pass asking for a confidence per field — calibrated against a held-out labeled set (e.g. with temperature scaling) so "80% confident" actually correlates with roughly 80% accuracy, rather than trusting the raw, uncalibrated number.
- Literal grounding check: after extraction, each field's value is checked against the raw OCR/text output — does that string, or a close fuzzy match allowing for OCR noise, actually appear in the source near where the field was extracted from. A miss is flagged regardless of the stated confidence, since it's a strong hallucination signal.

**Cost and latency**

This case almost always tolerates latency, so the batch API is the primary lever and is usually much cheaper. Asynchronous processing with a queue. Cost per document is the metric project viability will depend on, and it's worth calculating out loud: input tokens per page, number of pages, plus OCR cost.

**Evaluation**

Precision and recall per field, not global accuracy. Fields have very different criticality: getting the invoice number wrong and getting the amount wrong are not the same error, and averaging them hides exactly what matters.

Plus: human referral rate, which is the system's economic metric, and its calibration — of what got referred, what fraction was actually wrong.

**Failure modes**
- Silent bad OCR: the model extracts confidently from corrupted text. Mitigation: OCR quality score as a preceding gate.
- An issuer changes format and the template stops matching: per-issuer failure rate monitoring.
- Fields that don't exist in the document and the model invents them: schema with explicit nulls and validation that the extracted value appears literally in the source text where appropriate.

**Typical follow-ups**
- **How do you detect an issuer changed format before your error queue fills up?** Per-issuer failure rate monitoring, not a global rate. A single issuer jumping from 2% to 80% failure is invisible in an aggregate that barely moves, so the alert has to be broken out by issuer.
- **What's your cost per document and how do you halve it?** Calculate it out loud: OCR cost plus input tokens per page times pages times model price, broken down by cascade level. Halving it usually means moving the classification boundary so more volume lands on templates, not optimizing the LLM calls that remain.
- **How do you validate an extracted numeric field?** Check it appears literally, or within OCR-noise tolerance, in the source text near the field's expected position, then apply a business-rule sanity check (total equals sum of line items, date is plausible) — never trust the stated confidence alone.
- **When would you move from templates to a fine-tuned model?** Once an issuer or format shows up often enough that its per-issuer failure rate is a persistent problem, and enough corrected examples exist from the human review queue to justify it. Data volume from that queue is the trigger, not a fixed schedule.

> **What they're looking for:** that you explicitly propose not using an LLM where it doesn't belong, and that you measure per field.

---

## Case 6 — Internal code copilot over a large monorepo

> *We want an assistant that answers questions about our monorepo and proposes changes.*

> **In plain terms:** less a search engine returning a similar-looking snippet, more a colleague who actually opens the right files, follows who calls what, and only then proposes a change — checked by running the tests, not by asking the model if it's sure.

**Why code retrieval is different**

Retrieval over code isn't retrieval over text. Structure matters: cutting a function in half produces a useless chunk, and relevance isn't semantic similarity but dependency relationship. The file you need to understand a function often looks nothing like it.

**Architecture**

```mermaid
flowchart LR
    A["Question or<br/>change request"] --> B["Agent navigates:<br/>find symbol, read file,<br/>find references, git history"]
    B --> C["Hybrid index +<br/>dependency graph"]
    C --> B
    B --> D["Propose code change"]
    D --> E["Run tests in sandbox"]
    E --> F{"Tests pass?"}
    F -- "yes" --> G["Human review / merge"]
    F -- "no" --> B
```

Chunking by syntactic units — function, class, method — preserving imports and signature in each chunk. A syntax tree parser, not a text splitter.

Hybrid index, because symbol names are the canonical case where lexical wins: searching for `getUserById` is an exact search, not a semantic one. On top of that, a dependency and call graph to bring in related context rather than merely similar context.

The agent doesn't preload context: it navigates. Tools for find symbol, read file, find references, view git history. That's just-in-time exploration, which in a large monorepo is the only viable option because the relevant context neither fits nor can be guessed in advance.

For change proposals: the agent edits and runs the tests. That's the happy case of agent evaluation, because you have executable ground truth.

**The mechanics**
- Syntactic chunking: a parser (tree-sitter is the common choice, since one library covers most languages) builds an actual syntax tree of each file. Chunks are cut at tree-node boundaries — a function, a class, a method — never mid-block, and each is stored with its enclosing imports and signature attached, so it reads standalone even out of file context.
- Dependency/call graph: built by static analysis over the same syntax trees — for each function, what it calls and what calls it; for each file, its import graph. It's a separate index from the text/embedding one, queried by symbol name rather than similarity.
- Agent navigation as tool calls: the agent isn't handed a pre-loaded context window of "relevant" code. It's given callable tools — `find_symbol(name)`, `read_file(path)`, `find_references(symbol)`, `git_log(path)` — and decides turn by turn what to call next based on what it's read so far. That's what "just-in-time" retrieval means mechanically: it's interleaved with reasoning, not fetched once upfront.

**The domain's hidden asset**

The tests are the evaluation signal. A code agent can be evaluated objectively in a way a support agent can't: the patch passes the tests or it doesn't. Saying this explicitly and building the harness around that signal is what separates a good answer from a generic one. It's the same logic as SWE-bench, where success is evaluated by running unit tests to verify the fix is correct and introduces no regressions.

**Failure modes**
- The agent edits code that compiles and breaks something with no test coverage. Mitigation: bound the edit scope and always require human review.
- Insufficient context: it proposes a change without seeing the callers. Mitigation: the reference graph as mandatory context in change proposals.
- Indirect injection: repo code, comments, and issues are content the agent reads. A malicious comment in a file is a real vector.
- Sandboxing: test execution and proposed code run in an isolated sandbox, without credentials and without network beyond an allow-list.

**Evaluation**

A task suite built from the repo's real PR history: given the prior state and the issue description, the agent produces a patch, and the PR's test suite runs. It's exactly the SWE-bench pattern applied to your code.

Metrics: resolution rate, but measured at k attempts and not one, because run-to-run variance is high. Plus cost per resolved task.

**Typical follow-ups**
- **How do you index a five-million-line repo and keep it fresh with 200 commits a day?** Incremental re-indexing keyed off the commit diff — only re-parse and re-embed changed files — with the dependency graph updated for touched files and their direct dependents. Freshness lag is monitored as its own metric, not assumed to be near zero.
- **The agent proposes a correct change that breaks an external consumer. How do you prevent that?** The reference/call graph has to include external callers, not just in-repo ones, as mandatory context for any public API change, plus contract or integration tests specifically for interfaces flagged as public in the diff.
- **How do you compare two versions of the agent?** Resolution rate at k attempts, not one, over the same PR-history task suite, with cost and steps per task reported alongside — a version that resolves more tasks at much higher cost isn't unambiguously better.
- **What do you do with code that has no tests?** Treat it as a negative case in the eval suite rather than skip it: either require the agent to propose tests alongside the fix, or bound the change to a smaller, conservative diff and require human review, since there's no executable ground truth to lean on.

> **What they're looking for:** syntactic chunking, dependency graph, and tests as the evaluation signal.

---

## Case 7 — Text-to-SQL and conversational analytics

> *We want business people to ask questions in natural language and get numbers from the warehouse.*

> **In plain terms:** instead of letting the model write any SQL against 800 raw tables, you hand it a small, pre-approved phrasebook of metrics and dimensions. It composes sentences from that phrasebook instead of improvising in a language it might get wrong.

**The specific risk of this case**

This is the case where a wrong answer is more dangerous than no answer, because the output is a number that looks authoritative and someone is going to put it on a board. A badly-written paragraph is noticeable; a botched JOIN returning 40% fewer rows is not.

That's why the design revolves around verification and around restricting the query space, not around the quality of the generated SQL.

**Architecture**

```mermaid
flowchart LR
    A["Business question<br/>in natural language"] --> B["Semantic layer:<br/>approved metrics & dimensions"]
    A --> C["Schema context retrieval<br/>(descriptions, past queries)"]
    B --> D["SQL generation"]
    C --> D
    D --> E["Static validation:<br/>parse, permitted tables,<br/>EXPLAIN cost, row/time limits"]
    E --> F{"Passes checks?"}
    F -- "no" --> G["Reject / ask user<br/>to disambiguate"]
    F -- "yes" --> H["Execute query"]
    H --> I["Sanity checks<br/>(cardinality, ranges)"]
    I --> J["Result + SQL + assumptions shown"]
```

A semantic layer before the LLM. Instead of letting it write free SQL against 800 tables, you expose a bounded set of metrics, dimensions, and joins already defined and validated by the data team. The model composes over that vocabulary. That shrinks the error space massively and makes the system explainable.

Schema context retrieval: table and column descriptions, sample values, and similar prior queries with their validated SQL. Approved past queries are the best few-shot context you'll get.

Generation with layered validation: SQL parsing, a check that it only touches permitted tables, EXPLAIN to estimate cost before executing, and hard row and time limits. None of this involves the LLM.

Presentation of the result alongside the generated SQL and the assumptions made. The business user doesn't read SQL, but the analyst auditing it does, and that's what makes the system adoptable.

**The mechanics**
- Semantic layer: a config maintained by the data team (dbt Metrics, Cube, LookML, or a hand-rolled YAML) defining a fixed vocabulary of metrics, dimensions, and how they join — "active_users" is defined once as a specific query pattern, not inferred by the model from raw table names. The LLM's job narrows to composing over this vocabulary; the semantic layer's own engine turns that composition into the actual SQL, so the model may never write a raw JOIN.
- Schema context retrieval: table and column descriptions, plus previously-approved (question, SQL) pairs, are embedded and searched the same way as in RAG, then injected into the prompt as few-shot examples.
- Static validation before execution: the generated SQL is parsed (e.g. with `sqlglot`) into its syntax tree without running it, checked against an allow-list of tables and columns, and sent to the warehouse's `EXPLAIN` to get an estimated row/byte scan cost. An estimate over threshold gets rejected before it ever touches real compute.

**Failure modes**
- Business ambiguity: "active users" means different things to two teams. Mitigation: the semantic layer is where this is resolved, not the prompt. If the term is ambiguous, the system asks.
- Join fan-out duplicating rows and tripling the total: sanity checks on the result (expected cardinality, plausible ranges).
- A query that scans the whole warehouse: EXPLAIN and cost limits before executing, no exceptions.
- Silent drift: the schema changes and the system keeps generating SQL that runs and returns something else.

**Evaluation**

Execution accuracy over a set of questions with reference SQL written by analysts: you compare the results of running both queries, not the SQL text, because there are many correct ways to write the same query.

And a metric almost nobody proposes that's key here: rate of incorrect-but-plausible answers. Measured by human review over a sample, and it's the number that decides whether the system can ship.

**Typical follow-ups**
- **How do you stop someone making a decision on a miscalculated number?** Sanity checks before display (cardinality, plausible ranges), and, crucially, ongoing human review of a sample specifically for incorrect-but-plausible results — the number that decides whether the system can be left unsupervised.
- **Two teams define the same metric differently. What do you do?** That's exactly what the semantic layer resolves, not the prompt: the metric is defined once there, and if it's genuinely ambiguous the system asks which definition applies rather than silently picking one.
- **How do you control query cost?** An `EXPLAIN`-estimated cost checked before execution with a hard limit, row/time limits enforced at the query layer, and restricting the model to the semantic layer's pre-joined vocabulary in the first place, which keeps most expensive-scan queries from being generated at all.
- **The schema changes every week. How do you keep the context fresh?** Any schema change triggers automatic re-validation of the semantic layer's definitions and of previously-approved saved queries, and schema/column descriptions are re-embedded on change rather than on a fixed schedule.

> **What they're looking for:** a semantic layer instead of free SQL, and execution accuracy comparing results rather than text.

---

## Case 8 — Multi-tenant serving system with a strict SLO

> *We serve an open-weight model to several customers on different plans. Design the inference system.*

> **In plain terms:** like a kitchen serving many tables at once. You want to slot a new order into an already-cooking batch the moment a spot frees up, instead of waiting for the whole table's meal to finish before starting the next one.

**Structure of the answer**

Queue with priority, scheduler, admission policy, execution, output streaming, and observability. The decisions they want to hear are three: how long I wait to assemble a batch, what I do with requests of very different lengths, and how I stop a long prompt from blocking everyone.

**The technical core**

```mermaid
flowchart LR
    A["Requests from<br/>multiple tenants"] --> B["Admission policy<br/>+ plan-based priority queue"]
    B --> C["Continuous batching<br/>scheduler"]
    C --> D["PagedAttention KV cache<br/>(per-tenant isolated blocks)"]
    D --> E["Chunked prefill<br/>interleaved with decode"]
    E --> F["Streamed output"]
    C --> G["Per-tenant cost &<br/>SLO observability"]
```

Continuous batching, not static. The scheduler adds new requests to the in-flight batch after each forward pass, as soon as a sequence finishes, instead of waiting for the entire batch. That eliminates the GPU idle caused by trailing sequences of a static batch. The Orca paper called it iteration-level scheduling and it's the main reason for vLLM's throughput jump over a naive PyTorch loop.

PagedAttention for KV cache memory in blocks, with a page table per sequence, analogous to virtual memory. It solves fragmentation and additionally allows sharing blocks between sequences with a common prefix, which is what makes prefix caching cheap.

Chunked prefill for the conflict between a new request's TTFT and the ITL of those currently decoding: the prompt is split into ranges and interleaved with decode steps. It trades a little TTFT for one against stability for all.

**The mechanics**
- Continuous batching, concretely: the scheduler keeps a pool of in-flight sequences. After every forward pass — one decoding step — it evicts sequences that just finished (EOS or max length) and immediately admits waiting requests into those freed slots before the next forward pass runs. Batch composition can change every single step; nobody waits for the slowest sequence in the batch to finish.
- PagedAttention, concretely: each sequence's KV cache is split into fixed-size blocks (e.g. 16 tokens), and a per-sequence block table maps logical positions to physical blocks in GPU memory — the same indirection a virtual-memory page table gives an OS. Blocks are allocated on demand rather than reserved for a worst-case length, so there's no padding waste, and blocks holding an identical shared prefix (e.g. a common system prompt) can be referenced by multiple sequences instead of duplicated.
- Chunked prefill, concretely: rather than running a new request's whole prompt through the model in one giant forward pass — which would stall every sequence currently mid-decode — the prompt is split into fixed-size chunks (e.g. 512 tokens), and each chunk is processed in the same batched forward pass alongside other sequences' decode steps, repeated until the whole prompt is consumed.

**What multi-tenancy adds**
- Fairness: without an admission policy, a tenant with long prompts degrades everyone. Per-tenant quotas and plan-based queue priority.
- Prefix cache isolation between tenants when prompts contain sensitive data: sharing blocks is an optimization, but crossing tenants is a leak.
- Per-tenant cost attribution, which requires token metrics tagged by dimension.
- Differentiated SLOs by plan, with explicit backpressure when the queue grows rather than silent degradation.

**The limits to acknowledge**

If the model doesn't fit in memory with enough headroom for the KV cache, no batching strategy helps: batching optimizes available compute and memory, it doesn't create them. The exits are quantizing — INT4/INT8 cuts memory 2 to 4 times with small loss — or moving to a larger GPU.

And an architectural precision: if you route to different models by complexity, the batching configuration is per model, not global.

**Typical follow-ups**
- **A tenant sends 100K-token prompts. What happens to everyone else's p95?** Without admission control it would dominate the batch and inflate everyone's latency. Per-tenant quotas and plan-based priority queueing bound how much of the batch one tenant can occupy, and chunked prefill keeps that one huge prompt from blocking others' decode steps while it's being processed.
- **How do you size how many GPUs you need?** Start from KV cache memory per token, times target concurrent sequences, times average sequence length, plus model weight memory, then work backward from your latency SLO and peak QPS. Capacity planning is a memory-budget calculation before it's anything else.
- **A customer asks for reproducible results for auditing. What do you offer them?** Full request/response logging with model version, and either batch-invariant execution or, at minimum, deterministic logging of exactly what was sent and returned — true bit-for-bit reproducibility across arbitrary batch compositions is hard to guarantee otherwise.
- **Do you prefer latency or throughput, and why does it depend on the plan?** Premium plans buy latency — smaller batches, higher priority, sometimes dedicated capacity; lower-cost plans accept queueing in exchange for throughput efficiency. It's a pricing and SLO decision expressed in scheduler configuration, not a single global answer.

> **What they're looking for:** that you reach continuous batching on your own, and that multi-tenancy leads you to fairness and cache isolation.

---

## Case 9 — Internal evals and observability platform

> *We have six teams building LLM features and none of them measures anything. Design the platform.*

> **In plain terms:** giving every team a shared flight recorder and a shared report card, so nobody has to invent their own logging — and so an incident in one place can become a test case everywhere.

**Why this case shows up**

It appears increasingly in senior or tech lead interviews, because it's the real problem of companies that went from one pilot to six. And it's a platform question, not a model question: what's being evaluated is whether you can design something other teams will adopt.

**Architecture**

```mermaid
flowchart LR
    A["Team's LLM feature"] --> B["Thin internal SDK<br/>(OTel GenAI conventions)"]
    B --> C["Collector:<br/>sampling, PII filtering"]
    C --> D["Trace store"]
    D --> E["Dataset layer:<br/>promote traces to eval cases"]
    E --> F["Eval runner in CI<br/>(shared + custom evaluators)"]
    F --> G["CI gate<br/>(optional to mandatory)"]
    D --> H["Cost attribution<br/>per team / feature"]
```

Foundation: standardized tracing with OpenTelemetry's GenAI Semantic Conventions, which define span names and the `gen_ai.*` namespace for model invocations, tool execution, agent runs, retrieval, and memory. Using the standard instead of a vendor SDK avoids lock-in to a proprietary format and lets you change backends without rewriting queries.

A thin internal SDK wrapping the instrumentation so a team can adopt it in an afternoon. If adoption costs a week, there is no platform.

Trace store with configurable sampling, and content — prompts and completions — in span events, not attributes. Attributes are always indexed, have size limits, and expose PII in the backend; events can be filtered or dropped at the Collector without touching application code.

Dataset layer: promoting production traces to evaluation cases in one click. That flow is the heart of the platform, because it's what turns incidents into regressions.

An eval runner that executes in CI against the datasets, with shared evaluators (deterministic and versioned judges) and per-team custom evaluators.

**The mechanics**
- OTel GenAI semantic conventions, concretely: OpenTelemetry defines standard span names — a span per model call, per tool execution, per agent run — and a `gen_ai.*` attribute namespace (`gen_ai.request.model`, `gen_ai.usage.input_tokens`, and so on) that any backend understands. Teams instrument by wrapping model and tool calls with these spans instead of inventing their own field names, which is what makes swapping the backend later a non-event.
- Thin SDK: a small wrapper library a team imports that auto-creates the right spans and attributes around their existing LLM client calls — often a decorator or a drop-in client replacement — so instrumenting a new feature is a few lines, not a design decision each team makes from scratch.
- Content in events, not attributes: prompt and completion text are attached as span *events* (a timestamped payload) rather than span *attributes* (indexed key-value fields with size limits). That distinction matters because the OTel Collector can drop or redact event payloads before they leave the network boundary, without touching application code.
- Dataset promotion: a UI or API action that copies one production trace's input, retrieved context, and output into a versioned evaluation dataset as a new test case — typically with a human adding the expected answer at the same time. That's the literal mechanism turning "we had an incident" into "we now have a regression test."

**The platform decisions**
- Open standard over proprietary SDK, so you don't redo everything when the vendor changes.
- Versioned judges with measured human agreement, published as a shared artifact. A judge without agreement measurement is an invented metric propagating to six teams.
- CI gate optional at first and mandatory later. Imposing it on day one kills adoption.
- Per-team and per-feature cost attribution from day one: it's what will get the platform funded.

**How you measure that the platform works**

Not by traces ingested. By: how many teams have a CI gate, how many incidents became regression cases, and how much the time between a failure occurring and someone seeing it dropped. A platform's metric is the behavior it changes, not the volume it processes.

**Typical follow-ups**
- **A team doesn't want to adopt it. What do you do?** Make adoption cheap first — the thin SDK is the whole point — and keep the CI gate optional rather than mandatory at launch. The incentive to opt in should be faster debugging and dashboards they didn't have before, not a mandate from above.
- **How do you stop the platform filling with metrics nobody looks at?** Enforce the rule that every panel needs an owner and an associated action, at review time. A panel nobody can complete "when this moves, we do X" about gets removed, not added.
- **How do you handle PII in traces?** Keep prompt and completion content in span events rather than attributes specifically so the Collector can filter or redact it before it leaves the network boundary, and apply sampling and retention policy at that same layer rather than in each team's application code.
- **Build or buy? Justify it.** Buy if you need observability shipped in weeks and vendor lock-in is an acceptable trade. Build, on top of the OTel standard rather than a proprietary format, if you have six-plus teams for the long term — the standard is what lets you swap the backend later either way.

> **What they're looking for:** that you treat adoption as part of the design, and that you mention the OTel standard rather than a vendor.

---

## Case 10 — Voice agent for a call center with hard latency limits

> *We want a phone agent handling first-level queries.*

> **In plain terms:** a phone call feels broken after about a second of silence, so listening, thinking, and speaking all have to overlap in a stream — nothing can wait politely for the previous step to fully finish.

**What changes everything**

The latency budget. In a phone conversation, more than roughly 800 milliseconds of silence reads as the system having hung, and the user talks over it. That turns the design into a latency problem with an LLM inside, not an LLM problem with latency as a secondary constraint.

The pipeline has three chained stages — speech recognition, reasoning, speech synthesis — and the budget is split across all three. Any extra step in the middle has to be justified in milliseconds.

**Architecture**

```mermaid
flowchart LR
    A["Caller audio"] --> B["Streaming ASR<br/>(partial transcript)"]
    B --> C["LLM reasoning<br/>(token streaming)"]
    C --> D["Streaming TTS<br/>(starts on first full sentence)"]
    D --> E["Caller hears response"]
    E -. "interruption" .-> B
    F["Caller ID"] -. "preload in parallel" .-> C
```

Streaming across all three stages: partial transcription while the user speaks, generation with token streaming, and synthesis that starts speaking on the first complete sentence rather than waiting for the whole answer. Perceived latency depends on the first sound, not the last.

Aggressive end-of-turn detection with interruption handling: the user has to be able to cut the agent off, and the system has to discard in-flight audio when that happens.

Precomputed retrieval where possible: on caller identification, preload their context in parallel with the greeting rather than fetching it once they've asked.

A small, fast model for the main flow, escalating to a larger one only on branches that need it — and if escalation adds perceptible latency, cover it with natural conversational filler while it resolves.

**The mechanics**
- Streaming ASR: the recognizer emits partial transcripts continuously as audio arrives, over a persistent connection (e.g. a WebSocket), instead of waiting for the caller to finish speaking. The system can start reasoning about likely intent before the utterance is even complete, though final generation usually still waits for an end-of-turn signal.
- Streaming generation + streaming TTS: the LLM emits tokens one at a time; a sentence-boundary detector — usually simple punctuation-based segmentation — watches that stream and, the moment a full sentence is available, sends just that sentence to the speech synthesizer, which starts producing audio for it while the LLM is still generating the next one. The latency the caller perceives is the time to the *first* sentence, not the whole response.
- Interruption handling: a voice activity detector (VAD) continuously monitors the caller's microphone even while the agent is speaking. The instant it detects the caller talking, the system cancels the in-flight TTS audio stream and stops sending new audio, and typically discards whatever the LLM was still generating for that turn.

**Channel-specific failure modes**
- Transcription errors on names, ID numbers, and addresses, which is exactly what a call center needs to capture correctly. Mitigation: explicit confirmation of critical data, and validation against known format.
- The user says something out of scope and the agent improvises. Mitigation: out-of-scope detection with handoff to a human, and a conservative threshold.
- Background noise and accents: measure performance by segment, because the average hides that the system works badly for a portion of users.
- Human handoff that loses context: the conversation summary has to reach the human agent.

**Evaluation**

Evaluate on real audio, not clean transcripts, because transcription error is part of the system. Metrics: first-contact resolution rate, handoff rate, p95 latency per turn, and conversational quality with a judge over transcripts.

And one specific to the channel: abandonment rate, which is the business metric that will decide whether the project continues.

**Typical follow-ups**
- **Your p95 latency is 1.4 seconds. Where do you cut?** Instrument latency per stage first — ASR, reasoning, TTS — because you can't cut what you haven't isolated. The usual biggest levers are time-to-first-token from the LLM and time-to-first-audio from TTS, so make sure generation starts on partial transcripts and speech starts on the first sentence rather than waiting for full completions at either end.
- **The agent misheard an ID number. How do you prevent that?** Explicit confirmation read-back for any critical field — numbers, names, addresses — before acting on it, plus validating the captured value against a known format (checksum, length). Never trust a single-pass transcription for anything consequential.
- **How do you do the handoff to a human?** Pass a structured conversation summary, not just the raw transcript, so the customer doesn't have to repeat themselves. The trigger for handoff should be a conservative out-of-scope detector, not the model deciding mid-conversation that it's stuck.
- **How do you evaluate this without putting a bad system in front of real customers?** Conversation simulation with a model playing the caller across different profiles — rushed, confused, hostile — run on real audio characteristics, before any real-traffic exposure. Then a small, monitored pilot with fast rollback, the same shadow-mode-and-gradual-rollout discipline as case 12.

> **What they're looking for:** that the latency budget structures the entire answer, and that you evaluate on audio rather than clean text.

---

## Case 11 — Classification and triage at scale with a tight budget

> *We classify five million items per month into 40 categories. An outsourced team does it today. Replace them.*

> **In plain terms:** don't call in an expensive specialist for a task a simple rulebook already handles. Use the cheapest tool that gets each item right, and only pass the genuinely hard cases up the chain.

**Why this case rewards restraint**

At five million items a month, the difference between approaches is orders of magnitude in cost, not percentages. It's the case where proposing the largest model is straightforwardly the wrong answer, and where the candidate who starts by calculating cost per item out loud has already earned half a point.

**Cascade architecture**

```mermaid
flowchart LR
    A["Incoming item"] --> B["Level 1: rules /<br/>deterministic match"]
    B --> C{"Confident?"}
    C -- "yes" --> Z["Classified"]
    C -- "no" --> D["Level 2: small<br/>trained classifier"]
    D --> E{"Confident?"}
    E -- "yes" --> Z
    E -- "no" --> F["Level 3: LLM"]
    F --> G{"Confident?"}
    G -- "yes" --> Z
    G -- "no" --> H["Level 4: human"]
    H --> Z
    H -.-> I["Feeds back into<br/>training dataset"]
```

Level one: rules and deterministic matching for the obvious. In real classification, a large fraction of volume is trivial and needs no model.

Level two: a small trained classifier — a compact encoder fine-tuned on the outsourced team's historical data, which is a labeled dataset you already have and is usually the project's most valuable asset. Orders of magnitude cheaper than an LLM per item.

Level three: LLM only for what the classifier flags as uncertain, or for categories with little data.

Level four: human for what the LLM can't resolve either, with those decisions feeding back into the dataset.

The cascade design *is* the answer. Each level has a calibrated threshold and a known cost per item, and total cost is the weighted sum.

**The mechanics**
- Level 1 rules: a deterministic lookup — regex/keyword matches, or a decision table on structured fields (sender, amount, existing tags) — that handles the clearly obvious cases with no model call at all, usually just an ordered set of conditions checked before anything else runs.
- Level 2 small classifier: a compact model (a fine-tuned encoder such as DistilBERT, or even a classical model like logistic regression over TF-IDF features) trained on the historical labeled dataset from the outsourced team. It outputs a probability per category; the max probability is the raw confidence score, but that score has to be calibrated (e.g. temperature scaling or isotonic regression against a held-out set) so "70% confident" actually means roughly 70% of those predictions are correct — an uncalibrated softmax output routinely overstates confidence.
- Cascade routing: each level's confidence is compared against a threshold specific to that level, set from the cost-of-error analysis. Below threshold, only that item — not the whole batch — passes to the next level. The final human decision at level 4 is appended to the training set used to periodically retrain level 2's classifier.

**Where the real work is**

In threshold calibration, not the model. Each threshold defines a point on the cost-versus-error curve, and the choice depends on what a misclassification costs that business. That number has to be asked for: if an error costs cents, the cascade is aggressive; if it costs a fine, it's conservative.

And in handling imbalance: 40 categories are never balanced. Macro metrics and rare-category metrics are what matter, not global accuracy.

**Evaluation and operations**
- F1 per category and macro, not global accuracy. Confusion matrix reviewed by hand to find the pairs the system systematically confuses.
- Input distribution drift monitoring: emerging new categories show up first as falling confidence, not as errors.
- Continuous sampling for human audit, including over what the system classified with high confidence. Without it you don't find out it degraded.
- Comparison against the human baseline, which has its own error rate and is usually worse than the organization assumes.

**Typical follow-ups**
- **What's your cost per item at each cascade level?** Deterministic rules cost near zero per item, the small classifier costs a small fraction of an LLM call, the LLM costs orders of magnitude more, and human review costs the most. Total cost is the weighted sum given what fraction of volume lands at each level — the exact number worth saying out loud.
- **A new category appears. How do you find out and what do you do?** It shows up first as a cluster of items with falling confidence at the classifier level, not as a labeled error, since the system has never seen it. Input-distribution monitoring against the training distribution catches it; it gets routed to human review until enough labeled examples exist to add it to the classifier.
- **The small classifier degrades over time. How do you detect it?** Continuous audit sampling that includes high-confidence predictions, not just what got referred — a classifier can grow confidently wrong without its referral rate changing at all. A rising confusion-matrix pattern or falling agreement with the human baseline is the earliest signal.
- **How much error are you willing to accept, and who decides that?** It's derived from what a misclassification costs for that specific business and category, not chosen by the engineering team. That number has to come from whoever owns the business consequence, and it sets the threshold — not the model's raw accuracy.

> **What they're looking for:** that you design a cascade with calibrated thresholds and use the historical dataset as an asset.

---

## Case 12 — Migrating from one model to another without breaking anything

> *A new model is out, cheaper and faster. Migrate us.*

> **In plain terms:** like changing a key supplier — you don't switch the whole company overnight. You run the new one side by side with the old, quietly compare the results, and only then swap gradually, with an easy way back if something breaks.

**The prerequisite**

An evaluation suite that already runs on the current model and reflects real traffic. Without it, migration is blind and the correct answer to the question is "we can't migrate yet, and that's the first problem to solve." Saying that is a valid, strong answer — not an evasion.

**Process**

```mermaid
flowchart LR
    A["Old model"] --> C["Offline eval:<br/>same dataset, compared<br/>by segment"]
    B["New model"] --> C
    C --> D["Shadow mode:<br/>scored on real traffic,<br/>not shown to users"]
    D --> E["Gradual % rollout<br/>with per-cohort monitoring"]
    E --> F{"Regression<br/>detected?"}
    F -- "yes" --> G["Instant rollback"]
    F -- "no" --> H["Full migration"]
```

Run both models over the same dataset and compare **by segment, never on average**. The average hides concentrated regressions: a model can improve two points in aggregate and completely break a query type that's 5% of traffic but 40% of value.

Shadow mode over real traffic: the new model processes the same requests without its output reaching users, and both get scored online. It's the only way to see behavior over the real input distribution.

Gradual percentage rollout with instant rollback capability, and monitoring differentiated by cohort.

Watch output format and tool calling especially, which is where things break most between model families. A model that follows instructions equally well can have completely different function-calling behavior.

**The mechanics**
- Shadow mode, concretely: incoming production requests are duplicated. The primary request is served by the current model as always; asynchronously, and without blocking the response to the user, a copy of the same request is also sent to the new model. Its output is logged and scored by the same automated evaluators used offline, but never shown to the user — this runs over real traffic precisely because that's the only way to see the actual input distribution, not a curated eval set.
- Segment-level comparison, concretely: before computing any aggregate metric, every example in the eval set — and every shadowed request — is tagged with its segment (query type, customer tier, language, whatever dimension matters for this product). Metrics are computed per segment first, and the aggregate is reported alongside the breakdown, specifically so a regression concentrated in a small-but-important segment doesn't get averaged away by a larger segment that improved.

**What almost nobody mentions**

The prompts are tuned to the old model. A new model evaluated with old prompts usually measures worse than it actually is, and the team wrongly concludes migration isn't worth it. An honest comparison requires a prompt re-optimization pass for the new model before deciding.

And the real cost of migration isn't the evaluation: it's everything calibrated around the old model — confidence thresholds, judge prompts, token budgets. A more verbose model breaks your budget even if it's cheaper per token.

**Typical follow-ups**
- **The new model improves on average and gets worse on one segment. Do you migrate?** It depends on that segment's value concentration, not its size — a segment that's 5% of traffic but 40% of value regressing is a blocker regardless of the aggregate improvement. That number has to be asked for before deciding, not assumed.
- **How do you know your eval suite reflects real traffic?** It's built, and periodically refreshed, from actual production traces and their real distribution, not hand-written hypothetical questions — and its segment proportions are checked against current traffic, not the proportions from whenever the suite was created.
- **How long do you leave shadow mode running?** Until you've seen enough volume in every segment that matters, including the low-frequency-but-high-value ones, to trust the comparison. A fixed number of days is the wrong frame; volume per segment is the right one.
- **The provider deprecated the old model with 30 days' notice. Does that change your plan?** It changes the urgency, not the steps — you still need the eval suite, segment comparison, and shadow mode, just compressed. It's also the strongest argument for treating "we don't have an eval suite yet" as the blocker to raise immediately, not something to build later.

> **What they're looking for:** segment-level comparison, shadow mode, and the point that prompts aren't portable between models.

---

## Case 13 — Multi-hop question answering over a document corpus

> *A question requires combining facts from two or more different documents before it can be answered — "What's the total revenue of the three companies our CEO mentioned in the last board meeting?" Design retrieval for this.*

> **In plain terms:** single-hop RAG is looking up one entry in an encyclopedia. Multi-hop is following a citation trail — the answer names something you then have to look up separately, maybe more than once, before you have every piece.

**What to clarify before drawing anything**
- How many hops typically? Two is common in production; unbounded chains are a much harder, different problem, closer to case 3.
- Is the hop structure known in advance — a fixed schema like "person → company → revenue" — or does it have to be discovered from the question itself?
- Can a hop fail independently? Should the system say "I found the company but not its revenue," or must it retry or abstain entirely?
- Latency budget: each hop is a retrieval round, often with a small generation step in between, so hops multiply latency rather than add to it.

**Architecture**

```mermaid
flowchart TD
    A["Multi-hop question"] --> B{"Hop structure<br/>known upfront?"}
    B -- "yes" --> C["Decompose into<br/>ordered sub-questions"]
    B -- "no" --> D["Agentic loop:<br/>retrieve, read, decide next query"]
    C --> E["Hop 1: retrieve + extract entity/fact"]
    E --> F["Substitute result into<br/>Hop 2 query"]
    F --> G["Hop 2: retrieve + extract"]
    D --> G
    G --> H{"Enough evidence<br/>to answer?"}
    H -- "no" --> D
    H -- "yes" --> I["Synthesize answer<br/>with per-hop citations"]
```

Two strategies, and the choice between them is the answer. Upfront decomposition: one LLM call splits the question into an ordered list of sub-questions before any retrieval happens, with later sub-questions containing a placeholder for what an earlier one will produce. Iterative, agentic retrieval: the system alternates retrieve and reason steps, issuing a query, reading what comes back, and deciding whether it has enough to answer or needs another round — informed by what the previous hop actually found, not by a plan written blind.

Answer synthesis has to cite per hop, not just aggregate every retrieved document into one context blob — otherwise nobody, including you, can tell which hop's evidence supports which part of the final claim.

**The mechanics**
- Upfront decomposition, concretely: the planner call returns something like `["Q1: which company did the CEO mention?", "Q2: what is the revenue of {Q1_answer}?"]`. Q1 runs first; its extracted answer is substituted into Q2's placeholder before Q2 is retrieved. Cheap and deterministic, but wrong if the plan itself was wrong before you'd read anything.
- Iterative retrieval, concretely (the ReAct/IRCoT pattern): the LLM issues a query, gets results, and explicitly decides — in the same loop — whether to answer now or issue another query built from what it just read. It stops on a step budget or a confidence signal, not on a fixed number of hops decided in advance.
- Per-hop citation: each intermediate fact extracted between hops carries its own source document reference, and the final answer's citation list is the union of every hop's sources — not a single retrieval pass over the concatenated question.

**The decisions that define the answer**
- Prefer iterative retrieval over upfront decomposition whenever the hop structure isn't knowable from the question's wording alone — you usually can't phrase hop 2 correctly until hop 1 has actually resolved an entity.
- Cap the number of hops explicitly. An open-ended chain that "keeps going" is the same loop risk as the subagent budget in case 3.
- A failed hop must be visible in the final answer — a partial answer plus what's missing — never silently dropped in favor of a confident-sounding non-answer.

**Failure modes and mitigations**
- Error propagation: hop 1 resolves the wrong entity (an ambiguous reference), and every later hop compounds the mistake into an answer that's confident and about the wrong thing entirely. Mitigation: surface hop 1's entity resolution and its confidence, don't just chain silently.
- Premature stopping: the loop decides it has enough evidence after hop 1 when the question genuinely needed hop 2. Mitigation: the stopping check should test against what the *original* question asked for, not just whether the last retrieval returned something.
- A hop-2 query built from a noisily-extracted entity ("Acme Corp." vs. "Acme Corp" in the index) fails to match. Mitigation: normalize extracted entities before using them as the next query.
- Latency compounding: three sequential hops can cost three times a single-hop retrieval-and-rerank budget. Mitigation: cache resolved entities so a repeated first hop across similar questions doesn't re-pay the full retrieval cost.

**Evaluation**

Per-hop accuracy, not only final-answer accuracy — you need to know which hop broke, the same way case 1 separates retrieval from generation. Datasets built in the style of HotpotQA or 2WikiMultihopQA annotate supporting facts per hop precisely for this reason, and building your own eval set the same way pays off.

Plus: final answer correctness, supporting-fact precision and recall (did the citations cover the entities actually needed, not just semantically similar ones), and the real chain-length distribution in production traffic — a system built assuming two hops that actually sees three-hop questions half the time has a coverage problem, not a bug.

**Cost and latency**

Each hop is a full retrieval-plus-rerank round trip, so cap hops explicitly and cache intermediate entity resolutions — a question that resolves "our CEO's most recently mentioned company" once shouldn't pay that cost again for every subsequent question depending on the same fact.

**What I leave out of v1**

Unbounded, open-ended hop chains — that's research-agent territory, closer to case 3. And a full agentic retrieval loop when the domain only has two or three known relation types: a fixed two-hop template is cheaper and easier to test if that covers most of production traffic.

**Typical follow-ups**
- **How do you know which hop failed?** Instrument recall@k separately per hop and log the entity extracted between hops. A wrong final answer with a correct hop-1 retrieval and an empty hop-2 retrieval tells you exactly where to look.
- **The question actually needs three hops but your system assumes two. What breaks?** A fixed-depth decomposition either truncates early with a wrong answer or simply can't represent the third hop. Iterative retrieval generalizes better here, because it keeps going until its own stopping criterion is met rather than a hardcoded depth.
- **How do you stop it from hopping forever?** A hard cap on hops and steps enforced in the harness — the same discipline as the subagent budget in case 3.
- **How is this different from just giving the model a bigger context window with everything in it?** Long-context stuffing doesn't solve the addressing problem — you still need to know which two documents out of two million are relevant before you can put them in context. Multi-hop retrieval is what finds them when nothing in either document alone states the connection between them.

> **What they're looking for:** that you recognize single-shot retrieval can't answer a question whose relevant documents share no semantic neighborhood, and that you reach for iterative retrieval instead of just raising top-k.

---

## Case 14 — Multimodal RAG over documents with images and diagrams

> *Our documents — manuals, engineering specs, medical reports — contain diagrams, charts, and photos that carry meaning the surrounding text doesn't capture. Design retrieval that accounts for that.*

> **In plain terms:** a wiring diagram or an X-ray isn't a caption. The information is in the picture, and a system that only reads the words next to it is blind to exactly the content someone is most likely asking about.

**What to clarify before drawing anything**
- What kind of images: photos, charts and graphs, diagrams, scanned handwriting, screenshots? Each has a different best processing route.
- Does the answer need to show the image back to the user, or only reason about its content?
- Are questions about the image itself ("what does this symbol mean") or about data depicted in it ("what was Q3 revenue," read off a bar chart)?
- Do images repeat across documents — the same wiring diagram reused in ten manuals? That decides whether you can dedupe and cache image processing.

**Architecture**

```mermaid
flowchart LR
    A["Page with text + figures"] --> B["Layout-aware parser:<br/>split text vs. figure blocks"]
    B --> C["Text blocks:<br/>normal chunk + embed"]
    B --> D["Figure blocks"]
    D --> E["VLM caption<br/>(structured description)"]
    D --> F["Multimodal embedding<br/>(image vector)"]
    C --> G["Hybrid index"]
    E --> G
    F --> G
    Q["User question"] --> G
    G --> H{"Needs precise<br/>pixel-level reading?"}
    H -- "yes" --> I["Pass original image<br/>to a vision-capable model"]
    H -- "no" --> J["Answer from<br/>caption + text context"]
```

Two complementary indexing paths, usually combined. First: caption each image at ingestion with a vision-language model into a rich text description, and index that description like any other chunk — this is the higher-precision route for structured content like charts and diagrams, because natural-language questions match natural-language descriptions far better than they match raw pixel embeddings. Second: embed images directly with a multimodal encoder into the same or a parallel index, which matters most for photo-like content a caption can't fully capture.

At generation time, a question requiring precise reading — an exact value off a chart, a label in a diagram — gets the original image passed to a vision-capable model, not just its cached caption, because the caption is itself a lossy summary made once and can be the thing that's wrong.

**The mechanics**
- Layout-aware extraction: a document parser (a layout model or a PDF structure parser) separates a page into blocks — this paragraph, this figure, this table — and keeps each figure linked to its caption and surrounding paragraph as metadata, preserving exactly the figure-text relationship a naive page-to-plain-text conversion destroys.
- VLM captioning at ingestion: each image block goes once to a vision-language model with a prompt asking for a structured description — image type, what it depicts, and any labeled values if it's a chart. This runs at indexing time, paid once, instead of per query.
- Multimodal embeddings: a CLIP-family model maps images and short text queries into the same vector space, so "diagram of the cooling system" can match an image directly without going through a caption — the fallback path for photos where a caption would lose the visual detail that actually matters.
- Grounded reading at generation time: for a numeric or exact-value question, the original image — not the cached caption — is passed to a vision-capable model, since the caption was a lossy summary generated once and may itself be wrong.

**The decisions that define the answer**
- Caption-and-index beats pure image-embedding search for structured content — a bar chart, a wiring diagram — because natural-language questions match natural-language captions far better than cross-modal similarity. Reserve direct multimodal embedding for photo-like content a caption can't fully capture.
- Never answer a numeric or precise question from a cached caption alone. Re-read the original image with a vision-capable model at generation time, since the caption is itself a lossy summary and can be wrong.
- Keep each figure linked to its caption and surrounding text as one retrievable unit, the same parent-child pattern as case 1, so retrieving the image also brings the explanatory text.

**Failure modes and mitigations**
- The captioning step hallucinates a label or value on a chart at ingestion time, and every future question against that document silently inherits the error. Mitigation: sample-audit captions against the source image the way OCR is audited in case 5, and never trust a cached caption for a quantitative answer.
- A diagram referenced by "see figure 3 below" gets separated from its image during chunking; the text retrieves fine but the figure never does. Mitigation: layout-aware extraction that preserves the figure-caption-paragraph unit as one piece.
- Scanned, low-resolution images where captioning is unreliable. Mitigation: the same image-quality gate as case 5's OCR check, routing low-confidence cases to human review instead of a silent guess.
- Cost blowup: sending full-resolution images to a vision-capable model at generation time for every retrieved figure is far more expensive than text-only generation. Mitigation: gate that step behind a signal that the question actually needs pixel-level reading, and answer from the caption otherwise.

**Evaluation**

Image-question accuracy needs its own labeled set — questions specifically about diagram or chart content — since a generic plain-text RAG eval set never exercises this path at all. Plus caption faithfulness against the source image, audited the same way text faithfulness is audited against retrieved documents, and retrieval recall computed specifically for image-bearing chunks, since a text-embedding-only baseline systematically under-retrieves figures that have thin surrounding text.

**Cost and latency**

Caption generation is a one-time ingestion cost amortized over every future query. The recurring cost driver is sending original images to a vision model at generation time — gate it behind a detector for "this needs pixel-level reading" (a chart or diagram plus a numeric or label-reading question), not behind every retrieval.

**What I leave out of v1**

OCR- and handwriting-heavy scanned archives, which is a separate pipeline closer to case 5. Video. And full open-ended visual question answering over arbitrary photos, when the corpus is mostly charts and diagrams — that's a different failure profile than what production traffic will actually ask about.

**Typical follow-ups**
- **How do you retrieve an image the caption failed to describe well?** That's exactly why the parallel multimodal-embedding path matters: even a thin or bad caption doesn't block retrieval if the image's direct embedding still matches the query semantically.
- **A chart shows a value your caption got wrong. How do you catch it?** Never trust the cached caption for a numeric answer — re-read the original image with a vision-capable model before stating a specific number, and audit a sample of captions offline against the source image.
- **How is this different from OCR?** OCR extracts text that's already text-shaped — printed characters. This is about content that's inherently visual, a chart's shape or a diagram's wiring, where there's no text to extract, only something to describe or read visually. The two pipelines typically run side by side on the same document.
- **Do you embed images or caption them?** Caption for anything with structured, describable content, since natural-language questions match natural-language captions far better. Add direct multimodal embedding as a second path specifically for photo-like content a caption can't fully capture.

> **What they're looking for:** that you don't just OCR everything and call it done — that image content gets its own extraction and retrieval path, and that you know when a caption is enough versus when you have to go back to the pixels.

---

## Case 15 — "This looks like RAG, but it isn't"

> *A candidate proposes RAG for everything that involves "answering questions from data." This case is about the tell that says the interviewer wants something else.*

> **In plain terms:** not every "answer my question using our data" problem is a search problem. Sometimes the right tool is a database lookup, a live API call, a recommender system, or nothing more than the whole corpus dropped in context — and reaching for RAG anyway is itself a sign of weak judgment, not a safe default.

**The five tells**

1. **"What's the status of my order #4471?"** Looks like a question over data. The answer is one row in a transactional database that changes by the second. RAG's value is finding one relevant needle in a large, mostly-static corpus by semantic similarity — there's no semantic search here, there's an exact lookup by ID. *The tell:* a unique structured identifier and one correct current answer, not a fuzzy match against unstructured text. *Right architecture:* a tool call to the order system's API, as in case 2 — never an index.
2. **"What's the current price of AAPL?" / "Today's weather in Boston?"** Looks like retrieval, but the fact changes faster than any index can be refreshed economically. Building a vector index over data you'd have to re-embed every few seconds is solving a freshness problem with the wrong tool. *The tell:* the answer's shelf life is shorter than your reindexing cycle. *Right architecture:* a real-time API call, no index at all.
3. **"Recommend a product similar to this one."** Superficially a nearest-neighbor search, and it is one, but the actual objective isn't textual similarity — it's "what will this specific user buy," which needs collaborative signal (what similar users bought) as much as content similarity. *The tell:* the request is really a personalization and ranking problem with a business metric — conversion, click-through — as ground truth, not a groundedness problem. *Right architecture:* a recommender system, which may use embeddings as one input feature but is evaluated and trained very differently from a RAG pipeline.
4. **"Answer questions about these 12 internal policy documents."** A small, static, well-defined corpus that fits comfortably in a single context window. Building chunking, embeddings, an index, and a reranker for a corpus this size solves a scale problem that doesn't exist yet — most of RAG's machinery exists specifically to handle a corpus too large to fit in context, and if it fits, you've added failure modes (chunking losing structure, retrieval missing something) for no benefit. *The tell:* total corpus size comfortably under the model's practical context budget, and the corpus barely changes. *Right architecture:* long-context stuffing with prompt caching to keep the recurring cost down — no retrieval pipeline at all.
5. **"Remember what I told you three sessions ago about my project."** Structurally this is retrieval over a conversation history, but treating it like document RAG — chunk transcripts, embed, semantic search — misses what's different about it: recency matters as much as similarity, facts get updated or contradicted over time and the newer statement should generally win, and what's worth keeping isn't what's semantically close, it's what was stated as durable ("I prefer Python") versus transient ("my flight is delayed today"). *The tell:* the source is the user's own evolving state, not a static external corpus. *Right architecture:* a structured memory system — extracted facts with recency and update logic, per chapter 6 — not a plain RAG index over raw transcripts.

**Architecture — the decision tree**

```mermaid
flowchart TD
    A["Answer questions from data"] --> B{"Exact ID, or a fact<br/>that changes faster than<br/>you can reindex?"}
    B -- "yes" --> C["Tool call to the<br/>system of record / live API"]
    B -- "no" --> D{"Whole corpus fits<br/>in context and<br/>rarely changes?"}
    D -- "yes" --> E["Long-context stuffing<br/>+ prompt caching"]
    D -- "no" --> F{"Objective is personalization<br/>or ranking, not grounding<br/>in a source document?"}
    F -- "yes" --> G["Recommender system<br/>(collaborative + content signals)"]
    F -- "no" --> H{"Source is the user's<br/>own evolving state?"}
    H -- "yes" --> I["Structured memory<br/>(facts, recency, updates)"]
    H -- "no" --> J["RAG"]
```

**The mechanics**
- Tool call instead of index: the "retrieval" step is a function call with a typed argument (an order ID, a ticker symbol) against a live system, returning a current, exact value — there's no embedding, no similarity score, and no staleness window to reason about.
- Long-context stuffing instead of a pipeline: the entire corpus is placed in the prompt directly, with prompt caching (case 6's chapter, and the appendix numbers) covering the repeated-prefix cost across queries, so the recurring expense is close to a single forward pass over the new question, not the whole document again.
- Recommender instead of retriever: item and user embeddings are one input among several — collaborative-filtering signal from other users' behavior is combined with content similarity, and the system is optimized against a business metric (conversion, CTR) rather than against faithfulness or recall@k.
- Structured memory instead of transcript search: facts are extracted from the conversation as discrete, typed statements with a timestamp; a new statement that contradicts an old one updates or supersedes it rather than sitting alongside it as an equally-weighted retrieval candidate.

**Failure modes and mitigations**

Applying RAG where it doesn't belong doesn't fail loudly — it fails as a system that technically works and is worse than the simple thing on every axis: an indexed order-status lookup that's slower and staler than an API call; a chunked-and-embedded 12-document handbook that occasionally misses a clause a full read would never have missed; a memory system that "retrieves" an outdated preference because it was never told the new statement should replace the old one, not join it.

**Evaluation**

The giveaway usually shows up in the metrics before anyone questions the architecture: recall@k that's mediocre and stays mediocre no matter how retrieval is tuned, because there was never a meaningfully "relevant document" to rank in the first place — the correct answer was a live value or a personalization decision, not a passage to find.

**The rule that generalizes**

Ask what makes the answer correct. If it's "this exact current value from that system," you need a tool call. If it's "everything, and there isn't much of it," you need context, not retrieval. If it's "what this user specifically wants," you need a recommender. If it's "what the user told you, updated over time," you need structured memory. RAG is the answer only when the corpus is large, mostly static, and the right passage genuinely has to be found among many similar-looking ones.

**Typical follow-ups**
- **A candidate builds a vector index over the order-status database anyway. What goes wrong in production?** It's stale the moment an order updates between reindexing cycles, and it answers with the semantically closest order rather than the exact one requested if the ID isn't an exact-match field in the index — both strictly worse than a direct database read.
- **Someone insists on RAG for the 12-document handbook "in case it grows later."** Design for the scale you have; add a retrieval layer when the corpus outgrows the context budget, not before — YAGNI applies to retrieval infrastructure the same as anywhere else, and premature indexing adds real failure modes (chunking, missed passages) for a problem you don't have yet.
- **How do you tell a recommendation problem from a retrieval problem in an interview?** Ask what "correct" means for the answer. If correctness is measured by faithfulness to a source document, it's retrieval. If it's measured by whether the user acts on it (clicks, buys), it's ranking and personalization — a different evaluation discipline entirely.
- **The conversation-memory case still needs semantic search over old messages sometimes. Doesn't that make it RAG after all?** It can use retrieval as one component, but the system still needs the recency and contradiction-resolution logic RAG doesn't have — it's a memory system that borrows a retrieval technique, not a RAG system with a chat-shaped corpus.

> **What they're looking for:** that you don't reach for RAG by reflex — that you can name the actual property (freshness, structure, personalization objective, evolving state) that rules it out, and propose the simpler, more appropriate architecture instead.

---

[← Security](12-security.md) · [Contents](README.md) · [Next: Behavioral →](14-behavioral.md)

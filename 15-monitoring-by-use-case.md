# 15 — Monitoring and evaluation by use case

---

## Before you start

This chapter answers a question the previous ones leave open: it's all very well to know you have to measure, but what exactly goes on the dashboard, and how do you know a number is wrong?

**The general framework is three layers of metrics**, and confusing them is the most common mistake. The **system** layer measures whether infrastructure works: latency, errors, availability, throughput. The **quality** layer measures whether the AI did its job well: whether the answer was grounded, whether it called the right tool, whether the extracted field was correct. The **business** layer measures whether the system is worth anything: tickets deflected, time saved, conversion rate, cost per unit of work. All three break differently, which is why you need all three. A system can have perfect latency, acceptable quality, and zero business impact — and that's a failure too.

**The second distinction is offline versus online.** Offline runs against a fixed dataset in CI before deploying: reproducible, catches regressions on what you already know matters. Online scores real traffic: the only way to learn about what you didn't anticipate — distribution drift, frustrated users, attacks, edge cases nobody imagined. A team with only offline gets surprised in production; a team with only online can't deploy with confidence.

**On thresholds:** they're almost never chosen by eye, they're derived from the cost of the error. Always ask what being wrong costs that business. If an error costs cents, the system can be aggressive; if it costs a regulatory fine or someone's life, the threshold is conservative and the human referral rate goes up. That number isn't technical and you have to go find it.

**On sampling:** you don't need to score 100% of traffic with an LLM judge — that would be enormously expensive. You sample: a percentage of general traffic plus 100% of whatever trips a signal (low confidence, long session, user retrying, escalation). Targeted sampling of the suspicious is worth far more than uniform sampling.

**And on who looks:** a metric nobody looks at doesn't exist. Every number on the dashboard needs an owner and an associated action. If you can't say what you'd do when that number moves, don't put it there.

---

## 1. RAG question answering over documents

**What it is:** answers user questions using a proprietary corpus. Support, internal knowledge base, policy lookup.
**What's at stake:** information shown to a person who will act on it.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| Retrieval recall@k | The searcher isn't bringing back what's needed | Sustained drop of more than a few points against baseline |
| Faithfulness / groundedness | Invented or unsupported answers | Any drop is urgent; it's the product's trust metric |
| Citation correctness | Citations that don't exist or don't say what's attributed | Near-zero tolerance: a false citation is worse than no citation |
| Abstention rate | The system says "I don't know" too much or too little | Spikes: the index broke. Drops: the threshold is wrong |
| Query distribution | Drift: people started asking about something else | New clusters appearing with no corpus coverage |
| Index freshness | New documents that never got indexed | Lag exceeding the content publishing cycle |
| p95 latency per stage | Which stage degraded (retrieval, rerank, generation) | Reranking is the usual suspect |
| Cost per resolved query | Economic drift | Rises without volume rising: someone enlarged the context |

### Offline evaluation
- Dataset: 100–300 real questions pulled from ticket history or logs, with the correct document annotated by hand. Not invented questions — invented ones measure your imagination, not your product.
- Deterministic evaluators: the citation exists, the cited span is in the retrieved document, output format is valid, the answer doesn't exceed max length.
- Judge evaluators: faithfulness against retrieved context, answer relevance to the question, and correctness against a reference answer where one exists.
- Retrieval metrics computed separately and always first: recall@k, precision@k, MRR. If recall isn't there, looking at generation is pointless.

### Online evaluation
- Sample 1–5% of general traffic scored with judges, plus 100% of sessions with signals: abstention, user retry, sessions over N turns, negative feedback.
- Implicit quality signal: if the user rephrases the same question, the first answer failed. It's one of the strongest free signals there is and almost nobody uses it.
- Explicit thumbs up/down feedback, knowing it has strong negative bias and low volume. It's a review trigger, not a metric.

### What breaks first
- The corpus grew and the chunking that worked stopped working, with no code change.
- Someone published a new document contradicting an old one and the system started mixing the two.
- The provider updated the model and the citation format changed subtly, breaking the verifier.
- A marketing campaign brought a new user type asking about things the corpus doesn't cover.

### The dashboard for this case
- Recall@k and faithfulness as time series, with the baseline marked.
- Abstention rate and human escalation rate.
- Top 20 queries from the last week with unsatisfactory answers, grouped by theme. It's the panel with the most operational value and the one most often forgotten.
- p95 latency broken down by stage, and cost per query.

---

## 2. Tool-using agent that executes actions

**What it is:** receives a natural language request and operates on real systems: creates tickets, updates records, sends messages.
**What's at stake:** state changes in production systems. Errors have material consequences.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| Verified task completion | Whether the action actually happened in the destination system | Divergence between what the agent reports and real state |
| Tool-call accuracy | Wrong tool or malformed arguments | Rises after a model change or a tool description change |
| Steps per task (p50 and p99) | Inefficiency and incipient loops | p99 spikes before full loops appear |
| Tool call repetition rate | Loops with identical signature | Any repetition of tool-plus-arguments is suspicious |
| Schema validation failure rate | Structured output degradation | The number one early indicator that something changed in the model |
| Human escalation rate | Agent coverage and threshold calibration | Sudden drop: it got reckless. Rise: it lost capability |
| Reverted or compensated actions | Errors that reached production | The real damage metric; any value warrants case-by-case review |
| Cost per completed task | Agent economics | Always compare against the human cost of the same task |

### Offline evaluation
- CI suite with mocked and recorded tools: fixed inputs, recorded tool responses, verifiable expected result. Deterministic and runs in seconds.
- Golden trajectories: for the most common tasks, a reference trajectory to compare the step sequence against. Not to demand exact equality but to detect large deviations.
- Adversarial suite: ambiguous requests, out-of-scope requests, content with injection, and arguments that should be rejected. Every security incident becomes a case in this suite.
- Plus an integration suite against staging that runs less often, because it's slow and flaky, but it's the only one validating the real contract with destination systems.

### Online evaluation
- Final-state verification: for a sample of actions, query the destination system and confirm it ended up as the agent said. It's the only thing that catches silent failure.
- Trajectory scoring with a judge over a sample, looking for unnecessary steps, error recovery, and policy adherence.
- Real-time budget alerting: any task exceeding the step or cost threshold generates an event, not just a silent cut.
- Complete audit log with the trace that originated each action, which in a regulated domain stops being observability and becomes a requirement.

### What breaks first
- A model change alters function-calling behavior even though instruction-following looks the same.
- A destination API changes a field and the agent starts failing partially and silently.
- A user discovers they can ask for something out of scope and the agent attempts it anyway.
- The agent "succeeds" according to its own report and real state didn't change. It's the most dangerous failure because it generates no error.

### The dashboard for this case
- Verified completion against reported completion, on the same chart. The gap between those two lines is the system's most important metric.
- Distribution of steps per task, with p99 marked.
- Actions by type and by tool, with each one's error rate.
- Review queue: tasks that exceeded budget, escalated, or were reverted.

---

## 3. Multi-agent research and report generation

**What it is:** researches a topic, searches multiple sources, produces a document with citations.
**What's at stake:** the input to a human decision. The risk is a report that sounds good and is incomplete or poorly grounded.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| Facet coverage | Incomplete research | Against a reference set of facets an expert would expect |
| Citation verifiability | Invented sources, or sources that don't say what's attributed | Very low tolerance; checked automatically by fetching the source |
| Unsourced claims | Content generated from parametric knowledge | Counted per report; should trend to zero in factual reports |
| Subagents per query | Over-decomposition | The classic first-months symptom: fifty branches for a simple question |
| Redundancy across subagents | Several searching the same thing | High overlap of retrieved sources between branches |
| Cost and tokens per report | Economic viability | It's the number that decides whether the product exists |
| Time to first useful result | User experience on long tasks | With no visible progress, users abandon before the result |
| Source diversity and authority | Bias toward the easy-to-find | Concentration in few domains or in low-quality sources |

### Offline evaluation
- One of the hardest cases to evaluate because there's no single correct answer, and it's worth saying so in an interview rather than pretending a clean metric exists.
- Dataset: research queries with a reference facet set built by experts — not the ideal answer, but the list of topics a good report has to touch. Far cheaper to build and far more stable.
- Deterministic evaluators: every citation resolves to a live URL, every factual claim has at least one citation, report format is valid.
- Rubric judge for synthesis quality, evaluating separate criteria: coverage, coherence, explicit handling of contradictions, and absence of filler.

### Online evaluation
- Trajectory scoring alongside the result: how many subagents, how much redundancy, how much it cost. A good forty-dollar report can be a product failure.
- Automated citation verification on 100% of reports, because it's cheap and it's the primary reputational risk.
- Structured user feedback, not a thumbs: what was missing, what was excess, what was wrong. Here the user is an expert and their feedback is high-quality signal.

### What breaks first
- An important source changes its structure and the agent can no longer read it, with no obvious metric dropping.
- The system finds a shortcut: shorter reports that score similarly and cost less, degrading silently.
- Contradictions between findings silently resolved by the lead, which is the worst outcome because the report looks cleaner.
- Source contamination: the agent cites AI-generated content that itself cited badly.

### The dashboard for this case
- Facet coverage and verifiable citation rate, weekly.
- Cost per report and distribution of subagents dispatched.
- Ranking of most-cited domains, to detect concentration.
- Weekly sample of reports for expert review, with detected contradictions highlighted.

---

## 4. Structured document extraction

**What it is:** turns invoices, contracts, or forms into structured fields.
**What's at stake:** data entering accounting or legal systems. A wrong number propagates silently.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| Precision and recall per field | Which specific field is failing | Never average: fields have very different criticality |
| Human referral rate | System economics | It's the variable that defines whether the project saves money |
| Confidence calibration | Whether the confidence score means anything | Of what was referred, what fraction was actually wrong |
| Empty or null field rate | Fields the model can't find | Rises by issuer: that issuer changed format |
| OCR quality | The ceiling on everything downstream | Measured separately; without it blame gets misattributed |
| Failure rate by issuer or template | Upstream format changes | The most useful operational alert in the system |
| Cost per document | Viability at volume | Broken down by cascade level |
| Later human corrections | Errors that passed the filter | Free ground truth arriving with a delay |

### Offline evaluation
- Hand-labeled dataset by document type and issuer, with at least a few dozen examples of every relevant format. Built once, amortized for years.
- Field-by-field evaluation with separate metrics. Total amount and invoice number can't live in the same average as vendor name.
- Adversarial cases: rotated documents, crooked scans, stamps over text, two invoices on one page, crossed-out fields. In this domain the real world is hostile.
- Validation that the extracted value appears literally in the source text where appropriate, which cuts off an entire class of hallucination at the root.

### Online evaluation
- Human reviewer corrections are continuous, free ground truth. The whole evaluation system should be built around capturing them well.
- Per-issuer monitoring: the aggregate failure rate hides that one specific issuer changed their template. Broken out, it surfaces the same day.
- Audit sampling over documents processed with high confidence. Without it you never learn that confidence got miscalibrated.
- Reconciliation with downstream systems: if the extracted amount doesn't match the recorded payment, there's a discrepancy to investigate.

### What breaks first
- A large issuer changes their template and the global error rate barely moves while that issuer fails 100% of the time.
- The client's scanner quality drops and OCR starts producing plausible but incorrect text.
- A new document type appears that resembles a known one and gets routed to the wrong extractor.
- The confidence threshold goes stale after a model change and the referral rate collapses or spikes.

### The dashboard for this case
- Precision matrix by field, with critical fields highlighted.
- Referral rate over time, together with its precision.
- Issuer table sorted by error rate — the daily operational panel.
- Cost per document broken down by cascade level.

---

## 5. Classification and triage at scale

**What it is:** assigns category, priority, or route to a high volume of items: tickets, transactions, content.
**What's at stake:** where each item goes and who handles it. Errors accumulate statistically, not dramatically.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| F1 per category and macro-F1 | Rare categories the system ignores | Global accuracy hides this completely |
| Confusion matrix | Category pairs systematically confused | A high-confusion pair is usually a definition problem, not a model problem |
| Prediction distribution | Model or traffic drift | Shifting proportions with no known business change |
| Confidence distribution | Miscalibration | Mass shifting toward the middle: the model stopped being certain |
| Referral rate per level | Cascade health | Each level has its budget; if the first drops, cost rises |
| Cost per item | The central metric of this case | Broken down by level; a drop in the cheap level multiplies the total |
| Human reclassifications | Errors detected downstream | By category, to find where the real problem is |
| Unclassifiable items appearing | New categories emerging | Shows up first as falling confidence, not as errors |

### Offline evaluation
- Test set stratified by category, with enough examples of rare categories even though they're 0.5% of production volume. A test set reflecting the real distribution tells you nothing about the categories that matter and are infrequent.
- The historical dataset from the process you're replacing — the human team or the previous system — is usually the project's most valuable asset and already exists.
- Evaluation of the complete cascade, not each level separately: what matters is the final error and final cost of the whole system with the thresholds in place.
- Cost-versus-error curves varying the thresholds, so the business decision gets made with data instead of intuition.

### Online evaluation
- Continuous audit sampling, including over what the system classified with high confidence. It's the only thing that detects silent degradation.
- Input distribution drift monitoring: cluster incoming items and compare against the training dataset's distribution.
- Downstream human reclassifications feed both evaluation and retraining.
- Continuous comparison against the human baseline, which has its own error rate and is usually worse than the organization assumes — worth measuring and publishing.

### What breaks first
- A new category appears that doesn't exist in the schema and the system silently forces it into the nearest one.
- The product team changes a category definition and nobody tells the system.
- Seasonality: the category mix shifts and thresholds calibrated in another period stop working.
- The small classifier degrades gradually and the volume falling through to the LLM grows, raising cost with no quality metric dropping.

### The dashboard for this case
- Macro-F1 and F1 of the five most critical categories, as a time series.
- Volume distribution across cascade levels and the cost associated with each.
- Confusion matrix for the last week.
- Drift alerts: categories whose volume changed more than expected, and rate of low-confidence items.

---

## 6. Text-to-SQL and conversational analytics

**What it is:** turns business questions into warehouse queries and returns numbers.
**What's at stake:** numbers people will use to decide. The error looks authoritative.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| Execution accuracy | Queries returning the wrong result | Compared by executing, not by comparing SQL text |
| Incorrect-but-plausible rate | The central risk of this case | Measured by human review over a sample; it's the number that authorizes launch |
| Queries rejected by validation | Attempts to touch tables or costs outside policy | Rising: the model is trying to escape the semantic layer |
| Compute cost per query | Queries scanning too much | Estimated before execution and compared to actual |
| Ambiguity clarification rate | Semantic layer quality | Very low isn't good: it means it guesses instead of asking |
| Metric coverage | Questions the semantic layer can't answer | The semantic layer's backlog comes from here |
| Failed sanity checks | Join fan-out, impossible ranges, unexpected nulls | Each failure should block the result, not warn about it |
| Reuse of validated queries | Flywheel health | Analyst-approved queries reused as few-shot examples |

### Offline evaluation
- Dataset of business questions with reference SQL written by analysts. You compare the results of executing both queries, not the text, because there are many correct ways to write the same thing.
- Deliberate trap cases: ambiguous questions where the correct answer is to ask back, not to answer. A system that never asks back is guessing.
- Cases with modeling traps: metrics requiring deduplication, joins that fan out, date filters with time zones. These are the errors that propagate most.
- Static validation before execution: parsing, permitted tables, row limits, and estimated cost limits.

### Online evaluation
- Human review by analysts over a weekly sample, specifically looking for plausible-but-incorrect results. It's expensive and there's no substitute.
- Logging the generated SQL alongside the result and who used it, so you can trace backward when someone spots an odd number in a report.
- Schema change monitoring: any alteration to tables the semantic layer exposes triggers re-validation of saved queries.
- Anomalous result detection: if a known metric returns a value outside its historical range, flag it before displaying.

### What breaks first
- The schema changes and the system keeps generating SQL that runs without error but returns something else. It's the most dangerous failure in this case.
- Two teams define the same metric differently and the system picks one without saying so.
- A column changes meaning (starts being populated differently) without changing name or type.
- Someone asks something slightly different and gets a slightly different number, and nobody knows which one is right.

### The dashboard for this case
- Execution accuracy over the reference set, running nightly.
- Queries executed per metric and per user, with their cost.
- Analyst review queue with the weekly sample.
- Alerts for schema changes and for saved queries that stopped validating.

---

## 7. Code copilot

**What it is:** answers questions about a codebase and proposes changes.
**What's at stake:** code entering the repository. It has the rare advantage of executable ground truth.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| Resolution rate at k attempts | Real capability, not the best case | Measured at k, never at one: run-to-run variance is high |
| Tests passing after the change | Objective patch correctness | The gold signal of this domain |
| Suggestion acceptance rate | Utility as perceived by the developer | Low acceptance with passing tests indicates a style or context problem |
| Later revert rate | Changes that looked good and weren't | Arrives delayed and is the most honest metric |
| Context retrieval coverage | Whether the agent saw the files it needed | Measured against the set of files the real PR touched |
| Steps and tokens per task | Exploration efficiency | An agent reading forty files to change one has a retrieval problem |
| Repo index freshness | Lag behind the main branch | With hundreds of daily commits it's a real engineering problem |
| Sandbox incidents | Execution attempting to escape the isolated environment | Any value warrants immediate investigation |

### Offline evaluation
- A suite built from the repo's real PR history: given the prior state and the issue description, the agent produces a patch and that PR's test suite runs. It's the SWE-bench pattern applied to your code, and it's reproducible with relatively little work.
- Measurement at k attempts with reported variance. A single run says nothing in this domain.
- Negative cases: badly-described issues where the correct answer is to ask for clarification, and issues whose correct solution is to change nothing.
- Quality evaluation beyond passing: the patch respects repo conventions, doesn't add new dependencies without justification, doesn't break the public API.

### Online evaluation
- Acceptance and revert as product metrics, broken out by task type and by team.
- Time-to-merge for assisted versus unassisted PRs, which is the business metric that will justify the budget.
- Review sampling over accepted changes, looking for what the tests don't cover.
- Sandbox security monitoring: attempts to access network or credentials during execution of proposed code.

### What breaks first
- The agent proposes a locally correct change that breaks an external consumer with no test coverage.
- The repo index goes stale and the agent reasons about code that no longer exists.
- The team changes a convention and the agent keeps using the old one, creating friction in every review.
- The agent learns to make tests pass without solving the problem, if the eval metric is only that they pass.

### The dashboard for this case
- Resolution rate at k with a variance band, by task type.
- Acceptance and revert over time.
- Cost per assisted PR and average steps per task.
- Index freshness and indexing latency after each merge.

---

## 8. Real-time conversational agent (voice or live chat)

**What it is:** handles queries in a conversation with an expectation of immediate response.
**What's at stake:** the customer's direct experience. Errors are felt in the moment.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| p95 latency per turn | The metric that defines whether the product is usable | In voice, the perceptible threshold is around 800 ms of silence |
| First-contact resolution rate | The agent's real usefulness | The primary business metric in support |
| Human handoff rate | Coverage and calibration | Rising: it lost capability. Sudden drop: it's retaining cases it can't handle |
| Abandonment rate | User frustration | Correlates with latency and with excess turns |
| Turns to resolution | Conversational efficiency | Distribution, not average: the long tail is where the pain is |
| Transcription error on critical data | Names, ID numbers, addresses captured wrong | Measured separately from the rest of transcription |
| Mishandled interruptions | The agent keeps talking over the user | Voice-channel specific and very visible to the customer |
| Performance by segment | That it works worse for one group of users | The average hides that it fails with certain accents or noisy environments |

### Offline evaluation
- In voice, evaluation runs on real audio rather than clean transcripts, because transcription error is part of the system and evaluating it separately gives an optimistic, false number.
- Conversation simulation with a model playing the user, across different profiles: rushed, confused, hostile, topic-switching. Covers volume that would be impossible to test by hand.
- Critical data cases: capturing an ID number, an address, an email. That's where this kind of system fails and where the error matters.
- Out-of-scope cases where the correct answer is a fast handoff rather than an attempt.

### Online evaluation
- Latency instrumented per stage: transcription, reasoning, synthesis. When p95 spikes you need to know which of the three it was.
- Transcript scoring with a judge over a sample, evaluating resolution, tone, and policy adherence.
- Analysis of conversations ending in abandonment or handoff, which is where all the useful information lives.
- Handoff metric: when it hands to a human, did the human receive enough context not to make the customer repeat everything?

### What breaks first
- A model change adds 300 ms and the experience degrades without any quality metric moving.
- The agent starts retaining cases it used to hand off, and satisfaction falls even as the handoff rate improves.
- Seasonal background noise (summer, open windows) degrades transcription for a subset of users.
- The agent picks up a verbal tic or repetitive pattern that by the tenth interaction is irritating.

### The dashboard for this case
- p95 latency per stage, in real time.
- First-contact resolution, handoff, and abandonment on the same series.
- Distribution of turns per conversation.
- Daily sample of abandoned conversations for review.

---

## 9. Scoring and prioritization in a regulated domain

**What it is:** orders a queue of cases by risk or priority and documents the evidence: compliance alerts, fraud review, clinical administrative triage.
**What's at stake:** what a human analyst looks at first. The system doesn't decide, it prioritizes — and that distinction is what makes it defensible.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| Ranking metrics over resolved cases | Whether what matters lands at the top of the queue | Precision@k against historical final disposition |
| Evidence summary faithfulness | Summaries that invent or distort data | Near-zero tolerance; disqualifying in this domain |
| Analysis time per case | The real benefit justifying the system | Compared against the pre-system baseline |
| Agreement with the analyst | Whether the prioritization makes sense to whoever uses it | Sustained low agreement erodes adoption |
| Score distribution by segment | Systematic bias against groups | It's a legal risk, not only a quality one |
| Reproducibility | That the same case gives the same result | An audit requirement, not a preference |
| Audit trace completeness | That every recommendation is reconstructible | Any gap is an audit finding |
| Rare typology coverage | The infrequent cases that matter most | History under-represents them by definition |

### Offline evaluation
- Ground truth exists and it's gold: the final disposition of historical cases already resolved by analysts. It's this domain's advantage and it should be exploited.
- Ranking evaluation over resolved cases: what fraction of the ones that turned out to be true positives landed at the top of the queue.
- Typology-driven synthetic data to cover rare cases, validated by an analyst. It's the most defensible use of synthetic generation: evaluation coverage, not training augmentation.
- Bias auditing as part of the suite, not as an annual review: performance broken out by the segments regulation protects.

### Online evaluation
- Continuous agreement between the suggested priority and the analyst's final decision, with disagreements reviewed as an improvement source.
- Full trace retention per the regulator's policy, including prompt version, model version, and retrieved context.
- Typology drift monitoring: risk patterns change because actors adapt, faster than in any other domain.
- Periodic per-segment performance reporting, prepared to be shown to a regulator with no additional work.

### What breaks first
- The system learns historical analyst bias and amplifies it, with agreement metrics improving while the problem worsens.
- A model change alters priorities and nobody can explain why the queue changed.
- A new typology appears and the system ranks it low because it doesn't resemble anything historical.
- The analyst starts over-trusting and stops reviewing what the system put at the bottom — the classic automation risk.

### The dashboard for this case
- Precision@k over resolved cases, monthly.
- Analysis time per case against baseline.
- Agreement with analysts and volume of disagreements by type.
- Segment panel with disaggregated performance, ready for audit.

---

## 10. Content generation and summarization

**What it is:** produces text a human will publish, send, or use: meeting summaries, email drafts, product descriptions.
**What's at stake:** content going out under the organization's name. The risk is reputational and factual.

### What gets monitored

| Metric | What it detects | Alarm signal |
|---|---|---|
| Faithfulness against the source | Invented or distorted data in the summary | In summarization it's the primary metric, above fluency |
| Key point coverage | Important omissions | A summary omitting the decision made is worse than a long one |
| Human edit rate | Real usefulness of the draft | If everything gets edited, the system isn't saving work |
| Edit distance | How much has to change | More informative than the rate: distinguishes touch-up from rewrite |
| Style guide adherence | Voice consistency | Partly checkable with rules: forbidden terms, length, format |
| Rejected content rate | Inappropriate or off-policy outputs | Should be very low if guardrails work |
| Run-to-run variability | Inconsistency on the same input | High variability erodes trust more than a single error does |
| Cost per published piece | Real economics, counting what's discarded | Cost per generation lies if half gets discarded |

### Offline evaluation
- Dataset with source material and reference summaries or pieces written by humans, though the reference is used as a guide rather than an exact answer.
- Faithfulness evaluation with a judge, verifying claim by claim against the source. More expensive than a global judge and it catches far more.
- Deterministic style checks: forbidden terms, length, structure, presence of required sections. Cheap and catches a surprising fraction of problems.
- Deliberately hard cases: contradictory sources, very long sources, and sources with little real content where the temptation to pad is highest.

### Online evaluation
- Human editing is the richest signal and it arrives free: what was changed, how much, and where in the text. Instrumenting it well is worth more than any judge.
- Judge sampling over what got published without editing, which is what nobody reviewed and where an error may have been waved through.
- Repetition monitoring: if the system produces the same phrases over and over, perceived quality falls even though each individual piece is fine.
- Recipient feedback where the channel allows, for example response rate on generated emails.

### What breaks first
- The system starts padding when the source has little content, producing text that sounds good and says nothing.
- A model change alters the tone and nobody notices until a customer mentions it.
- Generated content becomes homogeneous and recognizably AI-written.
- The edit rate falls not because the system improved but because users got tired of editing.

### The dashboard for this case
- Faithfulness and key point coverage, weekly.
- Edit rate and edit distance, by content type.
- Volume published unedited versus edited versus discarded.
- Cost per piece actually published.

---

## The minimum dashboard that works for any case

If you had to set up monitoring for a new system tomorrow and only had a day, these are the eight panels with the highest return, in installation order:

1. Volume and latency p50/p95/p99, broken down by pipeline stage.
2. Technical error rate and structured-output validation failure rate — the most reliable early indicator that something changed.
3. Cost per unit of completed work (resolved query, task, document), not cost per call.
4. One automated quality metric — whichever is most central to the case — running over a sample of real traffic.
5. Escalation, abstention, or human referral rate — the valve that reveals when the system is getting overconfident or overly timid.
6. Input distribution, to detect drift before it manifests as errors.
7. A human review queue fed by signals (low confidence, user retry, budget exceeded), not by uniform sampling.
8. The week's top failures, grouped by type. It's the panel that turns monitoring into improvement.

And the rule that organizes all of the above: **every panel needs an owner and an associated action.** If you can't complete the sentence "when this number moves, we do X," the panel is decoration.

---

[← Behavioral](14-behavioral.md) · [Contents](README.md) · [Next: Stack and deployment →](16-stack-and-deployment.md)

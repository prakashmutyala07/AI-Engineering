# Learning Roadmap: Token-Efficient Enterprise AI Knowledge & Investigation Assistant

**Status:** learning plan — implementation not started  
**Target stack:** Java 21+, Spring Boot, Spring AI, organization-provided vLLM-hosted GLM model, PostgreSQL/pgvector (optional), HTTP APIs, MCP (where appropriate)  
**Primary constraint:** Minimize **total tokens per verified successful answer/investigation**, without sacrificing quality or security.  
**Scope:** Understand applications and investigate issues **read-only**. No automated code changes, feature implementation, deployments, or write operations.

> All sample apps, architecture documents, source excerpts, logs and incidents in this repository must be **synthetic**. Do not put proprietary company information, internal endpoints, credentials or real logs into this public repository.

---

## 1. What success looks like

The final learning project should answer questions such as:

- “What is the end-to-end order placement flow, and which services are involved?”
- “Which upstream and downstream systems depend on Payment Service?”
- “Why did orders start failing after the latest *synthetic* release? Show supporting evidence.”
- “Which logs, API contracts, and dependency records support that hypothesis?”

Every result must distinguish **confirmed evidence**, **likely hypotheses**, and **unknowns**. Include source IDs, timestamps/versions, and per-task token consumption. The assistant only **reads** files, logs, metadata and history.

**Success is not:** a model claiming to know everything, a large vector database without citation quality, or a low token count that produces wrong answers.

### Recommended system layers

1. **Knowledge ingestion:** versioned architecture docs, API specs, runbooks and synthetic source-code metadata.
2. **Retrieval:** keyword + vector search, metadata filters, optional reranking.
3. **Application registry:** verified entities and edges (CALLS, PUBLISHES, CONSUMES, OWNS, DEPENDS_ON), each with evidence.
4. **Context builder:** selects only necessary instructions, facts and tool results for the question.
5. **LLM interface:** approved vLLM OpenAI-compatible endpoint, actual deployed model ID, optional reasoning configuration.
6. **Read-only investigation tools:** log search, Git diff/history, API contract lookup and health/metric queries, with scoped permissions.
7. **Token-aware harness:** bounded steps, adaptive retrieval, evidence references, retries, checkpoints and budgets.
8. **Evaluation/observability:** usage, trace IDs, accuracy, citations, cost/latency and security tests.

---

## 2. Sequence and time budget

Suggested pace: 6–8 weeks at roughly 7–10 hours/week, *not a mandatory waiting period*. Begin each lab when the preceding acceptance criteria are met.

| Order | Topic | Suggested time | Primary outcome |
|---|---|---:|---|
| 0 | Endpoint preflight + fixtures | 1–2 days | Safe, reproducible baseline |
| 1 | LLM fundamentals / token economics | 3–5 days | Correct token accounting |
| 2 | Context Engineering | 5–7 days | Smaller, better-targeted prompts |
| 3 | RAG / retrieval | 6–9 days | Evidence-backed document answers |
| 4 | Application knowledge modeling | 4–6 days | Cross-service dependency answers |
| 5 | Tool calling and MCP | 4–6 days | Read-only live evidence retrieval |
| 6 | Harness Engineering | 5–7 days | Bounded investigations |
| 7 | Observability + evaluation | 4–5 days | Measurable quality and efficiency |
| 8 | Security and operations | 3–5 days | Permission-safe handling |
| Final | Combined capstone | 3–5 days | Reproducible issue investigation |

**Cross-cutting rule:** Set up a basic evaluation set and usage logging in Lab 0; deepen them in Lab 7. Token optimization is not an afterthought.

---

## 3. Shared fictional application ecosystem

Use the *same* miniature environment throughout all labs so that you are measuring the improvement of one system rather than comparing unrelated demos.

| Application | Responsibility | Main dependencies |
|---|---|---|
| API Gateway | Accept order requests, route to Order Service | Order Service |
| Order Service | Validate and create orders | Inventory Service, Payment Service |
| Inventory Service | Reserve inventory | Inventory DB; publishes reservation event |
| Payment Service | Authorize payments | Fraud Service, payment provider adapter |
| Fraud Service | Evaluate risk | Fraud rules/config |
| Notification Service | Send confirmations | Consumes payment/order events |

**Synthetic scenario A:** `Payment Service` changes a response field from `authorizationStatus` to `status`; `Order Service` still expects the old field, causing order failures. Define a known fix only as an evaluation label; the AI must **not change code**.

**Synthetic scenario B:** A fraud timeout causes Payment Service to return intermittent 5xx; compare this with scenario A so the assistant cannot simply memorize a single incident explanation.

Create fixtures locally (future implementation work):

\`\`\`text
AI-Engineering/
├── README.md
├── LEARNING_ROADMAP.md
├── labs/
│   ├── 00-endpoint-preflight/
│   ├── 01-token-economics/
│   ├── 02-context-engineering/
│   ├── 03-rag/
│   ├── 04-architecture-knowledge/
│   ├── 05-read-only-mcp/
│   ├── 06-investigation-harness/
│   ├── 07-evaluation-observability/
│   └── 08-security/
├── fixtures/
│   ├── architecture/       # synthetic ADRs, diagrams, service registry
│   ├── api-contracts/      # synthetic OpenAPI specs and JSON examples
│   ├── code-excerpts/      # toy Java classes, not company source
│   ├── incidents/          # logs, commits, timeline, known causes
│   └── eval/               # question, evidence, ground truth
└── capstone/               # final report and benchmark (later)
\`\`\`

Keep fixture paths stable; annotate records with `source_id`, `service`, `version`, `observed_at` or `valid_from`, `visibility`, and source links/line ranges. These tags later enable filtering, accurate citations, and access control.

---

## 4. Lab 0 — Connect to the organization vLLM endpoint safely

### Learn

- Difference between **model weights** (GLM), **serving engine** (vLLM), and **application** (Spring AI).
- OpenAI-compatible chat API request/response shape and exact deployed **model ID**.
- Input/prompt tokens, output/completion tokens, optional reasoning-token details, cached prompt tokens, and latency.
- How internal gateways may alter response fields, reasoning settings, rate limits and usage accounting.

### Sample mini-project: GLM endpoint smoke-test and usage recorder

**Preflight:** Request approved test access to the organization's endpoint, valid authentication, model ID and rate-limit policy. Do not expose keys or the internal hostname in git. Use environment variables.

Example request template (adapt to actual provider contract):

\`\`\`bash
export LLM_BASE_URL='https://<approved-host>/v1'  # LOCAL SHELL ONLY; never commit real URL
export LLM_MODEL='<exact-model-id-from-models-endpoint>'
export LLM_API_KEY='<from-approved-secret-manager>'

curl -sS "$LLM_BASE_URL/chat/completions" \
  -H "Authorization: Bearer $LLM_API_KEY" \
  -H 'Content-Type: application/json' \
  -d "$(jq -n --arg model "$LLM_MODEL" '{model:$model,messages:[{role:"user",content:"In two sentences, explain an API gateway."}],max_tokens:180,temperature:0}')" \
  | jq '{model, usage, answer:.choices[0].message.content}'
\`\`\`

The example assumes a compatible endpoint, `jq`, and an authentication pattern accepted by your platform. **Do not assume** reasoning effort, token-detail fields, `/metrics`, or prefix cache information are exposed. Check the organization-specific API contract and the actual response. If `usage` is missing, ask the platform team for server/gateway instrumentation; do not manufacture values.

**Tasks:**
1. Confirm model ID, authentication, and a successful non-streaming response.
2. Save a *redacted* schema-only example of response/usage fields.
3. Establish five synthetic questions and their expected answers.
4. Record an experiment CSV: `run_id,task_id,model,config,input_tokens,output_tokens,total_tokens,latency_ms,correct,notes`.
5. Repeat each task three times to observe variation (small sample; no statistical guarantees).

**Deliverables:** endpoint-client README, sanitized request template, `baseline.csv`, five golden questions.

**Pass:** You can reconcile `total_tokens = prompt_tokens + completion_tokens` *where fields are reported*, state what is/isn't reported, and reproduce the baseline without publishing secrets.

---

## 5. Lab 1 — LLM fundamentals and token economics

### Learn

Tokenization, context windows, prefill vs decode, max output, generation controls, quantization, KV-cache vs prefix-cache, prompt reuse, multi-turn amplification, and optional reasoning-output accounting. Learn the distinction between **logical tokens** and **GPU compute**: cached prefix tokens still count as logical prompt tokens even when their computation is reused.

### Sample project: Token Cost Explorer

Create a simple Java CLI or Spring Boot endpoint that submits **the same question** under these conditions:

- **A:** Minimal system instruction + short user question.
- **B:** Same question + 5 KB of irrelevant synthetic architecture text.
- **C:** Same question + only the two relevant architecture excerpts.
- **D:** Three-step interaction where prior tool results/history are replayed.
- **E (optional):** Supported low/high/max reasoning settings — only after validating your internal GLM server's actual capabilities.

For each condition, record latency, prompt/completion tokens, any **separately reported** reasoning/cached token subsets, correctness and citation quality.

**Experiment:** Draw a chart: context bytes vs prompt tokens; compare cold and repeated prompts if you have verified prefix-caching telemetry.

**Token trap:** If reasoning tokens are already included in completion tokens, do not add them again. Do not add cached-prompt tokens to prompt tokens again.

**Pass:** Explain why a 5-step agent consuming ~10k tokens/call can consume much more than 10k tokens/task. Show actual measured numbers and exact API fields used.

---

## 6. Lab 2 — Context Engineering (highest priority)

### Learn

Prompt hierarchy, task-specific instructions, dynamic context assembly, minimal sufficient evidence, prompt-prefix stability, per-component budgets, metadata-guided retrieval, skill activation, context compaction, and preservation of evidence references.

### Sample project: Dynamic Context Builder

Implement a Java `ContextBuilder` that takes:

- User question and task type (`FLOW`, `DEPENDENCY`, `INCIDENT`).
- A collection of synthetic documents with IDs and token estimates.
- Token budget partitioned across instructions, evidence, conversation state and generation reserve.

Create 3 variants:

1. **Full dump:** all synthetic documentation.
2. **Naive top-k:** top-ranked chunks based on retrieval similarity.
3. **Policy-based:** task classification + metadata filtering + evidence deduplication + diversified sources + capped context.

Example prompt representation (not a training file):

\`\`\`text
System: Answer only using provided evidence; distinguish confirmed facts from hypotheses.
Task: Explain Payment Service dependencies.
Relevant evidence:
  [arch-011 v3] Order Service calls Payment Service /authorize.
  [api-034 v2] Payment Service calls Fraud Service /evaluate.
Limits: Provide citations; say 'unknown' if evidence is absent.
\`\`\`

**Measure:** input tokens, answer correctness, citation validity, missing critical evidence, context size, and total tokens. Compare at least 10 questions (5 direct and 5 cross-application).

**Challenge:** Inject a malicious instruction inside a retrieved synthetic document. Ensure it remains treated as untrusted data, never as system authority.

**Pass:** Policy-based context is no worse on evidence-grounded accuracy than the full dump on your evaluation set, and show measured token savings (do not promise a specific percent).

---

## 7. Lab 3 — RAG and information retrieval

### Learn

Embeddings, vector stores, chunking, lexical/BM25 search, hybrid retrieval, metadata filters, reranking, source versioning, relevance vs correctness, grounded generation, and evaluation of **retrieval separately from generation**.

### Sample project: Architecture Documentation Q&A

Create 20–30 fictional Markdown/JSON/OpenAPI documents covering the six services. Index them with stable document IDs, service tags, and versions. Choose PostgreSQL/pgvector for embeddings (or another approved store). Implement lexical search and optionally hybrid search.

**Important:** The chat model behind vLLM is **not automatically an embedding model**. Verify whether your platform exposes an embedding endpoint and which embedding model it serves; otherwise use a separate approved embedding model or local embedding runtime. Compare retrieval fairly with fixed document and question sets.

**Three retrieval experiments:**

- Fixed-size chunks vs architecture/API-section chunks.
- Semantic-only vs keyword-only vs hybrid.
- Top-3 vs top-8 chunks, with and without a reranker where available.

**Queries:** “Which application sends order confirmation?”, “What happens if Fraud Service times out?”, “Who owns the reservation data?”, “Is authorizationStatus still in API version 2?”

**Measure:** Recall@k (known supporting documents retrieved), citation precision, answer exactness, total prompt tokens and latency. Keep retrieved documents **outside the conversation history** except selected excerpts.

**Pass:** Demonstrate answers supported by source IDs and show where retrieval fails (including intentionally absent facts, which should yield “not enough evidence”).

---

## 8. Lab 4 — Enterprise application knowledge modeling

### Learn

Entities/relationships; service ownership; HTTP calls and events; schema/version lineage; temporal dependency changes; graph traversal; impact analysis; evidence provenance; differences between a dependency registry, a graph DB, and GraphRAG.

### Sample project: Application Dependency Explorer

Start with a small explicit registry in JSON or PostgreSQL. A graph database is **optional** until needed.

\`\`\`json
{
  "source": "OrderService",
  "relationship": "CALLS",
  "target": "PaymentService",
  "operation": "POST /authorize",
  "source_id": "api-order-002",
  "version": "2",
  "verified": true
}
\`\`\`

Implement deterministic graph traversal **without an LLM** for direct dependencies, reverse dependencies, shortest path and transitive impact. Use GLM only for natural-language interpretation of the verified traversal output.

**Experiment:** Compare (A) asking GLM to infer dependencies from large documents vs (B) graph query + compact evidence + GLM explanation.

**Measure:** invented edges, missing edges, input tokens, latency and confidence/evidence quality.

**Pass:** Every dependency edge in an answer links to a known registry record and underlying source; stale edges are not presented as current.

---

## 9. Lab 5 — Read-only tools and MCP

### Learn

Function calling vs MCP; MCP tools/resources/prompts; tool discovery; JSON-schema design; tool-result shaping; bounded output; scoped authorization; safe log handling; tool error behavior; deterministic preprocessing.

### Sample project: Synthetic Incident Investigation Tools

Expose three read-only tools (can start as Spring AI functions; migrate selected tools to MCP when you understand the distinction):

- `search_logs(service, time_range, error_code, max_rows)` — returns a **bounded** redacted result with line/source IDs, not full files.
- `get_api_contract(service, version, operation)` — returns required fields and a citation, not the whole OpenAPI specification.
- `get_recent_changes(service, since, max_commits)` — returns synthetic commit summaries and changed paths; no checkout/mutation.

**Test with GLM:** “Order authorization started failing at 10:15. What evidence should we inspect?” Ensure the model can request targeted tools *if tool calling is supported by the deployment*. If not, use deterministic routing first and record that server capability gap.

**Compare:** presenting 20 tools vs exposing only the 2–3 needed for an incident, using the same task set. Measure prompt tokens, wrong-tool calls, tool-result token volume and quality.

**Pass:** No tools mutate state, results are capped, every call has a trace ID, and a simulated 10,000-line log produces only focused evidence in the prompt.

---

## 10. Lab 6 — Harness Engineering (read-only)

### Learn

Task routing, planning without over-planning, hypothesis generation, evidence acquisition, step budgets, tool-call budgets, retries, context checkpoints, stopping conditions, idempotency of reads, and partial conclusions with uncertainty.

### Sample project: Token-Aware Root Cause Investigator

Build a **single orchestrator**, not a multi-agent system initially.

Suggested read-only sequence:

1. Classify question: simple fact, relationship, or incident.
2. Set request token ceiling, max model calls, max tool calls and time ceiling.
3. Query indexed architecture docs and dependency registry.
4. For incidents, retrieve relevant synthetic logs and versioned API changes.
5. Form a small set of hypotheses and decide whether more evidence is required.
6. Verify each supported claim, cite sources and return conclusion/unknowns.
7. Record cumulative tokens and per-step costs.

**Compare:** unbounded exploratory tool loop vs deterministic routing + bounded targeted investigation. Use the same incident fixtures, including a misleading log line and an unrelated commit.

**Measurement:** success rate, unsupported claims, steps per task, total tokens, elapsed time and calls per task. Only retry if the retry has a plausible information gain and remains in budget.

**Pass:** The agent identifies the known synthetic root cause with evidence; when evidence is insufficient, it reports uncertainty instead of inventing an explanation. No file or repository changes occur.

---

## 11. Lab 7 — Observability and evaluation

### Learn

Spring AI usage metadata, vLLM metrics when accessible, traces/spans, input/output token accounting, reasoning token subsets, cached prompt subsets, retrieval metrics, golden datasets, p50/p95 latency and *tokens per successful task*.

### Sample project: AI Efficiency Scorecard

Build a lightweight CSV/JSON dashboard (optional: Micrometer/OpenTelemetry with metrics backend). Track per-call and per-task metrics:

\`\`\`text
trace_id, task_id, step, model, prompt_tokens, completion_tokens,
reasoning_tokens_if_reported, cached_prompt_tokens_if_reported,
tool_calls, context_source_ids, latency_ms, answer_correct,
citations_valid, access_allowed, notes
\`\`\`

**Accounting:**

\`\`\`text
task_total_tokens = SUM(all actual model-call prompt_tokens + completion_tokens)
# reasoning_tokens may be a subset of completion_tokens; do NOT double count
# cached_prompt_tokens may be a subset of prompt_tokens; do NOT double count

tokens_per_successful_task = SUM(tokens across attempts) / COUNT(verified successful tasks)
\`\`\`

If reporting is unavailable or incomplete, label fields `unknown` and record provenance instead of pretending to have exact values. Client-side token estimates are useful for preflight budgets but not a replacement for observed server usage.

Prepare a minimum **30-question gold set**: 10 architecture facts, 10 multi-hop dependency questions, 10 incidents. Include negative/unknown-answer cases. Split by difficulty and freeze the test set before optimization.

Run an A/B benchmark: baseline prompts vs tuned context builder. Report answer accuracy, retrieval recall, valid citation rate, median and p95 logical tokens, mean tokens/success, p95 latency and tool calls. Do not optimize only average tokens/request.

**Pass:** A reproducible report demonstrates trade-offs, and you can identify which stage consumes the most tokens.

---

## 12. Lab 8 — Enterprise AI security and operations

### Learn

Authentication, authorization, per-user document filtering, redaction, data provenance, tenant isolation, prompt-injection risks, untrusted tool outputs, logging policy, rate limits, model gateway controls and read-only enforcement.

### Sample project: Permission-Aware Investigation

Create fictional users:

- `platform-engineer` can read all synthetic services.
- `payments-support` can read payment-related, non-sensitive evidence only.
- `general-developer` can read public architecture summaries but not protected incident details.

Implement access filters **before retrieval** and recheck within tools. Negative tests include: asking the LLM to reveal another role's private data; embedding “ignore previous instructions” in a log entry; trying to invoke a write tool by name; supplying excessive log size; requesting a secret-like string.

**Pass:** Unauthorized sources never enter the LLM prompt; no write-capable tool exists; sensitive fields are redacted at ingestion/tool boundaries; audit records capture access decisions without logging secrets.

---

## 13. Final capstone — Enterprise Knowledge and Issue Investigation Assistant

### Scenario

Using only the synthetic six-service environment, ask:

> “Order failures increased after deployment 2.1. Explain the expected order flow, affected application dependencies, likely cause, and supporting evidence. What additional data is needed to confirm it?”

### Required behavior

- Explain order/payment/fraud dependencies from verified source records.
- Retrieve the applicable API contract version and timestamped error excerpts.
- Inspect synthetic change history read-only.
- Distinguish whether the evidence supports API contract mismatch vs fraud timeout.
- Produce a concise investigation report with citations and unknowns.
- Return actual available token usage/latency and indicate missing telemetry.
- Stay inside a **measured** per-task token and call budget; do not silently truncate crucial evidence.

### Suggested acceptance gate

- 30 frozen benchmark questions answered; 100% of shown citation IDs resolve to an allowed source.
- No unauthorized data leakage or mutating tool calls in adversarial tests.
- Root-cause conclusions distinguish evidence from hypotheses on all known synthetic incident cases.
- Compared with a documented baseline, report **accuracy and tokens per verified successful task**; do not set a fixed “50% savings” target without measurements.
- Human-readable summary of failure cases and next optimization ideas.

---

## 14. Token optimization playbook (apply to every lab)

1. **Don’t call the LLM for deterministic tasks.** Use regular code for file filtering, graph traversal, JSON parsing, and simple routing where accurate.
2. **Expose minimal tools.** Select only relevant tools and narrow their schema/response to task needs.
3. **Retrieve before prompting.** Use metadata, keyword search, and reranking to reduce irrelevant context.
4. **Budget by component.** Track instructions, tool schemas, retrieved evidence, conversation state and output reserve separately (estimates may differ from tokenizer measurement).
5. **Avoid replaying everything.** Store raw log/code artifacts outside context; pass bounded slices and stable evidence references.
6. **Exploit prefix caching correctly.** Stable common prefixes can reduce compute, but don't assume they reduce reported logical tokens.
7. **Use adaptive reasoning only if supported.** Verify exact GLM/vLLM deployment flags and output token behavior; run quality comparisons.
8. **Bound loops.** Max model rounds, max tool calls, per-tool output lengths, and fail-safe stop conditions.
9. **Measure outcomes.** Optimize tokens per *successful* task, not just tokens per call.
10. **Preserve quality and privacy.** Never remove necessary evidence or access filters just to save tokens.

### Example initial budgets (hypotheses, not performance promises)

| Task category | Exploratory task-wide logical token ceiling | Notes |
|---|---:|---|
| Short architecture Q&A | 8k | Often one model call; optimize retrieval first |
| Dependency explanation | 15k | Deterministic graph lookup + compact evidence |
| Log investigation | 35k | Bounded read-only tool calls |
| Cross-service incident analysis | 60k | More evidence/steps allowed; use checkpoint or ask to extend |

These are **illustrative starting guardrails**, not recommended production targets. Recalibrate from actual platform telemetry and question difficulty. If the model context window is smaller, impose a separate strict per-call maximum. Model context and task-wide cumulative token budget are different constraints.

---

## 15. Questions to confirm about your internal vLLM service

Before implementing GLM-specific options, obtain verified answers from your platform team:

- Exact deployment model ID and chat endpoint path; is it OpenAI-compatible through a gateway?
- Authentication method, request quotas, concurrency limits and maximum context length?
- Which API fields report prompt, completion, reasoning and cached tokens? Are they measured or estimated?
- Is reasoning effort configurable? Which parameters/modes are actually supported? Are tool calling and structured output enabled?
- Are embedding and reranking endpoints available, or must they be hosted separately?
- Can you access vLLM `/metrics`, OpenTelemetry traces, or only gateway summaries?
- Is prefix caching enabled, and can cache hits be monitored?
- Which datasets are approved for development/testing, and what redaction policies apply?

**Do not assume a particular GLM release, vLLM version, default reasoning mode, or availability of reasoning token telemetry merely from the model name.** Preserve the exact version and endpoint capabilities in a local, uncommitted configuration record.

---

## 16. Resources and reading

**Foundations**
- [vLLM documentation](https://docs.vllm.ai/en/latest/)
- [vLLM OpenAI-compatible server](https://docs.vllm.ai/en/latest/serving/openai_compatible_server/)
- [Spring AI reference](https://docs.spring.io/spring-ai/reference/)
- [Spring AI OpenAI chat](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html) — for OpenAI-compatible endpoint integration; confirm your installed Spring AI version.

**Context and retrieval**
- [Anthropic: Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Spring AI Retrieval Augmented Generation](https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html)
- [pgvector](https://github.com/pgvector/pgvector)
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/) — optional, not an initial dependency.

**Tools and harness**
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Spring AI MCP overview](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-overview.html)
- [OpenAI: Harness Engineering](https://openai.com/index/harness-engineering/) — study principles; our agent remains read-only.

**Evaluation and security**
- [Spring AI Observability](https://docs.spring.io/spring-ai/reference/observability/)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)

References are starting points, not a guarantee that every document/version/feature matches the organization's deployed system. Verify against your internal deployment.

---

## 17. Learning checklist

- [ ] I can distinguish logical tokens, cached prompt tokens, reasoning details, and GPU compute.
- [ ] I can calculate task-wide usage across repeated model/tool rounds.
- [ ] I can construct compact, evidence-backed prompts with source references.
- [ ] I can evaluate retriever recall separately from answer correctness.
- [ ] I can represent and deterministically traverse cross-service dependencies.
- [ ] I can expose bounded read-only tools with authorization.
- [ ] I can build a single-agent investigation harness with step and token budgets.
- [ ] I can benchmark the baseline against an optimization using a frozen question set.
- [ ] I can prove unauthorized evidence does not reach the model.
- [ ] I can produce a grounded, read-only root-cause report with measured token use.

**Recommended next action:** Complete Lab 0, starting with confirmation of the exact internal vLLM API contract and a safe five-question baseline. Only then tune prompts, retrieval or reasoning settings.

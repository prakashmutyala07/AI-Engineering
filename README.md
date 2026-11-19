# AI Engineering

A practical learning repository for designing a **token-efficient, read-only Enterprise AI Knowledge & Investigation Assistant**.

## Goal

Understand an enterprise application ecosystem; explain its architecture, API and event flows, data ownership, and inter-application dependencies; and investigate issues using evidence from approved documentation, source-code search, Git history, synthetic logs and monitoring tools.

**In scope:** LLM fundamentals, token accounting, Context Engineering, RAG, dependency modeling, read-only tools / MCP, harness design, evaluation, observability, and security.

**Out of scope:** Automated code changes, software development tasks, deployments, production modifications, or unrestricted access to data.

## Get started

See **[LEARNING_ROADMAP.md](LEARNING_ROADMAP.md)** for an eight-topic guided curriculum, a sample project for each topic, step-by-step vLLM experiments, deliverables, and acceptance criteria. The labs build toward one integrated capstone.

## Guiding principles

1. **Correctness before token reduction** — compare answer quality and total tokens per successful task.
2. **Evidence, not memorization** — retrieve current knowledge and cite its origin; do not fine-tune merely to memorize application documentation.
3. **Least privilege** — read-only tools and per-user authorization; public examples must use fictional data.
4. **Model-independent architecture** — adapt to the actual internal vLLM endpoint contract; don't assume particular reasoning flags or exposed metrics are supported.
5. **Incremental learning** — learn, build, measure, evaluate and optimize one capability at a time.

## Progress tracker

- [ ] Lab 0: Endpoint preflight and evaluation fixtures
- [ ] Lab 1: LLM fundamentals and token economics
- [ ] Lab 2: Context Engineering
- [ ] Lab 3: RAG and information retrieval
- [ ] Lab 4: Enterprise application dependency knowledge
- [ ] Lab 5: Read-only tools and MCP
- [ ] Lab 6: Token-aware investigation harness
- [ ] Lab 7: Observability and evaluation
- [ ] Lab 8: Enterprise AI security
- [ ] Capstone: Investigate a synthetic cross-service incident with grounded evidence and measured token use

## Important data-handling rule

This is a **public** repository. Never commit real company project files, proprietary architecture, internal URLs, credentials, user/customer records, or production logs. Use the fictional application ecosystem defined in the roadmap and perform company-endpoint experiments only where policy permits.

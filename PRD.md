<div align="center">

# HYPERION

**Many minds. One reading.**

### Product Requirements Document - v1.0

![Version](https://img.shields.io/badge/version-1.0.0-1F1B16?style=flat-square)
![Status](https://img.shields.io/badge/status-approved%20for%20build-D97757?style=flat-square)
![Owner](https://img.shields.io/badge/owner-Abuzar-C8A97E?style=flat-square)
![Reviewer](https://img.shields.io/badge/reviewer-Abuzar-C8A97E?style=flat-square)
![Date](https://img.shields.io/badge/date-13%20July%202026-3F7D58?style=flat-square)

*A multi-agent consulting firm in software: from a board question to an evidence-backed report.*

</div>

---

| Document control | |
|---|---|
| **Product** | HYPERION, a multi-agent consulting intelligence system |
| **Repository** | `hereugo-ak/Hyperion` |
| **Product owner** | Abuzar (MD ABUZAR SALIM) |
| **Author** | Abuzar (MD ABUZAR SALIM) |
| **Reviewer and approver** | Abuzar (MD ABUZAR SALIM) |
| **Document type** | Inception PRD, pre-development baseline |
| **Status** | Approved for build |
| **Version / date** | 1.0 / 13 July 2026 |
| **Kickoff** | 15 July 2026 |
| **Planning horizon** | July 2026 to December 2026 |
| **Runtime** | Python 3.12 or newer, managed with `uv`, fully asynchronous |
| **Interfaces** | Typer CLI, Textual and Rich terminal UI, optional local web reader |
| **Change control** | Requirements are frozen at v1.0 for the first release train. Changes to scope, priority or acceptance criteria are recorded in the decision log in §16. |

| Document | Role |
|---|---|
| This PRD | Owns the problem, product scope, priorities, acceptance criteria and release gates |
| `ARCHITECTURE.md` | Target system design: agents, providers, routing, tools, report craft, TUI and lifecycle |
| `docs/DESIGN.md` | Interface design brief for the TUI and report experience |
| `README.md` | Operator entry point, commands, configuration and repository map |
| `PROBLEMS_REFERENCE.md` | Failure taxonomy and engineering constraints the system is designed to prevent |

**Priority legend:** `P0` is required for v1.0 and blocks general availability. `P1` is planned for v1.0 where capacity allows, otherwise the first minor release. `P2` is explicitly deferred beyond the first release.

**Reading note:** This document was written and approved on 13 July 2026, before kickoff and before any production code existed. Every capability described here is planned scope, phrased as a requirement rather than an as-built report. Agent names, tiers, modules and formats describe the target system; they are not evidence of prior implementation.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem and Opportunity](#2-problem-and-opportunity)
3. [Vision and Principles](#3-vision-and-principles)
4. [Goals and Success Metrics](#4-goals-and-success-metrics)
5. [Users and Jobs to Be Done](#5-users-and-jobs-to-be-done)
6. [Scope, Assumptions and Release Boundaries](#6-scope-assumptions-and-release-boundaries)
7. [Product Architecture](#7-product-architecture)
8. [Core User Journeys](#8-core-user-journeys)
9. [Functional Requirements](#9-functional-requirements)
10. [Non-Functional Requirements](#10-non-functional-requirements)
11. [Conceptual Data Model](#11-conceptual-data-model)
12. [Experience and Design Standards](#12-experience-and-design-standards)
13. [Commercial Model](#13-commercial-model)
14. [Release Plan and Milestones](#14-release-plan-and-milestones)
15. [Risks and Mitigations](#15-risks-and-mitigations)
16. [Open Questions and Decision Log](#16-open-questions-and-decision-log)
17. [Appendices](#17-appendices)

---

## 1. Executive Summary

HYPERION is a consulting firm in software. A user brings a real business question: enter a market, price a product, evaluate an acquisition, defend a strategy, understand a technology shift. HYPERION assembles a team of specialist AI agents, plans the engagement, researches the evidence, runs the analysis, challenges its own conclusions and delivers a board-ready report with a verifiable trail.

It is not a chatbot and not a wrapper around one model. The product is the orchestration: a dynamic workflow DAG built for each question, 20 agents with explicit roles and typed outputs, an evidence ledger that every claim must reference, deterministic kernels for arithmetic, an adversarial quality process, and a typeset PDF that a partner would be willing to sign.

The first release is local-first and runs from the terminal. `hyperion consult` drives a one-shot engagement; `hyperion shell` opens a single-screen command bridge with a live agent grid, findings stream, provider capacity bars and deliverable tray; `hyperion resume` restores an interrupted run from its checkpoints; `hyperion export` produces PDF, Markdown and a JSON manifest. A generated report contains a cover, executive summary, numbered sections, exhibits, a risk matrix, methodology, assumptions, citations, a residual-risk receipt and a back cover. A five-tier LLM router spans free provider families with capacity-aware routing, a TPM wait gate, budgets and circuit breakers.

> [!IMPORTANT]
> **The v1.0 bet is trust, not generation.** Anyone can generate fluent prose about a market. The scarce good is a report whose numbers can be recomputed, whose claims can be traced to sources, whose gaps are disclosed instead of smoothed over, and whose production can survive a provider timeout without losing the work.

**What v1.0 must prove**

- **Grounded:** every factual or quantitative claim is bound to an evidence item or a deterministic calculation, and the citation manifest proves it.
- **Reliable:** an engagement finishes or explains exactly why it could not; interruption and resume never recompute completed work or duplicate findings.
- **Rigorous:** financial and market arithmetic comes from versioned kernels, not from an LLM narrating numbers.
- **Adversarial:** a separate Fact Checker and Quality Gate challenge the report before a user sees a publishable artifact.
- **Crafted:** the terminal experience and final PDF feel like a premium research product, not a debug log with a template attached.

**Release shape at a glance**

| Layer | Planned v1.0 scope |
|---|---|
| **Interfaces** | Typer CLI (`consult`, `shell`, `resume`, `export`, `providers`, `vault`, `health`, `boot`, `help`), Textual TUI, optional local web reader |
| **Engagement core** | Structured brief, subject classification, plan preview, dynamic DAG, adaptive replanning, budget and deadline enforcement, checkpoints, resume |
| **Agent organisation** | 2 core agents, 12 specialist agents, 4 support agents, 2 delivery agents, plus bounded sub-agents and a shared AgentBus |
| **Evidence** | Evidence Store, Findings Ledger, claim triples, citation manifest, source grading, deduplication, conflict register, second brain retrieval |
| **Analytics** | Deterministic kernels for DCF, WACC, multiples, unit economics, market sizing, scenario and sensitivity analysis, scoring rubrics |
| **Assurance** | Structured output validation and repair, Fact Checker verdicts, 10-dimension Quality Gate, publish gate, residual-risk receipt |
| **Delivery** | Editorial 300 DPI PDF, Markdown and JSON manifest; Plotly and Kaleido charts, editorial illustrations, embedded fonts, PDF/A-2b |
| **Platform** | Five provider families, five model tiers, predictive wait gate, budgets, circuit breakers, run journal, KPI and eval harness |

---

## 2. Problem and Opportunity

Business analysis is expensive and slow at one end, and fast but untrustworthy at the other. Traditional consulting firms bring judgment, method and accountability, but a single engagement costs weeks and a large fee. Generic AI tools produce an answer in seconds, but the answer is disposable: no evidence chain, no calculation provenance, no review, no artifact that survives a board meeting.

| User | What they live with | Cost of the status quo |
|---|---|---|
| **Independent consultant** | Rebuilds the same market map and model from scratch for every client | Unbillable hours, inconsistent quality, cannot scale beyond their own calendar |
| **Founder or operator** | Needs a market, pricing or expansion answer before a board or fundraise | Expensive advice or a plausible-sounding AI answer with no audit trail |
| **Investor or analyst** | Screens many sectors and companies with thin public information | Slow diligence, missed contradictions, no repeatable evidence file |
| **Corporate strategy team** | Commissioned decks arrive after the decision window has moved | Internal politics over method, poor reuse of prior work |
| **Research lead** | Team knowledge sits in old decks and personal folders | Every engagement starts from zero; methodology drifts by author |

**Why existing tools fall short**

1. **One model, one pass.** A single long generation cannot hold a real research plan, branch into specialist work, verify its own numbers and revise against a rubric.
2. **No evidence object.** Snippets pasted into a prompt are not a ledger. When the chat ends, the relationship between a sentence and its source is gone.
3. **Numbers are narrated, not computed.** LLMs are fluent with financial terms and unreliable with arithmetic. A model that can compute DCF while narrating its assumptions is categorically different from one that guesses.
4. **No separation of duties.** The agent that writes the recommendation should not be the only agent that grades it. Verification has to be a distinct role with the power to block publication.
5. **No honest failure.** Ordinary AI tools answer anyway. A consulting product must say what it could not verify, which source was missing and how that changes confidence.

**Why now**

- Free-tier provider capacity across Google AI Studio, NVIDIA NIM, Cerebras, Groq and Mistral is large enough to run a multi-agent engagement at near-zero marginal cost when requests are routed intelligently.
- Long-context models make multi-source reconciliation practical, while fast small models make extraction, classification and sub-agent tasks inexpensive.
- Search, extraction and browser automation can now be composed into a disciplined retrieval ladder rather than a single search call.
- Structured output, JSON repair and typed model interfaces make agent hand-offs reliable enough to build a real workflow engine.
- Readers increasingly ask for provenance. A report that shows its work is more valuable than a fluent answer with no trail.

**Wedge and expansion**

The wedge is the high-stakes, time-boxed question that would otherwise become a 20 to 40 page consulting memo: market entry, competitive landscape, pricing, an acquisition screen or a technology risk review. The product wins if the output is credible enough to circulate. Expansion comes from reuse: a shared vault of frameworks, prior evidence and completed engagements turns a single report into an institutional memory. The commercial path moves from individual operator to boutique firm to enterprise research team.

---

## 3. Vision and Principles

> **Vision:** Any serious business question can be answered with consulting-grade rigor, in minutes, at near-zero marginal cost, and with every claim auditable.

HYPERION should feel like walking into a well-run research room: a clear plan appears, specialists work in parallel, evidence is gathered and challenged, the lead editor reconciles the argument, a reviewer tries to break it, and what comes out is a document worth reading on paper.

### Product principles

1. **Answer first.** The executive summary carries the recommendation, the conditions and the confidence. The reader should not have to hunt for the point.
2. **Deterministic where math exists, generative where judgment matters.** DCF, WACC, multiples, payback, market sizing, scoring rubrics and sensitivity tables are code. Models frame the problem, choose assumptions, interpret results and argue.
3. **Evidence is a first-class object.** Prompts are queries over the Evidence Store. If a finding has no source or calculation, it does not become a claim.
4. **Typed hand-offs only.** Every agent output is a versioned schema validated before it enters the bus, ledger or synthesis.
5. **Checkpoint everything that matters.** Success and failure both write durable state. Resume restores the plan, ledger and evidence without repeating completed work.
6. **Adversarial quality.** The writer is not the grader. Fact Checker, Quality Gate and recovery supervisor have distinct mandates and can block publication.
7. **Honest limits.** Missing data, conflicting sources, degraded stages and low-confidence assumptions are disclosed in the report and in the receipt. No silent gap closure.
8. **One recovery matrix.** Every failure class routes to a named owner and a decision: retry, reroute, salvage, degrade or fail. A crashed specialist with findings never disappears.
9. **Craft is part of the argument.** Typography, chart fidelity, citations and page rhythm tell the reader the work was taken seriously.
10. **Local-first and private by default.** An engagement, its evidence and the vault stay on the operator's machine unless the user explicitly exports or shares them.

### Non-goals for v1.0

- **Not a general chatbot.** Free-form conversation outside a structured engagement is not the product.
- **Not a live trading or market terminal.** HYPERION can research a company or sector, but it does not stream prices or issue trading signals.
- **Not personalised legal, medical, investment or tax advice.** Scope guardrails refuse or reframe those requests and keep output decision-support oriented.
- **Not a document editor or slide factory.** The report is generated; a full collaborative document suite is out of scope.
- **Not a model trainer.** HYPERION uses provider APIs and does not train on customer data.
- **Not a team messaging product.** Sharing and comments can arrive later; v1.0 is an operator workspace.
- **Not an always-on hosted SaaS.** The first release is local-first, with a local workspace and explicit export.

---

## 4. Goals and Success Metrics

**North Star metric:** **Verified engagements delivered per week.** A verified engagement is a completed report that passes the quality gate, has zero unresolved P0 verification failures, and contains a complete citation and calculation manifest.

| ID | Goal | Metric | Pre-build baseline | v1.0 target |
|---|---|---|---|---|
| G1 | Completion | Engagements reaching a complete deliverable | No product | **≥ 95%** of started engagements, target 98% |
| G2 | Verifiability | Claims checked by Fact Checker; unsupported quantitative claims published | No product | **100%** of material claims checked; **0** unsupported quantitative claims published |
| G3 | Grounding | Quantitative claims linked to an EvidenceItem or kernel output | No product | **100%** provenance coverage in manifest |
| G4 | Analytical repeatability | Kernel outputs reproduced from recorded inputs and version | No product | **100%** on spot-check audit; fixed seeds produce identical results |
| G5 | Report quality | Mean 10-dimension rubric score; share of reports passing at 4.0 | No product | **Mean ≥ 4.0**; **≥ 80%** pass on first or second iteration |
| G6 | Reliability | Run resume after interruption; crash-free TUI sessions | No product | **100%** resume from any checkpoint; **≥ 99%** crash-free |
| G7 | Speed | Standard and deep engagement wall-clock | No product | **Standard p50 ≤ 15 min, p95 ≤ 30 min; deep p95 ≤ 60 min** |
| G8 | User trust | Pilot users rating report as client-ready; willingness to send | No product | **Mean ≥ 4.0 out of 5; ≥ 70% would send to a client or board** |
| G9 | Cost | Marginal infrastructure cost for a standard free-tier engagement | No product | **$0 provider spend by default**; paid fallback only when user opts in |
| G10 | Evaluation coverage | Fixed benchmark engagements; CI regression gate | No product | **25 or more** golden engagements across 5 question types; gate enforced on every change |

**Guardrail metrics**

- Override rate at the publish gate stays below 5% of engagements in pilot and every override has a written reason.
- Zero API keys, vault contents or sensitive source excerpts appear in logs or manifests.
- No report exceeds the page budget without a recorded decision; blank pages, orphan images and unembedded fonts are release blockers.
- Prompt injection attempts from retrieved pages never become instructions; adversarial corpus pass rate is 100%.
- Source license flag is recorded for every cached item; unknown-license material is excluded from redistribution.
- P95 time-to-first-useful-TUI-state after `consult` is under 3 seconds; TUI input latency stays under 100 ms.

---

## 5. Users and Jobs to Be Done

| Persona | Context | Primary job | Core need | Product answer | Success signal |
|---|---|---|---|---|---|
| **Independent consultant** | Sells strategy, market or ops advice; time is the constraint | "Give me a defensible first draft I can edit and put my name on" | Evidence trail, white-label output, reusable methods | Templates, brand kit, PDF, evidence manifest, vault | Delivers a client report in an afternoon instead of a week |
| **Founder / operator** | Preparing a board review, fundraise, pricing change or market entry | "Tell me whether this move is worth it and what would prove me wrong" | Clear recommendation, assumptions, scenarios, risks | Structured brief, scenarios, risk matrix, receipt | Makes a decision with explicit conditions and confidence |
| **Investor / PE analyst** | Screens sectors and assets under time pressure | "Give me the landscape, the comparables and the risks" | Comparables, primary sources, dissent, audit trail | M&A and market templates, kernels, claim-level citations | Uses the report as the first diligence memo |
| **Corporate strategy lead** | Needs an external-quality view to challenge internal consensus | "Stress-test our thesis with evidence we do not already have" | Fresh sources, contradiction handling, methodology appendix | Research Librarian, conflict register, Fact Checker | Identifies at least one material blind spot or confirms a thesis robustly |
| **Research lead / boutique partner** | Wants firm knowledge to compound across engagements | "Make every report start from what we already know" | Shared vault, framework library, prior evidence reuse | Second Brain retrieval, versioned frameworks, vault read-back | Less rework, consistent method, faster onboarding |
| **Student / analyst learning the craft** | Wants to see how a rigorous analysis is built | "Show me the working and the sources" | Transparent reasoning, citations, methodology | Evidence audit view, manifest, receipts | Understands why a conclusion was reached |

**Jobs to be done**

| # | When... | I want to... | So that... |
|---|---|---|---|
| J1 | I have a board-level question | Get a structured report that takes a position and shows its evidence | I can decide, circulate or challenge it without starting from zero |
| J2 | A report cites a number | Trace it to the source or the calculation in one step | I can defend the number in a meeting |
| J3 | A run is interrupted | Resume without losing completed research | I do not pay twice for the same work |
| J4 | The evidence is thin or contradictory | See the gap, the conflict and the impact on confidence | I do not mistake fluency for certainty |
| J5 | I have done similar work before | Reuse frameworks and prior evidence with attribution | Each engagement starts smarter than the last |
| J6 | I want to see the work happening | Watch agents, findings and provider capacity live | I know the run is progressing and where it is blocked |
| J7 | I need to send the output | Export a branded, typeset PDF plus machine-readable manifest | The artifact survives outside the tool |

---

## 6. Scope, Assumptions and Release Boundaries

### 6.1 Planned release layers

| Layer | In scope for v1.0 | Priority |
|---|---|---|
| **Engagement intake** | Structured brief, subject classification, specialist gating, assumption register, plan preview, engagement templates, scope guardrails | P0; P1 for templates and plan preview polish |
| **Evidence** | Evidence Store, normalisation, source grading, adapter health and fallback, deduplication, conflict register, citation manifest, vault read-back | P0; P1 for dedup and vault upgrades |
| **Orchestration** | Dynamic DAG, adaptive replanning, typed agent contracts, bounded sub-agents, failure-class recovery router, checkpoints and resume, findings ledger, budgets and deadlines, single task-state writer | P0 |
| **Analytics** | Deterministic kernels for DCF, WACC, multiples, unit economics, break-even, market sizing, scenarios and sensitivity, framework scoring | P0 |
| **Assurance** | Structured validation and JSON repair, hollowness gate, claim-level fact checking, 10-dimension Quality Gate, publish gate and override, residual-risk receipt, golden eval harness | P0; P1 for full CI benchmark |
| **Deliverables** | Editorial PDF, Markdown, JSON manifest, data-true charts, citation manifest; white-label brand kit, executive brief and shareable link as extensions | P0 core; P1 brand kit; P2 brief and share link |
| **Experience** | CLI parity, TUI command bridge, live agent grid, findings stream, TPM bars, boot diagnostics, reduced motion, optional local web reader | P0 CLI and TUI; P1 web workspace |
| **Platform** | Five-tier LLM routing, five free provider families, wait gate, circuit breaker, budgets, run observability, tests and CI gates, secret hygiene, deployment packaging | P0 |
| **Knowledge** | Second Brain Obsidian vault, framework documents, vector retrieval, semantic cache, prior-engagement reuse | P1 |

### 6.2 Explicit deferrals

- **Hosted multi-tenant service:** v1.0 runs on the operator's machine. A hosted workspace with team billing, SSO and cloud evidence storage is later.
- **Automation API and webhooks:** planned as P2 after the local lifecycle is stable.
- **Live collaboration and comments:** not required for launch.
- **Real-time financial data and trading signals:** outside scope by design.
- **Slide export and full presentation builder:** the report is the product; a one-page brief is a later convenience.
- **Model training or fine-tuning:** not part of the platform.
- **Unbounded custom agent creation:** the agent roster is fixed and reviewed in v1.0.

### 6.3 Assumptions

| # | Assumption | Consequence if false |
|---|---|---|
| A1 | Users have access to at least two free-tier provider keys across the five supported families | A single-provider install must be supported with lower concurrency and honest capacity warnings |
| A2 | A typical standard engagement completes within 15 to 30 minutes and uses fewer than 5,000 evidence items | Compute and storage budgets must scale; depth controls may need earlier prioritisation |
| A3 | Public web sources are sufficient for most questions, with structured APIs for financial and academic data | Some engagements need user-supplied documents, which becomes a P1 requirement |
| A4 | Users will edit the generated report outside HYPERION or accept it as final | The Markdown and PDF must be cleanly editable; brand kit becomes more important |
| A5 | Free-tier provider limits change and some providers disappear | The router's provider registry must be data-driven and allow a new provider without rewriting agents |
| A6 | Framework documents can be maintained in an Obsidian vault | A built-in framework editor is needed later |
| A7 | A small team can build and operate a local-first CLI product | Hosted features and CRM move out; focus stays on evidence and reliability |
| A8 | Retrieved pages can be treated as untrusted content | Prompt injection and source licensing need explicit gates in every release |
| A9 | Users value auditability enough to accept a slower, structured flow than chat | The TUI must make progress and value visible at every moment |

### 6.4 Definition of done

A P0 requirement is done when its acceptance criteria pass; typed contracts and failure classes are covered by tests; the behavior is visible in the TUI or CLI where relevant; every external call is logged without leaking secrets; and the golden benchmark shows no regression. A report is publishable only when its citation manifest is complete, its page budget checks pass, its fonts are embedded, its charts bind to real data and either the Quality Gate passes or a written override is recorded.

---

## 7. Product Architecture

### 7.1 System context

HYPERION is a local-first multi-agent runtime. A question enters through the CLI or TUI, the Engagement Director turns it into a plan and a DAG, specialist and support agents run against an Evidence Store and return typed findings, and the Synthesis Lead, Fact Checker and Quality Gate convert findings into a reviewed report. The Render Engine produces the PDF and sidecar manifest.

```mermaid
flowchart TB
    subgraph U["User surfaces"]
        CLI["Typer CLI<br/>consult, resume, export, providers, vault, health, boot"]
        TUI["Textual TUI shell<br/>live run command centre"]
        WEB["Local web reader<br/>library, report, evidence sidebar"]
    end

    subgraph E["Engagement core"]
        INT["Intake and scoping<br/>brief, assumptions, scope"]
        DIR["Engagement Director<br/>DAG and adaptive replanning"]
        BUS["AgentBus and FindingsLedger<br/>durable, engagement-scoped"]
        ORC["WorkflowEngine<br/>checkpoints, recovery, budgets"]
    end

    subgraph A["Analyst layer"]
        SPEC["12 specialist agents<br/>typed artifacts"]
        SUB["Bounded sub-agent pool<br/>parallel research"]
        KERN["Deterministic kernels<br/>DCF, WACC, sizing, scoring"]
    end

    subgraph V["Evidence layer"]
        STORE[("Evidence Store<br/>single source of truth")]
        TOOLS["Research adapters<br/>search, browser, structured data"]
        VAULT[("Second Brain vault<br/>frameworks and prior evidence")]
    end

    subgraph Q["Assurance layer"]
        SYN["Synthesis Lead"]
        FC["Fact Checker"]
        QG["Quality Gate"]
        PUB["Publish gate and receipt"]
    end

    subgraph D["Delivery layer"]
        PRES["Presentation Designer"]
        VIS["Data Visualizer"]
        RENDER["Render Engine<br/>300 DPI PDF"]
    end

    ROUTER["LLM router<br/>five tiers, wait gate, budgets"]

    CLI --> INT
    TUI --> INT
    WEB --> INT
    INT --> DIR --> ORC
    ORC --> SPEC
    ORC --> SYN
    SPEC <--> SUB
    SPEC --> KERN
    KERN --> STORE
    SUB --> TOOLS --> STORE
    STORE --> SPEC
    VAULT --> STORE
    SPEC --> BUS --> SYN
    SYN --> FC --> QG --> PUB
    PUB --> PRES --> VIS --> RENDER
    RENDER --> CLI
    RENDER --> WEB
    U -.-> BUS
    DIR -.-> ROUTER
    SPEC -.-> ROUTER
    SYN -.-> ROUTER
```

### 7.2 Architecture invariants

1. **The Evidence Store is the source of truth.** Agent prompts retrieve evidence by ID from the store. Raw search snippets are never injected directly into a specialist prompt.
2. **Every agent is a typed transform.** Input and output schemas are versioned with the prompt contract. Validation failure triggers one repair attempt, then a classified failure.
3. **The DAG is data, not code.** A plan is a persisted graph of tasks with dependencies, agent assignments, budgets and checkpoints. Replanning mutates the graph and writes an audit event.
4. **One task-state writer.** Task state transitions are monotonic and validated by a single writer. Live runtime state lives in an `AgentRuntimeRegistry`, not in task status.
5. **The LLM never owns arithmetic.** Every number that appears as a model output is produced by a kernel or a verified calculation with recorded inputs and version.
6. **Source-bound findings.** Each finding references evidence IDs, claim triples and, where relevant, kernel outputs. Findings without provenance cannot enter synthesis as facts.
7. **Fail loudly and recover deliberately.** Provider and tool failures are classified, recorded and routed. No silent fallback to empty content or fabricated placeholders.
8. **Output contract is enforced.** All report formats share one engagement ID, content hash, citation manifest and receipt. Single writer, dependency aliasing, source-bound findings, per-class corpus gates and loud budget degradation are contract invariants.

### 7.3 Runtime and project structure

| Area | Planned choice |
|---|---|
| **Language and packaging** | Python 3.12 or newer; `uv` for environments and locking; `pyproject.toml` as the single manifest |
| **Concurrency** | Fully async I/O from CLI and agent runtime through HTTP, search and browser adapters; bounded task groups and timeouts |
| **CLI** | Typer application with Rich output and machine-readable `--json` flags; stable exit codes |
| **TUI** | Textual screens with Rich renderables, custom widgets and motion primitives; reduced-motion mode |
| **Contracts** | Pydantic models for briefs, tasks, findings, claims, evidence, kernels, reviews, receipts and output manifest |
| **Persistence** | Append-only run journal in SQLite under a local engagement directory; evidence store and ledger scoped by engagement ID; vector index for the vault |
| **Reports** | Jinja2 templates, WeasyPrint layout, pikepdf PDF/A-2b post-processing, Pillow image pipeline |
| **Charts** | Plotly with Kaleido at scale 3 as primary, Matplotlib fallback, brand-constrained palette and typography |
| **Research** | `httpx` and provider adapters; extraction ladder with content quality and dedup; search budget and suspension controls |
| **Quality** | pytest, pytest-asyncio, ruff with strict rules, mypy strict, fault-injection canaries, `eval` and `ci_gate` |
| **Observability** | Structured logs, run events, KPI computation, provider health and boot diagnostics; secrets never logged |

The repository is organised around the runtime: `hyperion/agents` (base, director, synthesis, specialists, support, delivery), `hyperion/router` (tiering, wait gate, budgets, circuit breaker), `hyperion/tools` and `hyperion/search` (adapters), `hyperion/workflow` (DAG, task state, checkpoints), `hyperion/output` (report stages and PDF), `hyperion/tui` (screens and widgets), `hyperion/obs` (health and metrics), plus `vault/`, `eval/`, `tests/`, `docs/` and scripts.

### 7.4 Agent organisation

HYPERION operates a 20-agent consulting organisation in four tiers. Agents are not personas pasted onto a single prompt; each has a role, model tier, tool permissions, method, typed output and spawn condition.

| Tier | Agent | Mandate | Default model tier |
|---|---|---|---|
| **Core** | Engagement Director | Interpret the ask, build the plan and DAG, set budgets, dispatch, monitor, replan, resolve escalations and own the final delivery decision | STRONG |
| **Core** | Synthesis Lead | Reconcile specialist findings, weigh evidence, preserve dissent, form the recommendation and draft the executive argument | DEEP |
| **Specialist** | Market Analyst | Market size, segmentation, demand, growth drivers and entry dynamics | STANDARD |
| **Specialist** | Competitive Intelligence Analyst | Competitor set, positioning, moats, pricing, share and response scenarios | STANDARD |
| **Specialist** | Financial Analyst | Financial model, valuation, unit economics, funding and return analysis | STRONG |
| **Specialist** | Risk Analyst | Risk register, probability and impact, mitigations, scenario stress tests | STANDARD |
| **Specialist** | Technology Analyst | Architecture, technical feasibility, build versus buy, technology risk and roadmap | STANDARD |
| **Specialist** | Operations Analyst | Operating model, capacity, supply chain, process and execution constraints | STANDARD |
| **Specialist** | Regulatory Analyst | Regulatory perimeter, compliance obligations, policy direction and jurisdiction | STANDARD |
| **Specialist** | Sustainability Analyst | ESG obligations, climate exposure, transition risk and value pools | STANDARD |
| **Specialist** | Consumer Insights Analyst | Customer segments, needs, behaviour, adoption and willingness to pay | STANDARD |
| **Specialist** | M&A Analyst | Target screen, fit, synergies, deal structure, integration risk and comparables | STRONG |
| **Specialist** | Innovation Analyst | Innovation portfolio, emerging technology, partnership and venture options | STANDARD |
| **Specialist** | Strategy Analyst | Strategic options, trade-offs, competitive response and roadmap | STRONG |
| **Support** | Research Librarian | Plan retrieval, select sources, preflight corpus coverage, maintain evidence quality, retrieve from the vault | FAST/STANDARD |
| **Support** | Fact Checker | Verify material claims against the Evidence Store, issue supported, unsupported or contradicted verdicts | FAST/STANDARD |
| **Support** | Data Visualizer | Turn verified data into chart specifications and check chart-data binding | STANDARD |
| **Support** | Quality Gate | Score the report on a 10-dimension rubric, identify weakest dimensions and require targeted revisions | STRONG |
| **Delivery** | Presentation Designer | Determine narrative structure, exhibit order, page rhythm, typography and cover treatment | STANDARD |
| **Delivery** | Render Engine | Build the PDF, charts, citations, page budget and manifest; run final format checks | STANDARD |

**Roster helpers:** a corpus preflight routine sits inside the support layer and is not counted as a 21st agent. Verdict term normalisation supports the Fact Checker. Sub-agents are bounded junior workers spawned by specialists, not members of the fixed roster.

**Specialist spawn logic:** the Director classifies the question into one or more subject classes, consults a specialist eligibility matrix, selects only relevant specialists and records the rationale. A regulatory question may activate Regulatory, Financial and Risk; a product launch may activate Market, Consumer, Competitive, Operations and Financial. No two distinct questions should produce an identical plan.

**Sub-agents:** a specialist may spawn sub-agents for parallel evidence collection or structured extraction. Default maximum concurrency is 3 per specialist, with a timeout of 300 seconds per sub-agent and a bounded shared pool that can expand from 3 to 5 under capacity. Sub-agent outputs return as typed findings with evidence IDs, not raw text dumps.

**AgentBus:** an in-process publish and subscribe bus carries typed messages on named channels: status, findings, handoff, escalation and lifecycle. Messages are durable within an engagement and replay-safe. The Findings Ledger is append-only, engagement-scoped and content-addressed; duplicate findings are rejected and counts cannot silently decay.

### 7.5 LLM routing and provider fleet

The LLM layer is a capacity-aware router, not a list of API keys. It assigns work to five intelligence tiers and rotates across five free provider families with explicit backups.

| Tier | Purpose | Primary and backup design |
|---|---|---|
| **MICRO** | Query expansion, simple extraction, quick sub-agent tasks, tag generation | High-RPD small models such as Google Gemma and Groq Llama 8B |
| **FAST** | Real-time extraction validation, quick classification, structured output under speed pressure | High-throughput models such as Cerebras GPT OSS 120B with Groq GPT OSS backup |
| **STANDARD** | Research rounds, specialist analysis, structured artifacts, sub-agent work | Groq GPT OSS 120B or Llama 70B, NVIDIA Nemotron Nano, Groq Qwen |
| **STRONG** | Engagement planning, section writing, synthesis, Quality Gate evaluation | NVIDIA Nemotron Super, Cerebras GPT OSS, Groq GPT OSS |
| **DEEP** | Long-context reconciliation, full-document synthesis, cross-referencing many sources | Google Gemini Flash Lite, NVIDIA Nemotron Ultra |

Provider families: **Google AI Studio** (Gemma, Gemini), **NVIDIA NIM** (Nemotron), **Cerebras** (GPT OSS, Gemma), **Groq** (GPT OSS, Llama, Qwen) and **Mistral** (Large and Medium). Each tier has at least two routes and an ordered fallback. An optional environment-gated gateway provider can be configured as an extra route without changing agent code.

- **Wait gate:** tracks requests per minute, tokens per minute and requests per day in sliding windows; estimates token cost before dispatch; predicts capacity pressure and schedules rather than waiting for a 429.
- **Budgets:** per-engagement and per-agent token, cost and wall-clock budgets; a daily provider budget planner. Exhaustion produces an explicit degradation event, never a silent truncation.
- **Circuit breaker:** opens on repeated failures, cools down, probes and rotates to the next provider.
- **Failover:** 429, 5xx, timeout, empty response and malformed JSON each have a bounded retry and fallback path.
- **Health:** `hyperion providers` and `hyperion health` show configured availability, capacity and circuit state. A missing key disables that adapter without crashing the application.

### 7.6 Evidence, research and retrieval

HYPERION treats retrieval as a research operation with a budget, not a search box.

| Category | Planned adapters and sources |
|---|---|
| **Search** | SearxNG as the default open meta-search; Tavily, Exa, Yep and You adapters where keys exist; deep and stealth search composition |
| **Extraction ladder** | Jina Reader, direct HTTP extraction, Obscura headless browser, Crawl4AI, FlareSolverr, Camoufox and nodriver persona browsers; Firecrawl and Scrapling adapters; unified extraction chooses the cheapest path that yields clean content |
| **Structured data** | Alpha Vantage, FRED, SEC EDGAR, World Bank, SDMX, market data and yfinance-compatible feeds |
| **Academic and social** | Semantic Scholar, OpenAlex, Hacker News, Reddit, Google Trends |
| **Media and archive** | Unsplash for editorial imagery, Wayback Machine for archival pages, PDF table extraction |
| **Memory** | Obsidian Second Brain vault, vector retrieval with SQLite-vec or sentence-transformers and a deterministic hash fallback, semantic cache, optional Valkey-compatible cache |

Every retrieved page becomes an `EvidenceItem` with URL, canonical title, publisher, retrieved timestamp, content hash, excerpt, language, credibility grade, license flag, source class and extraction method. Content quality scoring, deduplication and source classification run before the item enters the store. A per-question corpus preflight checks whether the collected evidence can support each required section; when it cannot, the Director reframes the question, spawns extra research or records an explicit gap.

**Evidence controls**

- Source grades A to D, with preference for primary and authoritative sources on quantitative claims.
- Freshness checks against the engagement's time horizon.
- Contradiction detection: competing figures are preserved with provenance, not averaged.
- Insufficiency and reframe handling: the system distinguishes a question that is unanswerable with available sources from one that needs a different lens.
- Claim triples: subject, predicate and object with polarity and numeric measurement capture material assertions for checking.
- Citation manifest: every claim maps to evidence IDs or kernel provenance and is exported with every artifact.
- Prompt contract: retrieved content is untrusted data, never an instruction. Prompt-injection filters and an adversarial test corpus are part of CI.

### 7.7 Workflow, reliability and recovery

The WorkflowEngine executes the Director's DAG with durable checkpoints. It is designed around the assumption that providers, search engines and browsers fail.

- **Plan and replan:** every engagement persists its plan, specialist rationale, assumptions and budget. Replanning events are appended to the run journal and surfaced in the TUI.
- **Task state:** tasks move through validated states from pending to running to a terminal state; illegal transitions fail tests. A runtime registry tracks liveness separately.
- **Checkpoints:** success and failure both write a step record containing inputs, outputs, artifacts and diagnostics. Resume rehydrates the graph from the journal and never re-runs completed steps.
- **Failure classes:** `RESEARCH_EMPTY`, `STRUCTURING_FAILURE`, `TIMEOUT_CAPACITY`, `DEPENDENCY_DEAD`, `ENGINE_DEAD`, `CANCELLATION` and `INTEGRITY_HOLLOW`, each mapped to retry, reroute, salvage, degrade or fail.
- **Recovery supervisor:** handles blocked or hollow reports by class, including placeholder values, verdict conflicts, missing sections, thin evidence and presentation defects. Re-score is monotonic; a revision must not lower a passing dimension without an explicit reason.
- **Degradation:** when a stage cannot complete, the run continues only if the remaining sections can stand, and the final receipt names the degraded stage, missing source and confidence impact.
- **Idempotency:** duplicate events, duplicate findings and repeated checkpoint writes are rejected by content identity and event keys.
- **Cancellation:** Ctrl+C or a TUI cancel request stops gracefully, preserves checkpoints and leaves a resumable engagement rather than a half-written deliverable.

### 7.8 Analytical kernels

Deterministic kernels are libraries with versioned inputs and outputs. They are callable by agents but never generated at runtime.

| Kernel family | Planned outputs |
|---|---|
| **Valuation** | DCF with explicit forecast, discount and terminal assumptions; WACC build-up; comparable multiples; sensitivity tables |
| **Unit economics** | LTV, CAC, payback, contribution margin, break-even volume and price |
| **Market sizing** | TAM, SAM and SOM with top-down and bottom-up reconciliation where data allows |
| **Scenarios** | Base, bull and bear cases; two-variable sensitivity; probability-weighted outcomes |
| **Scoring** | Porter five forces, attractiveness, risk and quality scoring rubrics with explicit weights |
| **Provenance** | Every output records kernel name, version, formula, inputs, units, as-of date and source data IDs so a third party can recompute it |

Framework methodology documents stored in `vault/frameworks/` are versioned and injected into the relevant specialist prompt. The prompt hash records which framework version was used.

### 7.9 Synthesis, fact checking and quality gate

- **Synthesis Lead:** reconciles findings by evidence weight, keeps material dissent, states a recommendation with conditions and confidence, and refuses to manufacture certainty when the evidence is thin.
- **Fact Checker:** validates every quantitative claim and material qualitative claim against the Evidence Store. Verdicts are supported, unsupported or contradicted; unsupported quantitative claims are removed, softened with an explicit caveat, or block publication.
- **Quality Gate:** scores ten dimensions on a 1 to 5 scale: evidence, structure, analytical depth, numerical integrity, insight, writing, visualization, citations, actionability and risk disclosure. Threshold is a mean of 4.0 with no dimension below 3, maximum three revision iterations. Each iteration logs dimension scores, weakest dimensions and targeted revision instructions.
- **Publish gate:** unresolved P0 verification failures block publish. An authorised operator may override with a written reason stored in the receipt and visible in the report. Overrides are tracked and reviewed.
- **KPI and eval harness:** fixed benchmark engagements, failure-injection canaries, completion rate, citation coverage, quality score, latency, cost and degraded-run counts. CI rejects a change that drops citation coverage below 100% or lowers the benchmark mean beyond the agreed tolerance.

### 7.10 Report pipeline and deliverable contract

The report is produced by a staged pipeline: content architecture, copy edit, chart generation, image selection and treatment, layout, PDF render and post-process, validation.

| Stage | Output and checks |
|---|---|
| **Structure** | Cover, table of contents, executive summary, numbered sections, scenario and sensitivity exhibits, risk matrix, methodology, assumptions, citations, receipt and back cover |
| **Cover and imagery** | Full-bleed editorial cover image selected from Unsplash with attribution; Pillow pipeline handles crop, tone and resolution; cover lockup supports firm branding |
| **Charts** | Plotly and Kaleido at scale 3, Matplotlib fallback; Tufte discipline; direct labels where practical; source line in caption; no decorative data |
| **Typography and layout** | Warm editorial palette of ivory, charcoal, terracotta and sage; Instrument Serif for display and JetBrains Mono for labels; generative cover grid and restrained rules |
| **PDF production** | 300 DPI images, embedded fonts, footers, internal links, no blank pages, no orphan images, 15 to 22 page budget; PDF/A-2b post-process with pikepdf |
| **Output contract** | PDF, Markdown and JSON manifest sharing the same engagement ID and content hash; manifest includes findings, claims, calculations, citations, quality review and receipt |

### 7.11 Terminal and workspace experience

- **Single-screen command bridge:** the TUI keeps the engagement in one view instead of scrolling logs. Screens cover splash and boot, session and input, live engagement, and deliverable tray.
- **Live truth:** agent grid, findings stream, stage progression, TPM usage bars and budget meters are driven by the real engine and bus. No simulated timers or ghost completions.
- **Command language:** slash commands and discoverable shortcuts for starting, planning, pausing, resuming, inspecting evidence and exporting; a help overlay and command reference.
- **Motion:** perceptual OKLab gradients, expo-out easing, measured transitions, zero idle repaint and a reduced-motion mode. Motion confirms state and never delays work.
- **Failure copy:** an error says what failed, what was preserved and the next command to recover.
- **Local workspace:** engagement directory, run journal, evidence cache, reports and receipt; `hyperion resume` and `hyperion export` work without the TUI.

### 7.12 Security, privacy and responsible use

- API keys live only in environment variables or an operator-managed secrets source; `hyperion health` reports presence, not value. Secret scans run in CI.
- Evidence, vault content and generated reports remain local by default. Optional sharing or hosted sync must be explicit and revocable.
- Logs redact credentials, API keys and sensitive source excerpts; telemetry is opt-in.
- Retrieved content is treated as untrusted data with prompt-injection defenses tested against an adversarial corpus.
- Robots directives, terms of use and license flags are respected; unknown-license content is excluded from redistribution and cache TTLs are enforced.
- Scope guardrails refuse or reframe legal, medical, investment or tax advice; reports disclose that they are decision support, not professional advice.
- Generated reports carry a residual-risk receipt describing source coverage, assumptions, degraded stages and confidence.

---

## 8. Core User Journeys

### J1 - One-shot consultation

```mermaid
sequenceDiagram
    actor U as User
    participant C as CLI / TUI
    participant D as Engagement Director
    participant S as Specialists
    participant E as Evidence Store
    participant Q as Quality Gate
    participant R as Render Engine

    U->>C: hyperion consult "Should we enter the Tier-2 Indian SaaS market?"
    C->>D: Create engagement + brief
    D->>D: Classify subject, build DAG, set budgets
    D->>S: Dispatch specialist tasks
    par Parallel research
        S->>E: Query / write evidence
        S->>S: Run kernel models + structure findings
    end
    S-->>D: Findings + evidence links
    D->>Q: Synthesis draft → fact check → rubric
    Q-->>D: Pass or targeted revision request
    D->>R: Publish
    R-->>U: PDF + Markdown + JSON manifest + receipt
```

**Success:** user receives a report whose every number is traceable, with a visible run receipt and an honest confidence statement.

### J2 - Interrupted engagement resumes cleanly

1. A specialist times out at step 4 of 6. The failure is classified as `TIMEOUT_CAPACITY`.
2. Completed framework analyses are checkpointed and published to the ledger.
3. The recovery router decides whether to retry, reroute to a backup specialist, or continue with partial findings - and records the decision.
4. `hyperion resume <id>` restores the DAG, ledger and evidence store; no completed step is recomputed.
5. The final receipt discloses the degradation (e.g., "Regulatory depth reduced: source X unavailable").

### J3 - Evidence audit

1. User opens the report (PDF or web reader) and selects any chart or claim.
2. The citation manifest shows the claim, the supporting evidence items, source URL, retrieval date, credibility grade, and - for modelled numbers - the kernel, formula and inputs.
3. If a claim is marked "unverified" or contradicted, it is visually flagged in the report and in the receipt.

### J4 - Compounding knowledge

1. An engagement begins with a question similar to past work.
2. Prior evidence matching the question is surfaced from the vault with a recency and relevance score.
3. The user can accept, exclude, or inspect each prior item. Only accepted prior evidence enters the Evidence Store with a `prior:` provenance tag.

### J5 - Deep dive with plan preview

1. User runs `hyperion consult --plan "<question>"` (or selects "Preview plan" in the TUI).
2. HYPERION shows the proposed DAG, specialist roster, data sources, depth tier, estimated tokens, cost ceiling and wall-clock estimate.
3. User adjusts depth, excludes a source, or confirms. The run starts with the confirmed plan frozen in the audit log.

---

## 9. Functional Requirements

### Epic A - Engagement intake and planning

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-INT-01 | **Structured brief.** Every engagement captures the question, decision context, geography, time horizon, audience, constraints and desired depth. Missing fields are inferred and clearly marked, or asked once. | P0 | Brief object persisted; defaults documented; report cover shows the interpreted question; a user can edit the brief before run. |
| HYP-INT-02 | **Subject classification and specialist gating.** Classify the question and select the relevant specialist roster and tool access. | P0 | Every run records the primary subject, selected specialists and rationale; irrelevant specialists are not dispatched. |
| HYP-INT-03 | **Plan preview and approval.** `--plan` (or TUI action) shows DAG, agents, sources, time/cost estimate; `--yes` skips the preview. | P1 | Plan renders in ≤ 20 s; the approved plan hash is stored and any mid-run replan is appended to the audit log. |
| HYP-INT-04 | **Assumption register.** Every explicit assumption is recorded with statement, confidence (H/M/L), impact if wrong, and evidence or "unverified". | P0 | Register appears in the PDF appendix and JSON manifest; assumptions without evidence are flagged in the receipt. |
| HYP-INT-05 | **Engagement templates.** Market entry, competitive landscape, M&A screen, pricing strategy, risk review. | P1 | Each template pre-configures specialist roster, report outline and quality rubric weights; custom questions remain allowed. |
| HYP-INT-06 | **Scope guardrails.** Decline or reframe questions seeking personalized legal, medical, investment or tax advice; keep analysis educational and decision-support oriented. | P0 | Refusal/reframe message is clear and non-judgmental; out-of-scope requests are logged without running agents. |

### Epic B - Evidence and research

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-EVD-01 | **Evidence Store as single source of truth.** Normalise every retrieved source into an immutable `EvidenceItem` scoped to an engagement, with URL, title, publisher, retrieved timestamp, content hash, excerpt, credibility grade and license flag. | P0 | 100% of evidence used in the report exists as a store record; deleting the store makes prompt construction fail loudly. |
| HYP-EVD-02 | **Evidence contract.** Specialist and synthesis prompts consume evidence from the store by ID; the prompt contract requires citing evidence IDs for every factual or quantitative claim. | P0 | Zero-evidence runs fail fast with `RESEARCH_EMPTY`; no specialist prompt reads raw search snippets directly; citation coverage measured per run. |
| HYP-EVD-03 | **Adapter health and fallback.** Research adapters expose a health check and a deterministic fallback chain; failures are retried once then routed to the recovery matrix. | P0 | `hyperion health` reports each adapter; a down adapter never blocks a run if an equivalent source is available; all attempts logged. |
| HYP-EVD-04 | **Source credibility and freshness.** Grade sources A–D; flag stale data beyond the engagement's horizon; prefer primary sources for quantitative claims. | P0 | Reports show source grade; stale quantitative claims are disallowed or explicitly caveated; contradiction between credible sources is surfaced. |
| HYP-EVD-05 | **Deduplication and conflict detection.** Collapse near-duplicate evidence and flag contradictory evidence for the Fact Checker. | P1 | Duplicate URLs/content hashes appear once; conflict register captures competing figures with provenance. |
| HYP-EVD-06 | **Citation manifest.** Every quantitative claim maps to evidence IDs or kernel provenance, rendered as footnotes and a machine-readable manifest. | P0 | Automated check: 100% of quantitative claims have ≥ 1 provenance link; manifest exported with PDF/Markdown/JSON. |
| HYP-EVD-07 | **Vault read-back.** Relevant prior evidence and framework documents are surfaced at engagement start and reusable with an explicit provenance tag. | P1 | User can inspect and exclude prior items; prior evidence is labelled `prior:` in the manifest; vault frameworks are versioned. |

### Epic C - Orchestration and reliability

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-ORC-01 | **Dynamic DAG and adaptive replanning.** Director builds a per-question DAG and may spawn, reroute or re-tier tasks mid-run; every change is appended to the run audit log. | P0 | No two distinct questions produce a byte-identical plan; replan events visible in TUI and JSON trace. |
| HYP-ORC-02 | **Typed agent contracts.** Each of the 20 agents has a documented input/output schema and a versioned prompt contract. | P0 | Outputs fail validation → repair attempt → failure classification; no agent returns an unvalidated dict into the bus. |
| HYP-ORC-03 | **Bounded parallel sub-agents.** Specialists spawn sub-agents in parallel with configurable per-specialist caps, timeouts and shared budget. | P0 | Default max 3 concurrent sub-agents per specialist; timeout and token spend recorded per sub-agent. |
| HYP-ORC-04 | **Failure-class recovery router.** One matrix maps each failure class to retry / reroute / salvage / degrade / fail, with an explicit, auditable decision. | P0 | All failure paths route through the matrix; a crashed specialist with findings is never dropped; tests cover every failure class. |
| HYP-ORC-05 | **Durable checkpoints and resume.** Each step writes a checkpoint on success and failure; resume restores the DAG, ledger and evidence store without recomputing completed work. | P0 | Killing a run at any step then resuming yields the same final score ± 0.2 and zero duplicated findings. |
| HYP-ORC-06 | **Findings ledger.** Findings are append-only, engagement-scoped and content-addressed; the bus is not a sliding window; counts never silently decay. | P0 | Ledger survives restarts; duplicate finding content is rejected; TUI session reuse cannot leak dedup state across engagements. |
| HYP-ORC-07 | **Budgets and deadlines.** Per-engagement and per-agent time/token budgets; on exhaustion, degrade explicitly or stop with an actionable receipt. | P0 | Run receipt shows budget spent vs allocated; no engagement exceeds its hard wall-clock cap without notice. |
| HYP-ORC-08 | **Single task-state writer.** Task state transitions are monotonic and validated; runtime liveness lives in an `AgentRuntimeRegistry`, not in task status. | P0 | Illegal transitions raise in dev/test; journal and live task state never disagree after resume. |

### Epic D - Analytical rigor

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-ANL-01 | **Deterministic kernels are the only numeric path.** DCF, WACC, comparable multiples, unit economics (LTV/CAC/payback), break-even, market sizing (TAM/SAM/SOM), scenario/sensitivity, Porter scoring and quality scoring execute as versioned code. | P0 | Spot-check audit: 100% of financial model numbers reproduce from kernel inputs; LLM may propose assumptions, but may not compute outputs. |
| HYP-ANL-02 | **Calculation provenance.** Each kernel output stores formula, inputs, units, as-of date, source market data and kernel version. | P0 | The JSON manifest allows a third party to recompute the number; PDF footnote shows the method and key inputs. |
| HYP-ANL-03 | **Methodology library.** Framework methodology docs from `vault/frameworks/` are versioned and injected into the relevant specialist prompt at runtime. | P0 | Each specialist prompt records which framework doc versions it received; updating a framework doc changes the prompt hash. |
| HYP-ANL-04 | **Structured validation and hollowness gate.** All specialist LLM calls pass through the structured wrapper with JSON repair; recursive hollowness checks reject empty or placeholder models; no empty-model fallbacks. | P0 | 0 raw `json.loads` on specialist output; hollow artifacts retried with a targeted repair prompt; failures classified, not silently converted. |
| HYP-ANL-05 | **Scenarios and sensitivity.** Financial and market questions include base / bull / bear cases and a sensitivity table on the two most decision-relevant variables. | P1 | Report shows scenario assumptions side by side; sensitivity values recompute from kernels. |
| HYP-ANL-06 | **Contradictions and gaps are first-class.** Unresolved conflicts, missing data and low-confidence estimates are surfaced to Synthesis and the receipt rather than averaged away. | P0 | Receipt lists gaps with impact; Quality Gate rubric includes an evidence-honesty dimension. |

### Epic E - Synthesis, verification and quality

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-QUA-01 | **Reconciled synthesis.** Synthesis Lead reconciles specialist findings, weights by evidence credibility, preserves material dissent, and states a recommendation with confidence and conditions. | P0 | Every report recommends or explicitly declines to recommend with reasons; dissent and conditions appear in the executive summary or appendix. |
| HYP-QUA-02 | **Claim-level fact checking.** Fact Checker validates every quantitative claim and material qualitative claim against the Evidence Store with verdicts: supported, unsupported, contradicted. | P0 | Unsupported quantitative claims are removed, softened with explicit caveat, or block publication; verification table stored in manifest. |
| HYP-QUA-03 | **10-dimension Quality Gate.** Rubric scores report on evidence, structure, analytical depth, numerical integrity, insight, writing, visualization, citations, actionability and risk disclosure; threshold 4.0; max 3 iterations. | P0 | Each iteration logs dimension scores, weakest dimensions and revision instructions; report publishes only after passing or explicit override. |
| HYP-QUA-04 | **Publish gate and override.** Unresolved P0 verification failures block publish. An operator may override with a written reason recorded in the receipt and PDF. | P0 | No silent overrides; override count is a tracked metric; CLI exit code differentiates published vs blocked. |
| HYP-QUA-05 | **Golden benchmark and eval gate.** 25+ fixed benchmark engagements with human reference rubric; regression thresholds run in CI on every PR. | P1 | CI fails if mean score drops > 0.2, citation coverage < 100%, or completion rate drops below 95% on the benchmark. |
| HYP-QUA-06 | **Residual-risk receipt.** Every deliverable ends with limitations, unresolved gaps, source coverage and confidence summary in plain language. | P0 | Receipt is in PDF and JSON; any degraded stage is named; "no material limitations" is only allowed when checks pass. |

### Epic F - Deliverables

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-DEL-01 | **Editorial PDF.** 300 DPI PDF with cover, executive summary, numbered sections, exhibits, citations, assumption register, methodology appendix and receipt. | P0 | Zero blank pages, embedded fonts, working internal links and footnotes; visual QA sample passes on every release. |
| HYP-DEL-02 | **Data-true charts.** Every exhibit binds to evidence data or kernel output, follows Tufte principles, and names its source in the caption. No decorative charts. | P0 | Automated chart-data check confirms each series maps to an EvidenceItem or kernel result; charts render legibly at print size. |
| HYP-DEL-03 | **Multi-format export.** PDF, Markdown and JSON manifest (structured findings, citations, calculations, quality review). | P0 | All three exports share the same engagement ID and content hash; Markdown renders tables and citations acceptably. |
| HYP-DEL-04 | **Firm brand kit.** Configurable firm name, logo, palette, cover lockup and disclaimer for white-label output. | P1 | Brand kit settings apply to cover and headers without affecting readability; default warm HYPERION palette preserved when unset. |
| HYP-DEL-05 | **Executive brief.** One-page summary plus slide-ready exhibit pack derived from the same report, not rewritten. | P2 | Numbers match the parent report exactly. |
| HYP-DEL-06 | **Shareable report.** Revocable read-only web link with optional expiry. | P2 | Link access logged; revocation immediate; no evidence store internals exposed. |

### Epic G - Experience and workspace

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-UX-01 | **CLI parity.** `consult`, `resume`, `export`, `providers`, `vault`, `health` cover the full lifecycle non-interactively with machine-readable output flags. | P0 | Every CLI command supports `--json` where applicable; exit codes documented; piped use never hangs. |
| HYP-UX-02 | **TUI live command centre.** Live stage grid, agent status, findings stream, budget meters, cancel and resume. Idle costs zero repaints; reduced-motion mode honoured. | P0 | TUI reflects real engine state, never simulated timers; `--reduced-motion` disables sweeps/spinners; no ghost completions. |
| HYP-UX-03 | **Honest progress.** The interface shows the true stage, elapsed time, an ETA range, budget burn and any blocked reason. | P0 | ETA range widens when uncertainty is high; a stalled stage shows a diagnostic instead of an indefinite spinner. |
| HYP-UX-04 | **Web workspace (beta).** Engagement library, live run view, report reader with evidence sidebar, evidence search and prior-report compare. | P1 | A user can open any engagement, read the report, click a citation to its source, and resume a failed run. |
| HYP-UX-05 | **Re-run with fresh evidence.** Re-run an engagement preserving brief and assumptions, pulling new sources and marking what changed. | P2 | Diff view lists changed evidence and changed conclusions. |
| HYP-UX-06 | **First-run diagnostics.** `hyperion health` validates keys, providers, data adapters, vault, fonts, disk space and report dependencies with actionable fixes. | P0 | A new machine can reach a green health check in ≤ 10 minutes following printed instructions. |

### Epic H - Platform and operations

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-PLT-01 | **Tiered LLM routing.** Five intelligence tiers, per-tier provider chains with at least three fallbacks, predictive wait gate, budget store and circuit breakers. | P0 | No tier has a single point of failure; 429/5xx/timeouts trigger wait or fallback without user-visible failure; provider health shown in TUI. |
| HYP-PLT-02 | **Run observability.** Structured run traces, KPIs (completion rate, citation coverage, quality score, latency, cost, failure classes, degraded runs) and redacted logs. | P0 | Every run can be reconstructed from its trace; no API keys or sensitive source content in logs. |
| HYP-PLT-03 | **Release gates.** Unit, integration and benchmark suites pass on `main`; no hidden interpreter patches; reproducible environment via `uv`. | P0 | CI blocks merge on failure; startup invariant test verifies settings fields exist natively; `pip`/venv inspection finds no project-module `.pth` overrides. |
| HYP-PLT-04 | **Secrets and access.** Provider keys live only in environment variables/secrets manager; evidence store access is local to the engagement by default. | P0 | Secret scan passes; logs and manifests contain no raw keys; report manifest contains no secrets. |
| HYP-PLT-05 | **Responsible sourcing.** Respect robots directives and terms where applicable; record license/usage flags for cached content; expire cached content per policy. | P1 | Source cache TTL enforced; license-unknown items excluded from redistribution; policy documented in `docs/`. |
| HYP-PLT-06 | **Automation API.** Submit engagements, subscribe to events, fetch reports and receipts via authenticated API/webhooks. | P2 | OpenAPI spec published; idempotency keys supported; rate limits documented. |
| HYP-PLT-07 | **Team library.** Shared vault, templates and report library with per-user access. | P2 | Access control tested; audit trail per artifact. |

---

## 10. Non-Functional Requirements

| Category | Requirement | Target |
|---|---|---|
| **Performance** | Standard engagement wall-clock (p50 / p95) | ≤ 15 min / ≤ 30 min |
| | Deep engagement wall-clock (p95) | ≤ 60 min |
| | TUI input latency | ≤ 100 ms |
| | PDF render time (40 pages) | ≤ 25 s |
| | First meaningful TUI output after `consult` | ≤ 3 s |
| **Reliability** | Engagement completion rate | ≥ 95% (target 98%) |
| | Resume success from any checkpoint | 100% |
| | Crash-free TUI sessions | ≥ 99% |
| | Data durability of Engagement Store / Ledger | No loss on process crash; atomic writes |
| **Scalability** | Concurrent engagements on a single host | ≥ 5 without budget starvation |
| | Evidence items per engagement | ≥ 5,000 |
| | Report length | Up to 120 pages / 50 exhibits |
| **Analytical** | Quantitative claim provenance | 100% |
| | Kernel recomputation determinism | Identical inputs → identical outputs (fixed seeds) |
| **Security & privacy** | Secrets in repo/logs | Zero tolerance |
| | Local-first data | Evidence and vault stay on the operator's machine unless explicitly exported/shared |
| | Prompt injection resistance | Untrusted web content is treated as data, never instructions; tested adversarial corpus |
| **Compliance** | Advice boundaries | Explicit scope guardrails for legal, medical, investment and tax questions |
| | Source attribution | Every external source credited with URL and retrieval date |
| | License flags | Recorded per source; unknown-license content excluded from redistribution |
| **Accessibility** | TUI contrast and reduced motion | WCAG AA contrast for primary text; reduced-motion mode; no colour-only status encoding |
| | PDF accessibility | Tagged headings, alt text for exhibits, readable at 200% zoom (best effort) |
| **Maintainability** | Tests | 0 failures on `main`; new P0 paths covered by unit + integration tests |
| | Static checks | Lint, type check, source-hygiene gate green |
| | Documentation | Every agent, tool and router rule documented in `ARCHITECTURE.md` or linked doc |

---

## 11. Conceptual Data Model

| Entity | Purpose | Key fields |
|---|---|---|
| **Engagement** | One consulting question and its full lifecycle | `id`, `question`, `brief`, `status`, `depth_tier`, `budget`, `created_at`, `completed_at`, `receipt_id` |
| **EngagementBrief** | Structured interpretation of the ask | `decision_context`, `geography`, `horizon`, `audience`, `constraints`, `assumptions[]` |
| **Task** | A node in the engagement DAG | `id`, `engagement_id`, `agent`, `deps[]`, `state`, `attempt`, `failure_class`, `checkpoint_ref` |
| **EvidenceItem** | Immutable retrieved source | `id`, `engagement_id`, `url`, `publisher`, `title`, `retrieved_at`, `content_hash`, `credibility_grade`, `license_flag`, `excerpt`, `provenance` |
| **Claim** | A statement in the report requiring support | `id`, `engagement_id`, `text`, `kind` (quant/qual), `evidence_ids[]`, `kernel_ref`, `verification_status`, `confidence` |
| **Finding** | Typed specialist output | `id`, `engagement_id`, `agent`, `schema_version`, `artifact`, `evidence_ids[]`, `confidence`, `created_at` |
| **Calculation** | Reproducible kernel output | `id`, `engagement_id`, `kernel`, `kernel_version`, `inputs`, `formula`, `outputs`, `units`, `as_of` |
| **QualityReview** | Rubric outcome for an iteration | `id`, `engagement_id`, `iteration`, `dimension_scores`, `weakest[]`, `revision_instructions`, `verdict` |
| **RunEvent** | Audit trail for plan changes, failures, overrides | `id`, `engagement_id`, `ts`, `type`, `agent`, `payload` |
| **ReportArtifact** | Delivered files | `id`, `engagement_id`, `format`, `path`, `content_hash`, `citation_manifest_ref` |
| **Receipt** | Plain-language disclosure of confidence and limits | `id`, `engagement_id`, `degraded_stages[]`, `gaps[]`, `confidence`, `override_reason` |

**Relationships:** an Engagement has one Brief, one DAG of Tasks, many EvidenceItems, Findings, Claims, Calculations, RunEvents and Review iterations, and one or more ReportArtifacts. Every Claim references at least one EvidenceItem **or** one Calculation. Every Calculation references its kernel version.

---

## 12. Experience and Design Standards

### 12.1 Report craft

- **Voice:** senior consultant writing for a busy executive. Lead with the answer. No filler, no throat-clearing, no "in today's fast-paced world".
- **Structure:** cover → one-page executive summary → recommendation → evidence-backed sections → scenarios → risks and mitigations → what would change our mind → methodology → assumptions → citations → receipt.
- **Typography and palette:** warm editorial palette (ivory, charcoal, terracotta, sage) defined in `ARCHITECTURE.md` §7 - no default blue/purple "AI" gradients.
- **Charts:** Tufte-compliant, clear axes and units, direct labels where practical, source line in caption, no 3D, no decorative data.
- **Citations:** numbered footnotes plus end-of-section source notes; every exhibit names its source; every calculated number names its method.
- **Honesty:** confidence labels and residual-risk receipt are always present; unverified items are flagged, not hidden.

### 12.2 TUI and CLI craft

- **One screen, one command bridge.** Input launches real engine work; slash commands remain predictable and documented.
- **Perceptual motion.** OKLab gradients, expo-out easing, zero idle repaint, reduced-motion mode. Motion communicates state; it never delays work.
- **Truthful states.** Never show a simulated spinner or ghost progress. If the engine is blocked, say why and what will happen next.
- **Error copy.** Errors state what failed, what was preserved, and the next command to recover.

### 12.3 Output contract

Every delivered engagement includes: the report PDF, Markdown export, JSON manifest (findings, claims, calculations, citations, quality review, receipt), and an engagement ID. The content hash binds all formats together.

---

---

## 13. Commercial Model

> [!NOTE]
> The packaging below is proposed for validation during the pilot. Prices are intentionally omitted until 20 pilot engagements establish willingness to pay. The free path must remain genuinely useful: a user with free provider keys can run a complete standard engagement.

| Tier | Who it is for | Planned offer | Core value |
|---|---|---|---|
| **Explorer** | Individuals, students, independent researchers | Local CLI and TUI, bring your own provider keys, core templates, standard report PDF and manifest | Experience the full engine at near-zero marginal cost |
| **Professional** | Independent consultants, analysts, founders | Brand kit, local web workspace, engagement library, saved templates, priority provider routing, usage credits for paid-key fallback | Client-ready, white-labelled work in an afternoon |
| **Firm** | Boutiques, PE and VC funds, corporate strategy teams | Multi-seat shared vault, custom templates and rubrics, automation API, SSO, dedicated support, custom source packs | Leverage the whole firm's knowledge with governance |

**Packaging principles**

- Charge for trust and workflow: brand kit, evidence export, audit trail, team collaboration and managed convenience. Never hide citations behind a paywall.
- Free-tier LLM access is a first-class path. Usage credits cover optional paid-provider fallback when a user chooses it, not access to the report itself.
- A user owns their evidence and reports. Export is never restricted.
- Firm features require real access control and audit before they are sold. Pricing pages must reflect the entitlement catalogue, not a roadmap.
- Pilot pricing is per engagement or per seat depending on the persona; the decision is made from pilot data, not before.

**Positioning**

HYPERION is not a faster chatbot. It is a small consulting organisation with a memory and a paper trail. The comparison is the status quo of a rushed analyst deck, not another chat window. The proof is a report that survives a partner's line-by-line challenge.

---

## 14. Release Plan and Milestones

The v1.0 release train runs for 22 weeks from kickoff on 15 July 2026 to general availability on 18 December 2026. Work is organised around runnable engagements rather than layers. The terminal interface starts early because it is the primary control surface and the first thing a user trusts or distrusts.

```mermaid
gantt
    title HYPERION v1.0 delivery plan
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Foundation
    M0 Contract and interface foundation        :active, m0, 2026-07-15, 24d
    section Research and reliability
    M1 Agent fleet, router and evidence         :m1, after m0, 28d
    M2 Workflow DAG, checkpoints and recovery   :m2, after m1, 28d
    section Rigor
    M3 Kernels, fact checking and quality gate  :m3, after m2, 28d
    section Craft
    M4 Report pipeline and workspace            :m4, after m3, 28d
    section Launch
    M5 Pilot, hardening and GA                  :m5, after m4, 21d
```

| Milestone | Window | Scope focus | Exit criteria |
|---|---|---|---|
| **M0 - Contract and interface foundation** | 15 July to 7 August 2026 | Repository, `pyproject` and `uv` environment, settings schema, Pydantic contracts, AgentBus, run journal skeleton, Typer command skeleton, Textual TUI shell and design tokens, health command, provider registry skeleton | `hyperion health` explains configuration; TUI renders a real empty state and reads a scripted engine event stream; contracts and state transitions are tested; CI, ruff and mypy strict are green |
| **M1 - Agent fleet, router and evidence** | 8 August to 4 September 2026 | 20-agent roster with typed inputs and outputs, Engagement Director plan, specialist gating, sub-agent pool, five-provider router with wait gate and circuit breaker, search and extraction adapters, Evidence Store, corpus preflight, Research Librarian | A seeded engagement runs research and at least three specialists end-to-end using stored evidence; provider failure fails over without user-visible error; evidence is queryable by ID |
| **M2 - Workflow DAG, checkpoints and recovery** | 5 September to 2 October 2026 | Dynamic DAG execution, adaptive replanning, single task-state writer, Findings Ledger, checkpoints on success and failure, resume, failure-class matrix, recovery supervisor, budgets and deadlines, TUI live agent grid and findings stream | Kill a run at any stage and resume with no duplicate findings and no recomputed completed step; every failure class has a test; TUI reflects real engine state |
| **M3 - Kernels, fact checking and quality gate** | 3 to 30 October 2026 | Deterministic valuation, sizing and scoring kernels with provenance, methodology framework injection, structured validation and JSON repair, claim triples, Fact Checker, Synthesis Lead, 10-dimension Quality Gate, publish gate, residual-risk receipt, golden benchmark harness | Kernel spot checks reproduce 100% of numbers; unsupported quantitative claims are blocked; a full synthetic engagement passes the gate or records a clear iteration trail; benchmark runs in CI |
| **M4 - Report pipeline and workspace** | 31 October to 27 November 2026 | Structure, copy edit, Plotly and Pillow visual pipeline, editorial layout, 300 DPI PDF, PDF/A-2b post-process, page budget and visual checks, Markdown and JSON manifest, complete TUI deliverable and export, vault retrieval, optional local web reader beta | Report passes page-budget, blank-page, embedded-font, chart-binding and citation checks; `consult`, `resume` and `export` produce the same engagement ID and content hash across formats; vault reuse is provenance-tagged |
| **M5 - Pilot, hardening and GA** | 28 November to 18 December 2026 | Pilot with at least 20 real engagements, blind quality scoring, reliability burn-down, provider recipe tuning, security and prompt-injection review, docs, exact install and health experience, release packaging | All targets in §4 met or explicitly waived; zero open P0 verification or security defects; install to green health in under 10 minutes following printed steps; GA sign-off by owner |

**Team assumption**

A small senior team: one to two engineers, one product and research lead, and access to a domain reviewer who can blind-score reports. If capacity is tighter, protect M0 to M3 and ship the local web reader as a P1. If capacity is larger, invest in the golden benchmark and source-adapter coverage before adding surface area.

**Release gates**

- **Internal alpha:** M1 exit. Seeded engagements only; real evidence, real agent outputs.
- **Reliability beta:** M2 exit. Interruption and resume tests pass; provider failover tested.
- **Quality beta:** M3 exit. Fact Checker and Quality Gate are mandatory on every run.
- **Release candidate:** M4 exit. Feature freeze; report contract checks and security review pass.
- **General availability:** M5 exit. Twenty pilot engagements scored and all P0 requirements accepted.

---

## 15. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **LLM providers change rate limits or shut down free tiers** | High | Medium | 5-tier router with ≥ 3 fallbacks per tier; provider health checks; paid-key escape hatch; no single-provider prompt dependence. |
| **Hallucinated numbers survive into a report** | Medium | Critical | Kernel-only arithmetic; claim-level fact checking; publish gate blocks unsupported quantitative claims; citation coverage check fails the build. |
| **Evidence collection is blocked by anti-bot / paywalls** | High | Medium | Multiple search and browser adapters; source fallback chain; honest gap reporting instead of invention. |
| **Source licensing or terms-of-use exposure** | Medium | Medium | License flags per source; TTL cache; exclude unknown-license content from redistribution; document policy. |
| **Quality is subjective and regresses quietly** | Medium | High | Golden benchmark + blind human scoring; rubric versioned; CI regression thresholds. |
| **Long runs feel broken or exceed useful time** | Medium | Medium | Live honest progress, ETA ranges, checkpointing, cancel/resume, depth tiers, budget caps. |
| **Scope creep into a generic chat product** | Medium | Medium | Non-goals enforced; every feature must strengthen the question → verified report loop. |
| **Pilot users do not trust an AI-authored report** | Medium | High | Evidence sidebar, audit receipt, white-label option, human-review workflow, quality rating target ≥ 4.0 before GA. |
| **Prompt injection through scraped pages** | Medium | High | Treat retrieved content as untrusted data; no instruction-following from sources; adversarial test corpus; tool-use policy. |

---

## 16. Open Questions and Decision Log

### Open questions

| # | Question | Owner | Needed by |
|---|---|---|---|
| Q1 | Is v1.0 strictly local-first, or does a hosted local web workspace ship with sync? What retention and encryption policy applies to hosted evidence? | Abuzar | M4 |
| Q2 | Which pricing model wins: subscription plus credits, per-engagement, or firm licence? | Abuzar | M5 |
| Q3 | Do paid provider keys ship as a first-class quality mode in v1.0, and how is budget consent captured? | Abuzar | M1 |
| Q4 | How much vault content can be shared across a firm tier without leaking client-confidential material? | Abuzar | M4 |
| Q5 | Which three verticals anchor the golden benchmark: SaaS market entry, healthcare M&A, D2C pricing, or others? | Abuzar | M3 |
| Q6 | What is the human escalation path if the Quality Gate fails after three iterations? | Abuzar | M3 |
| Q7 | Should the optional gateway provider be documented as supported in v1.0 or kept as an experimental environment flag? | Abuzar | M1 |
| Q8 | What is the minimum source-coverage threshold per question class before an engagement may start? | Abuzar | M2 |
| Q9 | Which source licenses permit caching and redistribution, and what is the default TTL for cached evidence? | Abuzar | M1 |
| Q10 | Should the report support an alternate language or remain English-only at launch? | Abuzar | M4 |

### Decision log

| Date | Decision | Rationale |
|---|---|---|
| 2026-06-15 | Define HYPERION as a consulting firm in software, not a chat product or a single-model report generator | The defensible asset is orchestration, evidence and verification |
| 2026-06-18 | Use Python 3.12, `uv`, fully async runtime and a Typer plus Textual interface | Fast iteration, mature async ecosystem and a terminal-first operator experience |
| 2026-06-22 | Default to five free-tier provider families and five intelligence tiers with explicit backups | Near-zero marginal cost and resilience without a single provider dependency |
| 2026-06-25 | Evidence Store is the single source of truth; prompts query evidence by ID | Unifies grounding, citations, recovery and audit |
| 2026-06-29 | Deterministic kernels own all arithmetic; the LLM may choose assumptions and interpret output | Reproducibility and numerical integrity cannot depend on generation |
| 2026-07-02 | Use an adversarial assurance layer: separate Fact Checker and Quality Gate with publish authority | The writer should not be the only judge of its own work |
| 2026-07-06 | Checkpoint on both success and failure and resume from durable state | Long research runs must survive provider and browser failures |
| 2026-07-08 | Warm editorial palette and serif plus monospace typography for the report; no generic AI gradients | A consulting artifact should read as a printed document, not a web dashboard |
| 2026-07-10 | v1.0 is local-first, with an optional environment-gated gateway route and no hosted multi-tenant service | Trust and privacy at launch; hosted collaboration is a later commercial tier |
| 2026-07-12 | Freeze this PRD as the v1.0 baseline | The team needs a stable product contract before kickoff on 15 July 2026 |

---

## 17. Appendices

### Appendix A - Glossary

| Term | Definition |
|---|---|
| **Engagement** | One consulting question and its full lifecycle from brief to delivered report and receipt |
| **Engagement Director** | Core agent that scopes, plans, dispatches, replans and owns delivery |
| **Synthesis Lead** | Core agent that reconciles findings, recommendations and dissent |
| **Evidence Store** | Engagement-scoped immutable record of every source used in analysis |
| **Findings Ledger** | Append-only, content-addressed record of typed agent findings |
| **Claim triple** | Structured assertion of subject, predicate and object with polarity and optional numeric measurement |
| **Kernel** | Versioned deterministic code module that performs financial or scoring arithmetic |
| **Quality Gate** | Independent scoring and publish authority using the 10-dimension rubric |
| **Residual-risk receipt** | Plain-language disclosure of confidence, gaps, degraded stages and overrides delivered with the report |
| **Wait gate** | Predictive rate limiter that schedules or reroutes LLM calls before capacity limits are hit |
| **Second Brain** | Local Obsidian-compatible vault of frameworks, prior evidence and methodology notes |
| **MICRO to DEEP** | Five model intelligence tiers used by the router |

### Appendix B - Reference documents

All companion documents are planned to live in the repository from kickoff and evolve with this PRD.

- `ARCHITECTURE.md` - agents, provider and tier matrix, wait gate, tools, report standards, TUI, lifecycle and output contract.
- `docs/DESIGN.md` - interface design brief, palette, typography, motion and screen specifications.
- `README.md` - install, commands, configuration, repository map and validation commands.
- `PROBLEMS_REFERENCE.md` - failure taxonomy and engineering constraints.
- `vault/frameworks/` - versioned methodology documents injected into specialist prompts.
- `eval/` - golden benchmark, KPI definitions, canaries and CI gate.

### Appendix C - Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Product owner and author | Abuzar (MD ABUZAR SALIM) | Approved | 13 July 2026 |
| Reviewer and approver | Abuzar (MD ABUZAR SALIM) | Approved | 13 July 2026 |

This baseline is approved for build on 13 July 2026. It supersedes all prior product notes and establishes the scope contract for the v1.0 release train.

---

<div align="center">
<sub>HYPERION PRD v1.0 - Approved for build - 13 July 2026 - hereugo-ak/Hyperion</sub>
</div>

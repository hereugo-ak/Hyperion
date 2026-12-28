<div align="center">

# HYPERION

**Many minds. One reading.**

### Product Requirements Document — v1.0

![Version](https://img.shields.io/badge/version-1.0.0-1F1B16?style=flat-square)
![Status](https://img.shields.io/badge/status-draft%20for%20review-D97757?style=flat-square)
![Owner](https://img.shields.io/badge/owner-product-C8A97E?style=flat-square)
![Updated](https://img.shields.io/badge/updated-28%20Dec%202026-3F7D58?style=flat-square)

*From a working consulting engine to a firm you can trust with a board question.*

</div>

---

| Document control | |
|---|---|
| **Product** | HYPERION — multi-agent consulting intelligence system |
| **Repository** | `hereugo-ak/Hyperion` |
| **Document owner** | Product |
| **Status** | Draft for review |
| **Version / date** | 1.0 — 28 December 2026 |
| **Reviewers** | Founder, Head of Research, Engineering Lead |
| **Source of truth** | This PRD defines *what* and *why*. `ARCHITECTURE.md`, `docs/DESIGN.md`, and the codebase define *how*. |
| **Related documents** | `README.md` · `ARCHITECTURE.md` · `docs/DESIGN.md` · `HANDOFF_20260904_DEEP_SESSION.md` · `TBD_LATER.md` · `PROBLEMS_REFERENCE.md` |

**Priority legend:** `P0` must ship for v1.0 · `P1` ships in v1.0 if capacity allows, otherwise v1.1 · `P2` backlog.

**Status legend:** 🟢 shipped in v0.1 baseline · 🟡 partial or hardening required · ⚪ planned for this release

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem and Opportunity](#2-problem-and-opportunity)
3. [Vision and Principles](#3-vision-and-principles)
4. [Goals and Success Metrics](#4-goals-and-success-metrics)
5. [Users and Jobs to Be Done](#5-users-and-jobs-to-be-done)
6. [Current State Baseline](#6-current-state-baseline)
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

HYPERION is a **consulting firm in software**. A user brings a real business question — enter a market, price a product, evaluate an acquisition, defend a position — and HYPERION assembles a team of specialist AI agents, researches the evidence, runs the analysis, challenges its own conclusions, and delivers a board-ready PDF report.

It is not a chatbot and not an LLM wrapper. Its value lives in the orchestration: a dynamic workflow DAG built per question, 20 specialist agents with typed outputs, an evidence ledger, deterministic analytical models, adversarial quality gates, and a premium typesetting pipeline.

**The v0.1 prototype proved the architecture works.** Reports have been generated, the TUI is alive, and the agent roster is real. The deep audits also proved something more important: the prototype is not yet trustworthy enough to scale. Evidence collected by sub-agents does not reliably reach the analyst prompts; financial models are narrated by an LLM instead of computed; crashed specialists can lose hours of work; and the test suite carries known failures.

> [!IMPORTANT]
> **v1.0 is a trust release, not a feature release.** Success is not a longer agent list. Success is a report a managing director would put their name on — every number traceable, every recommendation defended, every engagement completed or honestly explained.

**What v1.0 must prove**

- **Trustworthy:** 100% of quantitative claims trace to a citation or a deterministic calculation.
- **Reliable:** ≥ 95% of engagements reach a complete deliverable; crashes resume without losing work.
- **Analytical:** deterministic kernels perform the math; LLMs frame, interpret, and challenge.
- **Fast enough:** a standard engagement completes in ≤ 15 minutes median on free-tier capacity.
- **Product-shaped:** a clean CLI, a live TUI, an engagement library, and a web reader for the final report.

---

## 2. Problem and Opportunity

### 2.1 The problem

Strategy work is expensive, slow, and opaque.

| Pain | Today | Consequence |
|---|---|---|
| **Cost** | A boutique strategy report costs $25k–$150k. | Good analysis is reserved for companies that can afford a tier-one firm. |
| **Speed** | 4–8 weeks from brief to readout. | Decisions are made on stale facts or gut feel. |
| **Coverage** | One generalist handles a slice of the question. | Blind spots in regulation, supply chain, or unit economics surface late. |
| **Trust in AI** | Generic chatbots produce fluent prose with invented numbers. | Teams cannot cite the output, so they cannot use it. |
| **Institutional memory** | Frameworks and prior evidence live in scattered decks and folders. | Every engagement starts from zero. |

### 2.2 Why now

Three shifts make this buildable in 2026:

1. **Multi-model supply is abundant.** Five free-tier providers with distinct strengths (long context, speed, reasoning) can be composed with a tier router and wait gate instead of paying enterprise rates.
2. **Structured agent systems are mature enough.** Typed artifacts, tool calls, and parallel sub-agents let a system imitate the division of labour of a real consulting team.
3. **The bottleneck has moved from generation to verification.** Whoever solves evidence-grounded, self-checking analysis wins the category. HYPERION already has the skeleton; v1.0 installs the muscle.

### 2.3 The wedge

Start with the person who needs consulting-grade output but cannot buy a consulting firm: the independent consultant, the PE/VC analyst, the founder preparing a board memo, the strategy lead at a mid-market company. They value **speed and defensibility**, will pay for **credible output**, and are willing to work from a CLI or browser workspace.

---

## 3. Vision and Principles

> **Vision:** Any serious business question can be answered with consulting-grade rigor, in minutes, at near-zero marginal cost, and with every claim auditable.

### Product principles

1. **Evidence before eloquence.** No quantitative claim ships without a citation or a kernel computation. If the evidence is missing, say so — do not smooth it over.
2. **Deterministic where math exists. Generative where judgment matters.** DCF, WACC, market sizing, scoring rubrics and unit economics are code. LLMs frame the problem, choose assumptions, interpret results, and argue.
3. **One source of truth: the Evidence Store.** Agents are stateless transforms over evidence and checkpoints. If a run crashes, the store is the recovery point.
4. **Every engagement finishes.** Failure is a stage, not an ending. Recover by failure class, salvage completed analysis, and disclose degradation plainly.
5. **Specialists, not generalists.** Every agent owns a methodology, a toolset, a tier, and a typed output contract. If a single prompt could replace an agent, the agent should not exist.
6. **Premium is a correctness property.** Typography, chart integrity, citation style and layout are part of the analysis. Sloppy formatting reads as sloppy thinking.
7. **Auditable by default.** Every plan change, source, calculation, revision and override is logged in a run receipt.
8. **Free-tier first, paid-tier ready.** The default path runs at $0 using free-tier providers; paid keys are a quality lever, not a requirement.

### Non-goals for v1.0

- A general-purpose chat assistant or document Q&A tool.
- Personalized investment, legal, medical or tax advice.
- A live financial terminal or real-time trading signal service.
- A full BI dashboard builder.
- A third-party agent or tool marketplace.
- Enterprise multi-tenant admin, SSO and billing (deferred to the hosted v1.x line).

---

## 4. Goals and Success Metrics

**North Star metric:** **Verified engagements delivered per week** — completed reports that pass the quality gate and contain no unresolved P0 verification failures.

| ID | Goal | Metric | Baseline | v1.0 target |
|---|---|---|---|---|
| G1 | Trust | Quantitative claims with a citation or kernel provenance | Not enforced | **100%** |
| G2 | Verifiability | Claims checked by Fact Checker; unsupported claims blocked before publish | Partial | **100% checked; 0 unsupported quantitative claims shipped** |
| G3 | Reliability | Engagements reaching a complete deliverable | Audited failure modes | **≥ 95%** |
| G4 | Resilience | Interrupted engagements resumed without losing completed work | Partial | **100% of resume attempts** |
| G5 | Analytical depth | Specialist artifacts produced via validated schemas; no hollow/empty models shipped | Bypassed on hot path | **100% through structured validation** |
| G6 | Quality | Mean Quality Gate score on golden benchmark | Not yet baselined | **≥ 4.2 / 5.0** |
| G7 | Speed | Standard engagement wall-clock time | 1–15 min (variable) | **p50 ≤ 15 min · p95 ≤ 30 min** |
| G8 | Cost | Blended LLM cost per engagement | $0 free tier | **≤ $0.50** (paid fallback only) |
| G9 | Usefulness | User rating of report ("would share with a client/board") | Not measured | **≥ 4.0 / 5.0 across first 20 pilot engagements** |
| G10 | Engineering health | Test suite green on `main`; CI gates enforced | 40 pre-existing failures | **0 failures; eval gate active** |

**Guardrail metrics:** percentage of engagements degraded with disclosure (target < 10%); TUI crash-free sessions (≥ 99%); median time-to-first-token in TUI (≤ 300 ms); reports with a residual-risk receipt (100%).

---

## 5. Users and Jobs to Be Done

| Persona | Context | Core job | What they hire HYPERION for | Success looks like |
|---|---|---|---|---|
| **Independent consultant / boutique firm** | Selling strategy work without a research bench | "Produce a client-ready report faster than I can assemble a deck" | Leverage: junior research and first-draft analysis without adding headcount | White-labelled PDF in an afternoon; client accepts the recommendation |
| **Strategy / ops lead at a mid-market company** | Preparing a board or leadership memo | "Give me a defensible view of this market before I commit budget" | Evidence-backed market sizing, competitive map, risks and a recommendation | Board asks "who did this?" but approves the plan |
| **PE / VC analyst** | Screening a sector or target | "Map the landscape, size the prize, show me what could kill this" | Fast landscape, comparable analysis, scenario range, red flags | Feeds diligence memo; flags the real risks |
| **Founder / operator** | Choosing a market, pricing or positioning | "Pressure-test my plan like an investor would" | Structured critique with evidence, competitors and a clear recommendation | Changes or confirms a decision with confidence |
| **Knowledge / strategy team** | Building institutional memory | "Remember what we learned and reuse it" | Vault-backed prior evidence and repeatable templates | Prior work gets cited in the next engagement |

**Core job stories**

- When I have a board-level question **and** no time to brief an analyst, I want a structured engagement plan and evidence-backed report, **so** I can walk into the meeting with a defensible recommendation.
- When a report lands on my desk, I want to click every number back to its source or formula, **so** I can trust it before I put my name on it.
- When a long run fails at minute eleven, I want to resume from the last completed step, **so** I do not pay twice for the same research.
- When my firm has written reports before, I want relevant prior evidence pulled forward, **so** we compound knowledge instead of starting from zero.

---

## 6. Current State Baseline

### 6.1 What exists today (v0.1)

| Capability | Status | Evidence in repo |
|---|---|---|
| CLI (`consult`, `resume`, `export`, `providers`, `vault`, `health`, `boot`) | 🟢 Shipped | `hyperion/cli.py` |
| TUI (`hyperion shell`) wired to the real `WorkflowEngine` and `AgentBus` | 🟢 Shipped | `hyperion/tui/`, `docs/DESIGN.md` |
| 20-agent roster: Engagement Director, Synthesis Lead, 12 specialists, 4 support, 2 delivery | 🟢 Shipped | `hyperion/agents/` — Director, Synthesis Lead, 12 specialists, Research Librarian, Fact Checker, Data Visualizer, Quality Gate, Presentation Designer, Render Engine |
| Dynamic workflow DAG + adaptive replanning + parallel sub-agents | 🟢 Shipped | `hyperion/orchestrator.py`, `agents/base.py` |
| Five-tier LLM router (MICRO → DEEP) + predictive wait gate + circuit breakers | 🟢 Shipped | `hyperion/router/` |
| 14+ data source integrations (search, browser, financial, academic, social, archival, images) | 🟢 Shipped | `hyperion/tools/`, `hyperion/search/` |
| 5-stage report pipeline with 10-dimension Quality Gate, threshold 4.0, 3 iterations | 🟢 Shipped | `ARCHITECTURE.md` §6; `quality_gate.py` |
| Premium 300 DPI PDF with warm editorial palette, Tufte charts, Pillow image pipeline | 🟢 Shipped | `hyperion/output/` |
| Structured finding/analysis schemas and Findings Ledger | 🟢 Shipped | `hyperion/schemas/`, `findings_ledger` |
| Evidence Store and vault framework injection | 🟡 Partial | P3.5 / P7-1 wiring recorded in `TBD_LATER.md` |
| Deterministic analytical kernels (DCF, WACC, Porter, etc.) | 🟡 Partial — kernels exist, not all wired to specialists | `TBD_LATER.md` P7-2 |
| Structured-output enforcement across all specialist call sites | 🟡 Partial — ~68 legacy call sites bypass the structured wrapper | `TBD_LATER.md` P5-4 |
| Announcements / report index | ⚪ Planned | this PRD |
| Web workspace, hosted multi-user, billing | ⚪ Planned | this PRD |

### 6.2 Known gaps this PRD closes

The deep audit of September 2026 (`HANDOFF_20260904_DEEP_SESSION.md`, `TBD_LATER.md`) established that the orchestration skeleton is proprietary, but several load-bearing behaviours are not yet true in production:

- **Evidence starvation:** specialist prompts were built from a handful of raw snippets rather than the rich sub-agent findings already collected.
- **LLMs doing arithmetic:** the DCF, WACC and scoring kernels exist but are bypassed; the LLM narrates numbers it imagined.
- **Lost work:** analysis was published only at the end of a specialist run, so a crash or timeout discarded completed frameworks.
- **Ungrounded recovery:** timeout partials were classified but never collected; gap-closure marked gaps resolved with truthy values.
- **Cross-cutting contract bypass:** many call sites use raw `json.loads` instead of the validated, repair-capable structured wrapper.
- **Test signal:** 40 pre-existing failures mean CI cannot be trusted as a release gate.

> [!NOTE]
> These are not new features. They are the difference between a demo and a product. Every P0 requirement below maps to one or more of them.

---

## 7. Product Architecture

```mermaid
flowchart TB
    subgraph U["User surfaces"]
        CLI["CLI<br/>consult · resume · export · health"]
        TUI["TUI shell<br/>live run command centre"]
        WEB["Web workspace (beta)<br/>library · reader · evidence"]
    end

    subgraph E["Engagement core"]
        INT["Intake and scoping<br/>brief · assumptions · plan"]
        DIR["Engagement Director<br/>DAG · adaptive replanning"]
        BUS["AgentBus and FindingsLedger<br/>durable, engagement-scoped"]
        ORC["WorkflowEngine<br/>checkpoints · failure-class recovery"]
    end

    subgraph A["Analyst layer"]
        SPEC["12 specialist agents<br/>typed artifacts"]
        SUB["Sub-agent pool<br/>parallel, bounded"]
        KERN["Deterministic kernels<br/>DCF · WACC · sizing · scoring"]
    end

    subgraph V["Evidence layer"]
        STORE[("Evidence Store<br/>single source of truth")]
        TOOLS["Research adapters<br/>search · browser · structured data"]
        VAULT[("Second Brain vault<br/>frameworks · prior evidence")]
    end

    subgraph Q["Assurance layer"]
        SYN["Synthesis Lead<br/>reconcile · recommend"]
        FC["Fact Checker"]
        QG["Quality Gate<br/>10-dimension rubric"]
        PUB["Publish gate + receipt"]
    end

    subgraph D["Delivery layer"]
        PRES["Presentation Designer"]
        VIS["Data Visualizer"]
        RENDER["Render Engine<br/>300 DPI PDF"]
    end

    LLM["LLM router<br/>5 tiers · wait gate · budgets"]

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
    DIR -.-> LLM
    SPEC -.-> LLM
    SYN -.-> LLM
```

**Architectural invariants**

1. **Evidence Store is the source of truth.** Prompts are queries over evidence, not ad-hoc snippet lists. Checkpoints reference store records.
2. **Typed hand-offs.** Every agent output is a Pydantic artifact validated before it enters the bus or ledger.
3. **Checkpoint everything that matters.** A step record is written on success *and* on failure; resume rehydrates from the store and ledger.
4. **One recovery matrix.** Failures are classified (`RESEARCH_EMPTY`, `STRUCTURING_FAILURE`, `TIMEOUT_CAPACITY`, `DEPENDENCY_DEAD`, `ENGINE_DEAD`, `CANCELLATION`, `INTEGRITY_HOLLOW`) and routed to one owner.
5. **The LLM never owns arithmetic.** Any numeric model output must come from a kernel with recorded inputs.

---

## 8. Core User Journeys

### J1 — One-shot consultation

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

### J2 — Interrupted engagement resumes cleanly

1. A specialist times out at step 4 of 6. The failure is classified as `TIMEOUT_CAPACITY`.
2. Completed framework analyses are already checkpointed and published to the ledger.
3. The recovery router decides whether to retry, reroute to a backup specialist, or continue with partial findings — and records the decision.
4. `hyperion resume <id>` restores the DAG, ledger and evidence store; no completed step is recomputed.
5. The final receipt discloses the degradation (e.g., "Regulatory depth reduced: source X unavailable").

### J3 — Evidence audit

1. User opens the report (PDF or web reader) and selects any chart or claim.
2. The citation manifest shows the claim, the supporting evidence items, source URL, retrieval date, credibility grade, and — for modelled numbers — the kernel, formula and inputs.
3. If a claim is marked "unverified" or contradicted, it is visually flagged in the report and in the receipt.

### J4 — Compounding knowledge

1. An engagement begins with a question similar to past work.
2. Prior evidence matching the question is surfaced from the vault with a recency and relevance score.
3. The user can accept, exclude, or inspect each prior item. Only accepted prior evidence enters the Evidence Store with a `prior:` provenance tag.

### J5 — Deep dive with plan preview

1. User runs `hyperion consult --plan "<question>"` (or selects "Preview plan" in the TUI).
2. HYPERION shows the proposed DAG, specialist roster, data sources, depth tier, estimated tokens, cost ceiling and wall-clock estimate.
3. User adjusts depth, excludes a source, or confirms. The run starts with the confirmed plan frozen in the audit log.

---

## 9. Functional Requirements

### Epic A — Engagement intake and planning

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-INT-01 | **Structured brief.** Every engagement captures the question, decision context, geography, time horizon, audience, constraints and desired depth. Missing fields are inferred and clearly marked, or asked once. | P0 | Brief object persisted; defaults documented; report cover shows the interpreted question; a user can edit the brief before run. |
| HYP-INT-02 | **Subject classification and specialist gating.** Classify the question and select the relevant specialist roster and tool access. | P0 | Every run records the primary subject, selected specialists and rationale; irrelevant specialists are not dispatched. |
| HYP-INT-03 | **Plan preview and approval.** `--plan` (or TUI action) shows DAG, agents, sources, time/cost estimate; `--yes` skips the preview. | P1 | Plan renders in ≤ 20 s; the approved plan hash is stored and any mid-run replan is appended to the audit log. |
| HYP-INT-04 | **Assumption register.** Every explicit assumption is recorded with statement, confidence (H/M/L), impact if wrong, and evidence or "unverified". | P0 | Register appears in the PDF appendix and JSON manifest; assumptions without evidence are flagged in the receipt. |
| HYP-INT-05 | **Engagement templates.** Market entry, competitive landscape, M&A screen, pricing strategy, risk review. | P1 | Each template pre-configures specialist roster, report outline and quality rubric weights; custom questions remain allowed. |
| HYP-INT-06 | **Scope guardrails.** Decline or reframe questions seeking personalized legal, medical, investment or tax advice; keep analysis educational and decision-support oriented. | P0 | Refusal/reframe message is clear and non-judgmental; out-of-scope requests are logged without running agents. |

### Epic B — Evidence and research

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-EVD-01 | **Evidence Store as single source of truth.** Normalise every retrieved source into an immutable `EvidenceItem` scoped to an engagement, with URL, title, publisher, retrieved timestamp, content hash, excerpt, credibility grade and license flag. | P0 | 100% of evidence used in the report exists as a store record; deleting the store makes prompt construction fail loudly. |
| HYP-EVD-02 | **Evidence contract.** Specialist and synthesis prompts consume evidence from the store by ID; the prompt contract requires citing evidence IDs for every factual or quantitative claim. | P0 | Zero-evidence runs fail fast with `RESEARCH_EMPTY`; no specialist prompt reads raw search snippets directly; citation coverage measured per run. |
| HYP-EVD-03 | **Adapter health and fallback.** Research adapters expose a health check and a deterministic fallback chain; failures are retried once then routed to the recovery matrix. | P0 | `hyperion health` reports each adapter; a down adapter never blocks a run if an equivalent source is available; all attempts logged. |
| HYP-EVD-04 | **Source credibility and freshness.** Grade sources A–D; flag stale data beyond the engagement's horizon; prefer primary sources for quantitative claims. | P0 | Reports show source grade; stale quantitative claims are disallowed or explicitly caveated; contradiction between credible sources is surfaced. |
| HYP-EVD-05 | **Deduplication and conflict detection.** Collapse near-duplicate evidence and flag contradictory evidence for the Fact Checker. | P1 | Duplicate URLs/content hashes appear once; conflict register captures competing figures with provenance. |
| HYP-EVD-06 | **Citation manifest.** Every quantitative claim maps to evidence IDs or kernel provenance, rendered as footnotes and a machine-readable manifest. | P0 | Automated check: 100% of quantitative claims have ≥ 1 provenance link; manifest exported with PDF/Markdown/JSON. |
| HYP-EVD-07 | **Vault read-back.** Relevant prior evidence and framework documents are surfaced at engagement start and reusable with an explicit provenance tag. | P1 | User can inspect and exclude prior items; prior evidence is labelled `prior:` in the manifest; vault frameworks are versioned. |

### Epic C — Orchestration and reliability

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-ORC-01 | **Dynamic DAG and adaptive replanning.** Director builds a per-question DAG and may spawn, reroute or re-tier tasks mid-run; every change is appended to the run audit log. | P0 | No two distinct questions produce a byte-identical plan; replan events visible in TUI and JSON trace. |
| HYP-ORC-02 | **Typed agent contracts.** Each of the 20 agents has a documented input/output schema and a versioned prompt contract. | P0 | Outputs fail validation → repair attempt → failure classification; no agent returns an unvalidated dict into the bus. |
| HYP-ORC-03 | **Bounded parallel sub-agents.** Specialists spawn sub-agents in parallel with configurable per-specialist caps, timeouts and shared budget. | P0 | Default max 3 concurrent sub-agents per specialist; timeout and token spend recorded per sub-agent. |
| HYP-ORC-04 | **Failure-class recovery router.** One matrix maps each failure class to retry / reroute / salvage / degrade / fail, with an explicit, auditable decision. | P0 | All existing failure paths route through the matrix; a crashed specialist with findings is never dropped; tests cover every failure class. |
| HYP-ORC-05 | **Durable checkpoints and resume.** Each step writes a checkpoint on success and failure; resume restores the DAG, ledger and evidence store without recomputing completed work. | P0 | Killing a run at any step then resuming yields the same final score ± 0.2 and zero duplicated findings. |
| HYP-ORC-06 | **Findings ledger.** Findings are append-only, engagement-scoped and content-addressed; the bus is not a sliding window; counts never silently decay. | P0 | Ledger survives restarts; duplicate finding content is rejected; TUI session reuse cannot leak dedup state across engagements. |
| HYP-ORC-07 | **Budgets and deadlines.** Per-engagement and per-agent time/token budgets; on exhaustion, degrade explicitly or stop with an actionable receipt. | P0 | Run receipt shows budget spent vs allocated; no engagement exceeds its hard wall-clock cap without notice. |
| HYP-ORC-08 | **Single task-state writer.** Task state transitions are monotonic and validated; runtime liveness lives in an `AgentRuntimeRegistry`, not in task status. | P0 | Illegal transitions raise in dev/test; journal and live task state never disagree after resume. |

### Epic D — Analytical rigor

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-ANL-01 | **Deterministic kernels are the only numeric path.** DCF, WACC, comparable multiples, unit economics (LTV/CAC/payback), break-even, market sizing (TAM/SAM/SOM), scenario/sensitivity, Porter scoring and quality scoring execute as versioned code. | P0 | Spot-check audit: 100% of financial model numbers reproduce from kernel inputs; LLM may propose assumptions, but may not compute outputs. |
| HYP-ANL-02 | **Calculation provenance.** Each kernel output stores formula, inputs, units, as-of date, source market data and kernel version. | P0 | The JSON manifest allows a third party to recompute the number; PDF footnote shows the method and key inputs. |
| HYP-ANL-03 | **Methodology library.** Framework methodology docs from `vault/frameworks/` are versioned and injected into the relevant specialist prompt at runtime. | P0 | Each specialist prompt records which framework doc versions it received; updating a framework doc changes the prompt hash. |
| HYP-ANL-04 | **Structured validation and hollowness gate.** All specialist LLM calls pass through the structured wrapper with JSON repair; recursive hollowness checks reject empty or placeholder models; no empty-model fallbacks. | P0 | 0 raw `json.loads` on specialist output; hollow artifacts retried with a targeted repair prompt; failures classified, not silently converted. |
| HYP-ANL-05 | **Scenarios and sensitivity.** Financial and market questions include base / bull / bear cases and a sensitivity table on the two most decision-relevant variables. | P1 | Report shows scenario assumptions side by side; sensitivity values recompute from kernels. |
| HYP-ANL-06 | **Contradictions and gaps are first-class.** Unresolved conflicts, missing data and low-confidence estimates are surfaced to Synthesis and the receipt rather than averaged away. | P0 | Receipt lists gaps with impact; Quality Gate rubric includes an evidence-honesty dimension. |

### Epic E — Synthesis, verification and quality

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-QUA-01 | **Reconciled synthesis.** Synthesis Lead reconciles specialist findings, weights by evidence credibility, preserves material dissent, and states a recommendation with confidence and conditions. | P0 | Every report recommends or explicitly declines to recommend with reasons; dissent and conditions appear in the executive summary or appendix. |
| HYP-QUA-02 | **Claim-level fact checking.** Fact Checker validates every quantitative claim and material qualitative claim against the Evidence Store with verdicts: supported, unsupported, contradicted. | P0 | Unsupported quantitative claims are removed, softened with explicit caveat, or block publication; verification table stored in manifest. |
| HYP-QUA-03 | **10-dimension Quality Gate.** Rubric scores report on evidence, structure, analytical depth, numerical integrity, insight, writing, visualization, citations, actionability and risk disclosure; threshold 4.0; max 3 iterations. | P0 | Each iteration logs dimension scores, weakest dimensions and revision instructions; report publishes only after passing or explicit override. |
| HYP-QUA-04 | **Publish gate and override.** Unresolved P0 verification failures block publish. An operator may override with a written reason recorded in the receipt and PDF. | P0 | No silent overrides; override count is a tracked metric; CLI exit code differentiates published vs blocked. |
| HYP-QUA-05 | **Golden benchmark and eval gate.** 25+ fixed benchmark engagements with human reference rubric; regression thresholds run in CI on every PR. | P1 | CI fails if mean score drops > 0.2, citation coverage < 100%, or completion rate drops below 95% on the benchmark. |
| HYP-QUA-06 | **Residual-risk receipt.** Every deliverable ends with limitations, unresolved gaps, source coverage and confidence summary in plain language. | P0 | Receipt is in PDF and JSON; any degraded stage is named; "no material limitations" is only allowed when checks pass. |

### Epic F — Deliverables

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-DEL-01 | **Editorial PDF.** 300 DPI PDF with cover, executive summary, numbered sections, exhibits, citations, assumption register, methodology appendix and receipt. | P0 | Zero blank pages, embedded fonts, working internal links and footnotes; visual QA sample passes on every release. |
| HYP-DEL-02 | **Data-true charts.** Every exhibit binds to evidence data or kernel output, follows Tufte principles, and names its source in the caption. No decorative charts. | P0 | Automated chart-data check confirms each series maps to an EvidenceItem or kernel result; charts render legibly at print size. |
| HYP-DEL-03 | **Multi-format export.** PDF, Markdown and JSON manifest (structured findings, citations, calculations, quality review). | P0 | All three exports share the same engagement ID and content hash; Markdown renders tables and citations acceptably. |
| HYP-DEL-04 | **Firm brand kit.** Configurable firm name, logo, palette, cover lockup and disclaimer for white-label output. | P1 | Brand kit settings apply to cover and headers without affecting readability; default warm HYPERION palette preserved when unset. |
| HYP-DEL-05 | **Executive brief.** One-page summary plus slide-ready exhibit pack derived from the same report, not rewritten. | P2 | Numbers match the parent report exactly. |
| HYP-DEL-06 | **Shareable report.** Revocable read-only web link with optional expiry. | P2 | Link access logged; revocation immediate; no evidence store internals exposed. |

### Epic G — Experience and workspace

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| HYP-UX-01 | **CLI parity.** `consult`, `resume`, `export`, `providers`, `vault`, `health` cover the full lifecycle non-interactively with machine-readable output flags. | P0 | Every CLI command supports `--json` where applicable; exit codes documented; piped use never hangs. |
| HYP-UX-02 | **TUI live command centre.** Live stage grid, agent status, findings stream, budget meters, cancel and resume. Idle costs zero repaints; reduced-motion mode honoured. | P0 | TUI reflects real engine state, never simulated timers; `--reduced-motion` disables sweeps/spinners; no ghost completions. |
| HYP-UX-03 | **Honest progress.** The interface shows the true stage, elapsed time, an ETA range, budget burn and any blocked reason. | P0 | ETA range widens when uncertainty is high; a stalled stage shows a diagnostic instead of an indefinite spinner. |
| HYP-UX-04 | **Web workspace (beta).** Engagement library, live run view, report reader with evidence sidebar, evidence search and prior-report compare. | P1 | A user can open any engagement, read the report, click a citation to its source, and resume a failed run. |
| HYP-UX-05 | **Re-run with fresh evidence.** Re-run an engagement preserving brief and assumptions, pulling new sources and marking what changed. | P2 | Diff view lists changed evidence and changed conclusions. |
| HYP-UX-06 | **First-run diagnostics.** `hyperion health` validates keys, providers, data adapters, vault, fonts, disk space and report dependencies with actionable fixes. | P0 | A new machine can reach a green health check in ≤ 10 minutes following printed instructions. |

### Epic H — Platform and operations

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
- **Typography and palette:** warm editorial palette (ivory, charcoal, terracotta, sage) defined in `ARCHITECTURE.md` §7 — no default blue/purple "AI" gradients.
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

## 13. Commercial Model

> [!NOTE]
> Packaging below is proposed for validation during the pilot. Prices are intentionally omitted until 20 pilot engagements establish willingness to pay.

| Tier | Who it is for | Proposed offer | Core value |
|---|---|---|---|
| **Explorer** | Individuals, students, tinkerers | Local CLI/TUI, bring your own provider keys, core templates, standard PDF | Experience the engine at $0 marginal cost |
| **Professional** | Independent consultants, analysts, founders | Brand kit, web workspace, engagement library, saved templates, priority provider routing, usage credits | Client-ready, white-labelled work in an afternoon |
| **Firm** | Boutiques, PE/VC funds, corporate strategy teams | Multi-seat shared vault, custom templates and rubrics, API, SSO, dedicated support, custom source packs | Leverage the whole firm's knowledge |

**Packaging principles:** charge for trust and workflow (brand kit, evidence export, audit trail, collaboration), not for hiding citations. Free-tier LLM access remains a first-class path. Usage credits cover paid-key fallback when a user chooses it.

---

## 14. Release Plan and Milestones

```mermaid
gantt
    title HYPERION v1.0 delivery plan
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Foundation
    M0 Evidence + environment integrity   :active, m0, 2027-01-05, 28d
    section Reliability
    M1 Bulletproof runs + checkpoints      :m1, after m0, 28d
    section Rigor
    M2 Kernels + structured output         :m2, after m1, 28d
    section Product
    M3 Workspace beta + design polish      :m3, after m2, 28d
    section Launch
    M4 Golden evals + GA v1.0              :m4, after m3, 14d
```

| Milestone | Scope (requirements) | Exit criteria |
|---|---|---|
| **M0 — Evidence foundation** (weeks 1–4) | HYP-EVD-01/02/03/04/06, HYP-PLT-03/04, HYP-INT-01/02/06, env integrity fixes | Zero evidence-less prompts; citations enforced; CI green on `main`; `hyperion health` green reproducible install |
| **M1 — Bulletproof runs** (weeks 5–8) | HYP-ORC-01→08, HYP-INT-03/04, HYP-QUA-06, HYP-UX-01/03/06 | Kill-and-resume test passes at every stage; 95% completion on a 20-run smoke set; failure-class tests cover every class |
| **M2 — Analytical rigor** (weeks 9–12) | HYP-ANL-01→06, HYP-QUA-01/02/03/04, HYP-DEL-01→03 | Kernel spot-check audit passes; unsupported quantitative claims = 0; quality rubric score ≥ 4.0 mean on internal set |
| **M3 — Workspace beta** (weeks 13–16) | HYP-UX-02/04, HYP-DEL-04, HYP-EVD-05/07, HYP-INT-05, HYP-ANL-05, HYP-QUA-05 | Web reader shows citations and receipt; 25-engagement golden benchmark running in CI; TUI reduced-motion and idle checks passed |
| **M4 — GA v1.0** (weeks 17–18) | All remaining P0; P1 exceptions triaged; documentation updated; pilot readout | All v1.0 targets in §4 met or explicitly waived with a decision-log entry; pilot NPS and quality rating collected |

**Team assumptions:** 1–2 senior engineers, 1 product/research lead, access to a reviewer who can blind-score reports. If capacity is smaller, protect M0–M2 and ship M3 as a CLI-reader-only beta.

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
| Q1 | Is v1.0 local-first only, or does the web workspace ship hosted? What is the data-retention policy for hosted evidence? | Founder + Eng | M3 kickoff |
| Q2 | Which pricing model wins: subscription + credits, per-engagement, or firm licence? | Founder | M4 |
| Q3 | Do we accept paid provider keys as a first-class "quality mode" in v1.0? | Product + Eng | M0 |
| Q4 | How much vault content can be shared across a firm tier without leaking client-confidential material? | Product + Legal | M3 |
| Q5 | Which 2–3 verticals anchor the golden benchmark (e.g., SaaS market entry, healthcare M&A, D2C pricing)? | Research | M2 |
| Q6 | What is the human escalation path if the Quality Gate fails after 3 iterations? | Product | M2 |

### Decision log

| Date | Decision | Rationale |
|---|---|---|
| 2026-07 | Warm editorial palette; no blue/purple AI gradients | Premium, distinctive, print-first identity |
| 2026-07 | Free-tier LLM providers as the default stack | $0 marginal cost; frictionless adoption |
| 2026-09 | Evidence Store as single source of truth; agents are stateless transforms | Unifies recovery, citations, and prompt grounding |
| 2026-09 | Deterministic kernels own all arithmetic | Trust and reproducibility cannot depend on generation |
| 2026-12 | v1.0 is defined as a trust release | Prototype proved orchestration; audits exposed trust gaps |

---

## 17. Appendices

### Appendix A — Glossary

| Term | Definition |
|---|---|
| **Engagement** | One consulting question and all its work, evidence, findings and outputs. |
| **Evidence Store** | Immutable, engagement-scoped record of every source and excerpt used. |
| **Findings Ledger** | Append-only store of typed specialist outputs. |
| **DAG** | The per-engagement directed acyclic graph of tasks, dependencies and agents. |
| **Kernel** | Deterministic code implementing an analytical method (e.g., DCF, WACC). |
| **Wait gate** | Predictive rate-limit scheduler that delays or reroutes LLM calls before a 429 occurs. |
| **Quality Gate** | 10-dimension rubric with threshold and revision loop before publication. |
| **Receipt** | Plain-language disclosure of gaps, degraded stages, overrides and confidence shipped with every report. |
| **Golden benchmark** | Fixed set of reference engagements used to detect quality regressions in CI. |

### Appendix B — Reference documents

- `README.md` — quick start, agent roster, providers and data sources.
- `ARCHITECTURE.md` — production architecture, agent specs, report and TUI standards.
- `docs/DESIGN.md` — TUI design notes and code map.
- `HANDOFF_20260904_DEEP_SESSION.md` — verified audit findings and proprietary fix programme.
- `TBD_LATER.md` — P0–P7 remediation programme and live-wiring status.
- `PROBLEMS_REFERENCE.md` — current defect catalogue.

### Appendix C — Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Founder / CEO | | ☐ Approve ☐ Revise | |
| Head of Research | | ☐ Approve ☐ Revise | |
| Engineering Lead | | ☐ Approve ☐ Revise | |

---

<div align="center">
<sub>HYPERION PRD v1.0 · Draft for review · 28 December 2026 · Proprietary © HYPERION Consulting</sub>
</div>

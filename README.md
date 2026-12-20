# ProposalAI — Multi-Agent Proposal Automation with Human-in-the-Loop

**System Analyst & Developer** · Undergraduate thesis, Informatics Engineering, Universitas Esa Unggul · Jun–Aug 2026

| | |
|---|---|
| **Role** | Sole analyst and developer |
| **Client context** | A management consulting firm (anonymized as *PT XYZ*) serving state-owned enterprises, government agencies, and corporations |
| **Analysis methods** | Non-participant observation · Semi-structured interviews with consultants and unit head · Document study of historical RFPs, proposals, budget templates, and pitch decks |
| **Scope** | 18 functional and 7 non-functional requirements · 8 AI agents · 17 domain tables · 8 test scenarios |
| **Result** | One proposal package drafted in about 43 minutes instead of 3–5 working days · budget calculations with zero difference from manual checks · SUS usability score 75.5 (Good) |
| **Stack** | Laravel 11 · MariaDB · Python (document parsing) · LLMs via OpenRouter · Tailwind CSS |

> This repository is a **case study** of my thesis. The firm, its clients, and its data are anonymized. Source code is kept private because the system was built around the firm's internal rates and templates.

## Documentation

This README is the summary. The full analysis and design documents are in `docs/`:

| # | Document | Contents |
|---|---|---|
| 01 | [Business Requirements (BRD)](docs/01-BRD.md) | Background, problems, objectives and success measures, stakeholders, scope, 17 business rules |
| 02 | [Functional Specification (FSD)](docs/02-FSD.md) | 18 functional requirements with acceptance criteria, 7 non-functional requirements, role permissions, requirements traceability matrix |
| 03 | [Business Process](docs/03-process.md) | As-is and to-be process, gap analysis, client cycle |
| 04 | [System Design](docs/04-system-design.md) | Use cases with 3 specifications, architecture, sequence and class diagrams, ERD, data dictionary |
| 05 | [Testing & Evaluation](docs/05-testing.md) | 8 test scenarios with detailed results and the next test cycle |

---

## Problem

For every tender, one consultant at PT XYZ produced three linked documents alone and in sequence: a **Technical Proposal** (Word), a **Budget / RAB** (Excel), and a **Pitch Deck** (PowerPoint). Head of Division approval came only at the very end.

![As-is activity diagram](docs/activity-as-is.png)

Observation, interviews, and document study surfaced six problems:

| # | Problem | Impact |
|---|---|---|
| M-01 | One consultant writes all three documents in sequence | 3–5 working days per package; the firm can respond to fewer tenders |
| M-02 | Man-days, duration, and costs in the proposal drift from the budget sheet, with no cross-check | Repeated revisions; risk of sending inconsistent numbers to a client |
| M-03 | Constant switching between narrative writing, numeric budgeting, and visual slides | Lower productivity and more errors per switch |
| M-04 | No shared template; every consultant writes and formats differently | Uneven proposal quality across projects |
| M-05 | Revisions live in local files with no history | No audit trail; better versions get lost |
| M-06 | Methodology and pricing knowledge sits in senior consultants' heads | Knowledge leaves when people leave |

The root cause was structural, not personal: one person held the whole workload, there was no consistency check between documents, and three disconnected tools forced every change to be copied by hand.

---

## Requirements

Requirements came from the three elicitation activities above. Interviews were recorded, transcribed, and coded with thematic analysis.

### Functional (18)

| Area | Requirements |
|---|---|
| Input & analysis | F-01 Upload and parse RFP/KAK (PDF, DOCX) · F-02 Extract scope, deliverables, duration, budget ceiling, staffing needs |
| Document generation | F-03 Methodology outline · F-04 Budget (RAB) calculation · F-05 Proposal narrative · F-06 Pitch deck outline |
| Quality & control | F-07 Cross-document consistency check · F-08 Review and approval at each step (HITL) · F-10 Revision and decision log · F-16 Head of Division approval; authors cannot approve their own proposal |
| Pricing | F-11 Three pricing schemes (target margin, fit client budget, AI recommendation) with deterministic tax calculation · F-12 Internal RAB (full detail) and external RAB (grossed-up) with identical totals |
| Output | F-09 Export Proposal (DOCX), RAB (XLSX with formulas), Pitch Deck (PPTX) |
| Client management (CRM) | F-13 Client and contact data · F-14 Pre-RFP approach notes using 5W1H · F-15 Win/loss outcome with reasons, plus dashboard |
| Access | F-17 Admin-only user management, no self-registration · F-18 Deactivated accounts cannot log in; accounts with history are deactivated, not deleted |

### Non-functional (7)

| # | Requirement | Target |
|---|---|---|
| NF-01 | Time efficiency | Draft package in under 1 hour (baseline 3–5 days) |
| NF-02 | Output consistency | Under 5% mismatch in shared data across the three documents |
| NF-03 | Ease of use | SUS score of at least 70 from consultants |
| NF-04 | Traceability | Every AI output and document change logged and viewable |
| NF-05 | Prototype reliability | 0 critical errors across 5 test sessions |
| NF-06 | Human control | No document exported without explicit approval |
| NF-07 | Modularity | Each agent replaceable without touching the others |

---

## System Design

### To-be process

![Pipeline](docs/pipeline.png)

The work that one consultant used to do alone is split across specialized agents. The consultant becomes the reviewer at every step, and the Head of Division gives final approval.

| As-is | To-be |
|---|---|
| One consultant writes three documents in sequence | Eight agents draft; the consultant reviews each step |
| Numbers retyped between Word, Excel, and PowerPoint | Every number computed once and stored in a shared context |
| Inconsistencies found at final review, or by the client | A validation agent cross-checks all three documents first |
| Approval by email, no record | Approval inside the system; every decision logged |

Formal UML models from the thesis: [system flowchart](docs/system-flowchart.png) · [use case diagram](docs/usecase.png) · [to-be activity diagram](docs/activity-to-be.png).

### Architecture

![Three-layer architecture](docs/architecture-3-layer.png)

| Agent | Responsibility |
|---|---|
| Document Analyst | Extracts key entities from the RFP/KAK into structured JSON |
| Methodology Planner | Builds phases, activities, durations, and deliverables |
| Technique Completion | Suggests complementary techniques when a consultant adds one manually |
| Financial / Budgeting | Derives activities and man-days per role from the methodology |
| Pricing Recommendation | Suggests a price with a written justification |
| Proposal Writer | Writes the proposal narrative from the shared context |
| Pitch Deck Composer | Turns the approved proposal into a slide outline |
| Consistency & Validation | Cross-checks man-days, cost, duration, and deliverable names across documents |

A ninth component, the **HITL Orchestrator**, is ordinary Laravel controller logic rather than an AI agent. It moves the proposal between steps and records every decision. See the [multi-agent architecture diagram](docs/multi-agent-architecture.png) and the [ERD](docs/erd.png) (17 domain tables).

### Key design decisions

**1. AI reasons, the program calculates.**
Language models do not guarantee correct arithmetic, and a budget is a binding financial document. So the AI only proposes activities, man-days, and a price with its reasoning. Every calculation (rate × man-days, subtotals, overhead, tax base, 11% VAT, 2% withholding tax Art. 23, discounts) runs in deterministic PHP classes. The same input always gives the same, auditable result.

**2. Human review at every step, not only at the end.**
A consultant reviews and can edit the output of each of the seven steps before the next agent starts. An error in the methodology is fixed before it spreads into the budget, proposal, and deck. Final approval belongs to the Head of Division, and the system blocks authors from approving their own work (separation of duties).

**3. One shared context as the single source of truth.**
Man-days, total cost, and phase durations are computed once and stored in MariaDB. Every later agent reads those values and never recalculates them, so consistency comes from the data flow itself rather than from careful copying.

**4. Model-agnostic LLM gateway.**
All agents call models through OpenRouter, so the firm is not locked into one AI provider and can switch models per agent.

**5. Internal and external budgets from one calculation.**
The internal RAB shows full cost detail for management. The external RAB shows grossed-up prices for the client. Both come from the same calculation and are tested to have identical totals.

**6. CRM that feeds decisions, not just records.**
Consultants log pre-RFP approaches with a 5W1H framework and record every outcome as won or lost with a reason. The dashboard shows win rate and the main loss reasons. If most losses are about price, management can revisit the margin policy in the pricing module. See the [CRM cycle](docs/crm-cycle.png).

---

## Features

- **7-step wizard:** extraction → methodology → pricing scheme → budget → proposal → pitch deck → summary
- **Three pricing schemes**, each with a full deterministic breakdown, including taxes
- **Export** to DOCX, XLSX (with live formulas), and PPTX
- **Revision and decision log** for every step
- **Role-based access** for Consultant, Head of Division, and Admin
- **Client management** with 5W1H approach notes and a win/loss dashboard
- **Knowledge base** with keyword and metadata search

![Pricing scheme screen](docs/screenshot-pricing-scheme.png)

---

## Results

The prototype was built with the Prototype Model: requirements, first build, evaluation by consultants on anonymized real RFPs, refinement, then formal testing.

| # | Test | Success criterion | Result |
|---|---|---|---|
| S-01 | Black-box test per agent | All cases pass | 24/24 (100%) |
| S-02 | End-to-end, normal flow | No critical error | Passed; about 42 min 40 s per full package |
| S-03 | End-to-end, edit at a checkpoint | Edits carry into later steps | Passed |
| S-04 | End-to-end, Head of Division rejects | Revision loop works | Passed |
| S-05 | Budget calculation accuracy | Zero difference from manual calculation | 0 difference on every component |
| S-06 | Cross-document consistency | Shared data matches across documents | 90% overall (total cost 100%, man-days 93%, phase durations 90%, deliverable names 71%) |
| S-07 | Access control | Correct response per role | All passed (e.g., 403 when a consultant approves own proposal) |
| S-08 | Usability (SUS) | Score of at least 70 | 75.5, "Good", from 5 consultants |

**Impact:**
- Drafting time fell from 3–5 working days to under an hour per package. The manual baseline comes from interviews, so this comparison is indicative.
- Every budget figure matched manual calculation exactly, which validated the "AI reasons, program calculates" decision.
- All numeric data was highly consistent across documents. Most remaining mismatches were wording differences in deliverable names on the pitch deck. This sits above the original 5% mismatch target (NF-02) and is the main item for the next iteration.
- All consultants who tested the system said it reduced their workload, and none objected to the step-by-step review.

### Limitations and next steps

- Usability was tested with a small group of consultants from one firm.
- Semantic search (vector database and RAG) was designed but not yet enabled. Enabling it would let agents learn from previously approved proposals.
- Testing ran in a local environment, not under concurrent production load.
- Output quality depends on the model chosen through the gateway.

---

## My Role

I was the **sole analyst and developer**, from problem discovery to evaluation.

**Analysis**
1. **Process analysis.** Observed the proposal workflow and mapped the as-is process, measuring durations and points where data was copied between documents.
2. **Requirements elicitation.** Interviewed consultants and the unit head, studied historical RFPs, proposals, budget templates, and decks, and turned the findings into 18 functional and 7 non-functional requirements.
3. **Process redesign.** Decomposed one consultant's job into specialized steps with a human checkpoint after each, plus tiered approval with separation of duties.

**Design**

4. **System modeling.** Produced use case, activity (as-is and to-be), sequence, and class diagrams, the system flowchart, and an ERD of 17 domain tables.
5. **Architecture.** Designed the three-layer architecture, the eight-agent pipeline, the shared-context data flow, and the split between AI reasoning and deterministic calculation.
6. **Business rules.** Defined the three pricing schemes, the tax and overhead calculation, the internal/external budget split, and the CRM outcome logic.

**Delivery & evaluation**

7. **Development.** Built the full application in Laravel 11, with Python document parsing, queued agent calls, and DOCX/XLSX/PPTX export.
8. **Testing.** Designed and ran eight test scenarios, from black-box tests per agent to a System Usability Scale evaluation with consultants.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Laravel 11 (PHP 8.2), Laravel Queue |
| Database | MariaDB 10.4 |
| Frontend | HTML5, Tailwind CSS, JavaScript |
| AI | LLMs via OpenRouter (model-agnostic gateway) |
| Document parsing | Python 3.11 (pdfplumber, python-docx) |
| Export | PhpWord, PhpSpreadsheet, PHPPresentation |
| Testing | Postman (API), black-box and end-to-end scenarios, SUS questionnaire |

---

*Case study by Devina Dewi Faustina Basam · [Portfolio](https://pinpinpinaaaaaa.github.io/portfolio/)*

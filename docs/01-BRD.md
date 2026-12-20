# 01 · Business Requirements Document (BRD)

**Project:** ProposalAI, multi-agent proposal automation with human-in-the-loop
**Organization:** PT XYZ, a management consulting firm (anonymized)
**Author:** Devina Dewi Faustina Basam, System Analyst & Developer
**Source:** Undergraduate thesis, Universitas Esa Unggul, 2026

---

## 1. Background

PT XYZ answers tenders from state-owned enterprises, government agencies, and corporations. Every tender needs three linked documents:

| Document | Tool today | Content |
|---|---|---|
| Technical Proposal | Microsoft Word | Approach, methodology, team, schedule |
| Budget (RAB) | Microsoft Excel | Man-days per expert, rates, operating costs, taxes |
| Pitch Deck | Microsoft PowerPoint | Summary of proposal and budget for the client presentation |

One consultant produces all three alone and in sequence, then sends them to the Head of Division for approval. One package takes **3–5 working days**.

## 2. Business problems

| # | Problem | Root cause category |
|---|---|---|
| M-01 | One consultant writes all three documents in sequence, creating a bottleneck | Structural |
| M-02 | Numbers in the proposal drift from the budget, with no cross-check | Procedural |
| M-03 | Switching between narrative, numeric, and visual work lowers productivity | Structural |
| M-04 | No shared template, so quality and format vary by consultant | Procedural |
| M-05 | Revisions live in local files with no history or audit trail | Technological |
| M-06 | Methodology, pricing, and client knowledge sit in individuals' heads | Structural |

**Root cause:** no decomposition of work, no consistency check between documents, and three disconnected tools that force every change to be copied by hand.

## 3. Business objectives and success measures

| # | Objective | Success measure |
|---|---|---|
| BO-1 | Remove the single-consultant bottleneck | A full draft package (proposal, budget, deck) in under 1 hour, against a 3–5 day baseline |
| BO-2 | Produce all three documents from one RFP/KAK input, consistently | Under 5% mismatch in shared data (man-days, cost, duration, deliverables) |
| BO-3 | Keep humans accountable for every output | No document exported without consultant review at each step and Head of Division approval |
| BO-4 | Make the system easy for non-technical consultants | System Usability Scale (SUS) score of at least 70 |
| BO-5 | Keep client and pricing knowledge in the organization | Every approach and proposal outcome recorded in the system with a reason |

## 4. Stakeholders

| Stakeholder | Role | Interest / need | System user? |
|---|---|---|---|
| Consultant (project lead) | Drafts proposals; primary user | Faster drafting, fewer errors, control over AI output | Yes |
| Head of Division | Approves proposals before they go to clients | Accountability, consistent quality, no self-approval | Yes |
| Admin | Manages users and standard expert rates | Controlled access, correct rate data | Yes |
| Unit head / management | Sponsor; owns pricing policy | Faster tender response, win/loss insight, margin control | Indirectly (dashboard) |
| Client | Receives proposal and external budget | Clear, consistent documents; no internal margin exposed | No |
| LLM provider (via OpenRouter) | External AI service | Stable API access; replaceable | External dependency |

## 5. Scope

**In scope**

- Upload and parse RFP/KAK documents (PDF, DOCX)
- Eight AI agents that draft the methodology, budget activities, price recommendation, proposal narrative, and pitch deck, and check consistency
- Step-by-step human review (7 checkpoints) and Head of Division approval
- Three pricing schemes with deterministic tax calculation, and internal and external budgets
- Export to DOCX, XLSX, and PPTX
- Client management: contacts, pre-RFP approach notes (5W1H), and win/loss outcomes with a dashboard
- User management with three roles

**Out of scope**

- Final, legally binding contracts. Outputs are editable drafts that need human approval.
- Training AI models. The system uses existing LLMs through prompt engineering.
- Semantic search and retrieval-augmented generation (RAG). The knowledge base uses keyword and metadata search only.
- Online deployment, advanced cybersecurity, and auto-scaling. The prototype runs locally.
- Automatic colour themes extracted from client logos.

## 6. Business rules

| # | Rule |
|---|---|
| BR-01 | The AI never performs budget arithmetic. All calculations run in program code. |
| BR-02 | Budget calculation follows a fixed order: base cost (rate × man-days + operating costs) → overhead 5% → tax base (DPP), including margin or discount per scheme → VAT 11% → withholding tax Art. 23 2% → internal deduction 6% → final contract value and net receipt. |
| BR-03 | Rate parameters (VAT, withholding tax, overhead, deduction) are stored as configuration, not in code. |
| BR-04 | Three pricing schemes are available: **A** target margin, **B** fit to the client's budget ceiling (calculated backwards), **C** AI-recommended price. Scheme C must be reviewed by the consultant. Switching schemes triggers a full recalculation. |
| BR-05 | Every calculation produces an internal budget (full detail including overhead, margin, deductions) and an external budget (grossed-up unit prices). Both totals must be identical; otherwise the document is flagged and the process stops. |
| BR-06 | A budget above the client's budget ceiling triggers a warning to the consultant. |
| BR-07 | Agents that write text (proposal, pitch deck) take every number from the shared context and never recalculate. |
| BR-08 | Each of the seven wizard steps needs consultant approval before the next starts. The wizard stage never moves backwards. |
| BR-09 | No document is exported before the Head of Division approves it. |
| BR-10 | The author of a proposal cannot approve it. |
| BR-11 | A rejection must include notes and returns the proposal to the consultant for revision and resubmission. |
| BR-12 | Every budget change is logged with the user, the action, and a data snapshot. |
| BR-13 | Every proposal has exactly one outcome record: pending, won, or lost, with a reason. Recording the outcome also updates the related approach status. |
| BR-14 | Only the Admin creates accounts and assigns roles; there is no self-registration. |
| BR-15 | Accounts with related data are deactivated, never deleted. Deactivated accounts cannot log in, and the login error does not reveal whether an account exists or is inactive. |
| BR-16 | An Admin cannot deactivate their own account. |
| BR-17 | Only the Admin maintains standard expert rates, each with an effective date. |

## 7. Assumptions and constraints

- All client data used in development and testing is anonymized or simulated.
- The manual 3–5 day baseline comes from interviews, not from controlled measurement.
- Output quality depends on the LLM selected through the gateway.
- Tax rates reflect the rules applied in the firm's 2026 budget templates and are configurable.

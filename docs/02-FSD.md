# 02 · Functional Specification Document (FSD)

This document turns the business needs in the [BRD](01-BRD.md) into testable system requirements, and traces each one to the problem it solves and the test that verifies it.

---

## 1. Functional requirements

| ID | Requirement | Acceptance criteria | Implemented by |
|---|---|---|---|
| F-01 | Upload and parse RFP/KAK | Accepts PDF and DOCX; stores parsed text; rejects other formats or oversized files with a message | Python parser (pdfplumber, python-docx), `rfp_documents` |
| F-02 | Extract key information | Returns scope, deliverables, duration, client budget ceiling, staffing needs, and constraints as valid JSON | Document Analyst agent |
| F-03 | Draft the methodology | Produces phases, activities, durations, and deliverables; suggests complementary techniques when a consultant adds one | Methodology Planner, Technique Completion agents |
| F-04 | Calculate the budget (RAB) | Derives activities and man-days per role; totals computed by program from standard rates | Financial agent + `RabCalculator` |
| F-05 | Write the proposal narrative | Follows the firm's template; every number comes from the shared context | Proposal Writer agent + PhpWord |
| F-06 | Outline the pitch deck | Executive summary, methodology, budget, and timeline slides consistent with the proposal | Pitch Deck Composer agent + PHPPresentation |
| F-07 | Check consistency across documents | Flags mismatched man-days, durations, costs, or deliverable names, with location and suggested fix | Consistency & Validation agent |
| F-08 | Review at each step (HITL) | Consultant can view, edit, and approve each step; edits carry into later steps | HITL Orchestrator (Laravel controller) |
| F-09 | Export documents | Proposal as DOCX, budget as XLSX with live formulas, deck as PPTX; only after final approval | PhpWord, PhpSpreadsheet, PHPPresentation |
| F-10 | Log revisions and decisions | Every review decision, revision instruction, and budget change is stored with user and time | `hitl_sessions`, `revision_logs`, `rab_change_logs` |
| F-11 | Pricing schemes | Schemes A, B, and C available; tax base, VAT 11%, withholding tax 2%, overhead, and deductions computed by program | `PricingSchemeCalculator` + Pricing Recommendation agent |
| F-12 | Internal and external budgets | Both versions generated from one calculation with identical totals | `PricingSchemeCalculator`, `rab_documents` |
| F-13 | Manage client data | Clients, multiple contacts with exactly one primary contact, and work history | `clients`, `client_contacts`, `client_work_histories` |
| F-14 | Record pre-RFP approaches (5W1H) | What, why, who, when, where, how, plus status | `client_approaches` |
| F-15 | Track outcomes and dashboard | Won/lost/pending with reason, feedback, contract value; dashboard shows win rate and loss reasons | `proposal_outcomes`, dashboard |
| F-16 | Tiered approval | Head of Division approves or rejects with notes; author cannot approve own proposal | HITL controller + role guard |
| F-17 | User management | Admin-only: create accounts, assign roles, deactivate; no self-registration | `UserManagementController` + admin middleware |
| F-18 | Block inactive accounts | Inactive accounts cannot log in; accounts with history are deactivated, not deleted | `users.is_active`, login request validation |

## 2. Non-functional requirements

| ID | Requirement | Target |
|---|---|---|
| NF-01 | Time efficiency | Full draft package in under 1 hour (baseline 3–5 working days) |
| NF-02 | Output consistency | Under 5% mismatch in shared numeric data across the three documents |
| NF-03 | Ease of use | Average SUS score of at least 70 from consultants |
| NF-04 | Traceability | Every AI output and document change stored and viewable |
| NF-05 | Prototype reliability | 0 critical errors across test sessions |
| NF-06 | Human control | No document exported without explicit approval |
| NF-07 | Modularity | Each agent is an independent class that can be changed or replaced without affecting the others |

## 3. Roles and permissions

Permissions follow the use case diagram. A dash means the role has no access to that function.

| Function | Consultant | Head of Division | Admin |
|---|---|---|---|
| Manage clients, contacts, approaches | ✅ | — | — |
| Upload RFP/KAK and run the wizard | ✅ | — | — |
| Approve each wizard step | ✅ | — | — |
| Submit proposal for approval | ✅ | — | — |
| Approve or reject a proposal | ❌ (403 on own proposal) | ✅ | — |
| Export approved documents | ✅ | — | — |
| Record proposal outcome | ✅ | — | — |
| View outcome dashboard | ✅ | ✅ | — |
| Manage standard expert rates | ❌ (403) | — | ✅ |
| Manage user accounts | — | — | ✅ (cannot deactivate self) |

## 4. Requirements Traceability Matrix (RTM)

Each requirement is traced back to the business problem it addresses and forward to the test that verifies it. Test scenarios are described in [05-testing.md](05-testing.md).

| Requirement | Solves problem | Verified by | Status |
|---|---|---|---|
| F-01 Upload and parse | M-01 | S-01, S-02 | ✅ Verified |
| F-02 Extract key information | M-01 | S-01 | ✅ Verified |
| F-03 Draft methodology | M-01, M-06 | S-01, S-03 | ✅ Verified |
| F-04 Calculate budget | M-02 | S-01, S-05 | ✅ Verified |
| F-05 Proposal narrative | M-01, M-04 | S-01, S-02 | ✅ Verified |
| F-06 Pitch deck outline | M-01, M-03 | S-01, S-02 | ✅ Verified |
| F-07 Consistency check | M-02 | S-01, S-06 | ✅ Verified |
| F-08 Review at each step | M-02, M-05 | S-03 | ✅ Verified |
| F-09 Export | M-03 | S-02 | ✅ Verified |
| F-10 Revision log | M-05 | S-03, S-04 (decisions recorded during the runs) | ⚠️ Verified indirectly |
| F-11 Pricing schemes | M-02 | S-05 | ✅ Verified |
| F-12 Internal and external budgets | M-02 | S-05 | ✅ Verified |
| F-13 Client data | M-06 | Implementation review only | ⚠️ No dedicated test |
| F-14 Approach notes (5W1H) | M-06 | Implementation review only | ⚠️ No dedicated test |
| F-15 Outcomes and dashboard | M-06 | Implementation review only | ⚠️ No dedicated test |
| F-16 Tiered approval | M-05 | S-04, S-07 | ✅ Verified |
| F-17 User management | Access control | S-07 | ✅ Verified |
| F-18 Block inactive accounts | Access control | S-07 | ✅ Verified |
| NF-01 Time efficiency | M-01 | S-02 (average 42 min 40 s) | ✅ Met |
| NF-02 Consistency | M-02 | S-06 (10% mismatch) | ❌ Not met; numeric totals 100% consistent, gaps are naming |
| NF-03 Ease of use | Adoption | S-08 (SUS 75.5) | ✅ Met |
| NF-04 Traceability | M-05 | S-03, S-04 | ⚠️ Verified indirectly |
| NF-05 Reliability | — | S-02 to S-04 (no critical errors) | ✅ Met |
| NF-06 Human control | BO-3 | S-04, S-07 | ✅ Met |
| NF-07 Modularity | — | Design review (one class per agent on a shared `BaseAgent`) | ✅ Met by design |

**Gaps found through the RTM:** the CRM requirements (F-13 to F-15) have no dedicated test scenario, and NF-02 missed its 5% target. Both are the first items for the next test cycle.

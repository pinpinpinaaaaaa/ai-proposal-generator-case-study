# 04 · System Design

## 1. Use cases

![Use case diagram](usecase.png)

| Actor | Use cases |
|---|---|
| Consultant | Manage client data · Record approach (extends Manage client data) · Upload RFP/KAK · Run drafting wizard (includes Choose pricing scheme, Build budget, Review each checkpoint) · Submit to Head of Division (extends Run wizard, only after every checkpoint is approved) · View outcome dashboard · Export documents |
| Head of Division | Approve or reject proposal (includes Review proposal) · View dashboard |
| Admin | Manage users · Manage standard expert rates |

### UC-01 · Draft a proposal with the wizard

| | |
|---|---|
| **Actor** | Consultant |
| **Precondition** | Consultant is logged in; RFP/KAK file is available |
| **Trigger** | Consultant starts a new proposal |
| **Related** | F-01 to F-12 · BR-01 to BR-08 |

**Main flow**
1. Consultant uploads the RFP/KAK (PDF or DOCX) and links it to a client.
2. System parses the file and runs the Document Analyst agent.
3. Consultant reviews the extraction, edits if needed, and approves.
4. System runs the Methodology Planner. Consultant reviews, adds techniques if needed, and approves.
5. Consultant selects pricing scheme A, B, or C. System calculates all figures. Consultant approves.
6. System runs the Financial agent and computes the internal and external budgets. Consultant reviews and approves.
7. System runs the Proposal Writer. Consultant reviews and approves.
8. System runs the Pitch Deck Composer. Consultant reviews and approves.
9. System runs the Consistency & Validation agent and shows the summary.
10. Consultant submits the proposal to the Head of Division.

**Alternative flows**
- **3a. File invalid:** wrong format or too large → system rejects the upload with a message.
- **4a. Consultant adds a technique:** the Technique Completion agent suggests complementary techniques.
- **5a. Scheme C:** the Pricing Recommendation agent suggests a price with justification; the consultant must accept it before calculation.
- **5b. Consultant switches scheme:** system recalculates everything from scratch.
- **6a. Budget exceeds the client's ceiling:** system shows a warning.
- **9a. Inconsistency found:** system flags the location and suggests a fix; the consultant corrects it before submitting.
- **Any step: Consultant edits output:** edits are saved and used by every later step.

**Postcondition:** proposal status is *review*, waiting for the Head of Division.

### UC-02 · Approve or reject a proposal

| | |
|---|---|
| **Actor** | Head of Division |
| **Precondition** | Proposal is in *review* and was not authored by this user |
| **Related** | F-16 · BR-09 to BR-11 |

**Main flow**
1. Head of Division opens the proposal from the approval panel.
2. System shows the proposal, both budgets, the deck, and the consistency summary.
3. Head of Division approves.
4. System records the decision and unlocks export.

**Alternative flows**
- **3a. Reject:** Head of Division enters mandatory notes → proposal returns to the consultant → consultant revises and resubmits (back to UC-01, step 10).
- **Exception: author tries to approve own proposal:** system returns 403 Forbidden.

**Postcondition:** proposal is *approved* and ready for export, or returned with notes.

### UC-03 · Record a proposal outcome

| | |
|---|---|
| **Actor** | Consultant |
| **Precondition** | Proposal has been sent to the client |
| **Related** | F-15 · BR-13 |

**Main flow**
1. User opens the proposal and selects *Record outcome*.
2. User selects *won* or *lost* and enters the reason, client feedback, and contract value if won.
3. System saves the single outcome record for that proposal.
4. System updates the related pre-RFP approach status to *won* or *lost*.
5. Dashboard updates the win rate and the loss-reason summary.

**Postcondition:** the client cycle for that tender is closed and available for analysis.

## 2. Architecture

![Three-layer architecture](architecture-3-layer.png)

| Layer | Components |
|---|---|
| Presentation | Web UI in HTML, Tailwind CSS, and JavaScript: dashboard, CRM, upload, wizard, review and approval panels, export |
| Application & AI | Laravel 11 controllers and services, eight agent classes on a shared `BaseAgent`, queued agent calls, `PricingSchemeCalculator`, `RabCalculator`, Python parsing called from Laravel, LLM access through OpenRouter |
| Data | MariaDB 10.4: 17 domain tables plus 8 Laravel framework tables |

![Multi-agent architecture](multi-agent-architecture.png)

## 3. Interaction design

**Normal flow:** consultant → wizard → agents → shared context → consultant review → Head of Division → export.

![Sequence diagram, normal flow](sequence-normal.png)

**Partial revision and approval:** a consultant edits one step, later steps reuse the edited data, and the Head of Division approves or rejects.

![Sequence diagram, revision and approval](sequence-revision-approval.png)

## 4. Class structure

![Class diagram](class-diagram.png)

## 5. Data model

![ERD](erd.png)

The schema has 17 domain tables in third normal form.

### Data dictionary

| Table | Purpose | Key columns |
|---|---|---|
| `users` | System accounts | `role` (consultant, kadiv, admin), `is_active` |
| `clients` | Client organizations; single reference for proposals and CRM | `name`, `industry`, `created_by` |
| `client_contacts` | Client contact persons; one marked primary | `client_id`, `position`, `is_primary` |
| `client_approaches` | Pre-RFP approach notes in 5W1H form | `what`, `why`, `who_approached`, `when_approached`, `where_context`, `how`, `status` (prospecting, proposal_stage, won, lost) |
| `client_work_histories` | Client's past work with other parties, for context | `client_id`, `title`, `year` |
| `rfp_documents` | Uploaded RFP/KAK files and parsed text | `format` (pdf, docx), `parsed_content`, `status` |
| `proposals` | Core record linking every output | `rfp_id`, `client_id`, `approach_id`, `status`, `wizard_stage` (9 stages, never moves back), `wizard_data` |
| `proposal_drafts` | Proposal sections with version and generating agent | `section`, `content`, `version`, `generated_by_agent` |
| `rab_documents` | Budget with every calculated component and both versions | `skema` (A, B, C), `items_internal_json`, `items_external_json`, `overhead_amount`, `dpp`, `ppn_amount`, `pph23_amount`, `net_receipt`, `total_cost` |
| `rab_change_logs` | Audit log of budget changes | `action`, `description`, `snapshot`, `user_id` |
| `pitch_decks` | Slide outline before PPTX export | `slides_json`, `pptx_path` |
| `proposal_outcomes` | One outcome per proposal, separate from document status | `result` (pending, won, lost), `decision_reason`, `client_feedback`, `contract_value` |
| `agent_logs` | Run log for each agent call | `agent_name`, `llm_model`, `tokens_used`, `duration_ms` |
| `hitl_sessions` | Human review decisions | `decision` (approve, revise), `notes`, `user_id` |
| `revision_logs` | Revision instructions from review decisions | `target_agent`, `instruction`, `status` |
| `knowledge_items` | Knowledge base (keyword and metadata search) | `type`, `tags`, `source`, `chroma_id` (reserved for future RAG) |
| `tariff_standards` | Standard expert rates for budget calculation | `role_name`, `unit` (man_day, man_hour), `rate`, `effective_date`, `is_active` |

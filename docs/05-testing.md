# 05 · Testing and Evaluation

## 1. Approach

The system was built with the **Prototype Model**. Consultants tried early prototypes on anonymized real RFPs, and their feedback on output quality, consistency, and the review screens drove each iteration. Formal testing ran on the final prototype through eight scenarios.

| ID | Scenario | Technique | Success criterion | Result |
|---|---|---|---|---|
| S-01 | Each agent in isolation | Black-box, via API (Postman) | Output meets the requirement and is valid JSON | ✅ 24/24 cases (100%) |
| S-02 | Full flow, no edits | End-to-end | Runs to export with no critical error; time recorded | ✅ Average 42 min 40 s |
| S-03 | Edit at a checkpoint | End-to-end | Edits carry into later steps | ✅ Passed |
| S-04 | Head of Division rejects | End-to-end | Rejected proposal returns with notes and can be resubmitted | ✅ Passed |
| S-05 | Budget accuracy | Comparison with manual calculation | Zero difference on every component | ✅ 0 difference |
| S-06 | Consistency across documents | Checkpoint comparison | Under 5% mismatch (NF-02) | ⚠️ 90% consistent (10% mismatch) |
| S-07 | Access control | Role-based API tests | Every attempt gets the expected response | ✅ All passed |
| S-08 | Usability | System Usability Scale | Average score of at least 70 | ✅ 75.5 (Good) |

## 2. Details

### S-01 · Black-box test per agent

Each of the eight agents ran on three RFP/KAK documents of different complexity. Each output was checked against its requirement and for valid JSON that the next agent could read. All 24 cases passed. Complex and mixed-language documents took longer but stayed valid.

### S-02 · Drafting time (three runs)

| Run | Duration | Note |
|---|---|---|
| 1 | 30 min | Warning shown when the budget exceeded the client's ceiling |
| 2 | 40 min | Methodology not specified in the KAK |
| 3 | 58 min | Ran smoothly but took longer |
| **Average** | **42 min 40 s** | Target under 1 hour met; baseline 3–5 working days |

### S-05 · Budget accuracy

One project was calculated under schemes A, B, and C, then recalculated by hand with the same parameters (overhead 5%, VAT 11%, withholding tax 2%, deduction 6%). Every component, including the internal and external budget totals, matched with zero difference.

### S-06 · Consistency across documents

| Checked item | Checkpoints | Consistent | Rate |
|---|---|---|---|
| Total project cost | 8 | 8 | 100% |
| Man-days per activity | 15 | 14 | 93.3% |
| Duration per phase | 10 | 9 | 90% |
| Deliverable names | 7 | 5 | 71.4% |
| **Overall** | 40 | 36 | **90%** |

Numeric totals were fully consistent. Most mismatches were wording differences in deliverable names on the pitch deck, not different values. The result misses the 5% target set in NF-02, so standardizing deliverable names in the shared context is the top fix for the next iteration.

### S-07 · Access control

| Attempt | Role | Expected | Actual |
|---|---|---|---|
| Approve own proposal | Consultant | 403 Forbidden | 403 Forbidden ✅ |
| Approve a proposal | Head of Division | 200 OK | 200 OK ✅ |
| Manage standard rates | Consultant | 403 Forbidden | 403 Forbidden ✅ |
| Manage standard rates | Admin | 200 OK | 200 OK ✅ |
| Log in with deactivated account | Consultant | Login fails | Login fails ✅ |
| Deactivate own account | Admin | Rejected | Rejected with message ✅ |
| Access a proposal without login | — | 401 Unauthorized | 401 Unauthorized ✅ |

The login error for a deactivated account is the same as for a wrong password, so the system does not reveal whether an account exists.

### S-08 · Usability (SUS)

Five consultants used the system in a guided session and completed the 10-item SUS questionnaire.

| Respondent | SUS score | Category |
|---|---|---|
| R1 | 75.0 | Good |
| R2 | 77.5 | Good |
| R3 | 77.5 | Good |
| R4 | 72.5 | Good |
| R5 | 75.0 | Good |
| **Average** | **75.5** | **Good** (industry average 68) |

**Open feedback:**
- **Output quality:** helpful overall; consultants asked for deeper proposal and deck content and a richer knowledge base.
- **Step-by-step review:** seen as useful; no complaints.
- **Workload:** every respondent said the system reduced their workload. One asked for a choice of AI model.

## 3. Limitations and next test cycle

- Add dedicated test scenarios for the CRM requirements (F-13 to F-15), which have none yet.
- Standardize deliverable names in the shared context, then re-run S-06 against the 5% target.
- The manual baseline comes from interviews; a controlled comparison on equal cases would make the time saving firmer.
- Usability was tested with five consultants from one firm.
- All tests ran locally; load testing with concurrent users is still needed.

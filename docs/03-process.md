# 03 · Business Process: As-Is → To-Be

## 1. As-is process

![As-is activity diagram](activity-as-is.png)

1. The client sends an RFP or terms of reference (KAK).
2. A consultant reads the whole document by hand (half a day to one day).
3. The consultant writes the Technical Proposal in Word.
4. The same consultant builds the budget in Excel: man-days, expert rates, operating costs.
5. The same consultant builds the pitch deck in PowerPoint, copying figures from the proposal and budget.
6. The Head of Division reviews all three documents at the end. Revisions go back to the consultant.
7. The approved proposal is sent to the client.

**Weak points:** one actor does every step; numbers are retyped across three tools; the only quality check happens at the end; no record of decisions.

## 2. To-be process

![To-be pipeline](pipeline.png)

1. The consultant uploads the RFP/KAK. A Python parser extracts the text.
2. **Extraction:** the Document Analyst agent pulls out scope, deliverables, duration, and budget ceiling. The consultant reviews and edits.
3. **Methodology:** the Methodology Planner agent drafts phases and activities. The consultant reviews and edits.
4. **Pricing scheme:** the consultant chooses scheme A, B, or C. The program calculates every figure.
5. **Budget:** the Financial agent proposes activities and man-days; the program computes totals and both budget versions. The consultant reviews.
6. **Proposal:** the Proposal Writer agent drafts the narrative from the shared context. The consultant reviews.
7. **Pitch deck:** the Pitch Deck Composer agent outlines the slides. The consultant reviews.
8. **Summary:** the Consistency & Validation agent cross-checks all three documents.
9. The consultant submits to the Head of Division, who approves or rejects with notes.
10. After approval, the system exports DOCX, XLSX, and PPTX files.

The formal swimlane version is in the [to-be activity diagram](activity-to-be.png) and the [system flowchart](system-flowchart.png).

## 3. Gap analysis

| Aspect | As-is | To-be | Problem solved |
|---|---|---|---|
| Who drafts | One consultant, alone | Eight specialized agents | M-01, M-03 |
| Consultant's role | Writer of everything | Reviewer at seven checkpoints | M-01, M-03 |
| Where numbers live | Retyped in Word, Excel, PowerPoint | Computed once, stored in a shared context | M-02 |
| Arithmetic | Manual in Excel | Deterministic program code | M-02 |
| Consistency check | Final review only, by eye | Automatic cross-check before submission | M-02 |
| Format and structure | Each consultant's own style | One template for every proposal | M-04 |
| Revision history | Local files, no log | Every decision and change logged | M-05 |
| Client knowledge | In consultants' heads | Contacts, approaches, and outcomes in the CRM | M-06 |
| Approval | Informal, at the end | In-system, tiered, no self-approval | M-05 |
| Time per package | 3–5 working days | About 43 minutes on average in testing | M-01 |

## 4. Client cycle (CRM)

![CRM cycle](crm-cycle.png)

The proposal workflow sits inside a wider client cycle: record the client and contacts → log the pre-RFP approach using 5W1H → receive the RFP and run the wizard → record the outcome (won or lost, with reason). Loss reasons feed back into pricing policy and the next approach.

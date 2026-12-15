# Step 04 notes: A Second Opinion and the Human Check

**Status: DRAFT.** The verification record and open items below were compiled by Claude from `work/fact-check.md`, `work/rounds.md` and the files in `work/`. The discussion answers, reviewer observations, Check Yourself scores and reflection are recorded below. The learner sign-off is recorded in `work/fact-check.md`; Rosa's approval remains pending, required Finance and bank approvals remain pending where required, unresolved payment decisions remain open, and the bank-facing summary is not approved for sending.

## 1. Verification record

**Confirmed by you personally** (recorded in `work/spreadsheet-check.xlsx`, column H, and in `work/fact-check.md`):

| Check | What you confirmed |
| --- | --- |
| A1 | Total owed = 40,048.40 |
| A1, H13 | I added the four overdue components to the not-yet-due amount; the second reconciliation is 40,048.40. |
| A2 | Total overdue = 20,526.44 |
| A2, H17 | I calculated overdue as 51.25% of total owed. |
| A2, H18 | I checked that 0 invoices are due exactly on 2 November 2026. |
| B18, customer names only | All 19 customer names in `balances` match the names in `figures.csv` and in `customers.csv` |
| A17 | I checked that the overdue bands reconcile to total overdue and that disputed INV-4199 (33 days overdue) is separate and excluded from 31–60. |
| A18 | I checked not-yet-due 19,521.96 and that it plus overdue equals total owed of 40,048.40. |
| A18, H30 and H32 | I checked there are 25 not-yet-due invoices and that 25 not-yet-due plus 18 overdue covers all 43 invoices. |
| A22 | I checked Harbourline’s 10,211.79 balance across five unpaid invoices, its 25,000 limit, the approximately 41% ratio and the 72-day-oldest invoice. |
| A22, H38 | I checked Harbourline’s share of total owed is 25.50%. |
| B19 | I checked The Lantern Room has the highest balance-to-limit ratio, approximately 93%. |
| B19, H51:H52 | I checked its balance is 6,484.91, its limit is 7,000, and its balance-to-limit ratio is 92.64%. |
| B18 part 1, H41 | I read the specified policy sections; the conflicting exact 10% boundary remains for Rosa to decide. |
| B18 part 1, H42 | I checked that balance includes everything owed, whether due or not yet due, and that section 3.1 includes not-yet-due invoices in the limit. |
| B18 part 2, H43 | I confirmed the balance-to-total difference is 0.00, sorted a copy by column D and checked the top three by eye, and checked one customer from invoices through to its credit limit in customers.csv. |
| B18 part 2, H45:H47 | I checked 0 accounts over their credit limit, 0 more than 10% over, and 0 at or over 110% of their credit limit. |
| A19, H58:H61 | I sorted a copy by column B, largest first, and checked the top three balances: 10,211.79, 7,538.14 and 6,484.91; Harbourline Hotels Group is largest. |
| A10, H62 | I checked the number of invoices with non-30-day terms is 0. |

**Automated checks by Claude (not a human check):** the workbook records the earlier recalculation in column H. **Codex automated/source-data checks (not a human check):** on 10 December 2026, Codex checked 225 formulas, found no cached formula errors or missing-sheet references, compared 46 populated G results with Expected at displayed precision (no mismatches), and independently reconciled the source data. These checks are Codex evidence only and remain separate from your personal verification records.

**Manual checks with specific Excel cross-check instructions:** none remain pending. H13, H17, H18, H51 and H52 are now personally verified, as are the previously recorded checks. The workbook's other automated-only entries are H7:H10, H16, H26:H27 and H53:H56; they contain Claude automated notes, not personal verification. No active human-check cell is blank. The exact 10% policy boundary remains a separate question for Rosa, not a pending numeric comparison.

**Review rounds** (full record in `work/rounds.md`, `work/chatgpt-review.md`):

| Round | Reviewer | Result |
| --- | --- | --- |
| 1 | Claude, review only | Graded against `work/goal.md`; no failed fact check |
| 2 | ChatGPT, independent | Five findings, each marked accepted or checked |
| 3 | ChatGPT, fresh conversation, final round | Grade 2 overall (13/15); no wrong figure or policy claim found; mandatory wording issue M2 since removed from the summary |

`work/goal.md` allows no fourth round. Edits made after Round 3 (the Lantern Room figures, the second two-way wording point, the Appendix A source) have not had an independent review.

## 2. Open items

1. **Currency.** No source names it. The summary keeps the placeholder "[Rosa to confirm the currency]" and the draft banner until Rosa confirms. (`work/note-for-rosa.md`, item 1)
2. **60-day hold wording** (policy 4.1, 5.1, Appendix A) and **10 percent wording** (4.1 and Appendix A). Rosa to say which controls at the exact boundary. No figure changes today. (`work/note-for-rosa.md`, items 2 and 3)
3. **Payments against INV-4242 and INV-4247.** The open-invoice list shows both at full amount, but `copperleaf/payments-week-44.csv` records PAY-9036 (401.05, an overpayment of 120.00) against INV-4242 (281.05) and PAY-9035 (50.49, a part-payment) against INV-4247 (100.99). Rosa to confirm the treatment. Nothing was adjusted: confirmed figures and source files are unchanged. (`work/note-for-rosa.md`, item 4; `work/fact-check.md`, D5)
4. **Should the open wording appear in the bank-facing summary at all?** Rosa's decision. (`work/note-for-rosa.md`, item 6)
5. **Latest one-page check.** Codex rendered the current work/bank-summary.md directly to work/bank-summary.pdf using A4, 2 cm margins, and 11 pt body text. The latest PDF is **1 page**; Codex inspected the page image and found the Sources line, table, figures and caveats visible and readable, with no clipping or overlap. This is a PDF layout check, not human verification or approval to send. Other formats and fonts have not been checked.
6. **Other payments, now added to the note for Rosa:** PAY-9038 (2,838.61, equals INV-4256 + INV-4197, both shown at full amount) and PAY-9037 (495.46, "OCT STATEMENT", equals INV-4220, shown at full amount). They are unresolved reconciliation questions (`work/note-for-rosa.md`, item 5; `work/fact-check.md`, D5a). Nothing was allocated or changed.
7. **Learner sign-off recorded; third-party approvals remain pending.** The record preserves Rounds 1, 2 and 3; no fourth round was added. The learner sign-off is recorded in `work/fact-check.md`. Rosa's approval and required Finance and bank approvals remain pending where required. Unresolved payment decisions remain open; the bank-facing summary is not approved for sending. Claude automated-only results remain identified as automated evidence, not personal verification.

## 3. Exam scores: Check yourself

I reread “Steps 4 to 6: A Second Opinion and the Human Check” after scoring 50% in Output Evaluation and Quality Control. **Rereading requirement: complete.**

I completed the Check Yourself assessment independently, without AI assistance, then checked my answers to obtain the domain scores below.

| Exam domain | Your score | Book sections to re-read if under 70 percent | Status |
| --- | --- | --- | --- |
| Domain 1 — Task Definition and Prompting | 3/4 (75%) | No rereading required. | Assessed |
| Domain 2 — Output Evaluation and Quality Control | 1/2 (50%) | Steps 4 to 6: A Second Opinion and the Human Check | Assessed |
| Domain 3 — Capability, Model, and Context Selection | 6/8 (75%) | No rereading required. | Assessed |
| Domain 4 — Workflow Design and Integration | 1/1 (100%) | No rereading required. | Assessed |
| Domain 5 — Configuration and Knowledge Management | 3/4 (75%) | No rereading required. | Assessed |
| Domain 6 — Responsible Use, Data Protection, and Governance | 5/7 (71.43%) | No rereading required. | Assessed |

## 4. Answers to the case's questions for discussion

**1. What problem was Nisha really trying to solve?**

Nisha was trying to solve three problems: making her professional knowledge useful to others, building her career, and understanding how AI could help her work. One book could help with these goals, but it could not solve all three completely.

**2. Which score should we trust: Claude's 9.5 or ChatGPT's 8 and 7?**

Neither score should be treated as an objective result. The reviewers assessed different versions and had different information. Their scores are opinions based on their instructions, not proof of quality. Independent review and human fact-checking are more important than the numbers alone.

**3. Which decisions did Nisha make herself?**

Nisha chose the book's audience and scope, reviewed the drafts, set the rules for improvement, decided which ChatGPT suggestions to accept, and performed the final fact-check. Her most important decision was keeping final authority over the content.

**4. Why did AI tools keep adding more than asked, and how did Nisha keep control?**

AI tools often add information because they try to be helpful and comprehensive. Nisha controlled this by setting clear instructions, limiting the scope, reviewing suggestions, and accepting only changes that improved the book.

**5. What should Nisha do next?**

She should continue writing the book using an improved version of this method. She should test the approach on more chapters, keep checking important claims against reliable sources, and get feedback from target readers before starting a company. Starting a company immediately would carry unnecessary risk.

## 5. What each reviewer caught that the others didn't

- **Claude:** Caught issues 1, 2, 3 and 5. It caught issue 4 but did not fix it, and partly caught issues 7 and 9. It missed issues 6, 8, 10, 11 and 12. Issue 8 was introduced by Claude; issue 12 arose later, in version 4.
- **ChatGPT:** Independently caught issues 4, 6, 7 and 11, and partly caught issue 8. It missed issues 9 and 10. Issues 1, 2, 3 and 5 had already been fixed in the version it reviewed; issue 12 did not yet exist in that version. Its proposed fixes also made issues 9 and 10 worse.
- **Human check:** The final fact-check confirmed the listed factual claims against their official sources. Nisha accepted the plain-English wording based on her professional judgment; that wording was not presented as an official-source fact.

## 6. Hours

**Time spent:** 10 hours.

## 7. Reflection

**1. What did I learn?**

I learned that AI can help me prepare and review work, but I must check important facts myself.

**2. What was hard, and how did I get past it?**

The hardest part was checking AI-generated information and verifying figures against the original source files. Comparing Claude and ChatGPT reviews was also challenging because they identified different issues. I got through this by checking the evidence carefully, using the spreadsheet, and keeping the final decisions under human control.

**3. What will I learn next on my own?**

I will learn more about AI output evaluation, independent fact-checking, and using AI agents safely. I also want to improve my skills in giving clear instructions and reviewing AI-generated work before accepting it.

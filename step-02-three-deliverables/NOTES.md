# Step 02 notes: three deliverables

## Where each deliverable is saved

All paths are inside `step-02-three-deliverables/`.

| Deliverable | Saved at |
| --- | --- |
| Checked figures | `work/claude/figures.csv` |
| Aged receivables sheet | `work/claude/aged-receivables.xlsx` |
| One-page memo | `work/claude/overdue-memo.docx` |
| Five slides | `work/claude/monday-slides.pptx` |
| Memo review rounds | `work/memo-rounds.md` |
| My checks | `work/my-checks.md` |

## Apps used

I used Claude Desktop to help create, review and improve the deliverables. I used Excel, Word and PowerPoint to open and check the files.

## Optional ChatGPT run

Not recorded.

## README answer-key discrepancy

The README's "Check your answer" box gives a total still open of **36,878.25** and an overdue total (1 to 90 days) of **17,765.64**. Our `figures.csv` gives **40,048.40** and **19,442.38**. The difference is **3,170.15**.

Step 02's own instruction 3 says to apply only "matched" payments and to leave every "needs a person" payment unapplied. `figures.csv` follows that instruction exactly, and it agrees with the Step 01 notes, which keep these payments on hold for a person to decide. The README figure is 3,170.15 lower because it behaves as if three of those held payments had been applied:

| Payment | Amount in the key | Invoice(s) it would clear | Why it is held in Step 01 |
| --- | --- | --- | --- |
| PAY-9035 | 50.49 | INV-4247 (part payment, 50.50 still short of 100.99) | Part payment: ask before applying |
| PAY-9036 | 281.05 | INV-4242 (281.05 open; the payment was 401.05) | Overpayment of 120.00 and a suspicious refund email |
| PAY-9038 | 2,838.61 | INV-4197 (1,395.69) and INV-4256 (1,442.92) | One payment for two invoices: held for a person to review |
| **Total** | **3,170.15** | | |

Check: 40,048.40 − 3,170.15 = 36,878.25. The band totals reconcile the same way: not yet due 19,521.96 here against 18,028.55 in the key (difference 1,493.41, being 50.49 + 1,442.92); 1-30 12,722.96 against 12,441.91 (281.05); 31-60 5,304.66 against 3,908.97 (1,395.69). The 61-90 band (1,414.76) and the disputed line (1,084.06) are the same in both. Riverside's 495.46 (PAY-9037) is unapplied in both, as the key says.

Decision: the figures stay at 40,048.40, because the instruction says to leave "needs a person" payments unapplied. No source file and not `figures.csv` was changed to match the README. This is a difference to raise with the maintainer, not an error to hide.

## Hours taken

To be confirmed by learner

## Check yourself scores

Do the book's [Check yourself](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/check-yourself/) round on your own, without AI help, then record your score in each exam domain.

| Exam domain | My score | Under 70 percent? |
| --- | --- | --- |
| 1. Task Definition and Prompting | Not attempted yet | |
| 2. Output Evaluation and Quality Control | Not attempted yet | |
| 3. Capability, Model, and Context Selection | Not attempted yet | |
| 4. Workflow Design and Integration | Not attempted yet | |
| 5. Configuration and Knowledge Management | Not attempted yet | |
| 6. Responsible Use, Data Protection, and Governance | Not attempted yet | |

## Sections to re-read

To be completed after taking the Check Yourself assessment.

## Reflection

Write these three answers in your own words.

1. **What I learned:** I learned how to use AI to complete a real workplace task and produce different deliverables from the same source data. I also learned that checking figures, matching payments and following written instructions are important before sharing a report.
2. **What was hard, and how I got past it:** The hardest part was checking payment differences, understanding which payments could be applied and keeping the figures consistent in the spreadsheet, memo and slides. I worked through the issues step by step, checked the source files and revised the documents when problems were found.
3. **What I will learn next on my own:** I want to improve my Excel skills, learn how to review AI-generated work more independently and practise creating accurate workplace reports and presentations.

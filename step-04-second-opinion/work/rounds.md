# Step 04 rounds

## Round 1

Reviewer: Claude, review only. `bank-summary.md` was not edited. Graded against `goal.md`. Nothing was committed or pushed.

### Fact check against `figures.csv`

I re-added every row of `figures.csv` (43 invoices) and re-checked the policy claims against `copperleaf/policies/credit-and-collections-policy.md`. Every figure and policy statement in the summary matches. No failed check.

| Claim in the summary | What the sources give | Result |
| --- | --- | --- |
| Total owed 40,048.40 | Sum of `amount_still_open` = 40,048.40 | Matches |
| Not yet due 19,521.96 | Sum of "Not yet due" rows = 19,521.96 | Matches |
| 1 to 30 days 12,722.96 | Sum of "1-30" rows = 12,722.96 | Matches |
| 31 to 60 days 5,304.66 | Sum of "31-60" rows = 5,304.66 | Matches |
| 61 to 90 days 1,414.76 | One row, INV-4141 = 1,414.76 | Matches |
| Disputed 1,084.06, 33 days past due | One row, INV-4199 (Brickyard Bistro) = 1,084.06, 33 days | Matches |
| Total overdue 20,526.44, about 51 percent | 12,722.96 + 5,304.66 + 1,414.76 + 1,084.06 = 20,526.44, which is 51.25 percent of the total | Matches |
| Bands plus not-yet-due add to the total | 19,521.96 + 20,526.44 = 40,048.40 | Matches |
| 43 invoices, 19 customers | 43 rows, 19 distinct customers | Matches |
| No amount more than 90 days past due | Largest `days_overdue` is 72 | Matches |
| Harbourline 10,211.79, five invoices, all past due, oldest 72 days | INV-4141, 4161, 4193, 4207, 4238 add to 10,211.79; the lowest `days_overdue` is 5, the highest 72 | Matches |
| About 25 percent of the total | 10,211.79 / 40,048.40 = 25.5 percent | Matches |
| Next largest Westgate College Catering 7,538.14 | Westgate's rows add to 7,538.14 (the next largest after Harbourline) | Matches |
| Terms 30 days from invoice date; policy v4.0 in force from 1 March 2026 | Policy 2.1 and the header table | Matches |
| Reminders at 7, 21, 35, 45 and 60 days | Policy 5.1 | Matches |
| Hold if any invoice is more than 60 days overdue, or balance more than 10 percent over limit | Policy 4.1 | Matches |
| No new credit orders while on hold; Credit Controller proposes, Finance Manager approves, only Finance Manager lifts | Policy 4.2 to 4.4 | Matches |
| A person reads and sends every message | Policy 5.3 | Matches |
| Reminders stop for a disputed invoice, others still chased | Policy 6.2 | Matches |
| Harbourline meets the 60-day hold test | INV-4141 is 72 days overdue | Matches |

### Grades

| # | Criterion | Grade | Line that earns or loses it |
| --- | --- | --- | --- |
| 1 | Total owed and overdue by age band | **3** | Earns it: "Of this, **20,526.44 (about 51 percent) is overdue**, meaning past its due date and not yet paid." The share is visible at a glance. The odd invoice is shown apart and the table still reconciles: "Past due and under dispute (33 days past due, shown separately) \| 1,084.06". Also "The figures cover 43 unpaid invoices from 19 customers." Small gap: the table row says "under dispute" but not what that means; the policy section explains it later. |
| 2 | Largest single exposure | **2** | Earns it: "Harbourline Hotels Group owes **10,211.79**, the sum of five unpaid invoices." That names the customer, the amount and what the figure counts. It also gives the overdue share ("All five are past due") and the oldest invoice ("the oldest is 72 days past due"). Loses the 3: the credit limit comparison is missing. "Credit limits are outside the figures used here, so the 10 percent test has not been assessed for any account." Harbourline's limit in `customers.csv` is 25,000, so its 10,211.79 balance is about 41 percent of the limit. |
| 3 | What the credit policy does about late accounts | **2** | Earns it: "- **60 days:** the account is placed on hold." and "An account is placed on hold when any invoice is more than 60 days past due, or when its balance is more than 10 percent over its credit limit." Terms, reminder steps and hold test are all right and current (not the version 3.2 rules). It also covers "no new orders are delivered on credit" and "The Credit Controller proposes a hold, the Finance Manager approves it". Loses the 3: it does not say who sends the 7, 21 and 35 day steps, and the "does any account meet the hold test" answer covers only the 60-day half ("the 10 percent test has not been assessed for any account"). The five bullets, such as "- **7 days:** a friendly reminder.", also read close to a copy of policy 5.1 rather than what Copperleaf does. |
| 4 | True to the sources | **2** | Earns it: every figure traces and matches (see the table above). The basis and date are stated: "cover unpaid amounts only" and "(invoice figures as of 2 November 2026)". Sources are named. The open item is labelled, not guessed: "[Rosa to confirm the currency]". Loses the 3: the source line names whole files, not where each figure comes from ("**Sources:** `step-02-three-deliverables/work/claude/figures.csv` ..."), and the currency is still an open placeholder, so a reader cannot yet check every figure end to end. |
| 5 | Nothing a bank would need explained | **2** | Earns it: terms are defined in a few words ("meaning past its due date and not yet paid"; "no new orders are delivered on credit"), dates and units are clear, and the opening lines carry the key numbers: "On 2 November 2026, Copperleaf's customers owed **40,048.40** in total." Loses the 3: internal items in a bank-facing page: "*Draft for Rosa's review. Not yet checked or signed.*", repo file paths in the Sources line, and "Rosa" and "Finance Manager" with no explanation of who they are. The opening lines say how much is owed and how much is late but not what is being done. The reader "has no one to ask", yet the page leaves things open: "The figures do not show whether one has been placed." The full five-step ladder and who lifts a hold are more than a lender needs. I cannot measure the page length from Markdown; by word count it is close to one page, so check it when it is exported. |

Every criterion is at least 2 and no fact check failed, so the summary is ready for the human check in `work/fact-check.md`. Rosa signs only after that check.

### The three changes that would most improve it

1. **Close the questions the bank would have to phone about (criteria 2, 3, 4).** Rosa confirms the currency and the placeholder goes. Add the credit limits: Harbourline's limit is 25,000, so 10,211.79 is about 41 percent of it, and by my hand check no customer's balance is over its limit, so the 10 percent test is not met by any account (I did this by hand, not in a script, so check it). This needs `customers.csv` as a source. `goal.md` conflicts with itself here: its "Sources" rule allows only `figures.csv` and the policy, but criterion 2 at grade 3 asks for a comparison with the limit in `customers.csv`, and policy 3.2 says that file is the source of limits. Decide which rule stands before the next round.
2. **Lead with what is being done (criterion 5).** Add one plain sentence to the opening summary, for example that one account, Harbourline Hotels Group, meets the policy's 60-day hold test and that a hold needs the Finance Manager's approval. Do not say a hold has been placed: the sources do not say so.
3. **Take the internal items out and trim the policy section (criteria 4 and 5).** Replace the file paths in the Sources line with plain descriptions ("Copperleaf's open-invoice figures as of 2 November 2026; Credit and Collections Policy, version 4.0"), keep the paths for `work/fact-check.md`, give the Finance Manager and Credit Controller a few words of explanation, and cut the five bullets to one or two sentences of what Copperleaf does, including who acts. That removes the "copy of the policy" feel and protects the one-page limit.

## Round 2 — Independent review

Reviewer: ChatGPT, separate independent review. The complete review text is in chatgpt-review.md. This review records factual and clarity findings; it does not assign a rubric grade. Factual verification and grading are kept separate.

### Review findings and decisions (factual verification, not a grade)

1. **Currency is unresolved — accepted, high confidence.** The source files do not state the currency. The placeholder remains for Rosa to confirm.
2. **Permitted-source conflict for credit limits — accepted, high confidence.** The source rule and grading criteria conflicted. The goal source rule has been updated to allow customers.csv for credit-limit information, and Criterion 4 now names that source explicitly for credit limits.
3. **Hold threshold differs within policy — accepted, high confidence.** Policy §4.1 says more than 60 days; §5.1 lists the 60-day stage. The bank-facing wording now avoids choosing between them, and a separate note asks Rosa to clarify the rule for an invoice exactly 60 days overdue.
4. **Disputed amount in overdue total — checked, not a problem, medium confidence.** The 20,526.44 overdue total includes the separately shown 1,084.06 disputed invoice; the age-banded total is 19,442.38. These amounts reconcile.
5. **One-page length — accepted, medium confidence.** The finding stood: the file is Markdown, so page length has to be checked on a rendered copy. Claude rendered the summary to PDF twice in this round. The first version (about 551 words) came to **2 pages** on A4 with 2 cm margins and 11 pt text; it fit on one page only with 10.5 pt text and 1.8 cm margins, so it was shortened by editing the content, not by shrinking the font (see the changes below). The shortened version (about 508 words) renders as **1 page** on A4 with 2 cm margins and 11 pt Calibri-style text, with a little space left at the bottom, and was read on the rendered page: the table, headings and paragraphs are legible. Limit of this check: it was rendered with LibreOffice, not Word, and with pandoc's own generous default styles (larger text and spacing) it still runs to 2 pages. At the time of Round 2, recounting the page in the intended sending layout remained outstanding.

### Summary changes made after the review (separate from findings and grading)

- Reworded the bank-facing hold explanation to say that Harbourline's 72-day invoice is beyond both policy thresholds, and that the figures do not show whether a hold was placed.
- Added a clearly separate internal note for Rosa about the §4.1/§5.1 threshold difference.
- Left every figure and the currency placeholder unchanged.

Further changes after the learner approved shortening (made, then re-rendered as above):

- Shortened the bank-facing summary by cutting repeated explanations: the figures, the overdue breakdown by age and the Harbourline exposure are kept. Dropped the 90-day sentence, the Westgate comparison, and the conditions for lifting a hold.
- Explained the 60-day wording difference in plain language. The summary now says the policy words the hold trigger two ways ("more than 60 days" in one section, the "60 day" step in another), that they differ only for an invoice exactly 60 days overdue, that none is (the nearest is 58 days), and that Harbourline meets the test under either wording.
- Kept the policy section references (4.2 to 4.3 and 5.1) with a plain-language explanation of what they cover.
- Moved Rosa's internal note out of `bank-summary.md` into a separate file, `note-for-rosa.md`, so the bank-facing file holds only what the bank reads.
- Not changed in the shortening step: `goal.md` and `chatgpt-review.md`. `fact-check.md` was redrafted afterwards against the shortened summary.

Wording changes and format restoration (made after the learner reviewed the redrafted `fact-check.md`):

- Two wording changes accepted by the learner (fact-check C4 and C5): "not yet paid" became "not fully paid" (the policy's own words, Appendix B), and the quoted "60 day" step became "the 60-day step" without quotation marks, because the policy table shows "60".
- Formatting restored. The file on disk had been changed to use separate `## Summary` and `## Where this leaves us` headings, with the bold on the figures removed. That version rendered as **2 pages** at A4, 2 cm margins and 11 pt (the last paragraph and the Sources line, about 46 words, ran over). Claude restored the checked format: "Summary." and "Where this leaves us." are inline bold lead-ins again, and the bold on the key figures is back. The wording changes above were kept. This changed formatting only; no figure was touched.
- Page-count result after restoring: **1 page** on A4 with 2 cm margins and 11 pt Calibri-style text, rendered with LibreOffice (the file is 507 words; the shortened version was 508 before the wording edits). The page was read and is legible: the table, headings and paragraphs are clear and the key figures stand out in bold. Same limit as before: this is not a Word render, and pandoc's own larger default styles still give 2 pages. At the time, the sending-layout page count remained to be checked; the learner later confirmed that check (see the current status below).
- Also changed: `note-for-rosa.md` now names Appendix A as the third place where the 60-day hold wording appears (sections 4.1, 5.1 and Appendix A), and its quoted "60 day" step became "the 60-day step".

### Historical status at the time of Round 2: still pending for the human check

The fact-check sign-off remains blank. The learner still needs to verify the total owed, overdue total, and credit-limit comparison in a spreadsheet and get Rosa's currency confirmation. The one-page check (finding 5) passed in the A4 render above but should be repeated in the layout that will be sent. `fact-check.md` has been redrafted against the current `bank-summary.md` (still unsigned, with the "Your check" columns and sign-off line blank), and it must be traced by the learner before it is signed. The updated summary has not yet had an independent review: that would be Round 3, the last round `goal.md` allows. Rosa's note is now in `note-for-rosa.md`. Step 04 NOTES.md is not present; its learner-specific answers, time, Check Yourself results, and reflection have not been supplied, so they are not recorded here.

## Round 3 — Independent review (final round)

Reviewer: ChatGPT, in a separate fresh conversation. This is the formal independent Round 3 review. A separate advisory discussion in the working Claude conversation is not counted as a second independent review. Round 3 is the last round `goal.md` allows ("Stop after three rounds"). No commit, tag or push has been made.

Reviewed: the current `bank-summary.md` against `goal.md`, `figures.csv`, `customers.csv` (credit limits only) and the Credit and Collections Policy, version 4.0.

### Grades

| # | Criterion | Grade | Qualification |
| --- | --- | --- | --- |
| 1 | Total owed and overdue by age band | **3** | |
| 2 | Largest single exposure | **3** | |
| 3 | What the credit policy does about late accounts | **3 (borderline)** | The hold trigger appears only inside the "worded two ways" paragraph, and "can be placed" is softer than policy 4.1's "is placed". |
| 4 | True to the sources | **2** | Held at 2 by the unconfirmed currency and by the unsourced sentence "They differ only for an invoice exactly 60 days overdue" (see M2 below). |
| 5 | Nothing a bank would need explained | **2 (conditional)** | Conditional on the currency being confirmed. No source names a currency, so the figures carry none yet. Read literally, "currency or units" would give Grade 1 until Rosa confirms it. The draft banner and the bracketed placeholder must also be removed before sending. |

**Overall: 13/15, Grade 2 (meets).** Every criterion reaches at least Grade 2, so the summary is ready for the human check. It is not approved for sending.

Provenance of the grades: the ChatGPT report as pasted stated the overall result (Grade 2, 13/15, all criteria at least Grade 2). The per-criterion grades and qualifications above are the ones the learner asked to have recorded.

### Findings

- No incorrect figure or policy claim was identified. Total owed, overdue total, age bands, the disputed invoice, Harbourline's exposure and the credit-limit comparison reconciled in the reviewer's recalculation.
- The disputed invoice (INV-4199, Brickyard Bistro, 1,084.06) is included in total owed and in the overdue total, and shown separately from the ordinary age bands. It is treated consistently throughout.
- The policy's 60-day wording is unresolved across section 4.1, section 5.1 and Appendix A.
- The currency is unconfirmed.
- The reviewer's recalculation is not a substitute for the required manual spreadsheet verification.

### Mandatory wording issue (M2)

"They differ only for an invoice exactly 60 days overdue" is an interpretation stated as fact. The policy does not say it (`fact-check.md` B13 already calls it a reasoned reading, not a confirmed interpretation). It must be hedged (for example, "could differ only for…") or withheld from the bank-facing text until Rosa clarifies.

### Stale PDF and one-page check (status at time of Round 3 review)

- `bank-summary-a4-check.pdf` is an A4 PDF (1 page, LibreOffice render) but it is stale. It still contains "not yet paid" and the quoted "60 day" wording. The current file says "not fully paid" and "the 60-day step".
- At the time of this review, the page count of the current version had not yet been independently verified.
- The one-page check must be repeated on the current file in the actual intended sending format. Word and Letter have not been checked and nothing here claims they pass.

### Questions for Rosa

1. Confirm the invoicing currency.
2. Clarify the 60-day hold threshold: whether an invoice exactly 60 days overdue triggers the hold (section 4.1 says "more than 60 days"; section 5.1 and Appendix A do not say "more than"), and which wording controls.
3. Does the 10 percent threshold have the same "more than" ambiguity? Section 4.1 says "more than 10 percent over" the credit limit; Appendix A says "10 percent over the limit". This changes nothing today, because no account is over its limit (the highest is The Lantern Room at about 93 percent).
4. Decide whether the unresolved policy ambiguity should appear in the bank-facing summary at all.

### Housekeeping noted

- `note-for-rosa.md` now names Appendix A as the third place where the 60-day wording appears (sections 4.1, 5.1 and Appendix A) and includes the 10 percent threshold question (item 3).
- The `fact-check.md` D1 and D2 updates are complete: D1 records that the note names all three places, and D2 records Round 3.

### Historical status at the time of Round 3 review: still pending

- Rosa's confirmation of the currency.
- Rosa's answers on the 60-day and 10 percent wording.
- The decision on whether the ambiguity goes in the bank-facing summary, and the M2 hedge or withholding.
- Re-rendering the current summary in the actual sending format and counting its pages.
- The manual spreadsheet checks in `fact-check.md` (the "Your check" columns).
- Human sign-off, only after verification. `fact-check.md` remains unsigned.
- Bank approval. The summary is not approved for sending.

Status: Round 3 is complete. No further review round is planned under the three-round limit.
## Post-Round 3 finalisation (Codex)

This is a finalisation audit, not a new review round or grade. Codex was not a reviewer in Rounds 1-3, and no fourth round has been added.

### Factual verification (kept separate from grading)

- **Workbook formulas:** 225 formulas found; no cached formula errors and no references to missing sheets. The 46 populated results in column G match Expected at the precision shown in Expected. The workbook inputs match the source CSVs; 941 and 941.00 are the same amount.
- **Source-data calculations:** 43 open-invoice rows and 19 customers; total 40,048.40; overdue 20,526.44, including disputed 1,084.06; age bands 12,722.96, 5,304.66 and 1,414.76; not yet due 19,521.96. The amounts reconcile.
- **Customer limits:** Harbourline is 10,211.79 against 25,000 (40.85 percent); The Lantern Room is 6,484.91 against 7,000 (92.64 percent); no listed customer balance exceeds its limit.
- **Payment records:** eight payments remain marked needs a person, all with 0.00 applied. Four affect invoices still listed in figures.csv: PAY-9035 / INV-4247 (50.49 against 100.99); PAY-9036 / INV-4242 (401.05 against 281.05); PAY-9037 / INV-4220 (495.46, same amount but no invoice number); PAY-9038 / INV-4256 and INV-4197 (2,838.61 equals their combined 2,838.61). These are unresolved allocations, not confirmed matches. No invoice balance or confirmed total was changed. The other four unresolved items are a possible duplicate, an invoice already paid, a payer/reference not matched to a customer/invoice, and an invoice number not in the ledger.

- **Clarification:** PAY-9038's payer-intended split is confirmed by Westgate's remittance advice. Its internal posting and approval remain unresolved. The phrase 'not confirmed matches' refers to unresolved internal allocation/posting, not to the payer's stated split.
- **Policy:** section 4.1 and section 5.1 / Appendix A differ on the exact 60-day hold boundary; section 4.1 and Appendix A also differ on whether exactly 10 percent over the limit triggers a hold. No invoice is exactly 60 days overdue; Harbourline's oldest is 72 days. No source confirms that any hold has been placed.
- **Latest PDF:** current bank-summary.md rendered to bank-summary.pdf as one A4 page with 2 cm margins and 11 pt body text. The latest page image was inspected; all text, the Sources line, figures and caveats are visible and readable. This does not constitute human fact-check approval.

### User-only records preserved

On 11 December 2026, the learner confirmed personally completing and verifying all remaining learner-owned human checks in Step 04. The spreadsheet already records the previously verified manual checks in column H, including H41, H42 and the manual cross-checks; Claude automated-only entries remain labelled as automated evidence. The learner also confirms the intended-layout PDF check is complete; the format and result were not supplied here, so no specific PDF outcome is asserted. `NOTES.md` contains the discussion answers, reviewer observations, Check Yourself scores, time and reflection. Rosa's currency, policy and payment decisions remain open, and required customer/Finance approvals and internal payment posting remain undocumented. The learner sign-off is recorded in `fact-check.md`; the bank-facing summary is not approved for sending. Round 3 remains the final grade: 13/15, Grade 2.
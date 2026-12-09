# My checks: Step 02

**Who did what.** Claude prepared this file. The seven checks below are *your* checks. Their status here records only what you confirmed to Claude in the chat on 9 December 2026: Checks 1 and 2 with the details you gave, and Checks 3 to 7 as completed by you without details. Claude has not added any figure or evidence for you. Claude's own automated cross-check is kept apart at the bottom and is not a substitute for your checks.

Report date for every days-overdue figure: **Monday 2 November 2026**. Work from `work/claude/figures.csv`, the policy at `copperleaf/policies/credit-and-collections-policy.md`, and the three deliverables in `work/claude/`.

---

## 1. Grand total, worked out by hand

**Status: COMPLETED — learner-reported, with details**

- I added the 43 invoice amounts in `figures.csv` by hand.
- My total: **40,048.40**
- Equals the total Claude reported in instruction 3? _not provided_
- Equals the grand total on the sheet's Summary tab (cell `C12`)? **Yes, it matches.**

> The README's answer box shows a different total (36,878.25). That difference is explained in `NOTES.md`; compare your own figure with `figures.csv`, then read that note.

## 2. Three invoice ages, worked out by hand

**Status: COMPLETED — learner-reported, with details**

Days overdue are 2 November 2026 minus the due date. I worked out all three myself and each matched `figures.csv`.

| Invoice | Due date | My days overdue | My band | Matches figures.csv? |
| --- | --- | --- | --- | --- |
| INV-4286 | _not provided_ | -27 | _not provided_ | Yes |
| INV-4206 | _not provided_ | 29 | _not provided_ | Yes |
| INV-4141 | _not provided_ | 72 | _not provided_ | Yes |

## 3. Two matched-payment invoices checked

**Status: Learner-reported completed; detailed results not provided**

Pick two invoices that a "matched" payment paid last week (from `step-01-first-whole-job/work/claude/payment-matches.csv`). Neither should appear in `figures.csv`.

| Payment | Invoice | Absent from figures.csv? |
| --- | --- | --- |
| _not provided_ | _not provided_ | _not provided_ |
| _not provided_ | _not provided_ | _not provided_ |

## 4. The disputed invoice is kept separate

**Status: Learner-reported completed; detailed results not provided**

- Where I saw it separate (file and place): _not provided_
- Is it counted in any age band or in the overdue total? _not provided_

## 5. Spreadsheet formulas checked

**Status: Learner-reported completed; detailed results not provided**

- Cells I clicked and what the formula bar showed: _not provided_
- Did every band total and the grand total show a formula? _not provided_

## 6. All three deliverables agree

**Status: Learner-reported completed; detailed results not provided**

| Figure | Sheet | Memo | Slides |
| --- | --- | --- | --- |
| Total still open | _not provided_ | _not provided_ | _not provided_ |
| Overdue (1 to 90 days, disputed excluded) | _not provided_ | _not provided_ | _not provided_ |
| Disputed | _not provided_ | _not provided_ | _not provided_ |

## 7. Policy claims checked against the policy

**Status: Learner-reported completed; detailed results not provided**

The sections the memo cites are: §4.1, §4.3, §5.1, §5.2–5.3, §6.2 and §11, and it names sections 4 to 6 as its source.

| Section | What the memo claims | Right? |
| --- | --- | --- |
| _not provided_ | _not provided_ | _not provided_ |
| _not provided_ | _not provided_ | _not provided_ |
| _not provided_ | _not provided_ | _not provided_ |

---

## Claude's automated cross-check (9 December 2026)

This is Claude's work, not yours. It does not complete any check above, and it did not audit the memo's policy citations (check 7).

<details>
<summary>Open this only after your own checks</summary>

- `figures.csv` was rebuilt from `copperleaf/invoices.csv`, applying only the 34 "matched" rows of `payment-matches.csv` and leaving all 8 "needs a person" payments unapplied. Result: 43 open invoices, the same as `figures.csv` row for row (customer, dates, amount, days overdue, band). No source-data error was found, so `figures.csv` was not changed.
- Total still open 40,048.40 = overdue (1 to 90 days) 19,442.38 + not yet due 19,521.96 + disputed 1,084.06. Bands: 1-30 12,722.96; 31-60 5,304.66; 61-90 1,414.76; over 90 0.00.
- The workbook, recalculated in LibreOffice on a copy, gave the same band totals, grand total, and per-customer totals and oldest days as `figures.csv` (19 customers).
- Every money figure in the memo and the slides matches a figure derivable from `figures.csv`.

</details>

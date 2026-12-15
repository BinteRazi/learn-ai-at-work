# Step 04 spreadsheet check guide (DRAFT)

**Status: DRAFT prepared by Claude to help you check. Nothing here has been checked or signed by a person.** The "Your result" and "Your check" boxes are blank on purpose: only you can fill them. This guide does not fill in `fact-check.md`, and it signs nothing.

It covers the seven starred lines in `work/fact-check.md`: A1, A2, A17, A18, A22, B18 and B19.

## How to use this guide

- The "Expected" values were recomputed by Claude from the source rows with a script. They tell you what to compare against. If your sheet disagrees, do not change your sheet to match: find out why, starting from the source file.
- Each check has a manual cross-check, a second route to the same answer. Do both.
- The formulas work in Excel and LibreOffice Calc. If your computer uses semicolons in formulas (some LibreOffice and European settings), replace each comma between arguments with a semicolon.
- **Unresolved payment allocations:** figures.csv still lists INV-4242, INV-4247, INV-4197, INV-4256 and INV-4220 at full amounts. PAY-9035, PAY-9036, PAY-9037 and PAY-9038 each have 0.00 applied and are marked needs a person. Matching amounts are not proof of allocation. Do not change the workbook inputs or confirmed totals; see note-for-rosa.md and fact-check.md, items D5 and D5a.

## Setup: build a new workbook without touching the source files

1. Open a new, empty workbook and save it at once under a new name, for example `step-04-check.xlsx`. Never save over `figures.csv` or `customers.csv`.
2. Rename the first sheet `figures`. Open `step-02-three-deliverables/work/claude/figures.csv`, select everything, copy it, paste it into `figures` at cell A1, then close the CSV **without saving**. Columns: A `invoice_no`, B `customer`, C `invoice_date`, D `due_date`, E `amount_still_open`, F `days_overdue`, G `age_band`. The data is rows 2 to 44.
3. Add a sheet called `customers`. Do the same with `copperleaf/customers.csv` (paste at A1, close without saving). Columns: A `customer_id`, B `name`, C `type`, D `credit_limit`. The data is rows 2 to 31. Credit limits come only from this file (policy 3.2), so do not use the superseded sheet in `copperleaf/archive/`.
4. Add a sheet called `check` for your formulas.

### Three things that can go quietly wrong

- **Dates in the age band column.** Excel may turn the text "1-30" in column G into a date (30 January). That is why the checks below use the numeric column F (`days_overdue`) for the bands, not column G. Column G is used only for the word "Disputed".
- **Numbers stored as text.** If a sum comes out as 0 or too low, the amounts in column E may be text. Check with P2 below.
- **Dates stored as text.** If P4 shows `#VALUE!`, the dates in column D came in as text. Wrap the reference in `DATEVALUE(...)`.

### Preparation checks (not starred, but run them first)

| # | What it confirms | Formula | Expected | Your result |
| --- | --- | --- | --- | --- |
| P1 | 43 invoice rows | `=COUNTA(figures!A2:A44)` | 43 | |
| P2 | All 43 amounts are real numbers | `=COUNT(figures!E2:E44)` | 43 | |
| P3 | 19 distinct customers | `=SUMPRODUCT(1/COUNTIF(figures!B2:B44,figures!B2:B44))` | 19 | |
| P4 | Days overdue match 2 November 2026 on every row | `=SUMPRODUCT(--(DATE(2026,11,2)-figures!D2:D44<>figures!F2:F44))` | 0 | |

## The seven checks

### A1: total owed

Claim: "customers owed Copperleaf **40,048.40**".

| | |
| --- | --- |
| Formula | `=SUM(figures!E2:E44)` |
| Expected | 40,048.40 |
| Manual cross-check | Select column E rows 2 to 44 and read the Sum in the status bar. Or add the four overdue components from A17 (1 to 30, 31 to 60, 61 to 90 and the disputed invoice) to the not-yet-due amount from A18: five components in all. The result should equal A1. |
| Your result | |
| Your check | |

### A2: total overdue

Claim: "**20,526.44** ... is overdue" (and "about 51 percent").

| | |
| --- | --- |
| Formula | `=SUMIF(figures!F2:F44,">0",figures!E2:E44)` |
| Expected | 20,526.44, from 18 invoices (`=COUNTIF(figures!F2:F44,">0")`) |
| Share | `=SUMIF(figures!F2:F44,">0",figures!E2:E44)/SUM(figures!E2:E44)` should show 51.25 percent, so "about 51" is fair |
| Manual cross-check | Filter column F for values above 0, then read the Sum of column E in the status bar. Also check that no invoice is due exactly today: `=COUNTIF(figures!F2:F44,0)` should be 0. |
| Your result | |
| Your check | |

### A17: overdue bands add up to the total overdue

Claim: the four overdue rows (1 to 30, 31 to 60, 61 to 90, and the disputed invoice) add to **20,526.44**.

The disputed invoice (INV-4199) is 33 days overdue, so a plain "31 to 60" formula would swallow it. Each band formula below therefore excludes the word "Disputed" in column G.

| Row | Formula | Expected |
| --- | --- | --- |
| 1 to 30 days | `=SUMIFS(figures!E2:E44,figures!F2:F44,">=1",figures!F2:F44,"<=30",figures!G2:G44,"<>Disputed")` | 12,722.96 (12 invoices) |
| 31 to 60 days | `=SUMIFS(figures!E2:E44,figures!F2:F44,">=31",figures!F2:F44,"<=60",figures!G2:G44,"<>Disputed")` | 5,304.66 (4 invoices) |
| 61 to 90 days | `=SUMIFS(figures!E2:E44,figures!F2:F44,">=61",figures!F2:F44,"<=90",figures!G2:G44,"<>Disputed")` | 1,414.76 (1 invoice) |
| Disputed | `=SUMIF(figures!G2:G44,"Disputed",figures!E2:E44)` | 1,084.06 (INV-4199, Brickyard Bistro, 33 days) |
| **Sum of the four** | `=SUM(` the four cells `)` | **20,526.44** |

| | |
| --- | --- |
| Manual cross-check | The sum of the four must equal your A2 result: `=ROUND(sum_of_four - A2_cell, 2)` should be 0. Without the disputed row the bands total 19,442.38. That figure is not in the summary; it is only there to show the reconciliation. Also check that no invoice is more than 90 days overdue: `=MAX(figures!F2:F44)` should be 72. |
| Your result | |
| Your check | |

### A18: not yet due plus overdue equals total owed

Claim: "Not yet due 19,521.96" and "Total owed 40,048.40".

| | |
| --- | --- |
| Formulas | Not yet due: `=SUMIF(figures!F2:F44,"<0",figures!E2:E44)`. Then `=ROUND(that + A17_total - A1_cell, 2)` |
| Expected | Not yet due 19,521.96 from 25 invoices (`=COUNTIF(figures!F2:F44,"<0")`). 19,521.96 + 20,526.44 = 40,048.40, so the difference is 0. |
| Manual cross-check | Check that the three groups cover every row: 25 not yet due + 18 overdue = 43 (P1). |
| Your result | |
| Your check | |

### A22: Harbourline's balance against its credit limit

Claim: "10,211.79 across five unpaid invoices ... about 41 percent of its credit limit of 25,000", with the oldest invoice 72 days past due.

| Item | Formula | Expected |
| --- | --- | --- |
| Balance | `=SUMIF(figures!B2:B44,"Harbourline Hotels Group",figures!E2:E44)` | 10,211.79 |
| Invoice count | `=COUNTIF(figures!B2:B44,"Harbourline Hotels Group")` | 5 |
| Credit limit | `=VLOOKUP("Harbourline Hotels Group",customers!B2:D31,3,FALSE)` | 25,000 (row C001) |
| Percent of limit | `=balance/limit*100` | 40.85, so "about 41" |
| Share of total owed | `=balance/SUM(figures!E2:E44)*100` | 25.50, so "about 25" |
| Oldest invoice | `=MAXIFS(figures!F2:F44,figures!B2:B44,"Harbourline Hotels Group")` | 72 |

| | |
| --- | --- |
| Manual cross-check | Filter column B for Harbourline and add the five amounts by hand: 1,414.76 + 1,115.12 + 2,583.78 + 2,852.39 + 2,245.74. Then find row C001 in `customers.csv` and read its limit yourself. A `#N/A` in the limit formula means the name is spelled differently in the two files. |
| Your result | |
| Your check | |

### B18: does the policy's 10 percent over-limit trigger apply to any account?

Claim: "No account is over its credit limit." (The summary also notes that the policy words the 10 percent test two ways: "more than 10 percent over" in 4.1, "10 percent over the limit" in Appendix A.)

This check has two parts. Do them separately, because the spreadsheet cannot tell you what the policy means.

**Part 1: read the policy (no formulas).** Open `copperleaf/policies/credit-and-collections-policy.md` and read 3.1, 3.2, 4.1 (second bullet), Appendix A and Appendix B ("Balance"). Write in your own words what the test is and what counts in the balance. Note that 4.1 says "more than 10 percent over" and Appendix A says "10 percent over the limit". Which one controls is a question for Rosa (`work/note-for-rosa.md`, item 3). Do not decide it here.

| | |
| --- | --- |
| Your reading of the test | |
| Balance includes (policy words) | |

**Part 2: test every customer against the limits.** Build the `balances` sheet:

1. In `balances`, copy `figures!B2:B44` into A2, then remove duplicates (Excel: Data, Remove Duplicates; LibreOffice: Data, More Filters, Standard Filter, tick "No duplications"). You should have 19 names in A2:A20.
2. Fill down these columns from row 2 to row 20:

| Column | Heading | Formula in row 2 |
| --- | --- | --- |
| B | Balance | `=SUMIF(figures!$B$2:$B$44,A2,figures!$E$2:$E$44)` |
| C | Limit | `=VLOOKUP(A2,customers!$B$2:$D$31,3,FALSE)` |
| D | Balance as share of limit | `=B2/C2` (format as percent) |
| E | Over limit? | `=IF(B2>C2,"OVER LIMIT","within limit")` |
| F | More than 10 percent over? | `=IF(B2>1.1*C2,"MORE THAN 10% OVER","no")` |
| G | At or over 110 percent? | `=IF(B2>=1.1*C2,"AT OR OVER 110%","no")` |

3. Summary cells:

| What | Formula | Expected |
| --- | --- | --- |
| Balances add to total owed | `=ROUND(SUM(B2:B20)-SUM(figures!E2:E44),2)` | 0 |
| Names not found in the customer list | `=SUMPRODUCT(--ISNA(C2:C20))` | 0 |
| Accounts over their limit | `=COUNTIF(E2:E20,"OVER LIMIT")` | 0 |
| Accounts more than 10 percent over | `=COUNTIF(F2:F20,"MORE*")` | 0 |
| Accounts at or over 110 percent | `=COUNTIF(G2:G20,"AT OR*")` | 0 |

Columns F and G are there so you can see the result under either reading of the wording. Today both give the same answer because no balance is anywhere near the boundary. That says nothing about which wording the policy intends.

| | |
| --- | --- |
| Manual cross-check | Sort column D from largest to smallest and look at the top three by eye. Then check one customer completely by hand, from the invoices to the limit in `customers.csv`. |
| Limits of this check | It covers the 19 customers with open invoices in `figures.csv`. The other 11 customers in `customers.csv` have no open invoice there, so their balance is zero only if `figures.csv` lists every open invoice. That is an assumption the files cannot prove. |
| Your result | |
| Your check | |

### B19: the highest balance against its limit

Claim: "The highest is The Lantern Room, with a balance of 6,484.91 against a limit of 7,000 (92.64 percent)."

| Item | Formula | Expected |
| --- | --- | --- |
| Highest share | `=MAX(balances!D2:D20)` | 92.64 percent |
| Who it is | `=INDEX(balances!A2:A20,MATCH(MAX(balances!D2:D20),balances!D2:D20,0))` | The Lantern Room |
| Its balance | `=SUMIF(figures!B2:B44,"The Lantern Room",figures!E2:E44)` | 6,484.91 (5 invoices) |
| Its limit | `=VLOOKUP("The Lantern Room",customers!B2:D31,3,FALSE)` | 7,000 (row C015) |
| Next two, for context | read from your sorted column D | Morning Tide Coffee 61.60 percent, Westgate College Catering 50.25 percent |

| | |
| --- | --- |
| Manual cross-check | Add the five Lantern Room invoices by hand: 1,245.69 + 1,614.43 + 1,974.83 + 360.92 + 1,289.04. Divide by 7,000. The result should be 92.64 percent. |
| Your result | |
| Your check | |

## Optional extra checks (not starred)

| Line in `fact-check.md` | Check | Expected |
| --- | --- | --- |
| A19 | The largest customer balance is Harbourline. Sort column B of `balances` by Balance, largest first. | Harbourline 10,211.79, then Westgate College Catering 7,538.14, then The Lantern Room 6,484.91 |
| A10 | Payment terms are 30 days on every row: `=SUMPRODUCT(--(figures!D2:D44-figures!C2:C44<>30))` | 0 |

Also note for later: the largest single invoice is not Harbourline's (INV-4224, Westgate College Catering, is 3,037.99). The summary uses "single exposure" to mean one customer's whole balance and says so ("across five unpaid invoices"), but you may want to decide whether that wording is clear enough.

## What this guide does not do

- It does not fill in the "Your check" columns or the sign-off in `fact-check.md`.
- It does not decide C1 (currency), C3 (the removed "differ only" sentence and the wording that replaced it), C6 (hold status) or C7. Those need Rosa or your own judgement.
- It does not decide the payment question for INV-4242 and INV-4247 (`work/note-for-rosa.md`, item 4; `work/fact-check.md`, D5). The workbook and this guide follow `figures.csv` as it stands.
- It does not confirm which policy wording controls for 60 days or 10 percent. Those are Rosa's questions in `note-for-rosa.md`.
- It does not check page length. Do that in the layout that will actually be sent.

# Step 04 fact-check

**Status: DRAFT prepared by Claude. Learner sign-off recorded below. The learner confirms personally completing and verifying all learner-owned human checks; recorded checks are listed in the Verification record below. Entries labelled Claude automated check remain automated evidence, not personal verification.** Rosa's approval remains pending; required Finance and bank approvals remain pending where required; unresolved payment decisions remain open; the bank-facing summary is not approved for sending.

Summary checked: `work/bank-summary.md`, the current one-page version. It was edited after Round 3, on the learner's instruction, in these ways: the unsupported sentence "They differ only for an invoice exactly 60 days overdue" was removed; the 60-day wording is now described across all three policy places (4.1, 5.1 and Appendix A); the 10 percent wording is described as a second two-way point; The Lantern Room's balance, limit and percentage were added; and the Sources line now mentions Appendix A. Those edits have not had an independent review, and `goal.md` allows no further round. A later, layout-only round of edits (no figure changed) made it fit one page again: the title no longer says "Monday"; "and come from 43 invoices and 19 customers" became "(43 invoices, 19 customers)"; the hold paragraph's explanation of what sections 4.2 to 4.3 and 5.1 cover was shortened to the section numbers alone; "which is" was dropped from the Harbourline sentence; the Sources line was compacted ("v4.0, incl. Appendix A", "(2 November 2026)") with all three sources kept; and the age table's column widths were set. These edits have not had an independent review either. Everything below is written against the current summary, line by line, in the order the summary says it.

Source files:

- **F** = `step-02-three-deliverables/work/claude/figures.csv` (43 data rows, one per open invoice; columns `invoice_no, customer, invoice_date, due_date, amount_still_open, days_overdue, age_band`)
- **C** = `copperleaf/customers.csv` (30 customers; columns `customer_id, name, type, credit_limit, payment_terms_days, account_status, contact_role, contact_email`). The summary uses it for credit limits only.
- **P** = `copperleaf/policies/credit-and-collections-policy.md` (version 4.0)
- **W** = `copperleaf/payments-week-44.csv` (used only for the open point D5)

All sums and ratios below were recomputed by Claude from the rows of F and C with exact decimal arithmetic. The learner confirms completing the required manual spreadsheet checks; their recorded outcomes appear below and in the workbook. A Claude recalculation is an automated check, not a human check.

## Verification record

**Confirmed by the learner (personally verified; recorded in `spreadsheet-check.xlsx`, column H):**

| Check | What the learner confirmed | Workbook cell |
| --- | --- | --- |
| A1 ★ | Manually calculated total owed = 40,048.40 | G12 / H12 |
| A1, second reconciliation | Personally added the four overdue components to the not-yet-due amount; total = 40,048.40 | G13 / H13 |
| A2 ★ | Manually checked total overdue = 20,526.44 | G15 / H15 |
| A2, overdue share | Personally calculated overdue as 51.25% of total owed | G17 / H17 |
| A2, due-date edge | Personally checked that 0 invoices are due exactly on 2 November 2026 | G18 / H18 |
| B18, customer-name part only | Compared the 19 names in `balances` with the unique names in F and with the names in C; all matched (names not found = 0) | G44 / H44 |
| A17 | Personally checked the overdue-band reconciliation and that disputed INV-4199 (33 days overdue) is separate and excluded from 31–60 | G20:G25 / H20:H25 |
| A18 | Personally checked not-yet-due 19,521.96 and that it plus overdue equals total owed 40,048.40 | G29, G31 / H29, H31 |
| A18, invoice count and coverage | Personally checked that there are 25 not-yet-due invoices and that 25 not-yet-due plus 18 overdue gives 43 invoices | G30 / H30; G32 / H32 |
| A22 | Personally checked Harbourline: 10,211.79 across five unpaid invoices; limit 25,000; approximately 41%; oldest invoice 72 days past due | G34:G37, G39 / H34:H37, H39 |
| A22, share of total owed | Personally checked Harbourline's share of total owed = 25.50% | G38 / H38 |
| B19 | Personally checked The Lantern Room is highest at approximately 93% of its credit limit; balance 6,484.91; limit 7,000; ratio 92.64% | G49:G52 / H49:H52 |
| B18 part 1, policy reading | Personally read sections 3.1, 3.2, 4.1 (second bullet), Appendix A and Appendix B; reported both wordings and left the exact 10% boundary for Rosa | H41 |
| B18 part 1, balance definition | Personally verified that balance includes everything owed, due or not yet due, and that section 3.1 includes not-yet-due invoices in the credit limit | H42 |
| B18 part 2, balance reconciliation | Personally confirmed the difference is 0.00; sorted a copy of balances by column D, checked the top three by eye, and checked one customer from invoices through to the credit limit in customers.csv | G43 / H43 |
| B18 part 2, credit-limit comparisons | Personally checked 0 accounts over their credit limit, 0 more than 10% over, and 0 at or over 110% of the limit | G45:G47 / H45:H47 |
| A19, largest customer balances | Personally sorted a copy by column B, largest first; confirmed 10,211.79, 7,538.14 and 6,484.91 in first, second and third place, with Harbourline Hotels Group largest | G58:G61 / H58:H61 |
| A10 | Personally checked that the number of invoices with non-30-day terms is 0 | G62 / H62 |
| D6, intended-layout human check | Learner confirms completing the PDF check in the intended sending format; the format and specific result are not stated here | Learner confirmation, 11 December 2026 |

The learner confirms personally completing and verifying the learner-owned human checks listed above and the intended-layout PDF check (D6). No PDF format or result beyond completion is asserted here. The exact 10% policy boundary remains a question for Rosa; the numeric comparison is verified separately.

**Claude automated checks (not human verification):** Claude recalculated formula-driven checks from the source CSVs and compared them with the workbook results. Any entries marked USER VERIFIED above also have separate learner confirmation; automated results alone do not count as the learner's check.

**Manual verification status:** H13 (A1 second total reconciliation), H17 (A2 overdue share), H18 (A2 invoices due exactly on 2 November), H51 (B19 Lantern Room balance), and H52 (B19 Lantern Room credit limit and ratio) are now personally verified; no specific manual cross-check remains pending. Other non-user-verified results are Claude automated notes in H7:H10, H16, H26:H27 and H53:H56. Those notes are not personal verification. No active human-check cell is blank. H45:H47 and A10 (H62) are also user-verified. The exact 10% policy boundary remains a separate question for Rosa, not a pending numeric comparison.

## A. Figures

### Opening summary paragraph

| # | Claim in the summary | Source and where | Claude's calculation | Claude's result | Your check |
| --- | --- | --- | --- | --- | --- |
| A1 ★ | "customers owed Copperleaf **40,048.40**" | F, column `amount_still_open`, all 43 rows | Sum of all 43 rows | 40,048.40, matches | User verified against the workbook and source data. |
| A2 ★ | "**20,526.44** ... is overdue" | F, rows with `days_overdue` above 0 (18 rows) | Sum of those 18 rows | 20,526.44, matches. Cross-check: the three age bands plus the disputed row (A13 to A16) give the same figure | User verified against the workbook and source data. |
| A3 | "about 51 percent" | A2 / A1 | 20,526.44 / 40,048.40 × 100 | 51.25 percent, so "about 51" is fair | User personally verified the overdue share is 51.25% (H17). |
| A4 | "meaning past its due date and not fully paid" | P Appendix B, "Overdue" | "past the due date and not fully paid" | Matches the policy wording | |
| A5 | "19,521.96 is not yet due" | F, `age_band` = "Not yet due" (25 rows) | Sum of 25 rows. Also checked that `days_overdue` is below 0 for every one of them | 19,521.96, matches | |
| A6 | "Figures follow the open-invoice list; four week-44 payment allocations remain unconfirmed and are not adjusted" | F and W | The summary uses the confirmed amounts in F and states that four allocations remain unresolved | Matches the available sources; see D5 and D5a for the questions for Rosa |
| A7 | "43 invoices" | F, row count | Count of data rows | 43, matches | |
| A8 | "19 customers" | F, column `customer` | Count of distinct names | 19, matches | |
| A9 | "On 2 November 2026" (also in the title and the sources line) | F, `due_date` and `days_overdue` | Recomputed 2 November 2026 minus `due_date` for the 18 rows with `days_overdue` above 0, and checked the 25 "Not yet due" rows have `due_date` after 2 November | 0 mismatches. (The as-of date itself comes from the task, not from a column in F.) | User personally checked 0 invoices are due exactly on 2 November 2026 (H18). |

### Age table and its lead-in

| # | Claim in the summary | Source and where | Claude's calculation | Claude's result | Your check |
| --- | --- | --- | --- | --- | --- |
| A10 | "Payment terms are 30 days from the invoice date" | P 2.1; F `invoice_date` and `due_date` | Checked `due_date` minus `invoice_date` for all 43 rows. (Cross-check only: C `payment_terms_days` is 30 for all 19 customers) | 30 days in every row, matches P 2.1 | User personally verified non-30-day terms = 0 (H62). |
| A11 | "'Days past due' counts the days after the due date" | P 5.1 ("counted in days after the due date"); F `days_overdue` | Same recomputation as A9 | Matches | |
| A12 | Table row "Not yet due 19,521.96" | F, `age_band` = "Not yet due" | See A5 | Matches | User personally verified the not-yet-due total (H29). |
| A13 | "1 to 30 days past due 12,722.96" | F, `age_band` = "1-30" | 12 rows (INV-4206, 4207, 4217, 4220, 4221, 4224, 4231, 4234, 4237, 4238, 4242, 4245) summed | 12,722.96, matches | User personally verified the overdue-band reconciliation (H20). |
| A14 | "31 to 60 days past due 5,304.66" | F, `age_band` = "31-60" | 4 rows (INV-4161, 4193, 4196, 4197) summed | 5,304.66, matches | User personally verified disputed INV-4199 is excluded from this band (H21). |
| A15 | "61 to 90 days past due 1,414.76" | F, `age_band` = "61-90" | 1 row (INV-4141) | 1,414.76, matches | User personally verified the overdue-band reconciliation (H22). |
| A16 | "Past due and under dispute (33 days past due, shown separately) 1,084.06" | F, row INV-4199 (Brickyard Bistro), `age_band` = "Disputed", `days_overdue` = 33 | 1 row | 1,084.06 and 33 days, matches | User personally verified INV-4199 is shown separately as disputed (H23). |
| A17 ★ | "Total overdue 20,526.44" | A13 to A16 | 12,722.96 + 5,304.66 + 1,414.76 + 1,084.06 | 20,526.44, matches A2. The bands alone, without the disputed row, total 19,442.38 (not in the summary; shown so you can see the reconciliation) | User personally verified the overdue components plus separate disputed amount reconcile to total overdue (H24:H25). |
| A18 ★ | "Total owed 40,048.40" | A12 and A17 | 19,521.96 + 20,526.44 | 40,048.40, matches A1 | User personally verified 19,521.96 not yet due plus overdue equals 40,048.40 (H29, H31); 25 not-yet-due invoices plus 18 overdue invoices cover all 43 (H30, H32). |

### Largest single exposure

"Exposure" is read as a customer's whole balance, as in `goal.md` criterion 2.

| # | Claim in the summary | Source and where | Claude's calculation | Claude's result | Your check |
| --- | --- | --- | --- | --- | --- |
| A19 | Harbourline Hotels Group is the "largest single exposure" | F, balance by customer | Summed `amount_still_open` per customer for all 19. Top three: Harbourline 10,211.79; Westgate College Catering 7,538.14; The Lantern Room 6,484.91 | Harbourline is the largest, matches | User personally verified ranked balances 10,211.79, 7,538.14 and 6,484.91, and Harbourline is largest (H58:H61). |
| A20 | "owes **10,211.79** across five unpaid invoices" | F, Harbourline rows: INV-4141 1,414.76; INV-4161 1,115.12; INV-4193 2,583.78; INV-4207 2,852.39; INV-4238 2,245.74 | Sum | 10,211.79 across 5 invoices, matches | User personally verified the 10,211.79 balance across five unpaid invoices (H34:H35). |
| A21 | "about 25 percent of the total owed" | A20 / A1 | 10,211.79 / 40,048.40 × 100 | 25.4986 percent, so "about 25" is fair. See also D3 | User personally checked Harbourline's share of total owed = 25.50% (H38). |
| A22 ★ | "about 41 percent of its credit limit of 25,000" | C, row C001 (Harbourline Hotels Group), `credit_limit` = 25,000; P 3.2 (C is the valid source of limits) | 10,211.79 / 25,000 × 100 | 40.85 percent, so "about 41" matches, and the limit is 25,000 | User personally verified the 25,000 limit and approximate 41% ratio (H36:H37). |
| A23 | "All five are past due" (also "all of it overdue" in the opening paragraph) | F, `days_overdue` of the five rows | 72, 58, 38, 29, 5, all above 0 | Matches | |
| A24 | "the oldest is 72 days past due" | F, INV-4141, `due_date` 2026-08-22 | Maximum of the five | 72, matches | User personally verified the oldest invoice is 72 days past due (H39). |

## B. Policy claims

| # | Claim in the summary | Source and where | What the source says | Result | Your check |
| --- | --- | --- | --- | --- | --- |
| B1 | "Credit and Collections Policy (version 4.0, in force since 1 March 2026)" | P header table: "Version 4.0"; "Effective from 1 March 2026" | Same | Matches | |
| B2 | "a person sends every reminder" | P 5.3 | "No reminder may be sent by any tool automatically. A person reads and sends every customer message." | Matches | |
| B3 | "Our Credit Controller sends reminders at 7 and 21 days past due" | P 5.1 table, rows 7 and 21, "Who" column | 7: "Friendly reminder email"; 21: "Second reminder, with a statement of the account"; both "Credit Controller" | Matches | |
| B4 | "and phones the customer at 35 days" | P 5.1 table, row 35 | "Phone call to the customer's accounts contact", "Credit Controller" | Matches | |
| B5 | "Our Finance Manager signs a final notice at 45 days" | P 5.1 table, row 45; P 11 ("Final notice (45 days)": Draft / Sign and send) | "Final notice, signed by the Finance Manager" | Matches | |
| B6 | "For a disputed invoice, reminders stop until it is settled; the account's other invoices are still chased" | P 6.2 (also 5.2) | "Reminders stop for a disputed invoice until the dispute is settled. Other invoices on the same account are still chased." | Matches. The summary does not say or imply that a dispute stops collection of other invoices | |
| B7 | "An account can be placed on hold (policy sections 4.2 to 4.3 and 5.1)" | P 4.2, 4.3 and 5.1 | 4.2 says what a hold means; 4.3 says who proposes and approves; 5.1 is the reminder schedule (its last row also names the hold) | The section numbers match what each section covers. (The summary no longer spells out what each section covers; the sentences that follow state the content of 4.2 to 4.4, see B8 to B10) | |
| B8 | "While on hold, no new orders are delivered on credit" | P 4.2 | "While an account is on hold, no new orders are delivered on credit." | Matches | |
| B9 | "The Credit Controller proposes a hold. The Finance Manager approves it" | P 4.3; P 11 ("Place an account on hold": Propose / Approve) | "The Credit Controller proposes a hold. The Finance Manager approves it." | Matches | |
| B10 | The Finance Manager "is the only person who can lift it" | P 4.4; P 11 ("Lift a hold": Finance Manager, Approve) | "Only the Finance Manager may lift a hold" | Matches. (The summary does not state the conditions for lifting one.) | |
| B11 | "The policy says a hold applies when an invoice is 'more than 60 days' overdue (section 4.1)" | P 4.1, first bullet | "any invoice is more than **60 days overdue**" | Matches, and the quoted words are in the policy | |
| B12 | "the reminder schedule (section 5.1) and Appendix A list the hold at 60 days without 'more than'" | P 5.1 table, row 60 (column "Days overdue"); P Appendix A, "Hold trigger" row | 5.1: "60 \| Account placed on hold (section 4) \| Finance Manager". Appendix A: "60 days overdue, or 10 percent over the limit" | Matches: neither says "more than" | |
| B13 | "The policy does not say which wording controls at the exact boundary, so Copperleaf's Finance Manager is to confirm both points" | P 4.1, 5.1 and Appendix A read together; `work/note-for-rosa.md` items 2 and 3 | The policy has no rule saying which wording wins at exactly 60 days or exactly 10 percent over | Matches as a statement about what the policy lacks. Who confirms is a plan, not a policy fact: Rosa is the Finance Manager and the draft note asks her. See C3 and D1 | |
| B14 | "No invoice is exactly 60 days overdue today (the nearest is 58 days)" | F, `days_overdue`, all 43 rows | The highest values, in order: 72, 58, 38, 37, 36, 33 | No invoice is at exactly 60; the nearest is 58 (INV-4161), matches | |
| B15 | "Harbourline's oldest invoice is 72 days overdue, which is past 60 days under every wording of the policy, so it meets the test for a hold" | A24 and P 4.1, 5.1 and Appendix A | INV-4141 is 72 days overdue, which is more than 60 and at least 60 | Matches | |
| B16 | "The figures do not show whether a hold has been placed" (see C6) | F, column list | F has no hold-status column | Matches for F. See C6 for what C shows. The summary does not claim any account has been placed on hold | |
| B17 | "The 10 percent test is also worded two ways: 'more than 10 percent over' the credit limit (section 4.1) and '10 percent over the limit' (Appendix A)" | P 4.1, second bullet; P Appendix A | 4.1: "the balance is more than **10 percent over** the credit limit". Appendix A: "10 percent over the limit" | Matches | |
| B18 ★ | "No account is over its credit limit" | F balances and C `credit_limit`, all 19 customers (every name in F is in C once). P 3.1, 3.2 and Appendix B ("Balance: everything a customer owes, due or not yet due") | Balance as a percentage of limit for each of the 19, tested at over 100 percent (and, for the 10 percent wording, at over and at or over 110 percent) | Highest is 92.64 percent, so none is over 100 percent, and none is over or at 110 percent. Matches. Learner personally verified the names, policy/balance reading, and all three numeric comparisons (see Verification record) | User verified names and H41:H47 against the workbook and source data. |
| B19 ★ | "The highest is The Lantern Room, with a balance of 6,484.91 against a limit of 7,000 (92.64 percent)" | F (Lantern Room rows: 1,245.69; 1,614.43; 1,974.83; 360.92; 1,289.04) and C row C015, `credit_limit` = 7,000 | 6,484.91 / 7,000 × 100 | 6,484.91, 7,000 and 92.64 percent all match. The next highest is Morning Tide Coffee at 61.60 percent | User personally verified the highest ratio and customer (H49:H50), balance 6,484.91 (H51), and limit 7,000 / ratio 92.64% (H52). |
| B20 | Sources line: open-invoice figures (2 November 2026); policy v4.0, incl. Appendix A; customer list (credit limits) | F, P, and C used only for `credit_limit` (A22, B18, B19). P 3.2 names `customers.csv` as the only valid source of limits | Read | Matches the files used | |

## C. Wording in the summary that is not directly in a source

Decide for each whether you can defend it, or want it changed.

| # | Wording | What I found | Your decision |
| --- | --- | --- | --- |
| C1 | "[Rosa to confirm the currency]" and "Amounts are in Copperleaf's invoicing currency" | No source (F, C, P or W) names a currency. This is an open placeholder. Rosa must confirm it, or the claim must be removed, before signing. I have not contacted anyone. | |
| C2 | "customers owed Copperleaf" and "Our Credit Controller", "Our Finance Manager" | The roles are the policy's own (P 5.1, 11). The words "our" and "owed Copperleaf" are plain wording, not claims from a source. | |
| C3 | The old sentence "They differ only for an invoice exactly 60 days overdue" | **Removed from the summary on the learner's instruction.** It was a reasoned reading, not something the policy says (Round 3 finding M2). The summary now says only that the policy words the 60-day and 10 percent tests more than one way and does not say which controls at the exact boundary (B11 to B13, B17). Nothing in the summary resolves the question; it stays with Rosa. | |
| C4 | "the reminder schedule (section 5.1) ... list the hold at 60 days" | Plain wording for the table row "60"; not a quotation. | Accepted (earlier round) |
| C5 | "past its due date and not fully paid" | The policy's own words (Appendix B). F's `amount_still_open` can be a part-paid amount, so "not yet paid" could be read as excluding part-payments. | Accepted (earlier round) |
| C6 | "The figures do not show whether a hold has been placed" | True of F. C has an `account_status` column: Harbourline Hotels Group is "Active - under review", and the only two values in C are "Active" and "Active - under review"; no customer is "On hold". That is not proof that no hold exists, and the summary uses C for credit limits only, so I have not used it as a source for this sentence. | |
| C7 | "so Copperleaf's Finance Manager is to confirm both points" | A plan stated in plain words, not a claim from a source. It matches the draft `note-for-rosa.md`, which has not been sent. If Rosa would rather the bank-facing page not mention the open wording at all, that is her decision (Round 3, question 4). | |

## D. Open points found while checking

**D1. The hold wording appears in three places in the policy, and the 10 percent wording in two. None is resolved.** P 4.1 says "more than 60 days overdue". P 5.1 shows the hold at row "60". P Appendix A says "60 days overdue, or 10 percent over the limit". For the credit limit, P 4.1 says "more than 10 percent over" and Appendix A says "10 percent over the limit". Which wording controls at exactly 60 days, and at exactly 10 percent over, is a question for Rosa (`work/note-for-rosa.md`, items 2 and 3). No figure or conclusion changes today: no invoice is at exactly 60 days (B14), Harbourline's is at 72 (B15), and no account is over its limit at all (B18).

**D2. Review rounds.** Round 1 (Claude, review only), Round 2 (ChatGPT, independent) and Round 3 (ChatGPT, fresh conversation, final round) are recorded in `work/rounds.md`. Round 3 gave **Grade 2 overall (13/15)**: criteria 1 to 3 at Grade 3 (criterion 3 borderline), criteria 4 and 5 at Grade 2, no wrong figure or policy claim found. Its recalculation is not a substitute for your own spreadsheet check. `goal.md` allows no further review round ("Stop after three rounds"). The edits listed at the top of this file were made after Round 3 and have not been independently reviewed. The Round 3 mandatory wording issue M2 has been addressed by removing the sentence, not by hedging it.

**D3. Rounding.** A3 (51.25 percent) and A21 (25.4986 percent) are fine as "about"; you may prefer "just over half" and "about a quarter".

**D4. Currency.** Still unconfirmed (C1). The placeholder and the draft banner must stay until Rosa confirms.

**D5. OPEN QUESTION FOR ROSA: payments received against INV-4242 and INV-4247.** F lists two invoices at their full invoice amount, but `copperleaf/payments-week-44.csv` records a payment against each, and F does not net it off. Claude has not changed any figure, any source file or the confirmed totals; this is a question about how Rosa wants these two payments treated.

| Invoice | Customer | Amount still open in F | Payment in W | What the payment is |
| --- | --- | --- | --- | --- |
| INV-4242 | Station Square Kiosks | 281.05 | PAY-9036, 28 Oct 2026, 401.05 | More than the invoice (an overpayment of 120.00) |
| INV-4247 | Bluebell Tea House | 100.99 | PAY-9035, 27 Oct 2026, 50.49 | 50.50 shortfall; invoice identified, reason and posting treatment unresolved |

Why it matters: the summary now says figures follow F and that four week-44 allocations remain unresolved and unadjusted (A6). The policy defines "overdue" as "past the due date and not fully paid". Policy section 8.1 says a payment larger than the invoice is recorded in the unallocated payments account and "never applied to an invoice by guesswork", which may be why F leaves INV-4242 at its full amount; the policy does not say how a part-payment such as the one on INV-4247 should be shown. If either payment should reduce the amount shown, the total owed, the age bands, the overdue total and the percentages could change. Claude has not worked out any adjusted total, because the treatment is Rosa's to decide. Every figure in this file is therefore confirmed against F, not against a payments-adjusted ledger. The other 34 invoices in `copperleaf/invoices.csv` that have an unpaid balance but are not in F each have a week-44 payment that equals the invoice amount (INV-4215 has two such payments), so they appear to have been treated as cleared; this is an inference from the files, not a stated rule.

PAY-9035 is 50.49 against 100.99 outstanding on INV-4247, a 50.50 shortfall. The invoice is identified, but the reason for the short payment and its posting treatment remain unresolved. No customer confirmation or authorized Finance decision is documented; no application is implied.

PAY-9036 operational evidence status: all seven required actions are NOT EVIDENCED: (1) keeping the 120.00 overpayment unallocated; (2) callback to the customer's known phone number; (3) not accepting new bank details by email alone; (4) second-person/Finance Manager approval before any bank-detail change; (5) same-day possible-fraud report to the Finance Manager; (6) Finance Manager approval before any refund; and (7) refund only to the bank account already on file if authorized. These are evidence gaps, not proof that the actions were or were not performed.

**D5a. OPEN QUESTION FOR ROSA: two further payments that may already cover invoices shown in full.** Same kind of question as D5. Claude has not allocated either payment, changed any invoice balance, any source file or any confirmed figure. Westgate's remittance explicitly supports PAY-9038's intended split: INV-4197 (1,395.69) and INV-4256 (1,442.92), totaling 2,838.61. This is stronger evidence than a simple amount match. However, internal posting/approval is still not recorded, and no allocation has been made. PAY-9037 remains an amount match only; its reference has no invoice number.

| Payment in W | Received | Amount | Reference | Invoices in F it appears to match | Amount in F |
| --- | --- | --- | --- | --- | --- |
| PAY-9038 | 29 Oct 2026, Westgate College Catering | 2,838.61 | "INV-4256 INV-4197" | INV-4256 1,442.92 + INV-4197 1,395.69 = 2,838.61 exactly | Both at full amount (INV-4256 is in the "Not yet due" band, INV-4197 in "31-60") |
| PAY-9037 | 28 Oct 2026, Riverside Deli | 495.46 | "OCT STATEMENT" (no invoice number) | INV-4220, 495.46, same amount | At full amount (in the "1-30" band) |

Why it matters: unlike the 34 invoices in D5 whose payments equal their amounts, these three invoices still appear in F at full amount. For PAY-9038, the remittance supports the intended split, but no internal allocation has been made. For PAY-9037, the same amount does not establish an allocation; whether it can be tied to INV-4220 without an invoice reference is Rosa's to confirm (`work/note-for-rosa.md`, item 5). If either allocation is recorded, the total owed, the age bands, the overdue total and the percentages could change; no adjusted figure has been worked out. Every figure in this file remains confirmed against F, not against a payments-adjusted ledger.

**D6. PDF and one-page check (latest render).** The current bank-summary.md was rendered directly to work/bank-summary.pdf by Codex from the current Markdown. The PDF is A4 with 2 cm margins and 11 pt body text (title 13 pt; section headings 11.5 pt). It has **1 page**. Codex inspected the latest page image: all text and the Sources line are visible, the table and figures are readable, and no clipping or overlap was observed. The currency placeholder, draft/unsigned status, policy caveats, payment-allocation caveat, Harbourline and Lantern Room figures, disputed line, and source references are present. This is a layout check of this PDF only; it is not a human fact-check and does not imply approval to send. The learner confirms separately completing the human PDF check in the intended sending format; the learner did not specify the format or result in this confirmation. This records completion only, not an additional test result or approval to send.

**D6a. Earlier render (stale, kept for the record).** An earlier version of `work/bank-summary.md` was rendered afresh to `bank-summary.pdf` with the same method as before: pandoc to Word format, then LibreOffice 24.2 to PDF, A4, 2 cm margins, 11 pt Carlito (Calibri-metric) text. Result of inspecting that newly rendered file: **1 page**, A4 (595 x 842 pt), about 1.9 cm of free space at the bottom, no clipped or missing text, the table and bold figures legible, the draft banner and "[Rosa to confirm the currency]" both visible. The check passed for this render only. At the time of this earlier render, it had not been made in Word, Letter size had not been checked, and it still needed to be copied into `work/` and counted in the intended sending layout. The learner later confirmed completing the intended-layout check (D6); no specific format or result is asserted.

**D7. Current status and remaining decisions.**

- The learner confirms all learner-owned human checks are complete. The workbook records the manual spreadsheet checks in column H as user verified; there are no blank active human-check cells. H7:H10, H16, H26:H27 and H53:H56 remain Claude automated notes only, not personal verification.
- The exact 10% policy boundary remains a question for Rosa; the related numeric comparisons (H45:H47) are personally verified.
- Get the currency decision from Rosa (C1). C3 is resolved: the sentence was removed from the summary and Round 3's M2 issue was addressed. Rosa's decisions about C6 (whether the sources support the hold-status statement) and C7 (whether to retain the open policy wording in the bank-facing summary) remain unresolved.
- Ask Rosa the two wording questions (D1) and the payment questions (D5 and D5a).
- D6: the learner confirms the intended-layout PDF check is complete; the specific format and result are not recorded.
- `NOTES.md` currently records the discussion answers, reviewer observations, Check Yourself scores, time and reflection.
- The learner sign-off is recorded below. Rosa's approval remains pending; required Finance and bank approvals remain pending where required; unresolved payment decisions remain open; the bank-facing summary is not approved for sending.

## D8. Codex finalisation checks (automated and source-data cross-checks; not user verification)

On 10 December 2026, Codex checked the workbook and source records. The workbook contains 225 formulas, no cached formula errors, and no references to missing sheets. All 46 populated check results in column G match the Expected column at its displayed precision. The workbook input sheets match the CSVs (the 941 versus 941.00 display is the same amount). The source-data recalculation confirms 43 open rows, 19 customers, total 40,048.40, overdue total 20,526.44, not-yet-due 19,521.96, age bands 12,722.96 / 5,304.66 / 1,414.76, and disputed 1,084.06. Harbourline is 10,211.79 against a 25,000 limit (40.85 percent); The Lantern Room is 6,484.91 against 7,000 (92.64 percent); no listed account is over its limit. All 4 payment allocations affecting rows still in figures.csv remain at 0.00 applied and unresolved. These checks are Codex evidence only; they remain separate from the learner-confirmed records and do not count as personal verification of Claude automated-only entries.

## Sign-off

Codex automated and source-data checks are recorded above. The learner confirms personally completing and verifying all remaining learner-owned human checks; previously recorded manual checks remain listed in the workbook and this file. Claude automated-only entries remain clearly separate from personal verification. The learner sign-off is recorded below. Rosa's approval remains pending; required Finance and bank approvals remain pending where required, and unresolved payment decisions remain open.

Checked by: Learner, 11 December 2026

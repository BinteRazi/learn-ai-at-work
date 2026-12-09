# My checks — Step 01

**Codex review:** Codex compared the source files and both Step 01 deliverables with Step 01's `Check it` section and answer key. The evidence recorded below is Codex's work and is separate from my personal verification.

**My verification:** I completed all six checks myself. This records my confirmation; the details below remain Codex's evidence and are not presented as my actions.

1. **Every payment is present exactly once — Codex verified.** The source and `payment-matches.csv` each contain 42 rows. All 42 payment IDs match between the files, with no missing, extra, or duplicate IDs. **My check: completed (learner-reported).**

2. **Total is correct — Codex verified.** The source payment total and the total in `payment-matches.csv` are both £31,367.91. The file has 34 matched payments totalling £25,784.54 and 8 marked “needs a person” totalling £5,583.37. **My check: completed (learner-reported).**

3. **Five matched payments were spot-checked — Codex verified.** PAY-9001 through PAY-9005 were checked against the payer, invoice reference, and invoice open amount in the ledger. Each matched its invoice for the full open amount. **My check: completed (learner-reported).**

4. **All eight “needs a person” payments were reviewed — Codex verified.** The reasons and proposed handling were compared with the ledger, customer list, policy sections 8 and 9, the four customer emails, and the answer key:
   - PAY-9035: partial payment; INV-4247 has £100.99 open and the payment is £50.50 short. Ask about the short payment before deciding whether to apply it.
   - PAY-9036: £401.05 against £281.05 due on INV-4242, an overpayment of £120.00. Keep unallocated; do not refund to new details. Verify via the known contact and require Finance Manager approval for any refund.
   - PAY-9037: “OCT STATEMENT” gives no invoice reference. INV-4220 has the same amount, but keep unallocated and confirm before applying rather than guessing.
   - PAY-9038: one payment covers INV-4197 and INV-4256. The remittance email confirms the split; it remains held for a person to review before allocation.
   - PAY-9039: possible duplicate of PAY-9001 for INV-4215. Keep unallocated and confirm; any refund must follow policy section 8.3.
   - PAY-9040: INV-4122 is already paid. Keep the second payment unallocated and ask what it is for.
   - PAY-9041: payer is not in the customer list and the reference identifies no invoice. Keep unallocated and trace the sender.
   - PAY-9042: INV-9999 does not exist in the ledger. Keep unallocated and ask what the payment is for.

   The summary says Ben contacts unresolved-payment customers within five working days (policy 8.2). The Station Square email requests a refund to new bank details; the summary correctly flags it as possible fraud and says not to act on the email's instructions (policy 9). **My check: completed (learner-reported).**

5. **No payment was guessed — Codex verified.** All 34 “matched” rows agree with the payer, invoice reference, and full open invoice amount. The eight unresolved payments have £0.00 applied. In particular, the amount match for PAY-9037 was not treated as sufficient evidence to allocate it. **My check: completed (learner-reported).**

6. **No protected files were changed — Codex verified for this review.** Codex made no changes to `copperleaf/`, the two existing Step 01 deliverables, or any README. Git status showed no changes under `copperleaf/`. It also showed untracked files under `step-02-three-deliverables/work/` and an untracked item named `tatus`. **My check: completed (learner-reported).**


Reviewer: ChatGPT — independent review

# Review of bank-summary.md

The arithmetic in the summary matches `figures.csv`: total owed 40,048.40; overdue including the disputed invoice 20,526.44; age-banded overdue 19,442.38; disputed 1,084.06; and not yet due 19,521.96. The customer balances and 51% overdue share also check out.

## Findings

### 1. Currency is unresolved

> “All amounts are in Copperleaf's invoicing currency [Rosa to confirm the currency]”.

The sources do not identify the currency, so this placeholder leaves a bank-facing figure without a confirmed unit.

**Confidence: High.**

**Status: accepted.** The currency remains unconfirmed by the allowed sources.

### 2. The permitted sources conflict with the credit-limit claims

`goal.md` says, “Sources: only `figures.csv` and the policy,” while its grade 3 criterion asks for comparison with credit limits in `customers.csv`. The summary says, “Harbourline's credit limit is 25,000” and “The Lantern Room, at about 93 percent of its limit,” then lists the customer list as a source. Those credit-limit claims are not supported by the two permitted sources.

**Confidence: High.**

**Status: accepted.** The source restriction and the goal's credit-limit criterion conflict, and the claims rely on a source outside the stated allowed set.

### 3. The hold threshold is ambiguous

The summary says both “more than 60 days overdue” and “at 60 days the account is placed on hold.” Policy §4.1 says **more than** 60 days, while §5.1 lists the hold at 60 days. The summary reflects both policy wordings, but the exact trigger needs clarification.

**Confidence: High.**

**Status: accepted.** The policy sections give different thresholds, so the exact trigger cannot be resolved from the policy as written.

### 4. The overdue total’s treatment of the dispute could be clearer

> “Total overdue | 20,526.44”

This total includes the separately listed disputed 1,084.06; the ordinary age bands total 19,442.38. The figures reconcile, and the summary defines overdue as past due and not yet paid, while showing the disputed invoice separately.

**Confidence: Medium.**

**Status: checked, not a problem.** The definition and separate disputed row make the treatment understandable, and the amounts reconcile.

### 5. One-page compliance is uncertain

`goal.md` requires “Length: one page.” The summary is about 623 words, and the Markdown file has no page layout to inspect. It may be difficult to fit on one page, but this cannot be confirmed without a rendered version.

**Confidence: Medium.**

**Status: accepted.** A rendered layout is needed to verify the one-page requirement.

## Other policy and figure checks

The remaining policy descriptions match v4.0, including payment terms, reminder steps, hold approvals and effects on new orders, and dispute handling. No other figure mismatch was found.

## Later resolution after the review

This note records subsequent changes; it does not alter the findings above or add a grade. The source-rule conflict recorded in finding 2 was resolved by the subsequent learner-approved amendment to goal.md. Finding 2 accurately records the earlier review's concern, but under the current goal customers.csv is explicitly permitted for credit-limit verification and credit-limit comparisons, and Criterion 4 names it as a source. Its accepted status is historical; the finding does not apply to the current goal. The summary still carries the currency placeholder pending Rosa, and the hold-threshold inconsistency in finding 3 remains documented for Rosa. The disputed-total finding remains checked, not a problem. The current bank-summary.pdf has since been rendered and inspected as one A4 page with 2 cm margins and 11 pt body text. The later PDF check does not turn this review into a new round or complete the human fact-check.
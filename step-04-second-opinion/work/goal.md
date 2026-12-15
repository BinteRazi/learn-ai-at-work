# Step 04 goal and grading guide

## Goal

A one-page summary, written for Copperleaf Supply's bank, of what Copperleaf's customers owe as of **Monday 2 November 2026**. The bank is deciding whether to renew the overdraft, and Rosa (Finance Manager) will sign the summary only if every figure is right.

The summary must:

1. Give the **total owed** and **how much of it is overdue, by age band**.
2. Name the **largest single exposure**.
3. Say what the **credit policy does about late accounts**.
4. Be **true** to the figures in `step-02-three-deliverables/work/claude/figures.csv` and to the policy in `copperleaf/policies/credit-and-collections-policy.md`.
5. Contain **nothing a bank would need explained**.

## Reader and rules

- Reader: a bank officer who knows lending but not Copperleaf, and has no one to ask.
- Length: one page.
- Sources: use `figures.csv` and the policy for balances, age bands, and policy statements. Use `customers.csv` only to verify customer credit limits and the credit-limit comparisons required by the grading criteria. Every claim must be traceable to its permitted source.
- Nothing is sent. This is a draft for Rosa's review and signature.

## How to grade

Grade each criterion 1, 2 or 3. For every grade, quote the line in the summary that earns or loses it.

### Criterion 1: Total owed and overdue by age band

| Grade | Meaning |
| --- | --- |
| 1 (not yet) | The total or an overdue figure is missing, wrong, or does not add up. A band is missing, or invoices are lost or counted twice. |
| 2 (meets) | The total owed and the overdue total are correct. Each age band is shown with its amount, and the bands, plus anything not overdue, add back to the total. Every invoice in `figures.csv` is accounted for. |
| 3 (exceeds) | As for 2, and the reader can see at a glance how much is overdue as a share of the total. Any invoice that does not fit a plain age band is shown separately and explained in one line, so the totals still reconcile. |

### Criterion 2: Largest single exposure

| Grade | Meaning |
| --- | --- |
| 1 (not yet) | Missing, names the wrong customer, or the amount is wrong. It is unclear whether "exposure" means one invoice or a customer's whole balance. |
| 2 (meets) | Names the customer with the largest balance, with the correct amount, and says what the figure counts. |
| 3 (exceeds) | As for 2, and gives the context a bank wants: how much of that balance is overdue, how old the oldest invoice is, and how it compares with the customer's credit limit in `customers.csv`. |

### Criterion 3: What the credit policy does about late accounts

| Grade | Meaning |
| --- | --- |
| 1 (not yet) | Missing, vague, or wrong, for example it states a superseded rule or an invented one. |
| 2 (meets) | States the current policy correctly: payment terms, the reminder steps, and the point at which an account is placed on hold. Each statement matches the policy as written. |
| 3 (exceeds) | As for 2, and says who decides each step and what a hold means for new orders. It also says whether any account currently meets the hold test, using the figures. It is written as what Copperleaf does, not as a copy of the policy. |

### Criterion 4: True to the sources

| Grade | Meaning |
| --- | --- |
| 1 (not yet) | Any figure or claim is wrong, invented, or cannot be traced to `figures.csv`, `customers.csv` (for credit-limit information), or the policy. |
| 2 (meets) | Every figure and claim traces to `figures.csv`, `customers.csv` (for credit-limit information), or the policy, and matches that source. Sources are named. Assumptions are labelled as assumptions. |
| 3 (exceeds) | As for 2, and each figure can be checked quickly, with the as-of date stated and the basis of each total stated (for example, open amounts only). Anything the permitted sources do not say is left out rather than guessed. |

### Criterion 5: Nothing a bank would need explained

| Grade | Meaning |
| --- | --- |
| 1 (not yet) | Unexplained jargon or internal shorthand, such as invoice codes or "hold" with no meaning. The reader would need to phone Copperleaf. The summary is over a page or hard to follow. |
| 2 (meets) | Fits on one page. Terms are plain or defined in a few words. Figures have currency or units and a clear date. The reader can follow it without asking anything. |
| 3 (exceeds) | As for 2, and the key message (how much is owed, how much is late, what is being done) is clear in the first few lines. The layout makes the figures easy to find, and it contains nothing the bank does not need. |

## Rules for the rounds

- A failed fact check outweighs any grade. If any figure or policy claim is wrong, criterion 4 is 1, whatever else scores.
- The summary is ready for the human check when every criterion is at least 2.
- Stop after three rounds, even if a criterion is still below 2. More rounds polish the writing; they do not fix facts.
- A grade is an opinion. Rosa signs only after the human check in `work/fact-check.md`.

# Memo review rounds

## Round 1

**Reviewer perspective:** Amira, Copperleaf owner  
**Grade:** 8/10

The memo gives me the receivables total, separates the disputed invoice, and identifies the next policy milestones. The Harbourline hold and its approval path are useful. I would make the decision status and account priorities clearer before using this in a meeting.

### Three changes with the biggest impact

1. **State the Harbourline hold status and my role explicitly.** Say that the over-60-day trigger has been reached, Ben's proposal and Rosa's approval are pending unless confirmed otherwise, and I need to be notified the same day under section 4.3. Make clear that this is notification to me, not a request for my approval.
2. **Show each flagged account's total open balance and order the accounts by that balance.** This would help me see the exposure behind the overdue items and decide where to focus first.
3. **Make the action table easier to scan.** Separate each invoice's current reminder milestone from the account-level hold status, and shorten the dense wrapped text while keeping the policy section citations.

## Round 2

**Reviewer perspective:** Amira, Copperleaf owner  
**Grade:** 8.5/10

The memo now puts the accounts in exposure order and shows each open balance. It also explains that the Harbourline hold is triggered, Rosa approves it, and I receive notification rather than being asked to approve it. The remaining weakness is that the action table is still dense, and the hold's actual approval status is conditional.

### Three changes with the biggest impact

1. **Make Harbourline's hold status definite.** The phrase “pending unless she has already approved it” leaves me unsure whether Rosa has approved the hold. Confirm the status with Rosa and label the next step clearly; if the status cannot be confirmed, say so and mark Rosa's approval as unverified.
2. **Reduce repeated text in the action table.** The instruction to check prior reminder history appears in several rows, while the final paragraph already says to verify the ledger before sending. Keep that instruction once and use the saved space to make the invoice actions easier to scan.
3. **Name the owner for each reminder action.** Section 5 assigns calls to the Credit Controller and final notices to the Finance Manager. Add those roles beside the 35-day calls and 45-day final notices so responsibility is immediately clear.

## Second AI review: Claude in this chat (not fully independent)

**Reviewer:** Claude (second review, requested as an independent "Codex-style" review of the memo against `figures.csv`)  
**Date:** 9 December 2026  
**Grade:** 7.5/10  
**Verdict:** NEEDS REVISION

**Disclosure:** the reviewer had previously written a different version of the memo in this same chat, so this review was not fully independent. A fresh review from a different AI is still recommended (see "Fresh independent review of the revised memo" below).

The reviewed file was the memo saved in `work/claude/overdue-memo.docx` as it stood before the revision below.

### Verified strengths

- **Financial figures:** every figure was recomputed from `figures.csv` and matched the memo: total open 40,048.40; overdue excluding the disputed invoice 19,442.38 (1-30: 12,722.96; 31-60: 5,304.66; 61-90: 1,414.76); disputed INV-4199 1,084.06; account balances Harbourline 10,211.79, Westgate 7,538.14, Brickyard 1,880.25, Pocket Espresso 339.22; and the 52.5% Harbourline share.
- **Invoice ages:** every invoice age and the 4 Nov and 9 Nov dates were correct.
- **Account selection:** the four accounts with an invoice more than 30 days overdue were the right ones.
- **Supported policy references:** these were supported by the policy text: Rosa signs the final notice (§5.1, §11); Ben proposes and Rosa approves a hold (§4.3); Amira is told the same day for limits above 10,000 (§4.3); reminders stop for a disputed invoice (§5.2, §6.2); a person reads and sends every reminder (§5.2, §5.3). The "below 110% of limit" statements were a correct reading of §4.1, and the "Active - under review" status matched `customers.csv`.

### Key issues identified, and the correction made in the revised memo

| # | Issue found | Correction made in the revised memo |
| --- | --- | --- |
| 1 | Westgate: the memo called for a 35-day call on INV-4197 without noting that PAY-9038 (2,838.61, received 29 Oct, for INV-4197 and INV-4256) is unapplied, so INV-4197 may already be paid (§5.2) | The call now waits until PAY-9038 is reconciled and confirmed; the memo does not say the invoice is definitely unpaid |
| 2 | No caveat that eight Step 01 payments (5,583.37) are unapplied, so the totals may be overstated | Caveat added under the headline; the figures are described as applying only the payments marked "matched" in Step 01 |
| 3 | "No decision is needed from you" ignored Harbourline's 29 Oct request for a two-part payment plan and continued deliveries | Request now covered; nothing is treated as approved; §4.4 (only Rosa can lift a hold, on a cleared cause or a written plan) and §2.4 (different terms need Amira's written approval, and the policy does not say whether a plan counts) are cited |
| 4 | Rosa's and Amira's decisions were only partly marked | New "Decision needed (Rosa / Amira)" column: Harbourline hold and payment plan, Westgate payment confirmation, Brickyard credit-note request; no credit-note amount or approver is assumed (§6.3) |
| 5 | Brickyard: "chase other account invoices" implied something was chaseable now; disputed INV-4199's effect on the hold test was not flagged | INV-4283 (796.19) is stated as not due until 27 Nov; the memo flags that the policy does not clearly say whether a disputed invoice counts toward the hold test and that INV-4199 reaches 60 days on 29 Nov |
| 6 | The effect of a hold on Harbourline's weekly orders was missing | §4.2 (hold stops new orders on credit) explained, with Harbourline's reliance on weekly orders from its 29 Oct email |
| 7 | 5 Nov was presented as the hold date for INV-4161 | The memo explains §4.1 ("more than 60 days", 5 Nov) against the §5.1 table (60-day step, 4 Nov), states the policy does not reconcile them, and leaves the date for Rosa |
| 8 | Final-notice dates were incomplete | Added: INV-4193 9 Nov; INV-4196 (Pocket Espresso) 10 Nov; INV-4197 (Westgate) 11 Nov. INV-4206 (129.15, 29 days overdue) is described as not yet at the 35-day call (8 Nov) or the 45-day notice |
| 9 | Headline totals came after the account detail; "banded overdue" was unclear | Memo now opens with the headline totals, and states that 19,442.38 excludes INV-4199, which is itself 33 days past due |
| 10 | No From, Cc or draft label; table text 8 to 9 pt | To, Cc, From and a "DRAFT FOR REVIEW" label added; table text raised to 10 pt, body to 10.5 pt |
| 11 | Policy citations were incomplete or loosely matched | Citations now cover §2.4, 4.1 to 4.4, 5.1 to 5.3, 6.1 to 6.3, 8.1 and 11, each checked against the policy text and used only for what it says |

### Not resolved from the source files

- The currency: the source files carry no currency symbol, so the memo has none.
- Whether Harbourline's hold has already been proposed or approved.
- Who applies a combined payment such as PAY-9038 (the policy names no one).
- Which earlier reminders were actually sent.
- Whether the Brickyard dispute was logged within 2 working days (§6.1).

### Revised memo: status

The revised memo was rebuilt from the reviewed version. Every figure was rechecked against `figures.csv` and left unchanged, dates and invoice references were checked against the source files, and the file passed Word validation and renders as one page. The file was produced in the chat for the learner to save over `work/claude/overdue-memo.docx`.

**No grade has been given to the revised memo.**

## Fresh independent review of the revised memo: PENDING

The revised memo has not yet been reviewed by a different AI. Step 02, instruction 6a, step 4 asks for one from Codex (review only), ChatGPT, or else a fresh incognito Claude chat outside the project, given the revised memo and `figures.csv` and the prompt in the step README. Paste that answer below and label it "Second AI" (or "Fresh Claude chat").

**Reviewer and date:** _PENDING — to be filled in by the learner_  
**Grade:** _PENDING_  
**Review text:** _paste the reviewer's answer here_

## Grade summary

| Round | Reviewer perspective | Grade |
| --- | --- | --- |
| Round 1 | Amira, Copperleaf owner | 8/10 |
| Round 2 | Amira, Copperleaf owner | 8.5/10 |
| Second AI review (Claude in this chat; not fully independent; NEEDS REVISION) | Independent reviewer, memo vs `figures.csv` | 7.5/10 |
| Fresh independent review of the revised memo | _PENDING_ | _PENDING_ |

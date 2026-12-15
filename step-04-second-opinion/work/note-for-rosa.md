# Note for Rosa (internal, not part of the bank-facing summary)

**Draft. Not sent. Do not send this with `bank-summary.md`.**

Before you sign `bank-summary.md`, these things need you:

1. **Currency.** Copperleaf's README says amounts have no currency symbol and are in Copperleaf's local currency, but no source names the specific currency. The summary has a placeholder, "[Rosa to confirm the currency]". Please confirm the currency name or symbol, or approve omitting it; until then, keep the placeholder.
2. **The 60-day hold wording.** The policy words the hold trigger in three places. Section 4.1 says an account meets the hold test when any invoice is *more than* 60 days overdue. Section 5.1 lists the hold at the 60-day step and Appendix A says "60 days overdue", neither with "more than". Please say which wording controls for an invoice exactly 60 days overdue. Today no invoice is exactly 60 days overdue (the nearest is 58), and Harbourline's 72-day invoice is past 60 days under every wording, so no figure or conclusion in the summary changes. The bank-facing summary states that the policy words this more than one way, says the policy does not say which controls at the exact boundary, and does not choose between them.
3. **The 10 percent credit-limit threshold.** Section 4.1 says an account is placed on hold when its balance is *more than* 10 percent over its credit limit, while Appendix A says "10 percent over the limit", without "more than". Does the 10 percent trigger apply only when an account is more than 10 percent over its limit, or does it also apply at exactly 10 percent over? Please confirm which wording controls. No account is over its credit limit at all: the highest is The Lantern Room, with a balance of 6,484.91 against a limit of 7,000 (92.64 percent). So no figure or conclusion in the summary changes.
4. **Payments received against INV-4242 and INV-4247.** The open-invoice list the summary is built from (`figures.csv`) shows these two invoices at their full invoice amounts, but `payments-week-44.csv` records a payment against each:

   | Invoice | Customer | Amount in the open-invoice list | Payment received | What it is |
   | --- | --- | --- | --- | --- |
   | INV-4242 | Station Square Kiosks | 281.05 | PAY-9036, 28 October 2026, 401.05 | More than the invoice (120.00 over); refund email requests payment to new bank details |
   | INV-4247 | Bluebell Tea House | 100.99 | PAY-9035, 27 October 2026, 50.49 | 50.50 shortfall; invoice identified, but reason and posting treatment unresolved |

   Policy 8.1 says a payment larger than the invoice goes to the unallocated payments account and is never applied to an invoice by guesswork, which may be why INV-4242 still shows in full. The policy does not say how a part-payment should be shown. The refund email requests payment of the 120.00 excess to new bank details; do not use or accept those details based on email alone (policy §9.1). Under §8.3, any refund requires Finance Manager approval and must go to the bank account already on file. Please confirm the appropriate review and refund process under §§8.3 and 9.1. This is not a request or authorization to initiate or approve a refund or change bank details. The summary now states that figures follow figures.csv and that four week-44 allocations remain unresolved and unadjusted. Please confirm the correct treatment of these two payments. If either should reduce what is shown, the total owed, the age bands, the overdue total and the percentages in the summary could change. Nothing has been changed, and no adjusted figures have been worked out: the figures in the summary and in the workbook still follow `figures.csv`.

    For PAY-9035, the payment is 50.49 against 100.99 outstanding on INV-4247, a 50.50 shortfall. The invoice is identified, but the reason for the short payment and its posting treatment remain unresolved; no customer confirmation or authorized Finance decision is documented.

    For PAY-9036, the available records do not evidence completion of any of these required actions. These are evidence gaps, not proof that an action was or was not performed:
    1. Keep the 120.00 overpayment unallocated.
    2. Call back using the customer's already-known phone number.
    3. Do not accept new bank details by email alone.
    4. Obtain second-person/Finance Manager approval before any bank-detail change.
    5. Report the email as possible fraud to the Finance Manager on the same day.
    6. Obtain Finance Manager approval before any refund.
    7. If a refund is authorized, refund only to the bank account already on file.
5. **Two further payments that may already cover invoices still shown in full.** The check records 0.00 applied to PAY-9038 and PAY-9037; the relevant invoices remain at their full amounts in figures.csv, and no balance has been changed. Westgate's remittance explicitly supports its intended split for PAY-9038:
   - INV-4197: 1,395.69
   - INV-4256: 1,442.92
   - Total: 2,838.61

   The PAY-9038 payment record lists both invoice numbers, and the line amounts total the transfer amount. The remittance is evidence of the customer's intended allocation; internal posting/approval is still not recorded, and no allocation has been made. Please confirm how this should be recorded. For PAY-9037, can it be tied to INV-4220, given that its reference has no invoice number?

   | Payment | Received | Amount | Reference | Invoices it appears to match | Amount in the open-invoice list |
   | --- | --- | --- | --- | --- | --- |
   | PAY-9038 | 29 October 2026, Westgate College Catering | 2,838.61 | "INV-4256 INV-4197" | INV-4256 (1,442.92) plus INV-4197 (1,395.69), which together equal 2,838.61 | Both shown at their full amounts |
   | PAY-9037 | 28 October 2026, Riverside Deli | 495.46 | "OCT STATEMENT" (no invoice number) | INV-4220 (495.46) has the same amount | Shown at its full amount (495.46) |

   PAY-9037's amount matches INV-4220, but that amount match is not a confirmed allocation. If PAY-9037 is allocated, the total owed, age bands, overdue total and percentages in the summary could change. No allocation has been made; the figures in the summary and workbook still follow `figures.csv`.
6. **Should the open wording appear in the bank-facing summary at all?** The summary currently says that the policy words the 60-day and 10 percent tests more than one way and that you are to confirm both points. You may prefer to resolve them first and take that paragraph out, or keep it. That is your decision.

The figures do not show whether a hold has been placed on any account. That is also stated in the summary.

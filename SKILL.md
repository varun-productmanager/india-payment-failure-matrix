---
name: india-payment-failure-matrix
description: Turns a PRD or flow description for any Indian payment feature (UPI pay/collect, UPI QR/P2M, UPI AutoPay or e-mandates, UPI Lite, cards, IMPS/NEFT, wallets/PPI, BBPS bill pay, refunds, payouts, loan repayments) into a complete failure-state matrix — pending/deemed/timeout states, double debits, auto-reversals, refund and chargeback cases — with the user-facing message, retry rule, reconciliation step, support script and regulatory turnaround time (TAT) for each. Use this whenever a PM or engineer is writing or reviewing a payment PRD, designing a checkout, payment status screen, refund flow, mandate flow, or payout flow in India, asks "what are the failure cases", "edge cases for UPI", "what if the payment is pending", or is preparing a payment feature for launch — even if they only say "unhappy paths" or "edge cases".
---

# India Payment Failure Matrix

A payment spec is mostly a failure-handling document with a small happy path attached. In India the failure modes are specific: UPI transactions can sit in "pending" or "deemed" states, money can be debited without the beneficiary being credited, RBI fixes how fast reversals must happen and what customers are owed when they don't, and NPCI limits how often you can poll for status. Generic edge-case lists miss all of this, so support tickets and compensation payouts pile up after launch.

This skill produces the matrix a PM can paste into the PRD and hand to engineering, design, support and ops.

## Inputs

Work from the PRD, flow diagram, screenshots or a short description. Identify:
- **Rails involved** — UPI (intent/QR/collect), UPI AutoPay, cards, net banking, IMPS/NEFT/RTGS, wallet/PPI, BBPS, NACH/e-NACH, payment gateway/aggregator in the middle
- **Direction** — pay-in (customer pays), pay-out (business pays), refund, P2P
- **Who the user is** — consumer, merchant, both
- **Steps** — initiation → authorisation → debit → credit → confirmation → fulfilment

If the rail isn't stated, infer the most likely one and say so in an "Assumptions" list. Don't block on missing info.

## Process

1. **Draw the state model first.** List the states a transaction can be in for this flow (e.g. Initiated → Pending → Success / Failed / Deemed / Expired → Reversed / Refunded). Engineering and design both need this, and every row in the matrix should map to a state transition.
2. **Read `references/india-rails.md`** for the rails in this flow. It lists the known failure modes and the regulatory turnaround times. Use it as a checklist, not a script — apply each item to this specific flow and skip what doesn't apply.
3. **Walk each step of the flow and ask what can fail there** — at the user's device, the app, the PSP/gateway, NPCI/network, remitter bank, beneficiary bank, and your own backend. Include failures *after* money moves (debit succeeded but fulfilment failed) — these are the expensive ones.
4. **For each failure, fill every column** of the matrix (below). A row without a user message or a retry rule is a bug waiting to be filed.
5. **Add the cross-cutting sections**: idempotency, reconciliation, notifications, support macros, and metrics.

## Output format

```markdown
# Payment Failure Matrix: <feature>

## Assumptions
- Rails: ...
- ...

## Transaction state model
<states and allowed transitions, as a list or simple diagram>

## Failure matrix
| # | Step | Failure | How we detect it | Money state (user / us / beneficiary) | Status shown to user | User message (plain, ≤ 20 words) | Retry rule | System action (recon / reversal / refund) | Regulatory TAT & compensation | Support action |

## Idempotency & duplicate protection
- ...

## Reconciliation
- What to reconcile, against which source (PSP/bank/NPCI report), how often, who owns breaks

## Notifications
- Which states trigger SMS/push/in-app, and what they say

## Support macros
- Ready-to-use replies for the top 5 ticket types (English + simple Hindi/Hinglish if the audience is Bharat users)

## Metrics to monitor
- Success rate by bank/PSP, pending ageing, reversal TAT breaches, duplicate debit count, ...

## Open questions & items to verify
- Rules from references that should be re-checked against the latest RBI/NPCI circulars before launch
```

## Writing the user messages

The money-state column and the user message are where most teams go wrong. Guidance:

- **Never show "Failed" when money may have left the account.** Use "Pending" with a clear time promise, e.g. "Payment is processing. If money was deducted, it will be returned within 1 working day." A false "Failed" causes the user to pay again → double payment → angry ticket.
- **Always say what happens to the money** and by when, using the regulatory TAT as the outer bound.
- **Tell the user what to do (or that they need to do nothing).** "Don't pay again" is often the most important sentence.
- Keep messages short and in plain language; first-time digital users read the first five words only.

## Judgment notes

- **Pending is a state, not an error.** Design the pending screen as carefully as the success screen: what's happening, how long, what the user should do, and a reference number (UTR/RRN) they can quote.
- **Respect polling limits.** Status-check frequency on UPI is restricted by NPCI; design for webhooks/callbacks plus bounded polling rather than hammering the status API. Check the current numbers in the reference.
- **Fulfilment-after-debit failures are on you.** If the bank debited and your backend failed to deliver (recharge not done, order not placed, loan not marked repaid), you own the refund and the clock. Call these out separately.
- **Regulatory numbers change.** The reference file records rules with sources and dates. Cite them in the matrix, and list anything time-sensitive under "items to verify" — say so honestly rather than presenting a possibly stale TAT as settled.
- **Not legal advice.** The matrix is a product artefact; compliance should confirm TATs and compensation handling before launch.

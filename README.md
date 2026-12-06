# India Payment Failure Matrix

Turn a payment PRD into the full set of failure cases for Indian payment systems — UPI pending and deemed states, debit-without-credit, double debits, auto-reversals, AutoPay/e-mandate failures, BBPS posting failures, refunds and chargebacks — with the user message, retry rule, reconciliation step, support script and RBI/NPCI turnaround time for each.

Part of a small set of open-source AI agent skills for product managers building payments, lending and consumer products in India:
[feature-abuse-review](https://github.com/varun-productmanager/feature-abuse-review) ·
[india-payment-failure-matrix](https://github.com/varun-productmanager/india-payment-failure-matrix) ·
[regulation-to-backlog](https://github.com/varun-productmanager/regulation-to-backlog)

## What you get

- Transaction state model (with Pending as a real state, not an error)
- Failure matrix: step, failure, detection, where the money is, status and message shown, retry rule, system action, regulatory TAT and compensation, support action
- Idempotency, reconciliation and notification plans
- Support macros (English + Hindi/Hinglish)
- Metrics to monitor and a list of rules to re-verify before launch
- Covers UPI (intent, QR, collect), AutoPay/e-mandates, cards, IMPS/NEFT/payouts, wallets/UPI Lite, BBPS, refunds

**See a full example:** [failure matrix for electricity bill payment via BBPS + UPI](examples/failure-matrix.md)

## Install

This follows the open [Agent Skills](https://agentskills.io) `SKILL.md` format.

**Claude Code**

```bash
git clone https://github.com/varun-productmanager/india-payment-failure-matrix.git ~/.claude/skills/india-payment-failure-matrix
```

**Claude.ai / Claude desktop** — download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

**Other agents** that support `SKILL.md` — point them at this folder per their docs.

## Try it

> Users pay their electricity bill in our app: fetch via BBPS, pay via UPI intent, show receipt, give ₹25 cashback. Users are tier-2/3 shopkeepers. What failure cases do I need in the PRD?

## Repo layout

```
SKILL.md        instructions the agent follows
references/     knowledge the skill loads when needed
examples/       a full sample output
evals/          a test case with the checks a good answer must pass
```

## Important

- **Not legal or compliance advice.** Rules in `references/india-rails.md` cite their circular and a last-reviewed date (December 2026), and items still to verify are marked. Confirm with compliance before launch.
- RBI and NPCI rules change — PRs with updated circulars are very welcome.

## Contributing

Spotted a stale rule, a missing case or a better approach? Open an issue or PR — with a source link for anything regulatory.

## License

MIT

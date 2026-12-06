# Indian Payment Rails: Failure Modes and Rules

Checklist of failure modes by rail, plus the regulatory rules that set deadlines and compensation. **Rules change** — each one carries its source and the date it was last checked. Before launch, have compliance confirm against the latest RBI/NPCI circulars, and list anything you relied on under "items to verify".

_Last reviewed: December 2026._

## Contents
1. Regulatory rules that apply across rails
2. UPI (pay, QR/P2M, intent, collect)
3. UPI AutoPay and e-mandates
4. Cards
5. IMPS / NEFT / RTGS / payouts
6. Wallets / PPI and UPI Lite
7. BBPS bill payments
8. Refunds and disputes
9. Your own backend (fulfilment after debit)

---

## 1. Cross-rail regulatory rules

### RBI: TAT and customer compensation for failed transactions
- Source: RBI circular *Harmonisation of Turn Around Time (TAT) and customer compensation for failed transactions using authorised Payment Systems*, 20 Sep 2019, effective 15 Oct 2019 (RBI/2019-20/67). https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=11693
- TAT is the **outer limit**; banks/operators should resolve faster.
- Compensation must be credited **suo moto** — the customer should not have to complain or claim.
- If unresolved, customer can complain under the RBI Integrated Ombudsman Scheme (RB-IOS 2026 for complaints from 1 Jul 2026).
- Key rows (T = transaction day; ₹100/day compensation beyond TAT):

| Scenario | TAT | Compensation beyond TAT |
|---|---|---|
| UPI/IMPS: remitter debited, beneficiary not credited | Beneficiary bank auto-reverses by **T+1** | ₹100/day |
| Card-not-present (e-commerce): account debited, merchant not confirmed | Auto-reversal by **T+1** | ₹100/day |
| Account debited, confirmation not received at merchant (payment to merchant) | Auto-reversal by **T+5** | ₹100/day — **verify which rails this row covers for UPI P2M in the annex** |
| ATM / micro-ATM: debited, cash not dispensed | T+5 | ₹100/day |

### NPCI: UPI API usage limits
- Source: NPCI circular UPI OC 214 (26 Apr 2025) and May 2025 API usage circular (effective ~1 Aug 2025), as reported in Business Standard / Inc42.
- **Check Transaction Status**: first call no earlier than **90 seconds** after initiation/authentication; **max 3 calls**, preferably within **2 hours**. NPCI may later allow 45–60s after notifying members.
- Response timers for status/transaction APIs shortened (reported 30s → 10s).
- Non-customer-initiated API calls (e.g. balance enquiries, bulk status checks) restricted in **peak hours (10:00–13:00, 17:00–21:30)**. Balance should be pushed with transaction notifications instead of polled.
- **AutoPay mandate executions** are expected outside peak hours under the same norms (verify current window).
- Design implication: rely on callbacks/webhooks + bounded polling; show "Pending" and a time promise rather than spinning on status.

### NPCI: UPI chargeback automation
- Source: NPCI UPI OC No. 213 (FY 2024-25), effective 15 Feb 2025. Chargebacks auto-accepted/rejected based on beneficiary bank's Transaction Credit Confirmation (TCC) and return (RET) status. https://npci.org.in/PDF/npci/upi/circular/2025/UPI-OC-No-213-FY-2024-25-Auto-Acceptance-Rejection-of-Chargeback.pdf
- Implication for merchants/acquirers: if you credited the merchant but didn't send proper TCC/RET in time, disputes resolve against you automatically.

### NPCI: P2P collect discontinued
- Source: NPCI circular 29 Jul 2025 — UPI **P2P collect requests not processed from 1 Oct 2025** (anti-fraud). Merchant collect continues but is reportedly being phased down — verify before designing collect-based flows.

---

## 2. UPI (pay, QR/P2M, intent, collect)
Failure modes to check:
- User abandons in UPI app (intent) — no callback returns to your app; status unknown
- Wrong UPI PIN / PIN attempts exceeded / PIN not set
- Remitter bank down / beneficiary bank down / NPCI timeout
- Insufficient balance; daily per-account UPI limit or per-app limit exceeded; per-transaction limit for category exceeded
- **Pending / deemed** — debit happened, credit unconfirmed (response codes indicating deemed/pending) → resolves to success or reversal; must not show "Failed"
- **Debited but not credited** → auto-reversal (T+1 rule) ; user sees money gone
- **Credited but merchant/your system not notified** (callback lost) → you show failure while merchant got money; reconcile with PSP/acquirer report
- **Double debit** from user retry during pending
- Expired QR / dynamic QR amount mismatch / static QR wrong VPA
- VPA invalid / beneficiary name mismatch (show verified name before pay)
- Device binding / SIM change → re-registration needed
- Collect request expired or declined (merchant collect only; P2P collect discontinued)
- Late success: transaction succeeds after you already marked it failed and the user paid again → refund one

## 3. UPI AutoPay and e-mandates (cards, UPI, e-NACH)
Rules: RBI *Digital Payments – E-mandate Framework, 2026* (21 Apr 2026) https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=13374
- AFA required at mandate registration and first transaction; subsequent recurring debits **up to ₹15,000** without AFA (category exceptions up to ₹1 lakh for MF subscriptions, insurance premiums, credit card bills existed under the Dec 2023 circular — **verify carried into 2026 framework**).
- **Pre-debit notification at least 24 hours before** each debit (merchant, amount, date/time, mandate reference, reason). Not required for FASTag / NCMC auto-replenishment.
- Modifying or revoking a mandate requires AFA.

Failure modes:
- Mandate registration fails (bank not supported, AFA failure, limit above allowed)
- Pre-debit notification not sent / sent late → debit not permitted
- Execution fails: insufficient balance, mandate paused/revoked by user, account closed, bank down, execution attempted in restricted hours
- Amount above mandate limit or above AFA-exempt threshold → needs AFA
- Retry policy for failed execution (how many, spacing) — and what you tell the user (late fee? service paused?)
- User revokes mandate from their UPI app — your system must detect and stop scheduling
- Double execution in the same cycle

## 4. Cards
- 3DS/OTP failure, OTP not received, timeout on ACS page
- Card declined (insufficient funds, international/online usage disabled, expired, tokenisation issues)
- Debited but merchant not confirmed (T+1 reversal for card-not-present)
- Partial authorisation / auth success but capture failed → auth hold visible to user
- Refund to card takes several days to reflect — set expectation
- Chargeback raised by cardholder

## 5. IMPS / NEFT / RTGS / payouts
- Invalid account number / IFSC; beneficiary name mismatch (use penny-drop / name check)
- Beneficiary account frozen, closed, dormant, NRE restrictions
- IMPS: debited, not credited → T+1 auto-reversal
- NEFT returns (credit could not be applied) come back in later batches — reconcile returns
- Payout succeeded at bank but status unknown to you (timeout) → do **not** retry blindly; check status first to avoid double payout
- Payout to wrong account due to user input → recovery is hard; prevention (name check) matters

## 6. Wallets / PPI and UPI Lite
- Wallet balance or monthly load limit exceeded (by KYC level)
- Wallet KYC expired/minimum-KYC limits
- Load from bank succeeded, wallet credit failed
- UPI Lite: balance cap / per-transaction cap (check current limits), lost device with Lite balance, auto top-up failure

## 7. BBPS bill payments
- Biller fetch fails / bill not found / amount changed
- Payment succeeded, biller not updated (shows unpaid) → BBPS complaint & reconciliation, set expectation on posting time
- Duplicate payment of the same bill
- Partial payment rules vary by biller

## 8. Refunds and disputes
- Merchant-initiated refund fails (original instrument closed) → fallback route needed
- Refund initiated but not reflected → give RRN/ARN to user
- Partial refunds, multiple partial refunds, over-refund attempts
- Refund after cashback/reward was credited → reward reversal policy
- User raises dispute via UPI app (UDIR) or bank while you are already refunding → double recovery risk

## 9. Your own backend (fulfilment after debit)
These are on you, not the bank:
- Payment success but order/recharge/loan repayment not marked (callback lost, DB failure)
- Payment success but fulfilment fails downstream (operator recharge failed, inventory gone)
- Ledger mismatch between your records and PSP settlement
- Settlement to merchant delayed or partial
For each: who triggers the refund, within what time, and what the user sees meanwhile.

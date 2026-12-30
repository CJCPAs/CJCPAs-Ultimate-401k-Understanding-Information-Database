# 401(k) Loans

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

Many 401(k) plans allow participants to borrow from their accounts. Understanding loan rules is essential for plan administration, compliance, and participant decision-making.

## Table of Contents

1. [Loan Basics](#loan-basics)
2. [IRC Section 72(p) Requirements](#irc-section-72p-requirements)
3. [Loan Administration](#loan-administration)
4. [Loan Repayment](#loan-repayment)
5. [Loan Defaults and Deemed Distributions](#loan-defaults-and-deemed-distributions)
6. [Plan Document Requirements](#plan-document-requirements)
7. [Fiduciary Considerations](#fiduciary-considerations)
8. [Audit Considerations](#audit-considerations)

---

## Loan Basics

### What is a 401(k) Loan?

A participant loan allows participants to borrow from their vested account balance and repay with interest over time.

### Advantages

| Advantage | Description |
|-----------|-------------|
| Access to funds | Without penalties (if compliant) |
| Interest to self | Interest paid goes back to account |
| No credit check | Based on account balance |
| Tax-free | If repaid properly |

### Disadvantages

| Disadvantage | Description |
|--------------|-------------|
| Lost investment growth | Borrowed funds not invested |
| Interest taxed twice | Interest is repaid with after-tax dollars and, in a pre-tax account, taxed again when withdrawn |
| Job loss risk | May become due soon after leaving (per plan terms); an unpaid balance is taxable unless rolled over in time |
| Retirement impact | Reduces retirement savings |

---

## IRC Section 72(p) Requirements

### Maximum Loan Amount

For the new loan **plus** any existing plan loans, the lesser of:
1. **$50,000**, reduced by the amount by which the highest outstanding loan balance in the prior 12 months exceeds the current outstanding balance, OR
2. **50% of vested account balance** (or $10,000 if greater, if the plan allows it)

Source: [IRC 72(p)(2)](https://www.law.cornell.edu/uscode/text/26/72); [IRS: Retirement topics - Loans](https://www.irs.gov/retirement-plans/plan-participant-employee/retirement-topics-loans).

### Maximum Amount Examples

**Example 1: Standard Calculation**
```
Vested balance: $100,000
50% of vested: $50,000
$50,000 limit: $50,000
Maximum: $50,000

If a prior loan was fully repaid but its highest balance in
the prior 12 months was $10,000:
Maximum = $50,000 - $10,000 = $40,000
```

**Example 2: Small Balance**
```
Vested balance: $40,000
50% of vested: $20,000
$50,000 limit: $50,000
Maximum: $20,000 (lesser amount)
```

**Example 3: Existing Loan**
```
Vested balance: $100,000
Highest loan balance, prior 12 months: $30,000
Current loan balance: $20,000

$50,000 limit: $50,000 - ($30,000 - $20,000) = $40,000 total loans
50% limit: $50,000 total loans
Lesser: $40,000 total
Maximum new loan: $40,000 - $20,000 existing = $20,000
```

### $10,000 Floor

Plans may allow loan up to $10,000 even if exceeds 50%:
- Optional plan feature
- Up to lesser of $10,000 or 100% vested
- Additional security is required, because no more than 50% of the vested balance may secure the loan ([29 CFR 2550.408b-1](https://www.law.cornell.edu/cfr/text/29/2550.408b-1))

### Repayment Term

| Loan Purpose | Maximum Term |
|--------------|--------------|
| General purpose | 5 years |
| Purchase of principal residence | Longer than 5 years; section 72(p) sets no maximum, so the plan's limit applies (often 10-30 years). Refinancing or improving a home generally does not qualify |

### Level Amortization

Repayment must be:
- Substantially level
- At least quarterly payments
- Amortized over loan term

### Interest Rate

Must be reasonable:
- Comparable to what commercial lenders would charge in similar circumstances
- Prime rate + 1% is a common practice, not a legal safe harbor
- Usually fixed at loan origination

---

## Loan Administration

### Loan Application Process

1. Participant requests loan
2. Plan verifies eligibility
3. Calculate maximum amount
4. Prepare loan documents
5. Process loan disbursement
6. Establish repayment schedule

### Required Documentation

| Document | Purpose |
|----------|---------|
| Loan application | Request and terms |
| Promissory note | Legally enforceable agreement |
| Truth in Lending | Generally exempt under Regulation Z for loans from the participant's own vested balance; confirm with counsel |
| Spousal consent | If plan requires |
| Security agreement | Pledge of account |

### Promissory Note Contents

| Element | Description |
|---------|-------------|
| Principal amount | Amount borrowed |
| Interest rate | Rate charged |
| Repayment schedule | Payment amounts and dates |
| Default provisions | What constitutes default |
| Prepayment terms | Rights to pay early |
| Security | Account as collateral |

### Loan Tracking

Maintain records of:
- Outstanding loan balance
- Payment history
- Interest accrued
- Remaining term
- Default status

---

## Loan Repayment

### Repayment Methods

| Method | Description |
|--------|-------------|
| Payroll deduction | Most common, automatic |
| ACH transfer | Direct bank transfer |
| Check | Manual payment |

### Payment Frequency

- At least quarterly
- Can be more frequent (per payroll)
- Must be level amortization

### Prepayment

Most plans allow:
- Partial prepayment
- Full prepayment
- No prepayment penalty

### Suspension of Payments

Permitted during:
- Military leave (USERRA)
- Leave of absence (limited)
- Qualified disaster relief

### Leave of Absence Rules

| Situation | Rule |
|-----------|------|
| Leave without pay, or with pay too low to cover payments | Plan may suspend up to 1 year |
| Return to work | Must resume payments |
| Term extension | Must still be repaid by the end of the original maximum term (5 years for a general loan), so later payments rise or a balloon is due |
| Military leave | May be suspended for the whole period of service, even beyond 1 year; the term is extended by the period of service |

---

## Loan Defaults and Deemed Distributions

### When Default Occurs

Default typically when:
- Payment missed after cure period
- Employment terminates (per plan terms)
- Plan terms violated

### Cure Period

Plans typically provide:
- Grace period after missed payment
- **Legal maximum:** the last day of the calendar quarter *following* the quarter of the missed payment ([IRS issue snapshot](https://www.irs.gov/retirement-plans/issue-snapshot-plan-loan-cure-period))
- Example: a payment missed May 15 can be cured no later than September 30
- A plan may set a shorter period, or none; check the plan document or loan policy

### Deemed Distribution

When loan defaults:
- Outstanding balance, including accrued interest, treated as distribution
- Taxable as ordinary income
- 10% additional tax if under 59½, unless an exception applies
- Cannot roll over
- Reported on Form 1099-R

### Deemed Distribution Example

```
Loan balance at default: $15,000
Participant age: 45
Tax bracket: 24%

Tax consequences:
- Income tax: $15,000 × 24% = $3,600
- 10% penalty: $15,000 × 10% = $1,500
- Total tax cost: $5,100

Participant still owes loan to plan
(loan is not forgiven)
```

State tax is extra. The 24% bracket is an assumption for illustration.

### Loan Offset

An offset is different from a deemed distribution. If a distributable event occurs (such as leaving the job or plan termination):
- Unpaid loan is offset against the account balance
- The offset is a taxable distribution unless rolled over with other money
- An ordinary offset can be rolled over within 60 days
- A **qualified plan loan offset** (caused by leaving employment or plan termination) can be rolled over until the tax return due date, including extensions, for the year of the offset (Tax Cuts and Jobs Act)

---

## Plan Document Requirements

### Required Plan Provisions

If plan allows loans, document must specify:
- Availability of loans
- Maximum number outstanding
- Minimum loan amount
- Interest rate methodology
- Repayment terms
- Default and cure provisions
- Application procedures

### Optional Provisions

| Provision | Description |
|-----------|-------------|
| Purpose restrictions | General, hardship, residence only |
| Loan limits | More restrictive than 72(p) |
| Minimum amount | Floor for loan amount |
| Maximum number | Limit concurrent loans |
| Waiting period | Time between loans |
| Fees | Administrative charges |

### Common Loan Policies

| Policy | Common Practice |
|--------|-----------------|
| Maximum loans | 1-2 outstanding |
| Minimum amount | $1,000 |
| Interest rate | Prime + 1% |
| Repayment | Payroll deduction |
| Default cure | End of quarter after the quarter of the missed payment (maximum allowed) |
| Termination | Offset at distribution |

---

## Fiduciary Considerations

### Prudent Loan Administration

Fiduciaries must ensure:
- Loans made per plan document
- Loans comply with 72(p)
- Fair treatment of participants
- Proper documentation
- Adequate security

### Prohibited Transaction Risk

Loans can be prohibited transactions if:
- Not per plan document
- Not per 72(p)
- Discriminatory in availability
- Used for improper purpose

### Exemption Requirements

The statutory exemption in ERISA Section 408(b)(1) and [29 CFR 2550.408b-1](https://www.law.cornell.edu/cfr/text/29/2550.408b-1) requires:
- Loans available to all participants on reasonably equivalent basis
- Not available to HCEs in greater amount
- Made pursuant to plan provision
- Reasonable interest rate
- Adequately secured

---

## Audit Considerations

### Loan Testing Procedures

Auditors typically test:
- Loan amounts vs 72(p) limits
- Repayment terms
- Interest rate reasonableness
- Level amortization
- Documentation completeness
- Default processing
- Deemed distributions

### Common Audit Findings

| Finding | Issue |
|---------|-------|
| Exceeds 50% vested | Amount too high |
| Exceeds $50,000 | Over IRC limit |
| Term > 5 years (not a home purchase) | Repayment too long |
| Missed payments | Potential deemed distribution |
| Missing documentation | No promissory note |
| Improper interest | Rate not reasonable |

### Loan Compliance Checklist

For each loan tested:
- [ ] Vested balance at loan
- [ ] 50% calculation
- [ ] $50,000 limit with lookback
- [ ] Loan amount within limits
- [ ] Repayment term appropriate
- [ ] Level amortization
- [ ] Reasonable interest rate
- [ ] Promissory note executed
- [ ] Payments current or properly defaulted

---

## Special Situations

### Multiple Loans

If plan allows:
- Combined cannot exceed 72(p) limits
- Each loan separately documented
- Track cumulative balance

### Refinancing

If permitted:
- Old loan paid off
- New loan must meet all requirements
- If the new loan ends **after** the old loan's original maximum repayment date, the old and new loans are both counted against the 72(p) limits at the refinancing date
- A new 5-year term is therefore not automatic; the usual fix is to keep the old portion on its original payoff date
- May trigger deemed distribution if improper
- See Treas. Reg. 1.72(p)-1, Q&A-20

### Plan Termination

At plan termination:
- Loans become due
- Offset against distribution
- Taxable as distribution
- Extended rollover period applies

### Participant Death

At participant death:
- Loan usually becomes due under the plan's terms
- An unpaid balance is typically offset, so the beneficiary receives the net amount
- The offset is generally taxable; confirm who reports it and any rollover rights with the plan administrator or a tax adviser

---

## Related Resources

- [401(k) Distributions](401k-distributions.md)
- [Audit Testing](401k-audit-testing.md)
- [Prohibited Transactions](401k-prohibited-transactions.md)
- [Plan Documents](401k-plan-documents.md)
- [Tax Treatment](401k-tax-treatment.md)

---

*Last Updated: December 2026*

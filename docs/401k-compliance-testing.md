# 401(k) Compliance Testing

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

Most 401(k) plans must undergo annual nondiscrimination testing to ensure that the plan benefits all employees fairly, not just highly compensated employees. This comprehensive guide covers all required compliance tests.

## Table of Contents

1. [Testing Overview](#testing-overview)
2. [ADP Test](#adp-test)
3. [ACP Test](#acp-test)
4. [Top-Heavy Test](#top-heavy-test)
5. [Coverage Test](#coverage-test)
6. [General Nondiscrimination Test](#general-nondiscrimination-test)
7. [415 Limits Test](#415-limits-test)
8. [Correction Methods](#correction-methods)
9. [Safe Harbor Exemptions](#safe-harbor-exemptions)

---

## Testing Overview

### Purpose of Nondiscrimination Testing

Testing ensures that:
- Plan benefits are fairly distributed
- HCEs don't disproportionately benefit
- Tax advantages are broadly shared
- Plan maintains qualified status

### Key Terms

| Term | Definition |
|------|------------|
| HCE | Highly Compensated Employee |
| NHCE | Non-Highly Compensated Employee |
| Key Employee | For top-heavy testing |
| Excludable Employee | Can be excluded from testing |

### HCE Definition

An employee is an HCE if:
- **5% owner** (owns *more than* 5%) at any time during current or prior year, OR
- **Compensation** in the prior (lookback) year was *more than* the threshold for that lookback year:

| Testing Year | Lookback Pay Year | Compensation More Than |
|--------------|-------------------|------------------------|
| 2024 | 2023 | $150,000 |
| 2025 | 2024 | $155,000 |
| 2026 | 2025 | $160,000 |
| 2027 | 2026 | $160,000 |
| 2028 | 2027 | $170,000 |

Source: [IRS COLA table](https://www.irs.gov/retirement-plans/cola-increases-for-dollar-limitations-on-benefits-and-contributions); 2027 amount from [Notice 2026-66](https://www.irs.gov/pub/irs-drop/n-26-66.pdf). The indexed amount for a year is applied to pay earned **in that year** to set HCE status for the **following** year.

**Top-Paid Group Election:**
- Can limit HCEs to top 20% by compensation
- Optional; must be provided for in the plan and applied consistently

### Key Employee Definition

For top-heavy testing only:
- Officers with compensation more than $220,000 (2024), $230,000 (2025), $235,000 (2026) or $245,000 (2027)
- More-than-5% owners
- More-than-1% owners with compensation > $150,000

---

## ADP Test

### What is Tested

The Actual Deferral Percentage test compares average deferral rates:
- Employee pre-tax contributions
- Employee Roth contributions
- Combined deferrals

### Calculating ADP

For each **eligible** employee (including those who defer 0%):
```
ADP = Employee Deferrals / Plan Compensation
```

Leave out catch-up contributions.

Then calculate average ADP for HCEs and NHCEs.

### ADP Test Limits

| NHCE ADP | Maximum HCE ADP |
|----------|-----------------|
| 0% - 2% | NHCE × 2 |
| 2% - 8% | NHCE + 2% |
| Over 8% | NHCE × 1.25 |

### Example ADP Test

```
(Simplified: assumes everyone in a group has the same pay and deferral rate.
The real test averages each person's individual percentage. It is not
total deferrals divided by total pay.)

NHCE Group (90 employees):
Total compensation: $4,500,000
Total deferrals: $180,000
NHCE ADP: $180,000 / $4,500,000 = 4.00%

HCE Group (10 employees):
Total compensation: $2,000,000
Total deferrals: $140,000
HCE ADP: $140,000 / $2,000,000 = 7.00%

Test:
NHCE ADP = 4.00%
Maximum HCE ADP = 4.00% + 2.00% = 6.00%
Actual HCE ADP = 7.00%

RESULT: FAIL (7.00% > 6.00%)
Excess: 1.00%
```

### Prior Year vs Current Year Testing

| Method | Description |
|--------|-------------|
| Prior Year | Use last year's NHCE ADP |
| Current Year | Use this year's NHCE ADP |

Plans must elect method and apply consistently.

---

## ACP Test

### What is Tested

The Actual Contribution Percentage test covers:
- Employer matching contributions
- Employee after-tax contributions
- Allocated forfeitures (if applicable)

### Calculating ACP

For each participant:
```
ACP = (Matching + After-Tax) / Plan Compensation
```

### ACP Test Limits

Same structure as ADP:
| NHCE ACP | Maximum HCE ACP |
|----------|-----------------|
| 0% - 2% | NHCE × 2 |
| 2% - 8% | NHCE + 2% |
| Over 8% | NHCE × 1.25 |

### ADP/ACP Aggregate Limit Test

**No longer applies.** This combined "multiple use" test was [repealed by EGTRRA](https://www.federalregister.gov/documents/2004/12/29/04-28011/retirement-plans-cash-or-deferred-arrangements-under-section-401k-and-matching-contributions-or) for plan years beginning after December 31, 2001. A plan that passes the ADP and ACP tests separately has passed. Ignore older checklists that still include it.

---

## Top-Heavy Test

### Purpose

Ensures key employees don't hold disproportionate share of plan assets.

### Top-Heavy Determination

Plan is top-heavy if:
```
Key Employee Account Balances > 60% of Total Account Balances
```

As of the determination date (last day of the prior plan year; for a new plan, the last day of the first plan year).

### Key Employee Accounts

Include:
- Current key employees and their beneficiaries
- Distributions in the 1-year period ending on the determination date (5 years for in-service distributions)

Leave out of the ratio entirely:
- Former key employees (people who are no longer key)
- Anyone who performed no services during the 1-year period ending on the determination date

### Top-Heavy Consequences

If plan is top-heavy:

| Requirement | Description |
|-------------|-------------|
| Minimum contribution | Generally 3% of compensation for **non-key** employees still employed at year-end |
| Vesting | 3-year cliff or 6-year graded, which is now the general minimum for all defined contribution plans |

The 401(a)(17) compensation cap applies to every plan, top-heavy or not. A non-key employee's own deferrals do not count toward the 3%.

### Top-Heavy Minimum Contribution

```
Minimum = 3% × Compensation
(or the highest key employee rate, counting their deferrals, if lower)
```

**Example:**
```
Highest key employee contribution rate: 4%
Required non-key minimum: 3%

If highest key employee contribution rate: 2%
Required non-key minimum: 2%
```

### Safe Harbor Exemption

A safe harbor plan is exempt from top-heavy testing only if it receives **nothing but** elective deferrals and safe harbor contributions ([IRS](https://www.irs.gov/retirement-plans/is-my-401k-top-heavy)). Adding a discretionary profit sharing contribution can lose the exemption. A 3% safe harbor nonelective contribution can count toward the top-heavy minimum.

---

## Coverage Test

### Purpose

Ensures plan benefits sufficient percentage of employees.

### Ratio Percentage Test

Most common test:
```
Benefiting NHCEs / All nonexcludable NHCEs
÷
Benefiting HCEs / All nonexcludable HCEs
```

Must equal at least 70%. For the 401(k) part of a plan, an employee who is *eligible* to defer counts as benefiting even if they defer nothing.

### Example Coverage Test

```
Total NHCEs: 100
NHCEs benefiting: 80
NHCE percentage: 80%

Total HCEs: 20
HCEs benefiting: 20
HCE percentage: 100%

Ratio: 80% / 100% = 80%

RESULT: PASS (80% > 70%)
```

### Average Benefit Test

Alternative test if ratio percentage fails:
1. Plan must cover a nondiscriminatory classification of employees
2. Average benefit percentage for NHCEs must be at least 70% of HCEs

### Excludable Employees

Can exclude from testing:
- Employees not meeting age/service
- Union employees (with certain exceptions)
- Nonresident aliens with no US income
- Employees of a qualified separate line of business (if IRC 414(r) is met)

---

## General Nondiscrimination Test

### IRC Section 401(a)(4)

Plans must not discriminate in favor of HCEs regarding:
- Contributions
- Benefits
- Rights and features
- Amendment and termination

### Design-Based Safe Harbors

Plans that meet safe harbor designs automatically satisfy:
- Uniform allocation formula
- Uniform points allocation
- Pro-rata contribution formula

### Testing Methods

| Test | Application |
|------|-------------|
| Design-based | Meets safe harbor design |
| General test | Mathematical testing of contributions |
| Cross-testing | Converts contributions to benefits |

### Benefits, Rights, and Features

Must be available to NHCEs on nondiscriminatory basis:
- Loans
- Hardship withdrawals
- In-service distributions
- Investment options
- Vesting schedules

---

## 415 Limits Test

### Annual Additions Limit

Maximum additions per participant:
```
Lesser of:
- $69,000 (2024), $70,000 (2025), $72,000 (2026), $75,000 (2027), or
- 100% of compensation
```

### What Counts as Annual Additions

| Included | Not Included |
|----------|--------------|
| Employee deferrals | Catch-up contributions |
| Employer contributions | Rollovers |
| Forfeitures allocated | Loan repayments |
| After-tax contributions | Restorative payments |

### Combined Plan Limits

If employee participates in multiple plans of same employer:
- Aggregate annual additions
- Cannot exceed 415(c) limit

### Correction of 415 Excess

If exceeded, correct under EPCRS ([Rev. Proc. 2026-34](https://www.irs.gov/pub/irs-drop/rp-26-34.pdf)):
- Generally return unmatched, then matched, employee contributions first (with earnings)
- Then forfeit employer contributions
- Cannot roll over excess

---

## Correction Methods

### ADP/ACP Failure Corrections

#### Corrective Distributions

Distribute excess contributions to HCEs:

| Deadline | Consequence |
|----------|-------------|
| Within 2.5 months (6 months for some plans with an eligible automatic contribution arrangement) | No excise tax |
| After that, within 12 months | 10% excise tax on the employer (Form 5330) |
| After 12 months | Plan disqualification risk; correct under EPCRS |

**Calculation:**
- Compute the total excess by leveling down the highest HCE *percentages* until the test passes
- Refund that total starting with the HCEs who deferred the highest *dollar amounts*
- Include earnings through the end of the plan year. For plan years beginning after 2007, earnings for the "gap period" between year-end and the refund are not required when the refund is made within the 12-month period; follow the plan document

#### QNEC Contributions

Make additional contributions to NHCEs:
- Must be fully vested
- Subject to distribution restrictions
- Increases NHCE ADP
- Helps only if the plan uses current-year testing; under prior-year testing the deadline has usually passed

#### QMAC Contributions

Make additional matching to NHCEs:
- Must be fully vested
- Subject to distribution restrictions
- Increases NHCE ACP

#### Recharacterization

Recharacterize HCE deferrals as after-tax:
- Rare option; must be done within 2.5 months after plan year-end
- Complex rules
- Must be permitted by plan

### Top-Heavy Failure Corrections

If minimum contribution not made:
- Calculate required minimum
- Make contribution by employer deadline
- Correct under EPCRS if late

### Coverage Failure Corrections

Options:
- Expand coverage
- Make QNEC to excluded NHCEs
- Amend plan retroactively by the 15th day of the 10th month after plan year-end (October 15 for calendar-year plans), 26 CFR 1.401(a)(4)-11(g)
- Correct under EPCRS

---

## Safe Harbor Exemptions

### Safe Harbor 401(k) Plans

Exempt from ADP testing, and from ACP testing of matching contributions if match limits are met. Employee after-tax contributions must still be ACP tested:

| Type | Required Contribution |
|------|----------------------|
| Basic match | 100% on 3%, 50% on next 2% (4% max) |
| Enhanced match | Equal to or better than basic |
| Non-elective | 3% to all eligible |
| QACA match | 100% on 1%, 50% on next 5% (3.5% max) |

### Safe Harbor Requirements

1. **100% immediate vesting** (2-year cliff for QACA)
2. **Annual notice** to participants 30-90 days before the plan year for match-based safe harbors. The SECURE Act removed the notice requirement for nonelective (3%) safe harbors for plan years beginning after 2019
3. **Cannot be reduced mid-year** (generally)
4. **No last-day requirement**

### Top-Heavy Exemption

Applies only when the plan's sole contributions are elective deferrals and safe harbor contributions. See [Top-Heavy Test](#top-heavy-test).

---

## Testing Timeline

### Calendar Year Plan

| Activity | Deadline |
|----------|----------|
| Plan year end | December 31 |
| ADP/ACP refunds without excise tax | March 15 following year |
| ADP/ACP refunds with 10% excise tax; QNEC/QMAC | December 31 following year |
| Retroactive coverage amendment | October 15 following year |
| Top-heavy determination | Prior year end |
| Top-heavy minimum | Following year end |

### Testing Best Practices

1. **Project results early** - Run mid-year estimates
2. **Monitor HCE deferrals** - Adjust if necessary
3. **Track employee status** - Know who is HCE
4. **Document everything** - Keep testing records
5. **Consider safe harbor** - If testing problematic

---

## Common Testing Issues

### Data Issues

| Issue | Solution |
|-------|----------|
| Incorrect compensation | Use plan definition consistently |
| Wrong HCE status | Apply prior year lookback |
| Missing participants | Include all eligible |
| Incorrect hours | Verify service tracking |

### Calculation Issues

| Issue | Solution |
|-------|----------|
| Wrong testing method | Elect and document |
| Incorrect aggregation | Know controlled group rules |
| Wrong year | Use correct plan year |
| Missing contributions | Include all sources |

---

## Related Resources

- [401(k) Plan Types](401k-plan-types.md)
- [Contribution Rules](401k-contribution-rules.md)
- [Correction Programs](401k-correction-programs.md)
- [Safe Harbor Plans](401k-plan-types.md#safe-harbor-401k-plan)

---

*Last Updated: December 2026*

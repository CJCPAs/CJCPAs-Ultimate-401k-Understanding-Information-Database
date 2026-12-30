# Common 401(k) Audit Findings

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

Understanding common audit findings helps plan sponsors proactively address issues before they become problems. This comprehensive guide covers the most frequently identified deficiencies, their causes, corrections, and prevention strategies.

## Table of Contents

1. [Contribution Issues](#contribution-issues)
2. [Participant Data Errors](#participant-data-errors)
3. [Distribution Problems](#distribution-problems)
4. [Loan Violations](#loan-violations)
5. [Investment Issues](#investment-issues)
6. [Fiduciary Failures](#fiduciary-failures)
7. [Documentation Deficiencies](#documentation-deficiencies)
8. [Compliance Failures](#compliance-failures)
9. [Internal Control Weaknesses](#internal-control-weaknesses)
10. [Correction Methods](#correction-methods)

---

## Contribution Issues

### Late Deposit of Employee Deferrals

**Description:**
Employee deferrals not deposited within the DOL's required timeframe.

**DOL Requirement:**
- Deposit as soon as the money can reasonably be segregated from the employer's general assets
- No later than 15th business day of following month (this is the outer limit, not a safe harbor)
- Safe harbor for plans with fewer than 100 participants at the beginning of the plan year: 7 business days

**Common Causes:**
- Lack of awareness of requirements
- Payroll processing delays
- Manual processes
- Staff turnover
- Cash flow management using participant funds

**Example Finding:**
```
Observation: During our testing of 40 payroll periods, we identified
15 instances where employee deferrals were deposited more than 7
business days after the payroll date.

Average Delay: 12 business days
Maximum Delay: 23 business days
Total Late Amount: $125,000
```

**Impact:**
- Lost earnings must be calculated and contributed
- Reportable on Form 5500 Schedule H, line 4a (Schedule I or Form 5500-SF for small filers)
- Prohibited transaction
- 15% excise tax under IRC 4975 on the interest element, reported on Form 5330 (some corrections qualify for relief under PTE 2002-51)

**Correction:**
- Calculate lost earnings using DOL VFCP calculator
- Deposit deferrals plus lost earnings
- Choose the DOL route. Full VFCP gives a no-action letter. The [Self-Correction Component](https://www.dol.gov/agencies/ebsa/about-ebsa/our-activities/resource-center/fact-sheets/vfcp) (effective March 17, 2025) is available when lost earnings are $1,000 or less, the money was remitted within 180 calendar days, and the other conditions are met; it gives an email acknowledgement, not a no-action letter
- Report on Schedule H, line 4a and the supplemental schedule even if fully corrected

**Prevention:**
- Establish same-day or next-day deposit procedures
- Automate payroll/remittance process
- Monitor deposit timing
- Segregate payroll responsibilities

### Incorrect Deferral Calculations

**Description:**
Employee deferrals not calculated correctly based on elections.

**Common Causes:**
- Incorrect compensation definition
- System errors
- Bonus/commission exclusions
- Election not properly recorded
- Failure to apply limits

**Example Finding:**
```
Participant: John Smith
Election: 6% of compensation
Compensation: $100,000 (including $15,000 bonus)
Expected Deferral: $6,000
Actual Deferral: $5,100 (bonus excluded in error)
Underdeferral: $900
```

**Correction:**
- Calculate the missed deferral ($900 in this example)
- Employer makes a QNEC, generally 50% of the missed deferral ($450), plus earnings. 25% or 0% may apply if an EPCRS safe harbor is met ([Rev. Proc. 2026-34](https://www.irs.gov/pub/irs-drop/rp-26-34.pdf))
- Employer also contributes any missed match, computed on the full missed deferral, plus earnings

### Employer Contribution Errors

**Description:**
Employer matching or profit sharing contributions calculated incorrectly.

**Types of Errors:**
| Error Type | Description |
|------------|-------------|
| Formula error | Match formula not applied correctly |
| Eligibility error | Ineligible participant received contribution |
| Compensation error | Wrong compensation used |
| Exclusion error | Eligible participant excluded |
| Timing error | Contribution made too late |

**Example Finding:**
```
Plan match formula: 100% on first 3%, 50% on next 2%
Participant: Jane Doe
Compensation: $80,000
Deferral: 5% ($4,000)

Expected Match:
- First 3%: $80,000 × 3% = $2,400
- Next 2%: $80,000 × 2% × 50% = $800
- Total: $3,200

Actual Match: $2,400 (only first tier applied)
Underfunding: $800
```

---

## Participant Data Errors

### Incorrect Eligibility Determination

**Description:**
Employees not enrolled when eligible or enrolled too early.

**Common Causes:**
- Service calculation errors
- Age miscalculation
- Break in service not tracked
- Rehire not properly handled
- Entry date calculation wrong

**Example Finding:**
```
Employee: Mary Johnson
Hire Date: April 15, 2023
Plan Requirement: 1 year of service, 1,000 hours
Entry Dates: January 1 and July 1

Hours by April 14, 2024: 2,080 (1 year of service completed)
Should Have Entered: July 1, 2024 (next entry date)
Actual Entry: January 1, 2025
Missed Deferrals: 6 months
```

**Impact:**
- Lost opportunity to defer
- Employer must generally provide a QNEC of 50% of the missed deferral (25% or 0% if an EPCRS safe harbor applies), plus earnings
- Employer must also contribute the full missed match, plus earnings

### Incorrect Compensation

**Description:**
Wrong compensation used for contributions or testing.

**Common Errors:**
| Error | Result |
|-------|--------|
| Excluded bonuses | Understated deferrals/match |
| Included severance | Overstated eligible compensation |
| Wrong compensation period | Incorrect contribution calculation |
| Limit not applied | Contributions on excess compensation |

### Incorrect Vesting

**Description:**
Vesting percentage not calculated correctly.

**Common Causes:**
- Service not properly credited
- Break in service rules not applied
- Schedule not per plan document
- Prior plan service not counted

**Example Finding:**
```
Participant terminated after 4 years service
Plan schedule: 6-year graded
Correct vesting: 60%
Applied vesting: 40% (only 3 years credited in error)
Underpayment: $3,000 of employer contributions
```

---

## Distribution Problems

### Incorrect Distribution Amount

**Description:**
Distribution amount does not match what participant was entitled to receive.

**Common Causes:**
- Vesting calculation error
- Account balance error
- Outstanding loan not accounted for
- Pending contributions not included
- Earnings not allocated

### Missing Spousal Consent

**Description:**
Required spousal consent not obtained for distribution.

**Requirement:**
- Applies to plans subject to QJSA rules. Many 401(k) plans are exempt if the spouse is the automatic 100% death beneficiary and no annuity option applies; check the plan document
- Spouse must consent to non-annuity distribution
- Witnessed or notarized

**Example Finding:**
```
Distribution: $150,000 lump sum
Married participant: Yes
QJSA plan: Yes
Spousal consent on file: None
Finding: Distribution made without required consent
```

### Improper Hardship Distribution

**Description:**
Hardship withdrawal does not meet requirements.

**Common Issues:**
| Issue | Description |
|-------|-------------|
| Not safe harbor event | Reason doesn't qualify |
| Excess amount | More than needed |
| Missing documentation | No supporting evidence, or no participant self-certification where the plan relies on it (SECURE 2.0 section 312) |
| Rollover permitted | Should not allow rollover |

### Failure to Make Required Minimum Distributions

**Description:**
RMDs not made when required.

**Common Causes:**
- Plan doesn't track RMD eligibility
- "Still working" exception misapplied
- Wrong life expectancy factor
- Calculation error

**Example Finding:**
```
Participant: Robert Williams, Age 75
Status: Retired
Account Balance (prior year-end): $500,000
Required RMD: $500,000 ÷ 24.6 = $20,325
Actual Distribution: $0
Excise Tax on participant: 25% = $5,081
                           10% = $2,033 if corrected within the
                           correction window
(The rate was 50% for years before SECURE 2.0. Relief is
claimed on Form 5329.)
```

---

## Loan Violations

### Exceeding Maximum Loan Amount

**Description:**
Loan exceeds IRC Section 72(p) limits.

**Limits:**
- Lesser of $50,000 or 50% of vested balance (the plan may allow up to $10,000 even if that is more than 50%)
- $50,000 reduced by highest outstanding balance in prior 12 months

**Example Finding:**
```
Participant: James Brown
Vested Balance: $80,000
50% of Vested: $40,000
Loan Amount: $45,000

Issue: Loan exceeds 50% of vested balance
Excess: $5,000
Result: $5,000 excess is a deemed distribution. (If a loan
fails the repayment-term, level-payment or written-agreement
rules instead, the entire loan is a deemed distribution.)
```

### Loan in Default/Deemed Distribution Not Processed

**Description:**
Participant has stopped repaying loan, but no deemed distribution processed.

**Default occurs:**
- When payment missed per plan terms
- After cure period expires. The cure period cannot run past the last day of the calendar quarter after the quarter in which the payment was missed ([IRS](https://www.irs.gov/retirement-plans/issue-snapshot-plan-loan-cure-period))
- Creates deemed distribution

**Example Finding:**
```
Loan: $25,000
Last Payment: January 2024
Cure Period: Per plan, loan defaults after 3 missed payments
Status as of Audit: 6 missed payments
Deemed Distribution Date: Should have been April 2024 under
                          the plan's terms (June 30, 2024 is the
                          latest any cure period could run)
1099-R Issued: None
```

### Improper Loan Terms

**Description:**
Loan does not meet IRC requirements.

**Requirements:**
| Requirement | Standard |
|-------------|----------|
| Repayment term | 5 years maximum (15 for primary residence) |
| Repayment method | Level amortization |
| Interest rate | Reasonable (typically prime + 1%) |
| Documentation | Written, enforceable |

---

## Investment Issues

### Failure to Follow Investment Policy

**Description:**
Investments not consistent with documented investment policy.

**Common Issues:**
- Investments outside policy parameters
- No regular monitoring
- Underperforming funds not addressed
- Fee benchmarking not performed

### Missing or Incomplete Investment Documentation

**Description:**
Inadequate documentation of investment decisions.

**Example Finding:**
```
Observation: The Committee changed the small-cap fund option
during the year. We were unable to obtain documentation of:
- Analysis performed for fund selection
- Committee meeting minutes approving change
- Comparison of alternatives considered
- Fee analysis
```

### Incorrect Investment Valuation

**Description:**
Investments not valued at fair value per GAAP.

**Common Issues:**
- Stale pricing
- Improper valuation methodology
- Hard-to-value assets not assessed
- Limited marketability not considered

---

## Fiduciary Failures

### Lack of Fiduciary Process

**Description:**
No documented process for fiduciary decisions.

**Missing Elements:**
| Element | Issue |
|---------|-------|
| Meeting minutes | Decisions not documented |
| Committee charter | Roles not defined |
| Monitoring procedures | No regular review |
| Service provider review | No benchmarking |

### Excessive Fees

**Description:**
Plan fees exceed reasonable levels for services provided.

**Example Finding:**
```
Plan Assets: $5,000,000
Recordkeeping Fee: $35,000 (0.70%)
Industry Benchmark (similar size): $15,000-$20,000 (0.30%-0.40%)
Observation: Fees significantly exceed benchmarks
Recommendation: Obtain competitive bids
```

### Prohibited Transactions

**Description:**
Transactions that are prohibited under ERISA Section 406.

**Common Prohibited Transactions:**
| Transaction | Issue |
|-------------|-------|
| Late deposits | Loan from plan to employer |
| Party-in-interest deals | Non-arm's length transactions |
| Self-dealing | Fiduciary benefits from decision |
| Improper use of assets | Not for exclusive benefit |

---

## Documentation Deficiencies

### Missing Plan Document Amendments

**Description:**
Plan document not updated for required changes.

**Common Missing Amendments:**
- SECURE Act provisions
- SECURE 2.0 provisions (December 31, 2026 is the general deadline for discretionary amendments already in operation in non-governmental, non-bargained plans; [required amendments may have later deadlines](https://www.irs.gov/retirement-plans/employee-plans-news))
- CARES Act changes
- Regulatory updates
- IRS remedial amendment period items

### Missing or Outdated SPD

**Description:**
Summary Plan Description not current or not distributed.

**Requirements:**
- Provide within 90 days of becoming participant
- SMM within 210 days after the end of the plan year in which a material change is adopted (unless an updated SPD is provided)
- Updated SPD every 5 years if the plan was amended, every 10 years if not

### Missing Beneficiary Designations

**Description:**
Beneficiary forms not on file for participants.

**Example Finding:**
```
Participants with Balances: 500
Missing Beneficiary Forms: 85 (17%)
Impact: Default beneficiary provisions apply
Risk: May not reflect participant intent
```

---

## Compliance Failures

### Nondiscrimination Test Failures

**Description:**
Plan fails ADP, ACP, or other nondiscrimination tests.

**Common Issues:**
| Test | Issue |
|------|-------|
| ADP Test | HCE deferrals too high relative to NHCEs |
| ACP Test | HCE matching too high |
| Coverage Test | Not enough NHCEs covered |
| Top-Heavy | Key employees exceed 60% of assets |

### Failure to Apply Contribution Limits

**Description:**
Contributions exceeded IRS limits.

**Limits Tested:**
- 402(g) - Employee deferral limit ($23,500 for 2025, $24,500 for [2026](https://www.irs.gov/pub/irs-drop/n-25-67.pdf), $25,500 for [2027](https://www.irs.gov/pub/irs-drop/n-26-66.pdf))
- 415 - Annual additions limit
- 401(a)(17) - Compensation limit
- Catch-up eligibility

**Example Finding:**
```
Participant: Susan Davis, Age 48
Deferrals: $25,000
402(g) Limit: $23,000 (2024)
Excess: $2,000

Issue: Non-catch-up eligible participant exceeded limit
Correction: Distribute excess plus earnings by April 15
```

### Form 5500 Errors

**Description:**
Errors or inconsistencies in Form 5500 filing.

**Common Errors:**
| Error | Description |
|-------|-------------|
| Participant count | Doesn't match records |
| Asset amounts | Don't match financial statements |
| Missing schedules | Required schedules omitted |
| Late filing | Not filed timely |

---

## Internal Control Weaknesses

### Inadequate Segregation of Duties

**Description:**
Same person performs incompatible functions.

**Example:**
```
Finding: The Payroll Manager:
- Processes payroll
- Initiates 401(k) remittances
- Reconciles bank accounts
- Reviews participant accounts

Risk: Single individual controls entire process
Recommendation: Segregate duties or implement compensating controls
```

### Lack of Reconciliation

**Description:**
Plan accounts not reconciled regularly.

**Should Reconcile:**
| Account | Frequency |
|---------|-----------|
| Trust account to recordkeeper | Monthly |
| Participant accounts to total | Quarterly |
| Contributions to payroll | Each payroll |
| Loans outstanding | Quarterly |

### Missing Review/Approval

**Description:**
No review or approval of transactions.

**Example Finding:**
```
Observation: Distributions processed without 
second-party review or approval.

28 distributions tested
0 had evidence of secondary approval
Total value: $1.2 million

Risk: Unauthorized or incorrect distributions
```

---

## Correction Methods

### IRS Correction Programs (EPCRS)

#### Self-Correction Program (SCP)

**For:** "Eligible inadvertent failures," which now include many operational, plan document, demographic, employer-eligibility and participant loan failures. Current guidance is [Rev. Proc. 2026-34](https://www.irs.gov/pub/irs-drop/rp-26-34.pdf), effective October 22, 2026 (it replaced Rev. Proc. 2021-30).

**Requirements:**
- Established practices and procedures to promote compliance
- Failure is not egregious, is not a diversion or misuse of plan assets, and is not a failure to adopt an initial written plan
- Correction within a reasonable period. Correction is deemed timely by the later of the end of the third plan year after the failure year or 18 months after identification ([Rev. Proc. 2026-34](https://www.irs.gov/pub/irs-drop/rp-26-34.pdf), section 7.05)
- No IRS filing or fee; keep documentation of the correction

#### Voluntary Correction Program (VCP)

**For:** Failures not eligible for SCP, or where the sponsor wants written IRS approval

**Process:**
1. Identify failure
2. Calculate correction
3. Prepare submission
4. Pay applicable fee
5. Receive compliance statement

**Fees (2026, Rev. Proc. 2026-4; check [IRS VCP fees](https://www.irs.gov/retirement-plans/voluntary-correction-program-vcp-fees) for later years):**
| Plan Assets | Fee |
|-------------|-----|
| Up to $500,000 | $2,000 |
| Over $500,000 to $10 million | $3,500 |
| Over $10 million | $4,000 |

#### Audit Closing Agreement Program (Audit CAP)

**For:** Failures found during IRS audit

**Process:**
- Negotiate with IRS
- Correction agreed with IRS
- Sanction amounts negotiated
- Closing agreement executed

### DOL Correction Programs

#### Voluntary Fiduciary Correction Program (VFCP)

**For:** Certain fiduciary violations

**Covered Violations:**
- Late deposits
- Improper participant loans
- Delinquent loan repayments
- Certain purchases, sales or holdings of assets at improper values
- Improper expenses

**Benefits:**
- Full VFCP application: DOL no-action letter and relief from the 20% civil penalty on the corrected breach
- Excise tax relief for certain transactions if PTE 2002-51 conditions are met
- Self-Correction Component (since March 17, 2025) for small, promptly corrected late deposits and certain loan failures: online notice, no no-action letter

#### Delinquent Filer Voluntary Compliance Program (DFVCP)

**For:** Late Form 5500 filings

**Reduced Penalties:**
| Plan Type | Per Day | Maximum per Filing | Maximum per Plan |
|-----------|---------|--------------------|------------------|
| Small Plan | $10 | $750 | $1,500 |
| Large Plan | $10 | $2,000 | $4,000 |

Source: [DOL DFVCP calculator](https://www.askebsa.dol.gov/dfvcepay/). Use DFVCP before the DOL issues a Notice of Intent to Assess a Penalty. Outside the program the DOL penalty is up to $2,739 per day with no cap, and the separate IRS penalty is $250 per day up to $150,000.

---

## Prevention Strategies

### Administrative Best Practices

1. **Document everything** - Meeting minutes, decisions, processes
2. **Review regularly** - Contributions, participant data, compliance
3. **Train personnel** - Keep staff current on requirements
4. **Monitor service providers** - Regular oversight and review
5. **Stay current** - Track regulatory changes

### Control Environment

1. **Segregate duties** - No single person controls process
2. **Require approvals** - Multiple levels for significant transactions
3. **Reconcile regularly** - Monthly at minimum
4. **Audit internally** - Periodic self-audits
5. **Maintain policies** - Written procedures for all functions

### Audit Preparation

1. **Start early** - Begin gathering documents well before audit
2. **Review prior findings** - Ensure corrections implemented
3. **Self-assess** - Identify issues before auditor does
4. **Organize documentation** - Make records accessible
5. **Communicate** - Keep all parties informed

---

## Related Resources

- [Audit Overview](401k-audit-overview.md)
- [Audit Process](401k-audit-process.md)
- [Audit Reports](401k-audit-reports.md)
- [Correction Programs](401k-correction-programs.md)
- [Limits Quick Reference](401k-limits-quick-reference.md)

---

*Last Updated: December 2026*

# 401(k) Plan Audit Case Studies

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

Illustrative, hypothetical scenarios showing common audit situations, findings, and resolutions. These case studies provide practical guidance for handling complex audit issues.

---

## Table of Contents

1. [Case Study 1: Late Participant Contributions](#case-study-1-late-participant-contributions)
2. [Case Study 2: Invalid Certification](#case-study-2-invalid-certification)
3. [Case Study 3: ADP/ACP Test Failure](#case-study-3-adpacp-test-failure)
4. [Case Study 4: Participant Loan Violations](#case-study-4-participant-loan-violations)
5. [Case Study 5: Hardship Distribution Errors](#case-study-5-hardship-distribution-errors)
6. [Case Study 6: Missing Participants](#case-study-6-missing-participants)
7. [Case Study 7: Prohibited Transactions](#case-study-7-prohibited-transactions)
8. [Case Study 8: First-Year Audit Challenges](#case-study-8-first-year-audit-challenges)
9. [Case Study 9: Employer in Financial Distress](#case-study-9-employer-in-financial-distress)
10. [Case Study 10: Merger and Acquisition](#case-study-10-merger-and-acquisition)
11. [Case Study 11: Self-Directed Brokerage Issues](#case-study-11-self-directed-brokerage-issues)
12. [Case Study 12: Material Weakness Identification](#case-study-12-material-weakness-identification)
13. [Case Study 13: Mid-Year TPA Change with Partial Certification](#case-study-13-mid-year-tpa-change-with-partial-certification)
14. [Case Study 14: Amended Adoption Agreement Without Determination Letter](#case-study-14-amended-adoption-agreement-without-determination-letter)

---

## Case Study 1: Late Participant Contributions

### Background

**Plan:** ABC Manufacturing 401(k) Plan
**Participants:** 350
**Plan Year:** December 31, 20XX
**Audit Type:** Limited Scope

During contribution testing, you discover that participant deferrals are consistently deposited 10-14 business days after each bi-weekly payroll.

### Facts Discovered

| Pay Date | Deposit Date | Days Elapsed | Amount |
|----------|--------------|--------------|--------|
| 1/15/XX | 2/3/XX | 13 business days | $45,000 |
| 1/29/XX | 2/17/XX | 13 business days | $47,500 |
| 2/12/XX | 3/2/XX | 12 business days | $44,200 |
| ... | ... | ... | ... |
| 12/17/XX | 1/6/XX+1 | 14 business days | $52,000 |

**Total contributions for year:** $1,180,000
**All 26 payrolls:** deposited 10-14 business days after payday

### Analysis

**DOL Safe Harbor:** Deposits within 7 business days are generally considered timely for plans with fewer than 100 participants. With 350 participants, this plan cannot use that safe harbor. Its standard is the earliest date the money can reasonably be segregated from the employer's general assets.

**Key Questions:**
1. Is there a valid business reason for the delay?
2. Has the pattern been consistent?
3. What is the lost earnings impact?

### Client's Explanation

The HR Director explained:
- Payroll is processed by an external provider
- Contribution reports are received 3 days after payroll
- Manual reconciliation takes 2-3 days
- Wire transfers are only processed on Wednesdays

### Auditor's Conclusion

**Finding:** Late remittance of participant contributions – Prohibited Transaction

**Reasoning:**
- The employer could reasonably segregate the money within about 3 business days (when the contribution report arrives), so 10-14 business days is late
- Pattern is consistent, indicating systemic issue, not isolated incidents
- No technical barrier exists to faster remittance
- This constitutes a prohibited transaction under ERISA Section 406 (including 406(a)(1)(D)) and IRC Section 4975

### Resolution Steps

1. **Calculate Lost Earnings**
   - Use DOL Online Calculator for each late deposit
   - Apply IRC Section 6621(a)(2) underpayment rate
   - Calculate from "should have been deposited" date to actual deposit

   **Example Calculation (one payroll):**
   ```
   Payroll: 1/15/XX
   Should have been deposited: 1/20/XX (3 business days, the
     earliest reasonable date for this employer)
   Actually deposited: 2/3/XX
   Late period: 14 days
   Amount: $45,000
   Underpayment rate: 8% annually (assumed)

   Lost earnings = $45,000 × (8%/365) × 14 = $138.08
   ```
   This is a simple-interest approximation. The DOL calculator compounds daily and uses the actual IRS rate for each quarter.

2. **Deposit Lost Earnings**
   - Total lost earnings for year, all 26 payrolls: $2,847 (assumed for this example)
   - Allocate to affected participant accounts

3. **File Under VFCP**
   - Consider filing under DOL's Voluntary Fiduciary Correction Program
   - Provides "no action" letter from DOL
   - Requires correction and documentation
   - The VFCP [Self-Correction Component](https://www.dol.gov/agencies/ebsa/about-ebsa/our-activities/resource-center/fact-sheets/vfcp) (since March 17, 2025) is not available here because lost earnings exceed its $1,000 limit
   - File Form 5330 and pay the 15% excise tax on the interest element for each year, unless PTE 2002-51 relief applies

4. **Report on Schedule of Delinquent Contributions**
   - Schedule H, line 4a, even after correction
   - Include in supplemental schedules

5. **Recommend Process Improvements**
   - Electronic payroll feeds
   - Daily contribution deposits
   - Eliminate manual reconciliation

### Audit Documentation

```
Finding: Late Remittance of Participant Contributions

Condition: Participant contributions were deposited 10-14 business
days after each payroll throughout the plan year.

Criteria: DOL regulations require participant contributions to be
remitted as soon as they can reasonably be segregated from the
employer's general assets. The 7-business-day safe harbor does not
apply because the plan has 100 or more participants.

Cause: Inefficient manual reconciliation process and weekly wire
transfer schedule.

Effect: Prohibited transaction; lost earnings of $2,847 owed to
participant accounts; potential DOL penalties.

Recommendation: Implement electronic payroll feeds and daily
contribution deposits. File under VFCP. Deposit lost earnings.
```

### Key Takeaways

- Late contributions are a common finding
- Calculate lost earnings using DOL methodology
- Consider VFCP filing for DOL protection
- Report on Schedule of Delinquent Contributions
- Recommend specific process improvements

---

## Case Study 2: Invalid Certification

### Background

**Plan:** XYZ Services 401(k) Plan
**Participants:** 180
**Plan Year:** December 31, 20XX
**Audit Type:** Initially Limited Scope

The plan administrator provided a certification from the recordkeeper (a national mutual fund company) to support a limited scope audit.

### The Certification Received

```
[Mutual Fund Company Letterhead]

INVESTMENT CERTIFICATION

To the Plan Administrator:

We certify that the attached investment statements for the
XYZ Services 401(k) Plan are complete and accurate as of
December 31, 20XX.

Total Investments: $8,547,293

[Signature]
Vice President, Retirement Services
```

### Analysis

**Problems with this Certification:**

| Requirement | Met? | Issue |
|-------------|------|-------|
| Qualifying institution? | ❌ | Mutual fund company is NOT a bank, trust company, or insurance carrier |
| Regulated by federal/state agency? | ⚠️ | SEC-regulated, but not supervised and examined as a bank or insurance carrier |
| Includes all required elements? | ❌ | Missing: investment income, gains/losses, transactions |
| Covers entire plan year? | ❌ | Only certifies ending balances |
| Proper certifying language? | ⚠️ | Says "complete and accurate," but the signer does not represent a qualifying institution |

### Auditor's Response

**Step 1: Notify Plan Administrator**

> "We have evaluated the certification provided and determined it does not meet the requirements of ERISA Section 103(a)(3)(C) for the following reasons:
>
> 1. The certifying entity (mutual fund company) is not a qualifying institution under DOL regulations
> 2. The certification does not include all required elements (income, gains/losses, transactions)
>
> Without a valid certification, we cannot perform an ERISA section 103(a)(3)(C) (limited scope) audit."

Management, not the auditor, is responsible for deciding that the election is permitted and that the certifier qualifies. The auditor evaluates that assessment.

**Step 2: Identify Alternatives**

| Option | Description | Feasibility |
|--------|-------------|-------------|
| Obtain proper certification | Request from the actual trustee (bank) | Preferred if bank serves as trustee |
| Convert to full scope | Perform full substantive testing on investments | Required if no valid certification available |
| Locate trust agreement | Determine who actually holds assets | First step |

**Step 3: Resolution**

Upon review of the trust agreement, it was discovered that:
- A national bank serves as trustee
- The mutual fund company is only the recordkeeper
- The bank can provide a proper certification

**New Certification Obtained:**

```
[National Bank Letterhead]

CERTIFICATION OF INVESTMENT INFORMATION
ERISA Section 103(a)(3)(C)

Plan Name: XYZ Services 401(k) Plan
Plan Year Ended: December 31, 20XX
EIN: XX-XXXXXXX  Plan Number: 001

We hereby certify that the information in the attached statements
prepared by [Bank Name] and furnished to the Plan Administrator
for preparation of the annual return/report of the Plan is complete
and accurate for the plan year ended December 31, 20XX.

The certified information includes:
- Fair value of investments at beginning of year: $7,892,156
- Fair value of investments at end of year: $8,547,293
- Investment income: $312,847
- Net realized and unrealized gains: $342,290
- All investment transactions during the plan year

This certification is provided in accordance with the requirements
of 29 CFR 2520.103-5.

[Signature]
[Title], [Bank Name]
Dated: March 15, 20XX+1

[Bank Name] is a national bank regulated and examined by the
Office of the Comptroller of the Currency.
```

*The figures are simplified: beginning value plus income and gains equals ending value because contributions and withdrawals are assumed to net to zero.*

### Key Takeaways

- Always verify the certifying entity is a qualifying institution
- Mutual fund companies and broker-dealers do NOT qualify (an affiliated trust company or bank that holds the assets may)
- The actual trustee/custodian must provide certification
- Know the difference between recordkeeper and trustee
- Review the trust agreement to identify proper parties

---

## Case Study 3: ADP/ACP Test Failure

### Background

**Plan:** Tech Startup 401(k) Plan
**Participants:** 125 (15 HCEs, 110 NHCEs)
**Plan Year:** December 31, 20XX
**Plan Type:** Traditional 401(k) with 50% match on first 6%

### Compliance Testing Results

**ADP Test:**

| Group | Average Deferral % |
|-------|--------------------|
| HCEs | 8.5% |
| NHCEs | 3.2% |

**ADP Test Limits:**

```
NHCE Average: 3.2%
Maximum HCE Average (3.2% + 2%): 5.2%
Actual HCE Average: 8.5%
RESULT: FAILED (HCEs exceed limit by 3.3%)
```

**ACP Test:**

| Group | Average Contribution % |
|-------|-----------------------|
| HCEs | 2.27% |
| NHCEs | 1.4% |

**ACP Test Limits:**

```
NHCE Average: 1.4%
Maximum HCE Average (1.4% × 2): 2.8%
Actual HCE Average: 2.27%
RESULT: PASSED
```

### Auditor's Procedures

**1. Verify Test Accuracy**

| Step | Procedure | Result |
|------|-----------|--------|
| 1 | Verify HCE identification | 15 HCEs correctly identified (more-than-5% owners, or prior-year pay above the lookback threshold: $150,000 of 2023 pay for 2024 testing) |
| 2 | Verify compensation used | Plan's testing compensation properly calculated and capped |
| 3 | Test sample of individual ADPs | Agreed to underlying records |
| 4 | Recalculate group averages | Confirmed test results |

**2. Evaluate Correction**

The plan administrator indicated the failure was discovered in February (after plan year end) and the TPA recommended corrective distributions to HCEs.

**Correction Timeline:**

| Date | Event |
|------|-------|
| Dec 31, 20XX | Plan year end |
| Feb 15, 20XX+1 | ADP test completed, failure discovered |
| March 1, 20XX+1 | Corrective distributions calculated |
| March 10, 20XX+1 | Corrective distributions processed |
| March 15, 20XX+1 | Deadline for distributions without 10% excise tax |

### Corrective Distribution Calculation

*Example uses 2024 limits. All 15 HCEs are under age 50, so no excess can be kept as catch-up.*

**Step 1: Total excess (level the percentages)**

The 15 HCE percentages add up to 127.5% (15 × 8.5%). To average 5.2% they can add up to only 78.0%. Lowering the highest percentages until that is met gives a leveled ADP of 7.25%.

| HCEs | Compensation | Deferral | Original ADP | Leveled ADP | Excess per Person | Total |
|------|--------------|----------|--------------|-------------|-------------------|-------|
| 4 HCEs | $160,000 | $23,000 | 14.375% | 7.25% | $11,400 | $45,600 |
| 4 HCEs | $184,000 | $23,000 | 12.50% | 7.25% | $9,660 | $38,640 |
| 5 HCEs | $200,000 | $8,000 | 4.00% | 4.00% | $0 | $0 |
| 2 HCEs | $200,000 | $0 | 0.00% | 0.00% | $0 | $0 |
| **Total** | | | | | | **$84,240** |

Check: (8 × 7.25% + 5 × 4.00% + 2 × 0%) / 15 = 78.0% / 15 = 5.2%.

**Step 2: Who gets it (level the dollars)**

The refund goes first to the HCEs who deferred the most dollars, not the highest percentages. All 8 HCEs deferred $23,000, so they share equally: $84,240 / 8 = **$10,530 each**. That leaves each with $12,470 of deferrals, still more than the next group's $8,000.

**Allocable Income:**
```
Excess Amount: $84,240
Investment Return for the plan year (Jan 1 - Dec 31): 2.1%
Allocable Income: $84,240 × 2.1% = $1,769

Total Corrective Distribution: $86,009
```

Earnings are required only through the end of the plan year. "Gap period" earnings (January 1 to the refund date) are not required for ADP/ACP refunds.

**Also check the match:** A match on refunded deferrals generally must be forfeited. Here each remaining deferral is still above 6% of pay ($12,470 is 7.8% of $160,000 and 6.8% of $184,000), so no match is lost.

### Audit Documentation

**Finding:** ADP test failure corrected through timely corrective distributions

**Condition:** The plan failed the ADP test for the 20XX plan year. HCE average deferral percentage of 8.5% exceeded the maximum allowable of 5.2%.

**Correction:** Corrective distributions totaling $86,009 (including allocable income) were made to 8 HCEs on March 10, 20XX+1.

**Compliance Status:** Distributions were made within 2½ months after plan year end; therefore, no 10% excise tax applies. Corrective distributions of pre-tax deferrals are taxable to recipients in the year distributed (20XX+1), not the year of the deferral.

**Alternative correction:** The employer could instead make a QNEC for NHCEs, if the plan uses current-year testing. Refunds or a QNEC must be completed within 12 months after plan year-end.

**Recommendation:** Consider converting to Safe Harbor 401(k) to avoid future testing failures.

### Form 1099-R Reporting

| Box | Content |
|-----|---------|
| 1 | Gross distribution: total for all eight forms $86,009 (each HCE's own refund plus earnings, about $10,751) |
| 2a | Taxable amount: same, if the deferrals were pre-tax |
| 7 | Distribution code: 8 (excess contributions plus earnings taxable in the year distributed); add B for a designated Roth account |
| Tax year | 20XX+1 (the year distributed) |

Issue one Form 1099-R per HCE. Confirm codes in the current [Form 1099-R instructions](https://www.irs.gov/instructions/i1099r).

### Key Takeaways

- ADP/ACP test failures are common
- Corrective distributions must be made by March 15 (calendar year plan) to avoid 10% excise tax; June 30 for certain eligible automatic contribution arrangements
- Calculate allocable income through the end of the plan year
- Document correction method and timing
- Consider recommending Safe Harbor conversion

---

## Case Study 4: Participant Loan Violations

### Background

**Plan:** Regional Healthcare 401(k) Plan
**Participants:** 500
**Plan Year:** December 31, 20XX
**Loan Program:** Yes, per plan document

### Sample Selection

From 85 outstanding loans, selected 20 for testing.

### Findings

| Loan # | Issue | Details |
|--------|-------|---------|
| 12 | Exceeds 50%/50K limit | Loan of $55,000; vested balance was $95,000 |
| 27 | Term exceeds 5 years | 7-year term for "vacation" |
| 45 | Payments not level | Balloon payment at end |
| 67 | No promissory note | Verbal agreement only |
| 89 | Cure period exceeded | Missed payments for 9 months |

### Detailed Analysis

**Loan #12 – Exceeded Maximum Amount**

```
Participant: John Smith
Date of Loan: April 15, 20XX
Loan Amount: $55,000
Vested Balance (at loan): $95,000

CALCULATIONS:
50% of vested balance: $47,500
$50,000 statutory limit: $50,000
Highest outstanding balance (prior 12 months): $0

Maximum allowable: $47,500 (lesser of 50% or $50K)
Actual loan: $55,000
Excess: $7,500

CONCLUSION: Deemed distribution of $7,500 on April 15, 20XX
            (only the excess, when the amount limit is the
            only failure)
```

**Loan #27 – Exceeded Term**

```
Participant: Jane Doe
Purpose: Personal vacation
Original Amount: $15,000
Term: 84 months (7 years)
Maximum Term for Non-Residence: 60 months (5 years)

CONCLUSION: Loan does not satisfy IRC 72(p)
             Deemed distribution of $15,000 on loan date
```

**Loan #89 – Cure Period Exceeded**

```
Participant: Bob Wilson
Original Loan: $25,000
Last Payment: March 15, 20XX (biweekly payroll)
First Missed Payment: March 29, 20XX
Outstanding Balance: $18,500
Cure Period End: June 30, 20XX (end of quarter + 1 quarter)
Audit Date: December 15, 20XX

Status: 9 months since last payment
Cure period expired: June 30, 20XX

CONCLUSION: Deemed distribution of $18,500 plus accrued
            interest when the cure period ended,
            June 30, 20XX
```

The cure period runs from the **missed** payment, not the last payment made. If the first missed payment had been in April, the latest cure date would be September 30.

**Loans #45 and #67 – Balloon Payment and No Written Agreement**

These failures are not limited to an excess amount. A loan that is not repaid in substantially level payments, or is not in an enforceable written agreement, is generally a deemed distribution of the **entire** loan balance at the date made. The amounts must be added to the total once determined.

### Resolution

**For Each Deemed Distribution:**

1. **Tax Reporting:**
   - Issue Form 1099-R
   - Code L (loan treated as distribution)
   - Taxable in year deemed distribution occurs
   - 10% early withdrawal penalty if under age 59½

2. **Account Adjustment:**
   - A deemed distribution is a tax event only. The loan is **not** offset against the account until a distributable event occurs, and it still counts toward loan limits while unpaid
   - Later repayments of a deemed loan create basis (investment in the contract)

3. **Prohibited Transaction:**
   - Failing 72(p) does not by itself make a loan a prohibited transaction. The separate test is ERISA section 408(b)(1): available to all on a reasonably equivalent basis, made under plan terms, reasonable interest rate, adequately secured
   - A loan that breaks plan terms or was never documented may fail that test. If it does, excise tax under IRC 4975 can apply and the loan may need to be reported as a nonexempt transaction (Schedule G)

**Correction Options:**

| Loan | Correction Approach |
|------|---------------------|
| #12 | Participant repays the excess to the plan; re-amortize the rest over the original term |
| #27 | Re-amortize so it is repaid within 5 years of the **original** loan date |
| #45 | Re-amortize in level payments within 5 years of the original loan date |
| #67 | No simple cure for a missing written agreement; discuss with ERISA counsel or VCP |
| #89 | Lump-sum catch-up, re-amortization, or both, within the maximum loan term. If not corrected, report the deemed distribution |

[Rev. Proc. 2026-34](https://www.irs.gov/pub/irs-drop/rp-26-34.pdf) expanded self-correction (SCP) for participant loan failures, so VCP is no longer the only route for many of these. Whether deemed-distribution reporting can be avoided depends on correcting under its terms; confirm with counsel.

### Audit Documentation

```
Finding: Multiple Participant Loan Violations

Condition: 5 of 20 sampled loans (25%) contained violations of
IRC Section 72(p) or plan document terms.

Criteria: IRC 72(p) requires loans to:
- Not exceed 50% of vested balance or $50,000
- Have maximum 5-year term (except principal residence)
- Be repaid in substantially level payments at least quarterly
- Be documented with a legally enforceable agreement

Cause: Lack of controls over loan approval process;
inadequate training of HR personnel.

Effect: Deemed distributions of at least $41,000 (loans #12, #27
and #89), plus loans #45 and #67; possible prohibited
transactions; participant tax liability; plan disqualification risk.

Recommendation: Implement loan approval controls including:
- Systematic calculation of maximum loan amount
- Required promissory note execution before funding
- Automated repayment monitoring with alerts
- Correct through SCP where eligible, otherwise VCP
```

### Key Takeaways

- Loan violations can result in deemed distributions
- A 72(p) failure and a prohibited transaction are separate questions; test both
- Many violations can now be corrected under SCP; others need VCP
- Strong controls over loan processing are essential
- Test both loan origination and ongoing repayment

---

## Case Study 5: Hardship Distribution Errors

### Background

**Plan:** Construction Company 401(k) Plan
**Participants:** 275
**Plan Year:** December 31, 20XX
**Hardship Distributions:** 12 during plan year

### Testing Performed

Tested all 12 hardship distributions.

### IRS Safe Harbor Requirements

For distributions to qualify as hardship under safe harbor:

**Immediate and Heavy Financial Need (must be one of):**
- Medical expenses
- Purchase of principal residence
- Tuition and education expenses
- Prevent eviction or foreclosure
- Funeral expenses
- Repair of casualty damage to principal residence
- Expenses and losses from a federally declared disaster (added by the 2019 hardship regulations)

**Distribution Necessary to Satisfy Need:**
- Employee has obtained all other currently available distributions (not loans, unless the plan still requires it)
- Employee represents that they have insufficient cash or other liquid assets
- Deferrals may **not** be suspended because of the hardship ([since January 1, 2020](https://www.irs.gov/retirement-plans/correct-common-hardship-distribution-errors))

A plan may instead use a facts-and-circumstances standard, and may rely on participant self-certification (SECURE 2.0 section 312, optional). This plan uses the safe harbor list and requires source documents.

### Findings

| # | Amount | Stated Purpose | Documentation | Issue |
|---|--------|----------------|---------------|-------|
| 3 | $15,000 | Medical | Doctor's letter | None - OK |
| 5 | $8,500 | Purchase home | None | No documentation |
| 7 | $22,000 | "Bills" | Credit card statements | Not qualifying purpose |
| 9 | $12,000 | Tuition | University bill | None - OK |
| 11 | $5,000 | Car repair | Repair invoice | Not qualifying purpose |

### Detailed Analysis

**Distribution #5 – No Documentation**

```
Participant: Mike Johnson
Amount: $8,500
Stated Purpose: Down payment on home

DOCUMENTATION PROVIDED: None

REQUIRED DOCUMENTATION:
- Purchase contract or closing statement
- Amount showing $8,500 is needed

CONCLUSION: Cannot verify hardship
             May not be valid distribution
```

**Distribution #7 – Non-Qualifying Purpose**

```
Participant: Sarah Williams
Amount: $22,000
Stated Purpose: "Pay off bills"
Documentation: Credit card statements showing $22,000 balance

ANALYSIS:
- Credit card debt is NOT a qualifying hardship purpose
- Does not fit any of the 7 safe harbor categories
- Even if participant is financially stressed,
  credit card debt alone does not qualify

CONCLUSION: Invalid hardship distribution
             Should have been denied
```

### Resolution Steps

**For Invalid Distributions:**

| Option | Description | Consequence |
|--------|-------------|-------------|
| EPCRS correction | SCP if eligible, otherwise VCP | Plan takes reasonable steps to have the employee return the amount plus earnings, and notifies the employee that it was not an eligible distribution |
| Recharacterize | Treat as other in-service (if eligible, e.g., age 59½) | Must meet other distribution rules |
| Leave as-is | Document finding; potential disqualification | Plan operational failure |

**Recommended Corrections:**

- **Distribution #5:** Obtain documentation retroactively if possible
- **Distribution #7:** EPCRS correction (SCP if eligible, otherwise VCP); request return of $22,000 + earnings
- **Distribution #11:** EPCRS correction; request return of $5,000 + earnings

A plan that adopts the optional emergency personal expense withdrawal (SECURE 2.0 section 115; up to $1,000 per calendar year) gives participants another route for small needs like a car repair.

### Control Recommendations

```
Hardship Distribution Controls:

1. DOCUMENTATION CHECKLIST
   □ Written request from participant
   □ Specific hardship reason stated
   □ Supporting documentation by category:
     - Medical: Bills, EOBs, provider statements
     - Home Purchase: Contract, closing disclosure
     - Tuition: School bill, enrollment verification
     - Eviction/Foreclosure: Notice from lender/landlord
     - Funeral: Death certificate, funeral home invoice
     - Home Repair: Contractor estimate, photos
     - Federal Disaster: Address in declared area, expense support
   □ Or signed self-certification, if the plan relies on it

2. APPROVAL PROCESS
   □ HR review of documentation
   □ Verification of qualifying purpose
   □ Calculation of maximum amount
   □ Secondary approval for amounts > $10,000

3. AMOUNT LIMITATIONS
   □ Cannot exceed the amount of need
   □ May include taxes and penalties the participant expects to owe
   □ Document calculation of need
```

### Key Takeaways

- Hardship distributions require documentation or, if the plan allows, participant self-certification
- There are 7 safe harbor purposes; anything else qualifies only if the plan uses a broader standard
- "Bills" or "debt" alone does not qualify
- Strong documentation controls prevent errors
- Invalid hardships can be corrected under EPCRS (SCP or VCP)

---

## Case Study 6: Missing Participants

### Background

**Plan:** Retail Chain 401(k) Plan
**Participants:** 850 active, 215 terminated with balances
**Plan Year:** December 31, 20XX
**Terminated Participant Accounts:** $2,340,000

### Discovery

During participant data testing, you notice:
- 47 terminated participants have not responded to distribution notices
- Many have outdated addresses
- Some accounts date back 10+ years

### Testing Performed

Selected 15 terminated participants with balances:

| Status | Count | Total Balance |
|--------|-------|---------------|
| Valid address, no RMD issue | 6 | $185,000 |
| Returned mail | 5 | $95,000 |
| Over RMD age, no distribution | 3 | $67,000 |
| No contact in 5+ years | 1 | $12,000 |

### Key Issues

**1. Returned Mail / Missing Participants**

```
5 participants with returned mail:
- John Smith: Balance $22,000, terminated 2018
- Jane Doe: Balance $18,500, terminated 2019
- Robert Brown: Balance $31,000, terminated 2016
- Mary Johnson: Balance $12,500, terminated 2020
- William Davis: Balance $11,000, terminated 2017
```

**2. RMD Failures**

```
3 participants past their RMD starting age (plan year 2026 assumed):
- Edward Miller: Age 75, balance $28,000, no RMDs taken
- Patricia Wilson: Age 74, balance $22,000, no RMDs taken
- James Taylor: Age 78, balance $17,000, no RMDs taken
```

### Fiduciary Obligations

**DOL Guidance on Missing Participants:**

The DOL's January 2021 [Best Practices for Pension Plans](https://www.dol.gov/sites/dolgov/files/ebsa/employers-and-advisers/plan-administration-and-compliance/retirement/missing-participants-guidance/best-practices-for-pension-plans.pdf) lists steps fiduciaries can consider. It is not a mandatory checklist or a safe harbor; what is reasonable depends on the facts, including account size and cost. Common steps:
1. Certified mail to last known address
2. Check related plan and employer records
3. Contact designated beneficiary
4. Use free electronic search tools and public records
5. Use commercial locator services
6. Search internet and social media

### Required Corrections

**For RMD Failures:**

```
Participant: Edward Miller (born 1951, terminated)
Age in 2026: 75
Required Beginning Date: April 1, 2025 (following the year he
turned 73, 2024)

RMD Calculation (Uniform Lifetime Table, prior year-end balance):
2024 (age 73): $28,000 / 26.5 = $1,057
2025 (age 74): $28,500 / 25.5 = $1,118
2026 (age 75): $29,000 / 24.6 = $1,179

Total Missed RMDs: $3,354

Excise Tax (participant liability): 25% = $839
Reduced rate if corrected in the correction window: 10% = $335
```

The excise tax rate was 50% before SECURE 2.0 section 302. Starting age depends on birth date: 70½ if born before July 1, 1949; 72 if born July 1, 1949 through 1950; 73 if born 1951-1959; 75 if born 1960 or later. James Taylor (age 78) therefore has more missed years than Edward.

**Correction Steps:**
1. Locate participant using search methods
2. Distribute missed RMDs with earnings (plan correction under EPCRS)
3. Participant files Form 5329 to pay the reduced tax or request a waiver
4. Document reasonable cause for waiver

**For Missing Participants:**

| Step | Action | Deadline |
|------|--------|----------|
| 1 | Certified mail to last address | Immediately |
| 2 | Search plan/employer records | Within 30 days |
| 3 | Use free locator services | Within 60 days |
| 4 | Consider commercial locator | Within 90 days |
| 5 | Document all search efforts | Ongoing |

**If Participant Cannot Be Located:**

Options for small balances:
- Over $1,000 up to the plan's cash-out limit (maximum $7,000): automatic rollover to an IRA if no election is made
- $1,000 or less: under [FAB 2025-01](https://www.dol.gov/agencies/ebsa/employers-and-advisers/guidance/field-assistance-bulletins/2025-01), DOL will not pursue fiduciaries who transfer the balance to an eligible state unclaimed property fund, if its conditions are met. This is voluntary. ERISA generally preempts state escheat laws for ongoing plans; ask counsel before turning over larger balances

Options for larger balances:
- Continue search efforts
- Maintain in plan
- For terminating plans only, consider the PBGC Missing Participants Program ([FAB 2021-01](https://www.dol.gov/agencies/ebsa/employers-and-advisers/guidance/field-assistance-bulletins/2021-01))

### Audit Documentation

```
Finding: Missing Participants and RMD Failures

Condition:
- 5 terminated participants with returned mail ($95,000)
- 3 participants over RMD age with no distributions ($67,000)

Criteria:
- ERISA fiduciary duties include reasonable efforts to locate
  missing participants
- IRC 401(a)(9) requires RMDs beginning at the applicable age
  (73 for participants born 1951-1959)

Cause:
- No systematic process for locating missing participants
- No monitoring of participants reaching RMD age

Effect:
- 25% excise tax liability for RMD failures, 10% if timely
  corrected (participant)
- Possible fiduciary breach for failing to look for participants

Recommendation:
1. Implement missing participant search procedures
2. Create RMD monitoring and distribution system
3. Consider automatic rollover program for small balances
4. Correct RMD failures under EPCRS (SCP if eligible,
   otherwise VCP)
```

### Key Takeaways

- Missing participants are a fiduciary issue
- Document all search efforts
- RMD monitoring is essential for terminated participants
- Consider automatic rollover programs
- Participants use Form 5329 for the reduced tax or a waiver on missed RMDs

---

## Case Study 7: Prohibited Transactions

### Background

**Plan:** Family Business 401(k) Plan
**Participants:** 145
**Plan Year:** December 31, 20XX
**Ownership:** 100% owned by Smith family

### Discovery

During expense testing, you notice a payment of $50,000 from the plan to "Smith Properties LLC" for "rent."

### Investigation

**Inquiry of Management:**

Q: What is Smith Properties LLC?
A: A real estate company owned by the Smith family that owns our office building.

Q: What was the $50,000 payment for?
A: The plan was paying rent for office space used for plan administration.

### Analysis

**Party-in-Interest Test:**

```
Smith Properties LLC:
- Owned 50% or more by the owners of the plan sponsor ✓
- Therefore: Party-in-Interest under ERISA 3(14)(G)

Transaction Type:
- Lease of property between plan and party-in-interest:
  ERISA 406(a)(1)(A)
- Transfer of plan assets to a party-in-interest:
  ERISA 406(a)(1)(D)
- Self-dealing, if a family member acting as plan fiduciary
  caused the plan to rent the space: ERISA 406(b)

CONCLUSION: Prohibited Transaction (unless exemption applies)
```

**Exemption Analysis:**

| Exemption | Applicable? | Reasoning |
|-----------|-------------|-----------|
| ERISA 408(b)(2) - Office space and necessary services | Possibly, for 406(a) only | Covers office space if necessary, under a reasonable arrangement, for no more than reasonable compensation |
| Any exemption for 406(b) self-dealing | No | [29 CFR 2550.408b-2](https://www.law.cornell.edu/cfr/text/29/2550.408b-2) says 408(b)(2) does not cover a fiduciary using its authority to benefit itself |

**ERISA 408(b)(2) Requirements:**

For office space provided by a party-in-interest:
1. Office space must be necessary for plan operation
2. The arrangement must be reasonable (including the right to terminate on reasonably short notice without penalty)
3. No more than reasonable compensation may be paid

**Evaluation:**

| Requirement | Analysis | Met? |
|-------------|----------|------|
| Necessary? | Plan has 145 participants and an outside recordkeeper; dedicated office space seems excessive | ❓ |
| Reasonable? | $50,000/year for "plan office" – need to compare to market rates | ❓ |
| Independent decision? | A Smith family member who is a plan fiduciary approved the rent | ❌ |

### Further Investigation

**Q: How much space is rented for plan administration?**
A: About 500 square feet.

**Q: What is market rent in this area?**
A: Approximately $25-30 per square foot.

**Calculation:**
```
Space rented: 500 sq ft
Market rate: $25-30/sq ft
Expected rent: $12,500 - $15,000/year

Actual rent: $50,000/year
Rate paid: $100/sq ft

CONCLUSION: Rent significantly exceeds market rate
             Does not meet "reasonable compensation" requirement
             Prohibited transaction without exemption
             The self-dealing problem would remain even at
             market rent
```

### Resolution

**Correction Required:**

1. **Refund excess rent to plan:**
   ```
   Rent paid: $50,000
   Reasonable rent (est., top of range): $15,000
   Excess: $35,000
   Plus lost earnings: $1,200 (estimated)
   Minimum refund to plan: $36,200
   ```
   Because a fiduciary approved the payment to his own family's company, ERISA counsel should decide whether the full $50,000 must be restored.

2. **Excise Tax:**
   - 15% of the "amount involved" for each year in the taxable period; 100% if not corrected in time
   - For *services* covered by IRC 4975(d)(2), IRC 4975(f)(4) limits the amount involved to the excess compensation. If office space gets the same treatment (a question for a tax adviser): $35,000 × 15% = $5,250
   - Otherwise, or if the exemption is unavailable because of self-dealing, the full rent may be the amount involved: $50,000 × 15% = $7,500. Get tax advice before filing
   - The disqualified person (not the plan) files Form 5330 and pays the tax

3. **Report on Schedule G:**
   - Part III: Nonexempt Transactions
   - Include all details

4. **Future Rent:**
   - The safest course is for the sponsor to stop charging the plan for space
   - Otherwise, an independent fiduciary should decide on necessity and market rent, with a written lease

### Audit Documentation

```
Finding: Prohibited Transaction - Office Space Rental

Condition: Plan paid $50,000 rent to Smith Properties LLC,
a company owned by the plan sponsor's owners.

Criteria: ERISA Section 406(a)(1)(A) prohibits leasing between a
plan and a party-in-interest unless an exemption applies. ERISA
408(b)(2) permits necessary office space at no more than
reasonable compensation, but does not exempt self-dealing under
Section 406(b).

Cause: Lack of understanding of prohibited transaction rules;
no independent review of related party transactions.

Effect: Prohibited transaction; 15% excise tax; correction
required; Schedule G disclosure.

Recommendation:
1. Refund at least the excess rent ($35,000) plus earnings
2. File Form 5330 and pay excise tax
3. Stop the arrangement or have an independent fiduciary review it
4. Implement related party transaction review procedures
```

### Key Takeaways

- Always scrutinize payments to related parties
- "Reasonable compensation" requires market rate analysis
- Even permitted transactions must meet exemption requirements
- Excise taxes apply to prohibited transactions
- Correction requires refund plus earnings

---

## Case Study 8: First-Year Audit Challenges

### Background

**Plan:** Startup Tech 401(k) Plan
**Participants (with account balances):** 85 at beginning of prior year, 128 at beginning of current year, 145 at current year-end
**Plan Year:** December 31, 20XX (first audit year)
**Plan Established:** January 1, 20XX-2 (two years ago)
**Prior Years:** Never audited (filed as a small plan and met the audit waiver conditions)
**Why an audit now:** 128 at the beginning of the year is above 120, so the plan can no longer file as small

### Unique Challenges

**1. No Prior Audit:**
- No audited opening balances
- No predecessor auditor workpapers

**2. Rapid Growth:**
- 85 participants at prior-year BOY → 128 at current-year BOY → 145 at EOY
- Crossed 100-participant threshold during prior year

**3. Opening Balance Verification:**
- Must obtain sufficient evidence about opening balances
- Prior year Form 5500 available (small plan filing)

### Procedures Performed

**Opening Balance Verification:**

| Item | Procedure | Result |
|------|-----------|--------|
| Investments | Confirm with trustee | Agreed to 12/31/XX-1 trust statement |
| Participant accounts | Foot account balances | Agreed to trust statement |
| Contributions receivable | Trace to January deposits | $45,000 deposited January 5 – OK |
| Form 5500 reconciliation | Compare to prior 5500 | Agreed (no prior audit adjustments) |

**Historical Testing:**

Since opening balances were never audited, performed limited historical testing:

| Area | Historical Procedure |
|------|---------------------|
| Contributions | Tested sample from prior 2 years |
| Distributions | Tested sample from prior 2 years |
| Vesting | Verified years of service calculations from hire dates |
| Eligibility | Tested proper entry dates for sample of participants |

### Issues Discovered

**1. Prior Year Contribution Error**

Testing of 20XX-1 contributions revealed:
- One participant was excluded from plan for 3 months after becoming eligible
- Missed deferrals: $2,400
- Missed match: $1,200
- Total missed: $3,600

**2. Vesting Calculation Error**

Three terminated participants in prior year:
- Used incorrect vesting schedule (6-year instead of plan's 3-year cliff)
- Resulted in $8,500 in over-forfeitures

### Resolution

**Contribution Error:**
```
Corrective Contribution:
- QNEC for missed deferrals: 50% × $2,400 = $1,200
- Missed match, on the full missed deferral: $1,200
- Lost earnings (2 years, estimated): $280
- Total corrective contribution: $2,680

Correction Method: Self-Correction Program (SCP)
```

The employer replaces the lost *opportunity* to defer, so the QNEC is 50% of the missed deferral, not all of it. It can be 25% or 0% if an EPCRS safe harbor and its notice rules are met ([Rev. Proc. 2026-34](https://www.irs.gov/pub/irs-drop/rp-26-34.pdf)).

**Vesting Error:**
```
Refund of Forfeitures:
- Participant A: $3,200 + $380 earnings = $3,580
- Participant B: $2,800 + $330 earnings = $3,130
- Participant C: $2,500 + $290 earnings = $2,790
- Total: $9,500

Note: Participants must be located and refunded
```

### Audit Report Considerations

**Question:** Can we issue an unmodified opinion on the current year given prior year findings?

**Analysis:**
- Errors are being corrected
- Opening balances have been verified
- Misstatements are being recorded as current year corrections
- No scope limitation exists

**Conclusion:** Unmodified opinion appropriate; disclose prior period adjustments in notes if material.

### Key Takeaways

- First-year audits require opening balance verification
- Consider historical testing for unaudited periods
- Document correction of prior period errors
- Self-Correction Program may apply to historical errors
- Prior year Form 5500 provides baseline for reconciliation

---

## Case Study 9: Employer in Financial Distress

### Background

**Plan:** Manufacturing Co. 401(k) Plan
**Participants:** 380
**Plan Year:** December 31, 20XX
**Situation:** Employer filed Chapter 11 bankruptcy in August 20XX

### Risk Factors

| Factor | Concern | Impact on Audit |
|--------|---------|-----------------|
| Bankruptcy filing | Going concern | Consider disclosure requirements |
| Cash flow issues | Contribution timing | Increased testing of remittances |
| Layoffs | Increased distributions | Test distribution processing |
| Management distraction | Control environment | Assess control risk |
| Vendor payments | Plan expenses | Verify proper payment |

### Procedures Performed

**1. Contribution Testing – Enhanced**

Expanded sample from 25 to 50 contribution remittances:

| Period | Days to Deposit | Issue? |
|--------|-----------------|--------|
| Jan-Jul | 3-5 days | No |
| Aug-Sep | 15-25 days | Yes – Late |
| Oct-Dec | 8-12 days | Yes – Some late |

**Finding:** After bankruptcy filing, contribution remittances deteriorated significantly.

**2. Going Concern Evaluation**

| Factor | Consideration |
|--------|---------------|
| Plan impact | Plan continues during reorganization |
| Asset protection | ERISA protects plan assets from creditors |
| Contribution obligations | DIP may continue employer contributions |
| Participant access | Participants can still take distributions |

**Conclusion:** Plan is not subject to going concern doubt; employer bankruptcy does not directly impact plan's ability to pay benefits from existing assets.

**3. Distribution Surge Testing**

Tested 45 distributions (vs. normal 25):
- Verified proper authorization
- Confirmed eligibility (termination, retirement, in-service)
- Verified calculations

**Finding:** 3 participants received distributions without proper termination documentation (later verified as actual terminations).

**4. Employer Contribution Verification**

| Contribution Type | Obligation | Status |
|-------------------|------------|--------|
| Match (current) | Required per plan | Suspended July 1 per amendment |
| Profit sharing | Discretionary | None declared |
| Safe harbor | N/A | Not a safe harbor plan |

**Finding:** Match suspension was properly communicated to participants via 30-day notice.

### Financial Statement Disclosures

Required disclosures for employer bankruptcy:

```
Note X: Plan Sponsor Bankruptcy

On August 15, 20XX, the Plan Sponsor, Manufacturing Co., filed
a voluntary petition for relief under Chapter 11 of the
United States Bankruptcy Code. The Plan Sponsor continues to
operate as a debtor-in-possession.

The Plan Sponsor suspended employer matching contributions
effective July 1, 20XX, following proper notification to
participants. The Plan Sponsor continued to remit participant
deferrals during the bankruptcy proceedings, although certain
remittances were delayed beyond the timeframes specified in
DOL regulations.

Plan assets are held in trust for the exclusive benefit of
participants and are protected from the claims of the Plan
Sponsor's creditors. The Plan Sponsor's bankruptcy filing
does not directly affect participants' ability to receive
benefits from their vested account balances.

As of the date of this report, the bankruptcy proceedings are
ongoing. The ultimate outcome of the bankruptcy case and its
effect on the Plan, if any, cannot be determined at this time.
```

### Key Takeaways

- Employer bankruptcy increases audit risk but doesn't directly impact plan
- ERISA protects plan assets from employer's creditors
- Watch for delayed contributions during financial distress
- Employer can suspend match with proper notice
- Disclosure required for significant employer events

---

## Case Study 10: Merger and Acquisition

### Background

**Situation:**
- Acquiring Company purchased Target Company on July 1, 20XX
- Target Company 401(k) Plan ($5M, 120 participants) merged into Acquiring Company 401(k) Plan ($25M, 400 participants)
- Merger effective October 1, 20XX

**Plan Being Audited:** Acquiring Company 401(k) Plan
**Plan Year:** December 31, 20XX

### Audit Considerations

**1. Pre-Merger Period (Jan 1 – Sep 30)**

For the acquired plan's pre-merger period:
- Obtain financial statements or trial balance from Target Plan
- Understand Target Plan provisions
- Identify any known issues
- Confirm the Target Plan files its own **final** Form 5500 for its short final plan year, with its own audit if it is a large plan

**2. Merger Date Testing (October 1)**

| Item | Procedure |
|------|-----------|
| Assets transferred | Agree to transfer documentation |
| Participant accounts | Reconcile accounts transferred |
| Investment mapping | Verify investment elections mapped correctly |
| Vesting | Verify service credit carried over |
| Loans | Verify loan balances transferred correctly |

**3. Post-Merger Period (Oct 1 – Dec 31)**

Normal audit procedures for the combined plan.

### Testing Performed

**Asset Transfer Verification:**

```
Target Plan Assets at 9/30/XX:        $5,247,893
Less: Distributions (9/30-10/1):       ($12,500)
Assets transferred (per trust):      $5,235,393
Per Acquiring Plan trust statement:  $5,235,393

RECONCILED ✓
```

**Participant Account Reconciliation (sample of 20):**

| Participant | Target Balance | Transferred Balance | Variance |
|-------------|---------------|---------------------|----------|
| A. Adams | $45,678 | $45,678 | $0 |
| B. Brown | $23,456 | $23,456 | $0 |
| ... | ... | ... | ... |
| T. Thomas | $67,890 | $67,890 | $0 |

**All sampled accounts reconciled without exception.**

**Investment Mapping:**

| Target Plan Fund | Acquiring Plan Fund | Mapping |
|-----------------|---------------------|---------|
| Target 2030 Fund | Vanguard Target 2030 | Automatic |
| Money Market | Stable Value | Participant choice required |
| Company Stock | No equivalent | Liquidated; participant chose new |

**Finding:** 15 participants did not make elections for unmapped investments; defaulted to QDIA per plan document.

**Vesting Credit:**

Verified service credit for Target employees:
- Prior service from Target employment recognized
- No breaks in service due to acquisition
- Sample of 10 employees' vesting verified

### Issues Discovered

**1. Loan Default:**

One participant loan from Target Plan was in default at merger:
```
Participant: Chris Wilson
Loan balance at merger: $8,500
Last payment: April 15, 20XX
Days since payment: 169 days (cure period for a
  payment missed in Q2 ended September 30)

ISSUE: Loan should have been treated as deemed distribution
       prior to merger

RESOLUTION: Process deemed distribution; issue 1099-R
```

**2. Compliance Testing:**

Post-merger compliance testing must consider:
- Combined HCE/NHCE populations
- Prior year data from both plans
- Coverage testing for both groups

### Financial Statement Presentation

**Statement of Changes:**

```
Additions:
  ...
  Transfer of assets from Target Company
    401(k) Plan                              $5,235,393
  ...
```

**Note Disclosure:**

```
Note X: Plan Merger

Effective October 1, 20XX, the Target Company 401(k) Plan
(the "Target Plan") was merged into the Plan. Approximately
$5,235,000 in assets and 120 participant accounts were
transferred from the Target Plan to the Plan.

Prior to the merger, the Target Plan was sponsored by Target
Company, which was acquired by [Acquiring Company] on
July 1, 20XX. Following the merger, all former Target Plan
participants became participants in this Plan with full credit
for vesting and eligibility service.
```

### Key Takeaways

- Plan mergers require asset and account reconciliation
- Verify investment mapping and participant elections
- Recognize service credit from predecessor plan
- Watch for outstanding loans and compliance issues
- Disclose merger in financial statement notes

---

## Case Study 11: Self-Directed Brokerage Issues

### Background

**Plan:** Financial Services 401(k) Plan
**Participants:** 650
**Self-Directed Brokerage Accounts:** 85 participants, $12.5M
**Plan Year:** December 31, 20XX

### Audit Considerations

Self-directed brokerage accounts (SDBAs) create unique audit challenges:
- Wide variety of investment types
- Individual participant trading
- Complex valuations possible
- Prohibited transaction risk

### Testing Performed

**1. Brokerage Statement Reconciliation:**

| Item | Brokerage Statements | Plan Records | Variance |
|------|---------------------|--------------|----------|
| Beginning balance | $9,247,893 | $9,247,893 | $0 |
| Contributions | $1,856,000 | $1,856,000 | $0 |
| Distributions | ($723,000) | ($723,000) | $0 |
| Investment income | $412,500 | $412,500 | $0 |
| Net gains | $1,706,607 | $1,706,607 | $0 |
| Ending balance | $12,500,000 | $12,500,000 | $0 |

**2. Investment Type Analysis:**

| Investment Category | Value | % of SDBA |
|--------------------|-------|-----------|
| Equities (stocks) | $8,125,000 | 65% |
| Fixed Income | $1,875,000 | 15% |
| Mutual Funds | $1,250,000 | 10% |
| ETFs | $875,000 | 7% |
| Options | $250,000 | 2% |
| Other | $125,000 | 1% |

**3. Prohibited Investment Testing:**

Reviewed holdings for prohibited investments:

| Investment | Concern | Finding |
|------------|---------|---------|
| Employer stock | Allowed if plan permits | Verified - not held in SDBAs |
| Collectibles | Treated as a taxable distribution when bought in a self-directed account (IRC 408(m)) | None found |
| Life insurance | Allowed only within incidental-benefit limits and if the plan permits | None found |
| S-Corp stock | Not prohibited, but the plan's share of S corporation income is generally unrelated business taxable income (Form 990-T) | Found in 2 accounts |
| Real estate | Not prohibited but complex | None found |
| Cryptocurrency | Complex; emerging issue | See below |

**4. Cryptocurrency Discovery:**

```
Finding: One participant holds cryptocurrency in SDBA

Participant: John Tech
Holdings: Bitcoin ($15,000), Ethereum ($8,000)
Total crypto: $23,000

ISSUES:
1. DOL position has changed (see below)
2. Valuation complexity
3. Plan document may not address

ANALYSIS:
- Plan document silent on cryptocurrency
- Brokerage allows crypto trading
- DOL Compliance Assistance Release 2022-01, which
  urged "extreme care," was rescinded May 28, 2025
  by Release 2025-01
- DOL is now neutral; ordinary fiduciary prudence
  and loyalty still apply
```

Source: [DOL Compliance Assistance Releases](https://www.dol.gov/agencies/ebsa/employers-and-advisers/plan-administration-and-compliance/compliance-assistance-releases). A DOL rule on selecting *designated* investment alternatives, including alternative assets, takes effect February 16, 2027 ([91 FR 81280](https://www.govinfo.gov/content/pkg/FR-2026-12-10/pdf/2026-25049.pdf)).

### Valuation Considerations

**For SDBA Investments:**

| Investment Type | Valuation Approach | Level |
|----------------|--------------------| ------|
| Publicly traded stocks | Quoted prices | Level 1 |
| Bonds | Matrix pricing | Level 2 |
| Options | Quoted prices if exchange-traded; otherwise pricing models | Level 1, 2 or 3 |
| Cryptocurrency | Exchange prices | Level 1* |

*Crypto pricing on exchanges may qualify as Level 1 but with high volatility.

### Audit Documentation

```
SDBA Testing Summary:

Population: 85 accounts, $12,500,000
Sample: 15 accounts, $4,875,000

Procedures:
1. Reconciled brokerage statements to plan records
2. Tested investment valuations (agreed to quoted prices)
3. Reviewed holdings for prohibited investments
4. Evaluated unusual investments (crypto)

Findings:
- No exceptions in reconciliation
- No collectibles or life insurance held
- One participant holds cryptocurrency ($23,000)

Conclusion:
- SDBA balances fairly stated
- Recommend plan document clarification on cryptocurrency
- Consider communication to participants about crypto risks
```

### Recommendations to Plan Sponsor

```
1. CRYPTOCURRENCY POLICY
   Consider adopting explicit policy on cryptocurrency
   investments in SDBAs, either permitting with restrictions
   or prohibiting.

2. PARTICIPANT COMMUNICATION
   If crypto is permitted, provide education about:
   - Volatility risks
   - Regulatory uncertainty
   - Concentration risk

3. PLAN DOCUMENT REVIEW
   Review plan document and SDBA provisions to ensure
   all permitted investment types are clearly defined.

4. MONITORING
   Implement periodic review of SDBA holdings for
   prohibited investments or unusual concentrations.
```

### Key Takeaways

- SDBAs require reconciliation to brokerage statements
- Review for prohibited investments (collectibles, insurance)
- Cryptocurrency is an emerging issue requiring attention
- Plan document should address SDBA investment restrictions
- Consider concentration risk in individual accounts

---

## Case Study 12: Material Weakness Identification

### Background

**Plan:** Distribution Company 401(k) Plan
**Participants:** 525
**Plan Year:** December 31, 20XX
**Finding:** Multiple control deficiencies discovered

### Control Deficiencies Identified

| # | Deficiency | Area |
|---|------------|------|
| 1 | No reconciliation of payroll to contributions | Contributions |
| 2 | Single person approves and processes distributions | Distributions |
| 3 | No review of participant data changes | Data |
| 4 | Loans processed without documented approval | Loans |
| 5 | No monitoring of compliance test results | Compliance |

### Evaluation Process

**Step 1: Evaluate Each Deficiency Individually**

| Deficiency | Likelihood of Misstatement | Magnitude if Occurs |
|------------|---------------------------|---------------------|
| 1. No contribution reconciliation | Reasonably possible | Could be material |
| 2. No segregation - distributions | Reasonably possible | Could be material |
| 3. No data change review | More than remote | Likely less than material |
| 4. Loan approval missing | More than remote | Likely less than material |
| 5. No compliance monitoring | Remote | Could be material |

**Step 2: Evaluate Combinations**

Even if individual deficiencies are significant deficiencies, combinations may rise to material weakness.

```
COMBINATION ANALYSIS:

Deficiencies 1 + 2 together:
- Lack of reconciliation (contributions) +
- Lack of segregation (distributions)
= Overall control environment weakness affecting
  multiple transaction cycles

Combined likelihood: Reasonably possible
Combined magnitude: Material

CONCLUSION: Together, these deficiencies create a
reasonable possibility that a material misstatement
could occur and not be prevented or detected.

CLASSIFICATION: MATERIAL WEAKNESS
```

### Classification Summary

| Deficiency | Individual Classification | Combined |
|------------|--------------------------|----------|
| 1. Contribution reconciliation | Significant Deficiency | Material Weakness (combined with #2) |
| 2. Distribution segregation | Significant Deficiency | Material Weakness (combined with #1) |
| 3. Data change review | Significant Deficiency | Significant Deficiency |
| 4. Loan approval | Significant Deficiency | Significant Deficiency |
| 5. Compliance monitoring | Deficiency | Deficiency |

### Communication Requirements

**Material Weakness – Required Communications:**

1. **Written communication to management and those charged with governance**
   - Must be in writing
   - Best made by the report release date, and no later than 60 days after it (AU-C 265)

2. **Content of communication:**
   - Definition of material weakness
   - Description of deficiencies
   - Potential effects
   - Recommendations

**Sample Communication:**

```
To: Plan Administrator and Retirement Committee

RE: Material Weakness in Internal Control

In planning and performing our audit of the financial
statements of [Plan Name] for the year ended December 31,
20XX, we considered the Plan's internal control over financial
reporting as a basis for designing our audit procedures, but
not for the purpose of expressing an opinion on the
effectiveness of the Plan's internal control. Accordingly, we
do not express such an opinion.

A material weakness is a deficiency, or combination of
deficiencies, such that there is a reasonable possibility that a
material misstatement will not be prevented, or detected and
corrected, on a timely basis. We identified the following
material weakness:

MATERIAL WEAKNESS:

The Plan does not have adequate controls over the contribution
and distribution processes. Specifically:

1. No reconciliation is performed between participant
   deferrals per payroll records and contributions deposited
   to the Plan trust.

2. A single individual has the ability to both approve and
   process participant distributions without independent review.

These deficiencies, considered together, create a reasonable
possibility that a material misstatement of the Plan's
financial statements could occur and not be prevented or
detected on a timely basis.

POTENTIAL EFFECTS:

- Contribution errors may not be detected
- Unauthorized distributions could occur
- Material misstatement of plan assets and participant balances

RECOMMENDATIONS:

1. Implement monthly reconciliation of payroll deferrals to
   trust deposits, with supervisory review and sign-off.

2. Require independent approval for all distributions,
   with documented authorization before processing.

This communication is intended solely for the information
and use of management and those charged with governance
and is not intended to be and should not be used by
anyone other than these specified parties.

[Firm Name]
[Date]
```

### Impact on Audit Report

**Question:** Does a material weakness affect the audit opinion?

**Answer:** Not necessarily. The audit opinion addresses whether the financial statements are fairly presented. A material weakness indicates a control deficiency, not necessarily a financial statement error.

**However:**
- Material weakness may indicate increased risk
- May require expanded substantive testing
- If actual material misstatement found and not corrected, opinion would be modified

### Key Takeaways

- Evaluate deficiencies individually AND in combination
- Material weakness = reasonable possibility of material misstatement not being prevented/detected
- Written communication to governance is required
- Material weakness doesn't automatically affect opinion
- Provide specific recommendations for remediation

---

## Case Study 13: Mid-Year TPA Change with Partial Certification

### Background

**Plan:** Regional Services 401(k) Plan
**Participants:** 285
**Plan Year:** December 31, 20XX
**Audit Type:** Initially Limited Scope
**Situation:** TPA and custodian changed mid-year; the certification in hand covers only part of the year

### Facts Discovered

The plan sponsor changed Third Party Administrators (TPAs) during the plan year:

| Period | TPA | Certification Status |
|--------|-----|---------------------|
| January 1 – September 30 | ABC Retirement Services | Valid certification provided |
| October 1 – December 31 | XYZ Benefits Administration | None received yet from the new custodian |

**Reason for Change:** The sponsor switched TPAs due to service quality issues and better pricing from the new provider.

### The Problem

**Former TPA (ABC Retirement Services):**
- Provided proper ERISA Section 103(a)(3)(C) certification
- Certification covers January 1 – September 30, 20XX only
- Certified by qualifying bank trustee (First National Bank)
- Investment information: $18,450,000 as of 9/30/XX

**New TPA (XYZ Benefits Administration):**
- Uses a different custodian (Regional Trust Company)
- Regional Trust Company only has records from October 1 forward
- It can speak only to its own period, not the full plan year
- It has not yet said whether it will certify that period
- Investment information: $19,875,000 as of 12/31/XX

### Analysis

**Question:** Can the plan elect an ERISA section 103(a)(3)(C) audit with two partial-year certifications?

**Answer:** Generally yes, if **each** institution that held assets during the year is qualified and certifies its own period, so that together the certifications cover the whole year. No single custodian needs to certify all 12 months. AICPA Employee Benefit Plan Audit Quality Center guidance tells administrators to obtain a certification from every trustee or custodian that held assets during the year, and lists having only one of the two as a common deficiency ([ERISA section 103(a)(3)(C) advisory](http://assets.ctfassets.net/rb9cdnjh59cm/1jVddJFGVj0IpXwxUyMath/9c366fa92fd72f79434d4b13cdd3e10e/erisa-section-103a3c-advisory.pdf); [common deficiencies](https://assets.ctfassets.net/rb9cdnjh59cm/5Gu1p0Oo4RGN9lCvhob2Jr/38f43bbd1f1329fc1bdbc9b5a663823d/common-deficiencies-in-erisa-section-103a3c-certifications.pdf)).

**Options Available:**

| Option | When it applies | Audit Impact |
|--------|-----------------|--------------|
| **Option A** | Regional Trust Company also provides a valid certification for October 1 – December 31 | 103(a)(3)(C) audit for the full year; reconcile the October 1 transfer |
| **Option B** | Only one valid certification can be obtained | Rely on it for the certified information; audit the uncertified information in full ("hybrid") |
| **Option C** | No valid certification, or management does not make the election | Full scope audit for the entire year |

**First step: Option A.** Ask Regional Trust Company for a certification of its own period. It is the simplest and least costly answer.

**In this case** Regional Trust Company declined to certify, so the auditor moved to **Option B**. Year-end balances are therefore uncertified and must be fully audited.

### Hybrid Audit Procedures (Option B)

**For Certified Period (January 1 – September 30):**

| Procedure | Scope |
|-----------|-------|
| Investment existence | Rely on certification |
| Investment valuation | Rely on certification |
| Investment transactions | Rely on certification |
| Compare certification to records | Required |

**For Uncertified Period (October 1 – December 31):**

| Procedure | Scope |
|-----------|-------|
| Investment existence | Confirm with custodian |
| Investment valuation | Verify fair values at 12/31 |
| Investment transactions | Test purchases, sales, income |
| Reconcile to certified balances | Required |

### Detailed Testing for Uncertified Period

**1. Beginning Balance Verification (October 1)**

```
Per ABC certification (9/30/XX):     $18,450,000
Per XYZ records (10/1/XX):           $18,450,000
Difference:                          $0

RECONCILED ✓
```

**2. Investment Existence Testing**

Confirmed all investment positions with Regional Trust Company as of 12/31/XX:

| Investment Type | Quantity | Value per Statement | Confirmed |
|-----------------|----------|---------------------|-----------|
| S&P 500 Index Fund | 45,684.144 shares | $8,234,567 | ✓ |
| Bond Fund | 123,456.486 shares | $4,567,890 | ✓ |
| Target Date Funds | Various | $5,123,456 | ✓ |
| Stable Value | N/A | $1,949,087 | ✓ |
| **Total** | | **$19,875,000** | ✓ |

**3. Investment Valuation Testing**

For each investment, verified fair value as of 12/31/XX:

| Investment | Plan Value | Quoted Price/NAV | Source | Variance |
|------------|------------|------------------|--------|----------|
| S&P 500 Index Fund | $8,234,567 | $180.25/share | Fund company | $0 |
| Bond Fund | $4,567,890 | $37.00/share | Provider | $0 |
| Target Funds | $5,123,456 | Various | Provider | $0 |
| Stable Value | $1,949,087 | Contract value | Contract | $0 |

**4. Investment Transaction Testing (Q4)**

Tested sample of 25 transactions during October – December:

| Transaction Type | Count Tested | Exceptions |
|------------------|--------------|------------|
| Participant contributions | 10 | None |
| Investment purchases | 5 | None |
| Benefit payments | 5 | None |
| Investment sales | 3 | None |
| Dividend reinvestments | 2 | None |

### Financial Statement Presentation

No special presentation is required in the financial statements. The statements present year-end balances and annual activity regardless of the audit approach.

### Audit Report – Modified for Hybrid Approach

This is an educational outline that follows the structure of AU-C 703 (SAS 136). It is not AICPA text. Partial certification is unusual, so build the actual report from the AU-C 703 illustrations and consult your firm's technical resources.

```
              INDEPENDENT AUDITOR'S REPORT

To the Plan Administrator and Plan Participants
Regional Services 401(k) Plan

Scope and Nature of the ERISA Section 103(a)(3)(C) Audit

[Identify the plan, the statements and the periods, and state that
the audit was performed as permitted by ERISA section 103(a)(3)(C).]

[State that management elected this type of audit after determining
it is permissible, and that the audit did not extend to investment
information for January 1, 20XX through September 30, 20XX that was
certified as complete and accurate by First National Bank, a
qualified institution, as described in Note X.]

[State that investment information for October 1, 20XX through
December 31, 20XX, including investments held at December 31, 20XX,
was not certified and was subject to the auditor's procedures.]

Opinion

In our opinion, based on our audit and the procedures described in
the Auditor's Responsibilities section:

- the amounts and disclosures in the financial statements, other than
  those agreed to or derived from the certified investment
  information, are presented fairly, in all material respects, in
  accordance with U.S. GAAP.

- the information in the financial statements related to assets held
  by and certified to by a qualified institution agrees to, or is
  derived from, in all material respects, the information prepared
  and certified by that institution.

Basis for Opinion
[Standard section]

Emphasis of Matter - Change in Service Providers (optional)

As discussed in Note X, the Plan changed its third-party
administrator and custodian effective October 1, 20XX. Our opinion
is not modified with respect to this matter.

[Responsibilities of Management; Auditor's Responsibilities]

Other Matter - Supplemental Schedules Required by ERISA
[Two-part opinion on the schedules]
```

### Note Disclosure

```
Note X: Change in Service Providers

Effective October 1, 20XX, the Plan changed its third-party
administrator from ABC Retirement Services to XYZ Benefits
Administration. Concurrently, plan assets were transferred from
First National Bank to Regional Trust Company.

Total assets transferred on October 1, 20XX: $18,450,000

First National Bank certified the completeness and accuracy of the
following investment information for the period January 1 through
September 30, 20XX: [list]. Management did not obtain a
certification of investment information for the period October 1
through December 31, 20XX.
```

The note describes the plan and the certified information. It should not describe the auditor's procedures; that belongs in the report.

### Audit Documentation

```
Finding: Mid-Year TPA Change Requiring Hybrid Audit Approach

Situation: The Plan changed third-party administrators and
custodians effective October 1, 20XX. The former custodian
(First National Bank) provided a valid ERISA 103(a)(3)(C)
certification for January 1 – September 30. The new custodian
(Regional Trust Company) was asked to certify October 1 -
December 31 and declined.

Resolution: Performed hybrid audit:
- ERISA section 103(a)(3)(C) election for January 1 – September 30
  (9 months), using the First National Bank certification
- Full scope investment procedures for October 1 – December 31
  (3 months) including existence confirmation and valuation testing

Result: No exceptions noted. Investment balances properly
reconciled between custodians. Two-part opinion issued, with an
optional Emphasis of Matter regarding the provider change.

Additional Testing Performed:
- Confirmed $18,450,000 transfer between custodians
- Tested 25 investment transactions during Q4
- Verified all 12/31/XX investment valuations
- Reconciled participant accounts across TPA transition
```

### Key Takeaways

- After a custodian change, get a certification from **each** institution for the period it held the assets; together they can support a full-year 103(a)(3)(C) audit
- If one period cannot be certified, that information must be fully audited
- One certification covering part of the year is not enough by itself to exclude the rest
- The report uses the two-part opinion, not a disclaimer; an Emphasis of Matter is optional
- Document reconciliation of assets transferred between custodians
- Financial statement notes should identify the certified information

---

## Case Study 14: Amended Adoption Agreement Without Determination Letter

### Background

**Plan:** Professional Services 401(k) Plan
**Participants:** 175
**Plan Year:** December 31, 20XX
**Plan Document Type:** Pre-approved Plan (formerly called "volume submitter" or "prototype")
**Situation:** Adoption agreement amended during year; no new Determination Letter obtained

### Facts Discovered

During review of plan documents, you discover:

**Original Plan:**
- Established: January 1, 20XX-5
- IRS opinion letter (issued to the document provider): March 15, 20XX-4
- Document Type: Pre-approved (volume submitter)

**Amendment:**
- Amendment Date: July 1, 20XX
- Amendment Number: 2020-1
- Signed by: Plan Sponsor CEO

**Amendment Content:**

```
Amendment 2020-1 to the Professional Services 401(k) Plan

Effective July 1, 20XX, the Plan is amended as follows:

1. Section 4.1(b) is amended to change the employer matching
   contribution formula from:

   "50% of the first 6% of compensation deferred"

   to:

   "100% of the first 4% of compensation deferred"

2. Section 5.3 is amended to change the vesting schedule for
   employer contributions from:

   "6-year graded vesting"

   to:

   "3-year cliff vesting"

All other provisions of the Plan remain unchanged.
```

### The Question

**Plan Administrator's Concern:**
> "Our attorney said we should get a new Determination Letter from the IRS, but we haven't done that yet. Does this affect the audit?"

### Analysis Framework

**When is a new Determination Letter required?**

| Situation | Determination Letter Required? |
|-----------|-------------------------------|
| Discretionary amendment to pre-approved plan | Generally NO |
| Changing to a different pre-approved plan | Generally NO |
| Significant customization outside plan boundaries | Reliance on the opinion letter may be lost; an application may be needed to restore it |
| Individually designed plan amendments | Usually not available. Since 2017 the IRS generally accepts individually designed plan applications only for initial qualification, plan termination and [limited other cases](https://www.irs.gov/retirement-plans/determination-letters-for-individually-designed-retirement-plans-faqs) |
| Response to IRS examination | Depends on findings |

**Evaluating This Amendment:**

| Change | Significance | Within Pre-Approved Terms? |
|--------|--------------|---------------------------|
| Match formula (50%/6% → 100%/4%) | Common provision | YES – typical elective choice |
| Vesting (6-year graded → 3-year cliff) | Common provision | YES – IRS-permitted schedule |

### IRS Determination Letter Program Background

**Key Points:**

1. **Pre-approved plans** (older terms: prototype and volume submitter) receive Opinion Letters (some older plans: Advisory Letters), issued to the document provider, that cover the plan document
2. **Adopting employers** may rely on the plan's Opinion/Advisory Letter
3. **Discretionary amendments** using options already in the pre-approved document do not require a new Determination Letter
4. **Significant modifications** outside the plan's pre-approved language may turn it into an individually designed plan. A Determination Letter is never legally required for qualification; it gives assurance

### Auditor's Evaluation

**Step 1: Review the Amendment**

```
Amendment Analysis:

Change 1: Matching Formula
- Old: 50% of first 6%
- New: 100% of first 4%
- Question: Is this a standard adoption agreement choice?
- Answer: YES – Both are typical match formulas within
          pre-approved plan options

Change 2: Vesting Schedule
- Old: 6-year graded
- New: 3-year cliff
- Question: Is this a permitted vesting schedule?
- Answer: YES – 3-year cliff meets IRC 411(a)(2)(A) minimum
          and is a standard adoption agreement option

CONCLUSION: Both changes are discretionary amendments using
options within the pre-approved plan document. No new
Determination Letter is required.
```

**Step 2: Verify Plan Qualification**

Even without a new Determination Letter, verify:

| Item | Procedure | Result |
|------|-----------|--------|
| Amendment properly adopted | Review board resolution | ✓ Approved 6/15/XX |
| Amendment within plan authority | Compare to pre-approved plan document | ✓ Options permitted |
| Effective date reasonable | Check for anti-cutback issues | ✓ Prospective only |
| Participant notice provided | Review SMM distribution | ✓ Sent 6/20/XX |
| Vesting change properly handled | Check 411(d)(6) compliance | ✓ See below |

**Step 3: Anti-Cutback Analysis (IRC 411(d)(6))**

The vesting schedule change requires analysis:

```
IRC 411(d)(6) Anti-Cutback Rule:

Question: Does changing from 6-year graded to 3-year cliff
violate anti-cutback rules?

Analysis:
- New schedule (3-year cliff) is MORE generous than old
  (6-year graded) for most participants
- However, some participants have higher vesting under the
  old schedule (2 years of service = 20% under graded,
  0% under cliff). At 3 or more years the cliff is higher

Requirement:
- No one's vested percentage may be reduced
  (IRC 411(a)(10)(A))
- Balances earned before the amendment keep the GREATER of
  the old or new schedule as service continues
- Participants with 3 or more years of service must be able to
  elect the old schedule (IRC 411(a)(10)(B)); not needed if
  the new schedule is never less favorable to them

Documentation Check:
- Amendment states new schedule is prospective
- Plan records show "protected" vesting percentages
- Tested 10 participants with 1-5 years of service:
  All show higher of two schedules applied

RESULT: 411(a)(10) and 411(d)(6) properly applied ✓
```

### Resolution

**Determination Letter Not Required**

Based on our analysis:

1. Both amendments are discretionary changes using pre-approved plan options
2. The pre-approved plan's Opinion Letter remains valid
3. No individual Determination Letter is required
4. No financial statement disclosure is necessary regarding the lack of Determination Letter

**Documentation Required**

Include in management representation letter:

```
Management Representations - Plan Qualification:

We represent that:

(a) The Plan is intended to qualify under IRC Section 401(a)
    and the related trust is intended to be exempt under
    IRC Section 501(a).

(b) The Plan is operated in accordance with a pre-approved
    plan document for which a favorable IRS Opinion Letter
    has been issued to the document provider, and the Plan
    may rely on that letter.

(c) Amendment 2020-1, effective July 1, 20XX, was adopted
    pursuant to discretionary provisions within the pre-approved
    plan document and does not require an individual
    Determination Letter from the IRS.

(d) The amendment was properly adopted by the Plan Sponsor
    with appropriate board authorization.

(e) The vesting schedule change complies with IRC Section
    411(d)(6), with affected participants receiving the greater
    of their vested percentage under the prior or new schedule.

(f) Participants were notified of the amendment through a
    Summary of Material Modifications distributed on June 20, 20XX.
```

### When WOULD a Determination Letter Be Required?

A Determination Letter is not legally required for a plan to be qualified. For comparison, these changes generally end reliance on the existing opinion letter and call for advice on whether an application is available:

| Amendment Type | Determination Letter? | Alternative |
|----------------|----------------------|-------------|
| Change plan type (e.g., add cash balance) | Consider | Or adopt new pre-approved document |
| Add ESOP features | Consider | Specialized plan |
| Significant customization of provisions | Consider | Keep to pre-approved options |
| Correct qualification failure | DEPENDS | May use VCP instead |
| Convert from pre-approved to individually designed | Consider | Check whether the IRS will accept an application (generally limited to initial qualification and termination) |

### Financial Statement Impact

**Disclosure Required?** NO

Since the amendment:
- Was properly adopted
- Falls within pre-approved plan options
- Does not affect the plan's tax-qualified status
- Does not create uncertainty about qualification

No disclosure regarding the Determination Letter is necessary.

**Note Disclosure for Amendment (Required):**

```
Note X: Plan Amendments

Effective July 1, 20XX, the Plan was amended to:

1. Change the employer matching contribution formula from
   50% of the first 6% of participant deferrals to 100%
   of the first 4% of participant deferrals.

2. Change the vesting schedule for employer contributions
   from a 6-year graded schedule to a 3-year cliff schedule.

Participants with service prior to July 1, 20XX, are entitled
to the greater vested percentage under either the prior or
new vesting schedule.
```

### Audit Documentation

```
Plan Document Review - Amendment Analysis

Document: Amendment 2020-1
Effective Date: July 1, 20XX
Board Resolution: June 15, 20XX

Changes Made:
1. Matching formula: 50%/6% → 100%/4%
2. Vesting schedule: 6-year graded → 3-year cliff

Analysis:
- Both changes are discretionary options within the
  pre-approved plan document
- Changes do not require modification of language beyond
  standard adoption agreement elections
- Pre-approved plan Opinion Letter remains valid
- Individual IRS Determination Letter is NOT required

Anti-Cutback Compliance:
- Tested 10 participants with 1-5 years of service
- All participant accounts reflect greater of prior or
  new vesting percentage
- IRC 411(a)(10) and 411(d)(6) requirements satisfied

Participant Notification:
- SMM distributed June 20, 20XX (verified)
- Distribution list retained in plan records

Conclusion:
- Amendment properly adopted and documented
- No Determination Letter required for pre-approved plan options
- Management representations obtained regarding qualification
- No financial statement disclosure required for DL status
- Standard amendment disclosure included in notes
```

### Key Takeaways

- Not all amendments require a new IRS Determination Letter
- Pre-approved plan (formerly Volume Submitter/Prototype) discretionary amendments generally do not require individual Determination Letters
- Evaluate whether amendments fall within pre-approved plan options
- Always check anti-cutback (411(d)(6)) and vesting-change (411(a)(10)) compliance for vesting changes
- Obtain management representations regarding plan qualification
- Document your analysis of whether Determination Letter is needed
- Standard plan amendment disclosures in notes are still required

### When to Recommend a Determination Letter

Discuss with ERISA counsel whether a Determination Letter is available and worthwhile when:

1. Converting from pre-approved to individually designed plan
2. Making significant modifications outside pre-approved options
3. An individually designed plan has never had a Determination Letter
4. Concerns about plan qualification
5. Major corporate transactions (merger, acquisition, spin-off)
6. In connection with plan termination

---

## Summary: Common Themes Across Case Studies

| Theme | Case Studies | Key Lesson |
|-------|--------------|------------|
| Documentation | 1, 5, 7, 14 | Proper documentation prevents findings |
| Timeliness | 1, 3, 6 | Meet all deadlines |
| Controls | 4, 12 | Strong controls prevent errors |
| Related parties | 7 | Extra scrutiny required |
| Compliance | 3, 4, 5, 14 | Know the rules |
| Communication | 8, 9, 10, 13 | Transparency is essential |
| Correction | All | Most issues can be corrected |
| Service provider changes | 10, 13 | Plan transitions require careful handling |
| Plan documents | 2, 14 | Verify certifications and amendments |

---

## Document History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024 | Initial release with 12 case studies |
| 1.1 | 2025 | Added Case Study 13 (Mid-Year TPA Change with Partial Certification) and Case Study 14 (Amended Adoption Agreement Without Determination Letter) |
| 1.2 | December 2026 | Corrected Case Studies 1-8, 10-14, including the ADP refund example, RMD ages and excise tax, loan corrections, QNEC amount, partial-year certification answer and the SAS 136 report structure |

---

*These case studies are based on common audit scenarios and are provided for educational purposes. Specific facts and circumstances may require different approaches. Always consult professional standards and firm guidance.*

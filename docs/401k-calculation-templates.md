# 401(k) Audit Calculation Templates & Worksheets

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

This document provides comprehensive calculation templates for 401(k) audits, including ADP/ACP testing, statistical sampling, materiality determination, and other essential audit calculations.

---

## Table of Contents

1. [Materiality Calculations](#materiality-calculations)
2. [Statistical Sampling Tables](#statistical-sampling-tables)
3. [ADP/ACP Testing Worksheets](#adpacp-testing-worksheets)
4. [Top-Heavy Testing Calculations](#top-heavy-testing-calculations)
5. [Coverage Testing (410(b))](#coverage-testing-410b)
6. [Contribution Limit Testing (415)](#contribution-limit-testing-415)
7. [Compensation Limit Testing (401(a)(17))](#compensation-limit-testing-401a17)
8. [Vesting Calculations](#vesting-calculations)
9. [Loan Compliance Calculations](#loan-compliance-calculations)
10. [RMD Calculations](#rmd-calculations)
11. [Forfeiture Allocation Calculations](#forfeiture-allocation-calculations)

---

## Materiality Calculations

### Planning Materiality Worksheet

Materiality for employee benefit plan audits is typically calculated as a percentage of net assets available for benefits.

#### Step 1: Determine Base Amount

| Item | Amount | Source |
|------|--------|--------|
| Net Assets Available for Benefits (Beginning of Year) | $__________ | Prior Year F/S |
| Net Assets Available for Benefits (End of Year) | $__________ | Current Trial Balance |
| **Average Net Assets** | $__________ | (Beginning + End) / 2 |

#### Step 2: Apply Materiality Percentage

| Plan Size | Typical Materiality Range | Rationale |
|-----------|---------------------------|-----------|
| Under $10 million | 1% - 3% | Higher percentage due to smaller base |
| $10 - $50 million | 0.5% - 2% | Moderate risk |
| $50 - $200 million | 0.5% - 1% | Lower percentage, higher absolute |
| Over $200 million | 0.25% - 0.75% | Large plans, lower percentage |

#### Step 3: Calculate Materiality

| Calculation | Amount |
|-------------|--------|
| Base: Average Net Assets | $__________ |
| Materiality Percentage Selected | ___% |
| **Overall Materiality** | $__________ |
| Performance Materiality (typically 50-75% of overall) | $__________ |
| Clearly Trivial Threshold (typically 3-5% of overall) | $__________ |

#### Materiality Calculation Example

```
Plan Assets: $45,000,000
Selected Percentage: 1%

Overall Materiality:     $45,000,000 × 1% = $450,000
Performance Materiality: $450,000 × 75%   = $337,500
Clearly Trivial:        $450,000 × 5%    = $22,500
```

#### Factors to Consider When Setting Materiality

| Factor | Impact on Materiality | Documentation |
|--------|----------------------|---------------|
| First-year audit | Lower | Higher risk |
| Prior audit adjustments | Lower | Control concerns |
| Plan complexity | Lower | More opportunity for error |
| Management integrity concerns | Lower | Higher risk |
| Participant demographics (near retirement) | Lower | Higher reliance on accuracy |
| Simple plan design | Higher | Less risk |
| Strong internal controls | Higher | Less substantive testing needed |

---

## Statistical Sampling Tables

### Sample Size Determination - Attribute Sampling

Use for compliance testing (e.g., testing whether contributions were properly calculated).

#### Table A: Sample Sizes for Attribute Sampling (95% Confidence Level)

| Population Size | Expected Deviation Rate 0% | Expected Deviation Rate 1% | Expected Deviation Rate 2% | Expected Deviation Rate 3% |
|-----------------|---------------------------|---------------------------|---------------------------|---------------------------|
| 100 | 45 | 65 | 81 | 92 |
| 200 | 51 | 78 | 121 | 155 |
| 500 | 56 | 87 | 139 | 230 |
| 1,000 | 57 | 90 | 146 | 291 |
| 2,000 | 58 | 92 | 150 | 325 |
| 5,000 | 59 | 93 | 179 | 332 |
| Very large | 59 | 93 | 181 | 361 |

**Tolerable Deviation Rate: 5%**

*Computed for this guide with the hypergeometric distribution (binomial for "very large"): the smallest sample at which finding no more than the expected number of deviations (rounded up) supports a deviation rate below 5% with 95% confidence. For populations between rows, use the next larger row. Published tables may differ slightly from rounding; use your firm's approved tables or software for an engagement.*

#### Table B: Sample Sizes Based on Risk Assessment

| Risk of Material Misstatement | Reliance on Controls | Suggested Sample Size Range |
|------------------------------|---------------------|----------------------------|
| High | Low/None | 60-90 items |
| Moderate | Moderate | 40-60 items |
| Low | High | 25-40 items |

### Sample Size Determination - Variables Sampling

Use for substantive testing (e.g., testing account balances).

#### Monetary Unit Sampling (MUS) Sample Size Formula

```
Sample Size = (Book Value × Confidence Factor) / (Tolerable Misstatement - Expected Error)
```

Tolerable misstatement is normally set at or below performance materiality, not overall materiality. When errors are expected, tables or software also apply an expansion factor to the expected error.

#### Confidence Factors

| Confidence Level | Risk of Incorrect Acceptance | Factor (0 errors expected) |
|-----------------|------------------------------|---------------------------|
| 95% | 5% | 3.00 |
| 90% | 10% | 2.31 |
| 85% | 15% | 1.90 |
| 80% | 20% | 1.61 |

#### MUS Sample Size Calculation Worksheet

| Input | Value |
|-------|-------|
| Book Value of Population | $__________ |
| Tolerable Misstatement (at or below performance materiality) | $__________ |
| Expected Error (typically 0 for EB plans) | $__________ |
| Confidence Level Selected | ___% |
| Confidence Factor | __________ |

| Calculation | |
|-------------|---|
| Sampling Interval = (Tolerable Misstatement - Expected Error) / Confidence Factor | $__________ |
| Sample Size = Book Value / Sampling Interval | __________ |

#### MUS Example Calculation

```
Book Value:           $45,000,000
Tolerable Misstatement: $337,500 (performance materiality above)
Expected Error:       $0
Confidence Factor:    3.00 (95% confidence)

Sampling Interval = $337,500 / 3.00 = $112,500
Sample Size = $45,000,000 / $112,500 = 400 items

This assumes all assurance comes from the sample. Assurance from
controls or other procedures lowers the confidence factor, and
individually significant items are usually tested separately.
```

### Quick Reference: Sample Size by Plan Size

*Rules of thumb only, not taken from a professional standard. Base sample sizes on assessed risk and tolerable misstatement.*

| Number of Participants | Minimum Recommended Sample - Contributions | Minimum Recommended Sample - Distributions |
|-----------------------|-------------------------------------------|------------------------------------------|
| 100-250 | 25-30 | 15-20 |
| 251-500 | 30-40 | 20-25 |
| 501-1,000 | 40-50 | 25-35 |
| 1,001-2,500 | 50-60 | 35-45 |
| 2,501-5,000 | 60-75 | 45-55 |
| Over 5,000 | 75-100 | 55-75 |

---

## ADP/ACP Testing Worksheets

### ADP Test (Actual Deferral Percentage) Calculation

The ADP test ensures that highly compensated employees (HCEs) do not defer disproportionately more than non-highly compensated employees (NHCEs).

#### Step 1: Identify HCEs and NHCEs

**HCE Definition:**
- More than 5% owner at any time during current or prior year, OR
- Prior-year compensation **more than** the threshold for that prior year (and in the top 20% if the plan elects it)

| Testing Year | Lookback Pay Year | Compensation More Than |
|--------------|-------------------|------------------------|
| 2024 | 2023 | $150,000 |
| 2025 | 2024 | $155,000 |
| 2026 | 2025 | $160,000 |
| 2027 | 2026 | $160,000 |
| 2028 | 2027 | $170,000 |

Source: [IRS COLA table](https://www.irs.gov/retirement-plans/cola-increases-for-dollar-limitations-on-benefits-and-contributions). The IRS amount for a year applies to pay **in that year** and sets status for the **next** year.

| Employee | Compensation | 5%+ Owner? | HCE or NHCE |
|----------|-------------|------------|-------------|
| __________ | $__________ | Yes / No | HCE / NHCE |
| __________ | $__________ | Yes / No | HCE / NHCE |
| __________ | $__________ | Yes / No | HCE / NHCE |
| __________ | $__________ | Yes / No | HCE / NHCE |

#### Step 2: Calculate Individual ADPs

Use the plan's testing compensation (a definition that satisfies IRC 414(s), which may be 415 compensation), capped at the 401(a)(17) limit. Exclude catch-up contributions from the test.

**ADP Formula:**
```
Individual ADP = (Elective Deferrals / Testing Compensation) × 100
```

| Employee | Elective Deferrals | Testing Compensation | Individual ADP |
|----------|-------------------|------------------|----------------|
| HCE 1 | $__________ | $__________ | ___% |
| HCE 2 | $__________ | $__________ | ___% |
| HCE 3 | $__________ | $__________ | ___% |
| **HCE Average** | | | **___% (A)** |
| NHCE 1 | $__________ | $__________ | ___% |
| NHCE 2 | $__________ | $__________ | ___% |
| NHCE 3 | $__________ | $__________ | ___% |
| **NHCE Average** | | | **___% (B)** |

#### Step 3: Apply ADP Test Limits

| If NHCE ADP (B) is: | Then HCE ADP (A) cannot exceed: |
|--------------------|--------------------------------|
| 0% - 2% | NHCE ADP × 2 |
| 2% - 8% | NHCE ADP + 2% |
| Over 8% | NHCE ADP × 1.25 |

#### Step 4: Test Results

| Calculation | Amount |
|-------------|--------|
| NHCE Average ADP | ___% |
| Maximum Allowable HCE ADP | ___% |
| Actual HCE ADP | ___% |
| **Test Result** | PASS / FAIL |

#### Step 5: Excess Contribution Calculation (If Failed)

The excess is found in two separate steps. Do not simply multiply the group shortfall by each HCE's pay.

**5a. Total excess (ratio leveling):** Lower the highest individual HCE ADP to the next highest, and keep going, until the HCE average equals the maximum ADP. The dollars removed are the total excess.

```
Excess for each HCE reduced = (Original ADP - Leveled ADP) × Testing Compensation
Total Excess = Sum of those amounts
```

| HCE | Original ADP | Leveled ADP | Compensation | Excess Amount |
|-----|--------------|-------------|--------------|---------------|
| __________ | ___% | ___% | $__________ | $__________ |
| __________ | ___% | ___% | $__________ | $__________ |
| **Total Excess Contributions** | | | | **$__________** |

**5b. Who gets the refund (dollar leveling):** Allocate the total excess starting with the HCEs who deferred the most **dollars**, lowering them to the next highest dollar amount until the total is used up. Add plan-year earnings. An HCE age 50 or older may be able to keep some of it as a catch-up contribution.

See [Case Study 3](401k-case-studies.md#case-study-3-adpacp-test-failure) for a worked example.

---

### ACP Test (Actual Contribution Percentage) Calculation

The ACP test applies to employer matching contributions and after-tax employee contributions.

#### ACP Calculation Worksheet

**ACP Formula:**
```
Individual ACP = (Matching Contributions + After-Tax Contributions) / Testing Compensation × 100
```

| Employee | Match | After-Tax | Testing Comp | Individual ACP |
|----------|-------|-----------|----------|----------------|
| HCE 1 | $__________ | $__________ | $__________ | ___% |
| HCE 2 | $__________ | $__________ | $__________ | ___% |
| **HCE Average** | | | | **___% (C)** |
| NHCE 1 | $__________ | $__________ | $__________ | ___% |
| NHCE 2 | $__________ | $__________ | $__________ | ___% |
| **NHCE Average** | | | | **___% (D)** |

#### ACP Test Limits (Same as ADP)

| If NHCE ACP (D) is: | Then HCE ACP (C) cannot exceed: |
|--------------------|--------------------------------|
| 0% - 2% | NHCE ACP × 2 |
| 2% - 8% | NHCE ACP + 2% |
| Over 8% | NHCE ACP × 1.25 |

---

### Combined ADP/ACP Testing Summary

| Test | NHCE Average | Max HCE | Actual HCE | Result |
|------|--------------|---------|------------|--------|
| ADP | ___% | ___% | ___% | PASS/FAIL |
| ACP | ___% | ___% | ___% | PASS/FAIL |

#### Safe Harbor Exemptions

| Safe Harbor Type | ADP Test | ACP Test | Matching Requirement |
|-----------------|----------|----------|---------------------|
| Basic Safe Harbor | Exempt | Exempt | 100% on first 3%, 50% on next 2% |
| Enhanced Safe Harbor | Exempt | Exempt | At least as generous as basic at every deferral level, e.g., 100% on first 4% (no match on deferrals above 6%) |
| QACA Safe Harbor | Exempt | Exempt | 100% on first 1%, 50% on next 5% |
| Non-Elective 3% | Exempt | Exempt only if any match meets the ACP safe harbor limits; otherwise tested | 3% to all eligible |

After-tax employee contributions must be ACP tested even in a safe harbor plan.

---

## Top-Heavy Testing Calculations

### Top-Heavy Determination Worksheet

A plan is top-heavy if key employees' accounts are more than 60% of total accounts on the determination date (the last day of the prior plan year, or the last day of the first plan year for a new plan). Add back certain distributions from the prior year; exclude former key employees and people with no service in the year. Aggregate related plans where required.

#### Step 1: Identify Key Employees

**Key Employee Definition:**
- Officer with compensation more than the limit: $220,000 (2024), $230,000 (2025), $235,000 (2026), $245,000 (2027)
- More than 5% owner
- More than 1% owner with compensation over $150,000 (not indexed)

Source: [IRS COLA table](https://www.irs.gov/retirement-plans/cola-increases-for-dollar-limitations-on-benefits-and-contributions), [Notice 2025-67](https://www.irs.gov/pub/irs-drop/n-25-67.pdf) (2026) and [Notice 2026-66](https://www.irs.gov/pub/irs-drop/n-26-66.pdf) (2027).

| Employee | Position | Compensation | Ownership % | Key Employee? |
|----------|----------|--------------|-------------|---------------|
| __________ | __________ | $__________ | ___% | Yes / No |
| __________ | __________ | $__________ | ___% | Yes / No |
| __________ | __________ | $__________ | ___% | Yes / No |

#### Step 2: Calculate Account Balances

| | Key Employees | Non-Key Employees | Total |
|---|--------------|-------------------|-------|
| Account Balances | $__________ | $__________ | $__________ |
| Percentage | ___% | ___% | 100% |

#### Step 3: Top-Heavy Determination

| Calculation | Result |
|-------------|--------|
| Key Employee Account Balance | $__________ |
| Total Plan Assets | $__________ |
| Key Employee Percentage | ___% |
| **Top-Heavy Status** (>60% = Top-Heavy) | TOP-HEAVY / NOT TOP-HEAVY |

#### Step 4: Minimum Contribution Requirement (If Top-Heavy)

If top-heavy, non-key employees who are participants and employed on the last day of the plan year generally must receive minimum contribution of **3%** of compensation (or highest key employee contribution percentage if less).

| Non-Key Employee | Compensation | Minimum Required (3%) | Actual Contribution | Shortfall |
|-----------------|--------------|----------------------|--------------------|-----------|
| __________ | $__________ | $__________ | $__________ | $__________ |
| __________ | $__________ | $__________ | $__________ | $__________ |
| **Total** | $__________ | $__________ | $__________ | $__________ |

---

## Coverage Testing (410(b))

### Ratio Percentage Test Worksheet

The plan must benefit a sufficient percentage of non-highly compensated employees.

#### Step 1: Count Employees

| Category | Count |
|----------|-------|
| Total Employees | __________ |
| Excludable Employees | |
| - Under age 21 | __________ |
| - Less than 1 year of service | __________ |
| - Covered by collective bargaining | __________ |
| - Nonresident aliens | __________ |
| **Non-Excludable Employees** | __________ |

#### Step 2: Separate HCEs and NHCEs

| | HCEs | NHCEs |
|---|------|-------|
| Non-Excludable Employees | __________ | __________ |
| Benefiting Under Plan | __________ | __________ |
| **Percentage Benefiting** | ___% | ___% |

#### Step 3: Ratio Percentage Test

```
Ratio Percentage = NHCE Percentage / HCE Percentage
```

| Calculation | Value |
|-------------|-------|
| NHCE Benefiting Percentage | ___% (A) |
| HCE Benefiting Percentage | ___% (B) |
| **Ratio Percentage (A/B)** | ___% |
| Minimum Required | 70% |
| **Test Result** | PASS / FAIL |

A plan that fails the ratio percentage test may still pass coverage under the average benefit test.

---

## Contribution Limit Testing (415)

### Annual Additions Limit Worksheet

The total annual additions to a participant's account cannot exceed the lesser of:
- The dollar limit for the limitation year (table below), or
- 100% of compensation

| Limit | 2024 | 2025 | 2026 | 2027 |
|-------|------|------|------|------|
| 415(c) annual additions (excludes catch-up) | $69,000 | $70,000 | $72,000 | $75,000 |
| Elective deferral 402(g) | $23,000 | $23,500 | $24,500 | $25,500 |
| Catch-up, age 50+ | $7,500 | $7,500 | $8,000 | $8,500 |
| Catch-up, ages 60-63 (if plan allows) | N/A | $11,250 | $11,250 | $11,750 |
| 415(c) + age 50+ catch-up | $76,500 | $77,500 | $80,000 | $83,500 |
| 415(c) + ages 60-63 catch-up | N/A | $81,250 | $83,250 | $86,750 |
| Compensation 401(a)(17) | $345,000 | $350,000 | $360,000 | $375,000 |

Sources: [IRS COLA table](https://www.irs.gov/retirement-plans/cola-increases-for-dollar-limitations-on-benefits-and-contributions), [Notice 2025-67](https://www.irs.gov/pub/irs-drop/n-25-67.pdf) (2026) and [Notice 2026-66](https://www.irs.gov/pub/irs-drop/n-26-66.pdf) (2027). Combined rows are computed. More limits, and which year's number applies: [Limits Quick Reference](401k-limits-quick-reference.md).

#### Individual 415 Test

| Participant | Employee Deferrals | Employer Contributions | Forfeitures Allocated | Total Annual Additions | 415 Limit | Result |
|-------------|-------------------|----------------------|----------------------|----------------------|-----------|--------|
| __________ | $__________ | $__________ | $__________ | $__________ | $__________ | PASS/FAIL |
| __________ | $__________ | $__________ | $__________ | $__________ | $__________ | PASS/FAIL |

#### Participants Age 50 or Older by December 31 (Catch-Up Eligible)

2026 example:

| Participant | Base Limit | Catch-Up Used | Total Limit |
|-------------|-----------|---------------|-------------|
| __________ | $72,000 | $8,000 | $80,000 |

#### SECURE 2.0 Enhanced Catch-Up (Ages 60-63, Effective 2025)

Applies to a participant who is 60, 61, 62 or 63 on December 31 of the year. At 64 the regular catch-up applies again. 2026 example:

| Participant | Age | Base Limit | Enhanced Catch-Up | Total Limit |
|-------------|-----|-----------|-------------------|-------------|
| __________ | 61 | $72,000 | $11,250 | $83,250 |

**Roth catch-up check (2026 and later):** A participant whose prior-year FICA wages from the employer sponsoring the plan were more than $150,000 (2025 wages, for 2026) or $155,000 (2026 wages, for 2027) can make catch-up contributions only as Roth. This is a wage test, not the HCE test ([final regulations](https://www.govinfo.gov/content/pkg/FR-2025-09-16/html/2025-17865.htm)).

---

## Compensation Limit Testing (401(a)(17))

### Compensation Cap Worksheet

Plan compensation for testing and contribution purposes is limited to $345,000 (2024), $350,000 (2025), $360,000 (2026) or $375,000 (2027). Use the limit in effect at the start of the plan year; prorate it for a short plan year.

| Participant | Actual Compensation | Capped Compensation | Difference |
|-------------|--------------------|--------------------|------------|
| __________ | $__________ | $__________ | $__________ |
| __________ | $__________ | $__________ | $__________ |
| __________ | $__________ | $__________ | $__________ |

#### Impact on Contribution Calculations

| Participant | Match Rate | Actual Comp | Capped Comp | Match on Actual | Match on Capped | Excess |
|-------------|-----------|-------------|-------------|-----------------|-----------------|--------|
| __________ | ___% | $__________ | $__________ (limit for the year) | $__________ | $__________ | $__________ |

---

## Vesting Calculations

### Vesting Schedule Application Worksheet

#### Common Vesting Schedules

| Years of Service | 3-Year Cliff | 6-Year Graded | 2-Year Cliff (longest allowed for QACA safe harbor contributions) |
|-----------------|--------------|---------------|---------------------------|
| Less than 1 | 0% | 0% | 0% |
| 1 | 0% | 0% | 0% |
| 2 | 0% | 20% | 100% |
| 3 | 100% | 40% | 100% |
| 4 | 100% | 60% | 100% |
| 5 | 100% | 80% | 100% |
| 6+ | 100% | 100% | 100% |

Traditional (non-QACA) safe harbor contributions, elective deferrals and rollovers are always 100% vested. The 3-year cliff and 6-year graded schedules are the slowest allowed; a plan may vest faster.

#### Individual Vesting Calculation

| Participant | Hire Date | Term Date | Years of Service | Vesting % | Employer Balance | Vested Amount | Forfeiture |
|-------------|-----------|-----------|------------------|-----------|------------------|---------------|------------|
| __________ | __________ | __________ | __________ | ___% | $__________ | $__________ | $__________ |
| __________ | __________ | __________ | __________ | ___% | $__________ | $__________ | $__________ |

---

## Loan Compliance Calculations

### Maximum Loan Amount Calculation

#### IRC Section 72(p) Limits

The maximum loan is the lesser of:
- $50,000 reduced by highest outstanding loan balance in prior 12 months, or
- 50% of vested account balance (or $10,000 if greater, but only if the plan document allows it), reduced by any loan balance still outstanding

#### Loan Limit Worksheet

| Participant | Vested Balance | 50% of Vested | Highest Loan (Prior 12 Mo) | $50,000 Limit | Maximum Loan |
|-------------|---------------|---------------|---------------------------|---------------|--------------|
| __________ | $__________ | $__________ | $__________ | $__________ | $__________ |
| __________ | $__________ | $__________ | $__________ | $__________ | $__________ |

**Example Calculation:**
```
Vested Balance:               $120,000
50% of Vested:               $60,000
Highest Loan (Prior 12 Mo):  $10,000
$50,000 - $10,000:           $40,000

Maximum Loan = Lesser of $60,000 or $40,000 = $40,000
```

#### Loan Repayment Testing

| Loan | Original Amount | Term (Months) | Interest Rate | Required Payment | Actual Payment | Level Amortization? |
|------|----------------|---------------|---------------|------------------|----------------|---------------------|
| __________ | $__________ | __________ | ___% | $__________ | $__________ | Yes / No |

---

## RMD Calculations

### Required Minimum Distribution Worksheet

#### RMD Age Requirements (Post-SECURE 2.0)

| Birth Year | RMD Beginning Age |
|-----------|-------------------|
| Before July 1, 1949 | 70½ (already started) |
| July 1, 1949 - December 31, 1950 | 72 (already started) |
| 1951-1959 | 73 |
| 1960 or later | 75 |

The 2022 law was unclear for people born in 1959. A technical corrections bill (H.R. 11373) that sets their age at 73 was passed by Congress in December 2026; check [Congress.gov](https://www.congress.gov) for enactment. An employee who does not own more than 5% of the employer may delay RMDs until retirement if the plan allows. Roth 401(k) accounts have had no lifetime RMDs since 2024.

#### RMD Calculation

```
RMD = Prior Year-End Account Balance / Distribution Period Factor
```

#### Uniform Lifetime Table (Partial)

If the sole beneficiary is a spouse more than 10 years younger, use the Joint and Last Survivor Table instead.

| Age | Distribution Period |
|-----|---------------------|
| 73 | 26.5 |
| 74 | 25.5 |
| 75 | 24.6 |
| 76 | 23.7 |
| 77 | 22.9 |
| 78 | 22.0 |
| 79 | 21.1 |
| 80 | 20.2 |
| 85 | 16.0 |
| 90 | 12.2 |

#### Individual RMD Calculation

| Participant | Age | Prior Year Balance | Life Expectancy Factor | Required RMD | Actual Distribution | Shortfall |
|-------------|-----|-------------------|----------------------|--------------|--------------------|-----------|
| __________ | ___ | $__________ | __________ | $__________ | $__________ | $__________ |
| __________ | ___ | $__________ | __________ | $__________ | $__________ | $__________ |

---

## Forfeiture Allocation Calculations

### Forfeiture Tracking Worksheet

| Date | Participant | Reason | Gross Forfeiture | Restoration | Net Forfeiture |
|------|-------------|--------|------------------|-------------|----------------|
| __________ | __________ | Term/5-year rule | $__________ | $__________ | $__________ |
| __________ | __________ | Term/5-year rule | $__________ | $__________ | $__________ |
| **Total Available Forfeitures** | | | | | $__________ |

#### Forfeiture Usage (Per Plan Document)

| Use | Amount | Remaining |
|-----|--------|-----------|
| Beginning Forfeiture Balance | | $__________ |
| Offset Employer Contributions | $__________ | $__________ |
| Pay Plan Expenses | $__________ | $__________ |
| Reallocate to Participants | $__________ | $__________ |
| **Ending Forfeiture Balance** | | $__________ |

#### Audit Considerations

| Forfeiture Issue | Test |
|-----------------|------|
| Timing of forfeiture recognition | Per plan document: usually the earlier of distribution of the vested balance or 5 consecutive one-year breaks |
| Use within reasonable time | Per plan document. Proposed IRS regulations (REG-122286-18, not final as of late 2026) would allow until 12 months after the end of the plan year of forfeiture |
| Allocation per plan document | Match document terms |
| Suspense account accuracy | Reconcile balance |

---

## Appendix: Excel Formula Quick Reference

### Key Formulas for 401(k) Calculations

#### ADP/ACP Percentage
```excel
=IF(Compensation>0, Deferrals/Compensation, 0)
```

*The maximum-ADP formula below expects ADPs in percentage points (3.2 for 3.2%). Multiply this result by 100 first.*

#### Average ADP
```excel
=AVERAGE(ADP_Range)
```

#### Maximum HCE ADP (Based on NHCE)
```excel
=IF(NHCE_ADP<=2, NHCE_ADP*2, IF(NHCE_ADP<=8, NHCE_ADP+2, NHCE_ADP*1.25))
```

#### Top-Heavy Percentage
```excel
=Key_Employee_Balance / Total_Plan_Assets
```

#### Ratio Percentage Test
```excel
=NHCE_Benefiting_Pct / HCE_Benefiting_Pct
```

#### Maximum Loan Amount
```excel
=MAX(0, MIN(Vested_Balance*0.5-Current_Loan_Balance, 50000-Highest_Prior_Loan))
```

#### RMD Calculation
```excel
=Prior_Year_Balance / VLOOKUP(Age, Life_Expectancy_Table, 2, FALSE)
```

#### Vesting Percentage (6-Year Graded)
```excel
=IF(Years<2,0,IF(Years<3,0.2,IF(Years<4,0.4,IF(Years<5,0.6,IF(Years<6,0.8,1)))))
```

---

## Document History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024 | Initial release |
| 1.1 | December 2026 | Limits for 2024-2027; corrected HCE lookback, ADP excess method, QACA vesting, RMD ages, attribute sampling table and MUS example |

---

*This template is part of the Ultimate 401(k) Understanding Information Database. For the most current IRS limits and guidance, always verify with official IRS publications.*

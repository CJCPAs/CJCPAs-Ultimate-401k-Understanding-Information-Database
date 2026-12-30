# 401(k) Audit Requirements

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

This document provides detailed information about when a 401(k) plan audit is required, the specific requirements that must be met, and the regulatory framework governing plan audits.

## Table of Contents

1. [Do I Need a 401(k) Audit This Year?](#do-i-need-a-401k-audit-this-year)
2. [Participant Count Requirements](#participant-count-requirements)
3. [80-120 Participant Rule Details](#80-120-participant-rule-details)
4. [DOL Requirements](#dol-requirements)
5. [Auditor Qualifications](#auditor-qualifications)
6. [Independence Requirements](#independence-requirements)
7. [Engagement Requirements](#engagement-requirements)
8. [Documentation Requirements](#documentation-requirements)
9. [Reporting Requirements](#reporting-requirements)

---

## Do I Need a 401(k) Audit This Year?

This is one of the most common questions plan sponsors ask. The answer depends on your participant count and filing history. Here's how to figure it out quickly.

### The Simple Answer

**If your plan has 100 or more participants with account balances at the beginning of the plan year, you generally need an audit.** Plans under 100 are usually exempt, but only if they meet the [small-plan waiver conditions](#small-plan-audit-waiver-conditions). There's also a transition rule that provides flexibility for plans near this threshold.

### Important: 2023 Participant Count Changes

**Effective for plan years beginning January 1, 2023**, the DOL changed how participants are counted:

| Before 2023 | After 2023 |
|-------------|------------|
| Count all **eligible** participants | Count only participants **with account balances** |
| Included employees who declined to participate | Only includes those with actual money in the plan |

This change reduced audit requirements for roughly 19,500 plans, by the DOL's [estimate](https://www.govinfo.gov/content/pkg/FR-2023-02-24/pdf/2023-02652.pdf).

### Where to Find Your Participant Count

Use the Form 5500 for the plan year you are testing ([2025 instructions](https://www.dol.gov/sites/dolgov/files/ebsa/employers-and-advisers/plan-administration-and-compliance/reporting-and-filing/form-5500/2025-instructions.pdf)):
- **Line 6g(1)**: participants with account balances at the **beginning** of the plan year (January 1 for a calendar year plan). This is the number that drives the audit decision for an existing plan. Form 5500-SF: line 5c(1).
- **Line 6g(2)**: participants with account balances at the **end** of the plan year, used in the first plan year. Form 5500-SF: line 5c(2).
- Line 5 is the **total** participant count, including people with no balance. Do not use it for the audit test.

To plan ahead before that form exists, last year's end-of-year count, line 6g(2), is usually close to this year's beginning count.

### The Decision Tree

Follow this flowchart to determine if you need an audit:

```
                              START HERE
                                  │
                                  ▼
                  ┌───────────────────────────────────┐
                  │  Is this your plan's FIRST        │
                  │  plan year (brand new plan)?      │
                  └───────────────────────────────────┘
                             │           │
                            YES          NO ─────────────────────────────┐
                             │                                           │
                             ▼                                           │
          ┌─────────────────────────────────────┐                        │
          │  How long is the first plan year?   │                        │
          └─────────────────────────────────────┘                        │
                   │                    │                                │
          7 MONTHS OR LESS         MORE THAN 7 MONTHS                    │
          (Short Plan Year)                │                             │
                   │                       │                             │
                   ▼                       ▼                             │
    ┌──────────────────────┐  ┌──────────────────────┐                   │
    │ Count participants   │  │ Count participants   │                   │
    │ WITH ACCOUNT         │  │ WITH ACCOUNT         │                   │
    │ BALANCES at          │  │ BALANCES at          │                   │
    │ YEAR-END             │  │ YEAR-END             │                   │
    └──────────────────────┘  └──────────────────────┘                   │
           │         │              │         │                          │
         <100      100+           <100      100+                         │
           │         │              │         │                          │
           ▼         ▼              ▼         ▼                          │
    ┌──────────┐ ┌───────────┐ ┌──────────┐ ┌───────────┐                │
    │ NO AUDIT │ │ AUDIT CAN │ │ NO AUDIT │ │ AUDIT     │                │
    │          │ │ BE        │ │          │ │ REQUIRED  │                │
    │ File as  │ │ DEFERRED  │ │ File as  │ │           │                │
    │ small    │ │ to Year 2 │ │ small    │ │ Full year │                │
    │ plan     │ │           │ │ plan     │ │ - no      │                │
    │          │ │ Combined  │ │          │ │ deferral  │                │
    │          │ │ audit for │ │          │ │ allowed   │                │
    │          │ │ both years│ │          │ │           │                │
    └──────────┘ └───────────┘ └──────────┘ └───────────┘                │
                                                                         │
    ┌────────────────────────────────────────────────────────────────────┘
    │
    │  EXISTING PLAN (Not First Year)
    ▼
    ┌───────────────────────────────────────────────────┐
    │  How many participants WITH ACCOUNT BALANCES      │
    │  at BEGINNING of plan year (1/1 for calendar)?    │
    └───────────────────────────────────────────────────┘
                          │
            ┌─────────────┼─────────────┐
            │             │             │
            ▼             ▼             ▼
       ┌────────┐    ┌────────┐    ┌────────┐
       │  121+  │    │100-120 │    │  <100  │
       └────────┘    └────────┘    └────────┘
            │             │             │
            ▼             ▼             ▼
    ┌─────────────┐       │     ┌─────────────────────┐
    │ YES - AUDIT │       │     │ NO AUDIT REQUIRED   │
    │ REQUIRED    │       │     │                     │
    │             │       │     │ File as small plan  │
    │ No          │       │     │ regardless of prior │
    │ exceptions  │       │     │ year status         │
    └─────────────┘       │     └─────────────────────┘
                          │
                          ▼
          ┌───────────────────────────────────┐
          │  What was PRIOR year filed as?    │
          └───────────────────────────────────┘
                   │                │
            SMALL PLAN         LARGE PLAN
                   │                │
                   ▼                ▼
        ┌─────────────────┐  ┌─────────────────┐
        │ NO AUDIT        │  │ AUDIT           │
        │ REQUIRED        │  │ REQUIRED        │
        │                 │  │                 │
        │ Stay small      │  │ Once large,     │
        │ until 121+      │  │ stay large      │
        │                 │  │ until <100      │
        └─────────────────┘  └─────────────────┘
```

**Every "NO AUDIT" box assumes the plan meets the small-plan waiver conditions below.** A large plan that drops to 80-99 may also elect to keep filing as large.

### Small-Plan Audit Waiver Conditions

Under 100 participants is not automatically audit-free. [29 CFR 2520.104-46](https://www.law.cornell.edu/cfr/text/29/2520.104-46) waives the audit for a small plan only if:

1. At least **95% of plan assets are "qualifying plan assets"** (for example, assets held by a bank, insurer, registered broker-dealer or mutual fund, participant loans, and participant-directed accounts with at least annual statements from a regulated institution), **or** every person who handles the non-qualifying assets is covered by an ERISA fidelity bond at least equal to the value of those assets; **and**
2. The Summary Annual Report includes the required extra disclosures, and participants can get the supporting statements and bond evidence on request.

Plans with real estate, private company interests, limited partnerships or similar holdings should check this every year. A plan relying on the bond files Form 5500, not Form 5500-SF.

### The 80-120 Participant Rule (Also Called the "100/120 Rule")

The rule is in [29 CFR 2520.103-1(d)](https://www.law.cornell.edu/cfr/text/29/2520.103-1). A plan with **80 to 120 participants** at the beginning of the year **may elect** to file in the same category (small or large) as the prior year's Form 5500. So 80 is a real number in the regulation, but it rarely changes the answer: **100 and 120** decide whether an audit can be avoided.

**Here's how it ACTUALLY works:**

| Your Prior Year Status | Your Current Participant Count | Result |
|------------------------|-------------------------------|--------|
| **Small plan** | Under 121 | **NO AUDIT** - Stay small |
| **Small plan** | 121 or more | **AUDIT REQUIRED** - Must file large |
| **Large plan** | 80-99 | **NO AUDIT** if filed as small; may instead elect to stay large (audit required) |
| **Large plan** | Under 80 | **NO AUDIT** - Files small |
| **Large plan** | 100 or more | **AUDIT REQUIRED** - Must stay large |

"NO AUDIT" assumes the [small-plan waiver conditions](#small-plan-audit-waiver-conditions) are met. The "stay small" row also assumes a Form 5500 was actually filed for the prior year as a small plan.

**The thresholds that decide the audit question:**
- **100** = The point where a large plan can DROP to small plan status
- **120** = The point where a small plan can STAY small (up to 120)
- **121** = The point where a small plan MUST become large

**Where "80" comes in:** A plan under 100 can file as a small plan whether it has 50 or 99 participants. You do **not** need to drop below 80 to stop filing as large. The 80 only sets the lower limit for a former large plan that *chooses* to keep filing as large. A plan that makes that choice cannot claim the small-plan audit waiver.

### First Plan Year Rules - CRITICAL DISTINCTION

**First-year plans are NOT automatically exempt.** The rules depend on plan year length:

| Plan Year Length | Participant Count Timing | Result if 100+ Participants |
|------------------|--------------------------|------------------------------|
| More than 7 months | Count at **END** of plan year | Audit **REQUIRED** this year |
| 7 months or less | Count at **END** of plan year | Audit can be **DEFERRED** to Year 2 |

**Why count at year-end for new plans?** A brand new plan has zero participants at the beginning—there are no accounts yet. So for the first plan year only, the count is based on participants with account balances at the **end** of the plan year.

### The 7-Month Short Plan Year Deferral (29 CFR 2520.104-50)

If your plan's first year is **7 months or less**, you may **defer** (not waive) the audit. (The rule covers any two consecutive plan years where one of them is 7 months or less, so it can also help with a later change in plan year.)

- **Deferral means**: The audit is postponed to the following year, not eliminated
- **Combined audit**: The second year's audit will cover BOTH plan years
- **Example**: Plan effective October 1, 2024 (calendar year-end). The 3-month short year audit can be deferred and combined with the 2025 audit
- **Still required**: If 100+ participants with balances at year-end, you still need an audit—just combined with the next year
- **Still file for the short year**: The first Form 5500 must include the (unaudited) financial statements and schedules and a statement that cites 29 CFR 2520.104-50, explains why the audit is deferred, and says the next report will cover both years

**Important**: This is a DEFERRAL, not an exemption. The plan will still be audited.

### Quick Scenarios Table

| Scenario | Prior Year Filing | Participants (with balances) | Audit Required? |
|----------|-------------------|------------------------------|-----------------|
| Growing plan | Small plan | Under 121 at BOY | **NO** - Stay small |
| Growing plan | Small plan | 121+ at BOY | **YES** - Must file large |
| Shrinking plan | Large plan | Under 100 at BOY | **NO** - Can file small (at 80-99, may elect to stay large) |
| Shrinking plan | Large plan | 100+ at BOY | **YES** - Must stay large |
| Stable small | Small plan | Under 100 at BOY | **NO** - Stay small |
| Stable large | Large plan | 100+ at BOY | **YES** - Stay large |
| New plan (>7 mo) | N/A | Under 100 at EOY | **NO** - File as small |
| New plan (>7 mo) | N/A | 100+ at EOY | **YES** - Audit required |
| New plan (≤7 mo) | N/A | Under 100 at EOY | **NO** - File as small |
| New plan (≤7 mo) | N/A | 100+ at EOY | **DEFERRED** - Combined with Year 2 audit |

*BOY = Beginning of Year; EOY = End of Year. Every **NO** assumes the [small-plan waiver conditions](#small-plan-audit-waiver-conditions) are met.*

### Quick Reference Rules

1. **121+ participants with balances = Audit needed** (a short plan year may allow deferral)
2. **Under 100 participants with balances = Usually no audit** (can file as small plan regardless of prior year, if the [small-plan waiver conditions](#small-plan-audit-waiver-conditions) are met)
3. **100-120 participants = Depends on prior year filing status** (transition zone)
4. **First year of plan = Based on YEAR-END count** (not exempt—count at year-end, not beginning)
5. **Short plan year (≤7 months) = Can DEFER audit** (not exempt—combined audit covers 2 years)
6. **"Once large, stay large"** only applies while you have **100+ participants**
7. **Since 2023: Count only participants with account balances** (not all eligible employees)

### Common Mistakes to Avoid

| Mistake | Reality |
|---------|---------|
| "We only count eligible employees" | **OUTDATED** - Since 2023, count only participants **with account balances** |
| "We're at 115, we were 98 last year, no audit needed" | **Correct**, if last year was filed as small and the waiver conditions are met. Small plans can stay small up to 120 participants |
| "We dropped to 85 from 130, we're under 100!" | **Correct**, if filed as small and the waiver conditions are met |
| "We need to drop below 80 to avoid the audit" | **WRONG** - Under 100 is enough to file as small. Between 80 and 99, staying large is a choice, not a requirement |
| "We have 40 participants, so we never need an audit" | **NOT ALWAYS** - Check the 95% qualifying asset / bonding test |
| "Our new plan started July 1 with 200 employees, no audit" | **WRONG** - Count at year-end. If 100+ have balances at 12/31, an audit is required. July 1 - December 31 is 6 months, so it **can be deferred** and combined with Year 2 |
| "Our plan started Oct 1, 150 employees, first year exempt" | **WRONG** - Can DEFER to Year 2, but audit still required (covers both years) |
| "First-year plans are exempt from audits" | **WRONG** - First-year plans use year-end count; audit required if 100+ |

### Still Unsure?

When in doubt:
1. Pull your prior year Form 5500
2. See whether it was filed as a large plan (Schedule H) or small plan (Schedule I or Form 5500-SF), and note line 6g(2), participants with balances at year-end
3. Count your current participants **with account balances** as of 1/1
4. For first-year plans, count participants with balances at **year-end**
5. Follow the decision tree above

---

## Participant Count Requirements

### Basic Threshold

A 401(k) plan generally requires an annual audit when it has **100 or more participants with account balances** at the beginning of the plan year (year-end for the first plan year), subject to the transition rule below.

### 2023 Regulatory Change - IMPORTANT

**Effective for plan years beginning January 1, 2023**, the DOL changed the participant counting methodology under 29 CFR 2520.103-1:

| Rule | Before 2023 | After 2023 |
|------|-------------|------------|
| Who to count | All **eligible** participants | Only participants **with account balances** |
| Zero-balance accounts | Counted | Not counted |
| Eligible but not enrolled | Counted | Not counted |
| Impact | Higher participant counts | Lower participant counts |

This change was made in anticipation of long-term part-time (LTPT) employee requirements under the SECURE Act and SECURE 2.0, which will make more employees eligible but may not result in contributions.

### Who Counts as a Participant (Post-2023)

**Include (Participants WITH Account Balances):**

| Category | Description |
|----------|-------------|
| Active with balance | Currently employed with account balance > $0 |
| Terminated with balance | Former employees with remaining account balance |
| Retired with balance | Retirees with remaining account balance |
| Deceased with benefits owed | Accounts pending distribution to beneficiaries |
| Participants on leave with balance | Those on leave with account balance > $0 |

**Exclude:**

| Category | Reason |
|----------|--------|
| Active without balance | No account balance to count (new 2023 rule) |
| Eligible not enrolled | No account balance (new 2023 rule) |
| Terminated with $0 | No account balance |
| Ineligible employees | Haven't met eligibility requirements |
| Beneficiaries | Count participant, not multiple beneficiaries |
| Former participants paid out | Received full distribution, $0 balance |

### Counting Date

**For Existing Plans:**
- Count is as of **first day of plan year**
- For calendar year: January 1
- For fiscal year: First day of fiscal year
- Count determines entire year's requirement

**For First Plan Year:**
- Count is as of **last day of the plan year** (since no participants have balances at the beginning of a new plan)
- See [First Plan Year Rules](#first-plan-year-rules---critical-distinction) for details

### Voluntary Audit Exception

Even if under 100 participants, plan may voluntarily:
- Have audit performed
- Attach to Form 5500
- File as large plan

---

<a id="100120-participant-rule-details"></a>

## 80-120 Participant Rule Details

### Purpose

The 80-120 rule (some advisers call it the "100/120 rule", after the two numbers that usually decide the outcome) provides administrative relief for plans near the 100-participant threshold, preventing audit status from fluctuating year to year.

**Important clarification:** The regulation covers plans with 80 to 120 participants, but the thresholds that decide whether an audit is needed are **100** and **120**.

### How It Works

#### Scenario 1: Small Plan Growing

```
Prior Year: 95 participants (small plan, no audit)
Current Year: 110 participants

110 is between 100 and 120
Prior year filed as small plan
→ May continue filing as small plan (NO AUDIT if waiver conditions met)

Current Year: 125 participants
Now exceeds 120
→ Must file as large plan (AUDIT REQUIRED)
```

#### Scenario 2: Large Plan Shrinking

```
Prior Year: 105 participants (large plan, audit required)
Current Year: 95 participants

95 is UNDER 100
Prior year filed as large plan
→ Can file as small plan (NO AUDIT if waiver conditions met)

Note: Whether 95, 85, 75, or 50—any count under 100
allows the large plan to drop to small plan status.
At 80-99 it may instead elect to stay large (audited).
```

### Decision Matrix

| Prior Year Status | Current Count | Required Action |
|------------------|---------------|-----------------|
| Small plan | Under 121 | Small plan (no audit) |
| Small plan | 121 or more | Large plan (audit required) |
| Large plan | 80-99 | May become small (no audit) or elect to stay large |
| Large plan | Under 80 | Small plan (no audit) |
| Large plan | 100 or more | Large plan (audit required) |

"No audit" assumes the [small-plan waiver conditions](#small-plan-audit-waiver-conditions) are met.

**Key insight:** Two thresholds decide the audit question:
- **100** = Point where large plans can drop to small
- **121** = Point where small plans must become large

### First Year Plans

**First-year plans follow DIFFERENT rules than existing plans:**

| Rule | Existing Plans | First-Year Plans |
|------|----------------|------------------|
| Count timing | Beginning of year | **End of year** |
| Why | Prior year baseline exists | No participants at beginning of new plan |
| Audit trigger | 100+ at BOY | 100+ at EOY |

**Short Plan Year Deferral (29 CFR 2520.104-50):**
- If the first plan year is **7 months or less**, the audit can be **deferred** to Year 2
- The Year 2 audit will cover **both** plan years
- This is a deferral, NOT an exemption—audit is still required

**Examples:**

| Effective Date | Plan Year End | Plan Year Length | 100+ at EOY? | Result |
|----------------|---------------|------------------|--------------|--------|
| January 1, 2025 | December 31, 2025 | 12 months | Yes | Audit required for 2025 |
| January 1, 2025 | December 31, 2025 | 12 months | No | No audit required |
| July 1, 2025 | December 31, 2025 | 6 months | Yes | Can defer audit to 2026 (covers both years) |
| July 1, 2025 | December 31, 2025 | 6 months | No | No audit required |
| September 1, 2025 | December 31, 2025 | 4 months | Yes | Can defer audit to 2026 (covers both years) |

### Documentation

Maintain records showing:
- Beginning of year participant count (with account balances)
- End of year participant count (for first plan year)
- Methodology for counting (participants with balances, per 2023 rules)
- Categories included/excluded
- Support for 80-120 election
- Short plan year deferral election (if applicable)

---

## DOL Requirements

### Regulatory Authority

The Department of Labor regulates 401(k) audits under:
- ERISA Title I
- 29 CFR Part 2520

### Key Regulations

#### 29 CFR 2520.103-1: Contents of Annual Report

Specifies required content:
- Financial statements
- Schedules
- Auditor's report
- Administrator's certification

#### 29 CFR 2520.103-1(b)(5): Accountant's Report

Requirements for the audit report:
- Opinion on financial statements
- GAAS compliance
- Independence
- Professional qualifications

#### 29 CFR 2520.103-8: Limited Scope Audit (ERISA Section 103(a)(3)(C))

Permits reliance on certification:
- From bank, trust company, or insurance carrier
- For investment information
- Certified as complete and accurate under 29 CFR 2520.103-5

#### 29 CFR 2520.104-50: Short Plan Years

Audit deferral:
- Applies when one of two consecutive plan years is 7 months or less
- First filing must include unaudited statements and an explanatory statement
- Second filing's audit covers both years

#### 29 CFR 2520.104a-5: Filing Deadline

- Annual report due by the last day of the 7th month after plan year-end
- 2½-month extension by filing Form 5558 by the original due date

### Form 5500 Attachments

Required audit attachments:
- Schedule H (Large Plan Financial Information)
- Schedule I (for small plans, not applicable to audited plans)
- Independent Auditor's Report
- Financial statements
- Required schedules

### DOL Enforcement

DOL may:
- Reject incomplete filings
- Request additional information
- Assess penalties for late or deficient filings: up to [$2,739 per day with no cap](https://www.govinfo.gov/content/pkg/FR-2026-05-27/pdf/2026-10456.pdf) (current as of December 2026). A missing or unacceptable audit report can make a filing deficient. The IRS penalty of $250 per day, up to $150,000, is separate
- Refer potential crimes for criminal investigation

---

## Auditor Qualifications

### Professional Requirements

#### Certified Public Accountant

Auditor must be:
- Licensed CPA (individual or firm)
- In good standing with state board
- Authorized to practice
- Properly registered (if required)

#### Competence

Per professional standards:
- Knowledge of ERISA and regulations
- Understanding of plan operations
- Experience with EBP audits
- Current on standards and guidance

### DOL Qualifications Criteria

Under ERISA Section 103(a)(3)(A):
- Independence
- Public accounting license
- Technical competence

### Peer Review Requirement

ERISA itself does not require peer review. AICPA membership and most state licensing rules do for firms that perform audits:
- Participate in AICPA peer review program
- Undergo review at least every 3 years
- Maintain acceptable rating
- Make results available

### EBPAQC Membership

The AICPA [Employee Benefit Plan Audit Quality Center](https://www.aicpa-cima.com/topic/employee-benefit-plans):
- Voluntary membership available
- Demonstrates commitment to quality
- Access to additional resources
- Not required but recommended

### Verifying Auditor Qualifications

Plan sponsors should verify:
- Current CPA license
- Peer review results
- EBP experience
- Client references
- EBPAQC membership

---

## Independence Requirements

### DOL Independence Rule

ERISA section 103(a)(3)(A) requires an "independent" accountant. DOL [Interpretive Bulletin 2022-01](https://www.federalregister.gov/documents/2022/09/06/2022-18898/interpretive-bulletin-relating-to-the-independence-of-employee-benefit-plan-accountants) (29 CFR 2509.2022-01) explains how DOL reads that. It is separate from, and in places stricter than, the AICPA rules. For example, an accountant is not independent if the accountant or firm **maintains financial records for the plan**, or holds a direct or material indirect financial interest in the plan or plan sponsor during the covered periods. Both sets of rules must be met. If independence is impaired, a new audit may be needed.

### AICPA Independence Rules

Auditors must be independent in fact and appearance:

#### Prohibited Relationships

| Relationship | Impact |
|--------------|--------|
| Financial interest in plan | Impairs independence |
| Family member is participant | May impair if material |
| Employment with plan sponsor | Impairs independence |
| Business relationship | May impair |
| Contingent fee arrangement | Prohibited |

#### Permitted Activities

| Activity | Status |
|----------|--------|
| Participant in another plan of same sponsor | Generally permitted |
| Prior employment (with cooling period) | Permitted |
| Providing other services (with safeguards) | May be permitted |

### Prohibited Non-Audit Services

The auditor cannot:
- Maintain the plan's financial records (DOL rule)
- Perform management functions or make management decisions
- Act as plan fiduciary, trustee, custodian or investment adviser with discretion over plan assets

These services raise independence threats and need analysis and safeguards before they are accepted, and may be prohibited:
- Preparing financial statements or bookkeeping for the sponsor
- Financial information systems design
- Appraisal or valuation services
- Internal audit assistance
- Recordkeeping or third-party administration for the plan

Plans that file Form 11-K must also meet SEC and PCAOB independence rules, which prohibit more services outright.

### Independence Threats

| Threat Type | Example |
|-------------|---------|
| Self-interest | Financial stake in outcome |
| Self-review | Auditing own work |
| Advocacy | Promoting client's position |
| Familiarity | Close relationship with client |
| Intimidation | Being threatened by client |

### Documentation

Auditors must:
- Document independence assessment
- Obtain management representation
- Evaluate throughout engagement
- Monitor firm-wide compliance

---

## Engagement Requirements

### Engagement Letter

Must be in writing and include:

#### Required Elements

1. **Scope of services**
   - Financial statement audit
   - Limited or full scope
   - Period covered

2. **Responsibilities**
   - Management responsibilities
   - Auditor responsibilities
   - Governance responsibilities

3. **Limitations**
   - Not designed to detect all fraud
   - Inherent limitations of audit
   - Sample-based testing

4. **Deliverables**
   - Audit report
   - Management letter (if applicable)
   - Communication requirements

5. **Fees and timing**
   - Fee arrangement
   - Billing terms
   - Expected timeline

6. **Other terms**
   - Access to records
   - Client assistance
   - Working paper retention

### SAS 136 Requirements

Under SAS 136 (effective for periods ending on or after December 15, 2021):

#### New Engagement Letter Elements

Management acknowledges responsibility for:
- Maintaining a current plan instrument, including all amendments
- Administering the plan and determining that transactions conform to its provisions
- Keeping sufficient records to determine benefits due to each participant
- Giving the auditor a substantially complete draft Form 5500 before the report is dated

#### Enhanced Responsibilities

When electing an ERISA section 103(a)(3)(C) audit, management is responsible for determining that:
- The election is permissible
- The certifying institution is qualified
- The certification meets 29 CFR 2520.103-5
- The certified information is properly measured, presented and disclosed

### Engagement Quality

Auditors must have:
- Appropriate competence
- Adequate resources
- Proper supervision
- Quality control procedures

---

## Documentation Requirements

### Audit Working Papers

#### Purpose

Working papers:
- Document audit procedures
- Support conclusions reached
- Provide evidence of work
- Enable review and supervision

#### Required Documentation

| Area | Documentation |
|------|---------------|
| Planning | Risk assessment, materiality, scope |
| Understanding | Internal controls, procedures |
| Testing | Samples, results, conclusions |
| Findings | Issues identified, resolution |
| Conclusions | Basis for opinion |
| Communications | Correspondence, meetings |

#### Retention

Working papers must be retained:
- At least 5 years from the report release date under AICPA standards (AU-C 230)
- Longer if required by firm policy, state board, or PCAOB rules (7 years for Form 11-K audits)
- Available to the DOL on request (ERISA plan sponsors keep their own supporting records at least 6 years under ERISA section 107)
- Secure storage required

### Client Documentation

Plans should maintain:

#### Permanent File Items

| Document | Purpose |
|----------|---------|
| Plan document | Governing rules |
| Trust agreement | Asset holding |
| Summary Plan Description | Participant communication |
| Amendments | Plan changes |
| IRS determination letter | Qualified status |
| Service agreements | Provider relationships |
| Investment policy | Investment guidelines |

#### Annual File Items

| Document | Purpose |
|----------|---------|
| Trust statements | Investment verification |
| Contribution records | Deposit evidence |
| Distribution records | Benefit payments |
| Participant data | Census information |
| Loan documentation | Loan compliance |
| Testing results | Nondiscrimination |
| Meeting minutes | Fiduciary decisions |

---

## Reporting Requirements

### Auditor's Report

#### Report Elements

1. **Title**: Must include "independent"
2. **Addressee**: Usually plan administrator
3. **Opinion**: On financial statements
4. **Basis for opinion**: Standards followed
5. **Responsibilities**: Management and auditor
6. **Auditor's signature**: Firm (individual name only if required by state law or regulation)
7. **Date**: Date of report
8. **Location**: City and state

#### Opinion Types

| Opinion | Meaning |
|---------|---------|
| Unmodified | Fair presentation |
| Qualified | Except for specific issue |
| Adverse | Not fairly presented |
| Disclaimer | Cannot express opinion |

#### Limited Scope Audit Report

Under AU-C 703 (SAS 136), an ERISA section 103(a)(3)(C) report has:
- A section describing the scope and nature of the audit
- Reference to the certified information and the certifying institution
- An opinion that non-certified amounts and disclosures are fairly presented
- An opinion that certified information agrees to, or is derived from, the certification
- **No** disclaimer of opinion

See [Audit Reports](401k-audit-reports.md#limited-scope-audit-reports).

### Financial Statements

#### Required Statements

1. **Statement of Net Assets Available for Benefits**
   - Assets by category
   - Liabilities
   - Net assets

2. **Statement of Changes in Net Assets**
   - Contributions
   - Investment income
   - Benefits paid
   - Administrative expenses
   - Net change

#### Required Schedules

| Schedule | When Required |
|----------|---------------|
| Schedule of Assets (Held at End of Year) | Always for large plans (unless all assets are in a master trust or similar reporting entity) |
| Schedule of Assets (Acquired and Disposed Within Year) | If applicable |
| Schedule of Reportable Transactions | If 5% threshold met; participant-directed transactions generally excluded |
| Schedule of Delinquent Participant Contributions | If late deposits |
| Schedule of Nonexempt Transactions | If prohibited transactions |

### Form 5500 Integration

Auditor's report must be attached:
- As IQPA (Independent Qualified Public Accountant)
- With schedules
- Before filing deadline
- Consistent with Form 5500 data

### Communication Requirements

#### To Governance (Committee)

Auditors must communicate:
- Significant audit findings
- Difficulties encountered
- Disagreements with management
- Material weaknesses
- Significant deficiencies

#### To DOL

GAAS and ERISA do not set up routine direct reporting by the auditor to the DOL. Issues reach the DOL through the Form 5500, the audit report and the supplemental schedules filed by the plan administrator. If an auditor finds suspected fraud or illegal acts, or management will not correct a filing, the auditor should consider legal advice on any further duty and on withdrawal.

---

## Special Situations

### Change of Auditor

When changing auditors:
- Communicate with predecessor
- Review prior work papers
- Assess opening balances
- Document transition

### Multiemployer Plans

Special considerations:
- Larger scope typically
- Collective bargaining considerations
- Multiple employer coordination
- Different filing requirements

### Governmental Plans

Subject to:
- Exempt from ERISA Title I, so no ERISA audit or Form 5500 requirement
- State or local law may require an audit, sometimes under Government Auditing Standards

### New Plans

First audit considerations:
- No comparative prior year
- Opening balance verification
- Initial system review
- Document procedures

---

## Regulatory References

### DOL Regulations (Code of Federal Regulations)

- **[29 CFR 2520.104-46](https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XXV/subchapter-C/part-2520/section-2520.104-46)** - Waiver of examination for plans with fewer than 100 participants
- **[29 CFR 2520.104-50](https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XXV/subchapter-C/part-2520/section-2520.104-50)** - Short plan years, deferral of accountant's examination
- **[29 CFR 2520.103-1](https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XXV/subchapter-C/part-2520/subpart-C/section-2520.103-1)** - Contents of the annual report (participant count methodology)

### IRS Guidance

- **[IRS Notice 2026-66](https://www.irs.gov/pub/irs-drop/n-26-66.pdf)** - 2027 retirement plan contribution limits
- **[IRS Notice 2025-67](https://www.irs.gov/pub/irs-drop/n-25-67.pdf)** - 2026 retirement plan contribution limits
- **[IRS Notice 2024-80](https://www.irs.gov/pub/irs-drop/n-24-80.pdf)** - 2025 retirement plan contribution limits
- **[IRS Retirement Topics - 401(k) Contribution Limits](https://www.irs.gov/retirement-plans/plan-participant-employee/retirement-topics-401k-and-profit-sharing-plan-contribution-limits)**

### Additional Resources

- [DOL Form 5500 Series Instructions](https://www.dol.gov/agencies/ebsa/employers-and-advisers/plan-administration-and-compliance/reporting-and-filing/form-5500)
- [AICPA Employee Benefit Plan Audit Quality Center](https://www.aicpa-cima.com/topic/employee-benefit-plans)

---

## Related Resources

- [Audit Overview](401k-audit-overview.md)
- [Audit Preparation](401k-audit-preparation.md)
- [Audit Process & Procedures](401k-audit-process.md)
- [Audit Reports](401k-audit-reports.md)
- [Choosing an Auditor](401k-choosing-an-auditor.md)

---

*Last Updated: December 2026*

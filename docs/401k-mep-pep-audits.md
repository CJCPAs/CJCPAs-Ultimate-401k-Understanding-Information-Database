# Multiple Employer Plans (MEPs) and Pooled Employer Plans (PEPs) Audit Guide

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

A guide to understanding and auditing Multiple Employer Plans (MEPs) and Pooled Employer Plans (PEPs), including the unique audit considerations, regulatory requirements, and practical procedures for these increasingly popular plan structures.

---

## Table of Contents

1. [Overview of MEPs and PEPs](#overview-of-meps-and-peps)
2. [Types of Multiple Employer Arrangements](#types-of-multiple-employer-arrangements)
3. [Regulatory Framework](#regulatory-framework)
4. [Audit Requirements](#audit-requirements)
5. [Planning Considerations](#planning-considerations)
6. [Unique Audit Procedures](#unique-audit-procedures)
7. [Pooled Plan Provider (PPP) Responsibilities](#pooled-plan-provider-ppp-responsibilities)
8. [Financial Statement Presentation](#financial-statement-presentation)
9. [Form 5500 Reporting](#form-5500-reporting)
10. [Common Issues and Challenges](#common-issues-and-challenges)
11. [MEP/PEP Audit Program](#meppep-audit-program)

---

## Overview of MEPs and PEPs

### What Are Multiple Employer Plans?

Multiple Employer Plans (MEPs) are retirement plans that cover employees of two or more unrelated employers. Unlike single employer plans, MEPs allow multiple businesses to participate in a single plan, potentially reducing costs and administrative burdens.

### What Are Pooled Employer Plans?

Pooled Employer Plans (PEPs) are a specific type of MEP created by the SECURE Act of 2019. PEPs are administered by a Pooled Plan Provider (PPP) and allow unrelated employers to participate in a single plan without requiring a common connection or "nexus."

### Key Differences

| Feature | Traditional MEP | Association MEP | PEP |
|---------|----------------|-----------------|-----|
| Common nexus required | Yes, for single-plan treatment under ERISA | Yes (same industry/geography) | No |
| One bad apple (unified plan) rule | Relief available under IRC 413(e) if conditions met | Relief available under IRC 413(e) if conditions met | Relief available under IRC 413(e) if conditions met |
| Pooled Plan Provider | Not required | Not required | Required |
| Available since | Pre-SECURE | 2019 (DOL rule) | 2021 (SECURE Act) |
| Audit requirement | Plan-level | Plan-level | Plan-level |
| Form 5500 filing | Single filing | Single filing | Single filing |

### Historical Context

| Year | Development |
|------|-------------|
| Pre-2019 | DOL treated a MEP as a single plan only if the employers shared a genuine common interest and controlled the plan |
| 2019 | DOL issued rule allowing "Association Retirement Plans" (ARPs) |
| 2019 | SECURE Act created PEPs |
| 2021 | PEPs became available (January 1) |
| 2022 | SECURE 2.0 expanded and clarified PEP rules, including 403(b) plans |
| 2023 | Schedule MEP added to the Form 5500 series |

---

## Types of Multiple Employer Arrangements

### 1. Traditional Multiple Employer Plans

**Definition:** Plans covering employees of two or more employers that are **not** under common control but share a genuine common interest unrelated to the plan, and that control the plan in form and substance (IRC 413(c); 29 CFR 2510.3-55).

**Characteristics:**
- Employers are unrelated for tax purposes but linked by a common interest (e.g., franchise, supplier, or partial common ownership below controlled-group levels)
- Single plan document
- Single trust
- Unified administration
- "One bad apple" risk, with relief under IRC 413(e) (see below)

**Example:** Several companies with overlapping but minority ownership, and a shared business relationship, sponsor one 401(k).

**Not a MEP:** A parent company's plan covering employees of its controlled-group subsidiaries. A controlled group or affiliated service group is treated as one employer (IRC 414(b), (c), (m)), so that is a single-employer plan.

### 2. Association Retirement Plans (ARPs)

**Definition:** MEPs sponsored by bona fide employer groups or associations.

**Requirements:**
- Association must be a bona fide organization
- Employers must share a common interest (industry, geography)
- Employers must exercise control over the plan
- Association's primary purpose cannot be offering benefits

**Examples:**
- Industry trade association plan (construction industry association)
- Geographic chamber of commerce plan
- Professional association plan (medical practices)

### 3. Pooled Employer Plans (PEPs)

**Definition:** Defined contribution plans established and maintained by a Pooled Plan Provider that allows unrelated employers to participate.

**Key Requirements:**
- Must be administered by a registered PPP
- PPP must be named fiduciary
- PPP must register with DOL and Treasury (Form PR) before starting operations
- No common nexus required between employers
- "One bad apple" relief depends on the plan document containing, and the PPP following, the IRC 413(e) procedures

**Structure:**
```
                    ┌─────────────────────┐
                    │  Pooled Plan        │
                    │  Provider (PPP)     │
                    │  - Named Fiduciary  │
                    │  - Plan Admin       │
                    └─────────┬───────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
   ┌────▼────┐          ┌────▼────┐          ┌────▼────┐
   │Employer │          │Employer │          │Employer │
   │    A    │          │    B    │          │    C    │
   │(adopting│          │(adopting│          │(adopting│
   │employer)│          │employer)│          │employer)│
   └─────────┘          └─────────┘          └─────────┘
```

### 4. Professional Employer Organization (PEO) Plans

**Definition:** Plans maintained by PEOs for worksite employees of client companies.

**Considerations:**
- Co-employment relationship
- May or may not qualify as MEP
- Special DOL guidance applies
- Not the same as a PEP

---

## Regulatory Framework

### ERISA Requirements

| Requirement | MEP | PEP |
|-------------|-----|-----|
| ERISA coverage | Yes | Yes |
| Fiduciary duties | Apply | Apply (PPP is named fiduciary) |
| Reporting (Form 5500) | Single plan filing | Single plan filing |
| Audit requirement | Same as single employer | Same as single employer |
| Bonding | Required (max $500,000; $1,000,000 if employer securities) | Required (max $1,000,000; [FAB 2008-04](https://www.dol.gov/agencies/ebsa/employers-and-advisers/guidance/field-assistance-bulletins/2008-04)) |
| Prohibited transactions | Apply | Apply |

### IRC Requirements

| Requirement | MEP | PEP |
|-------------|-----|-----|
| Qualification under 401(a) | Required | Required |
| Nondiscrimination testing | Per employer | Per employer |
| 415 limits | Per participant, combining **all** participating employers | Same |
| 401(a)(17) compensation limit | Per employer | Per employer |
| ADP/ACP testing | Per employer | Per employer |
| Coverage testing | Per employer | Per employer |
| Top-heavy testing | Per employer | Per employer |
| Eligibility and vesting service | Counts service with all participating employers | Same |

"Employer" here means each participating employer together with its controlled group. Sources: [IRS IRM 7.11.7, Multiple Employer Plans](https://www.irs.gov/irm/part7/irm_07-011-007); IRC 413(c); Treas. Reg. 1.413-2, 1.415(a)-1(e), 1.401(a)(17)-1(b). The regulation texts could not be opened when this table was last updated, so confirm the 415 and 401(a)(17) rows in the current regulations before relying on them.

### DOL Guidance

**Key DOL Guidance:**
- 29 CFR 2510.3-55: Definition of employer, association retirement plans and other MEPs
- 29 CFR 2510.3-44: Registration requirements for PPPs (Form PR)
- Field Assistance Bulletin 2019-01: past, time-limited penalty relief for MEP Form 5500 filings that lacked participating-employer information. It is not ongoing relief

### One Bad Apple Rule

**Traditional Rule (MEPs):**
If one participating employer fails to satisfy qualification requirements, the entire plan could be disqualified.

**Statutory Relief (IRC 413(e), added by SECURE Act Section 101):**
Available to PEPs **and** to defined contribution MEPs whose employers share a common interest. If the plan terms and procedures meet the statute, one employer's failure does not disqualify the plan for the others:
- The plan document must provide for spinning off or otherwise removing the noncompliant employer's portion, to a plan or IRAs, unless the IRS finds that is not in participants' best interest
- The noncompliant employer is responsible for its own failure
- Relief is not automatic. Read the plan document and confirm the procedures were followed

The IRS [proposed regulations in March 2022](https://www.govinfo.gov/content/pkg/FR-2022-03-28/pdf/2022-06005.pdf) with detailed notice and spin-off steps. No final rule was found as of December 2026. Check for updates.

---

## Audit Requirements

### When Is an Audit Required?

The audit requirement for MEPs and PEPs follows the same rules as single employer plans:

| Participants with balances at beginning of plan year | Audit Requirement |
|-----------|-------------------|
| Under 100 | Usually none, **if** the small-plan audit waiver conditions are met ([29 CFR 2520.104-46](https://www.law.cornell.edu/cfr/text/29/2520.104-46): qualifying assets or extra bonding, plus disclosures) |
| 100-120 | Depends on last year's filing category (80-120 rule below) |
| Over 120 | Audit required |

**Important:** The participant count is for the entire MEP/PEP, not per employer.

**2023 Rule Change:** Effective for plan years beginning January 1, 2023, count only participants **with account balances**, not all "eligible" participants. Count at the beginning of the plan year (for a plan's first year, at year-end).

**No special MEP exemption found:** The SECURE Act let DOL create simplified reporting for some MEPs with fewer than 1,000 participants and no employer with 100 or more. No rule putting that into effect was found as of December 2026, so do not assume an exemption.

### Counting Participants

For MEPs and PEPs, count all participants **with account balances** across all participating employers:

```
Employer A participants with balances:    45
Employer B participants with balances:    35
Employer C participants with balances:    55
                                        -----
Total participants with balances:        135 → Audit required
```

### 80-120 Rule Application

Under the 80-120 rule ([29 CFR 2520.103-1(d)](https://www.law.cornell.edu/cfr/text/29/2520.103-1)), a plan with 80 to 120 participants at the beginning of the year may elect to file in the same category (large or small) as last year.

| If Last Year Was Filed As: | And This Year Participants Are: | Audit Requirement |
|-------------------|---------------------------------|-------------------|
| Large plan (audit) | 100 or more | Audit required |
| Large plan (audit) | 80 to 99 | Small by count; may elect to stay large (then the audit is required) |
| Large plan (audit) | Under 80 | Small plan |
| Small plan (no audit) | 120 or fewer | May stay small |
| Small plan (no audit) | 121 or more | Audit required |

Small-plan status avoids the audit only if the waiver conditions above are also met.

### Limited Scope vs. Full Scope

MEPs and PEPs can elect an ERISA Section 103(a)(3)(C) audit (formerly "limited scope") if:
- A qualifying institution holds the assets
- A proper certification is obtained
- The certification covers all employers' assets (any uncertified assets are fully audited)

---

## Planning Considerations

### Understanding the Plan Structure

| Area | Questions to Address |
|------|---------------------|
| Plan Type | MEP, Association MEP, or PEP? |
| Governance | Who is the plan sponsor? Plan administrator? |
| Employers | How many participating employers? |
| PPP (if PEP) | Who is the PPP? Are they registered? |
| Service Providers | Who handles recordkeeping, custody, TPA functions? |
| Contributions | Are contribution formulas uniform or employer-specific? |
| Investments | Common investment menu or employer-specific? |

### Risk Assessment Considerations

| Risk Factor | Higher Risk Indicators |
|-------------|----------------------|
| Number of employers | Many employers with high turnover |
| Employer diversity | Varied industries, sizes, locations |
| Contribution complexity | Multiple formulas, employer-specific |
| Data integration | Multiple payroll systems, manual processes |
| PPP experience | New PPP, limited track record |
| Growth rate | Rapid addition of new employers |
| Employer withdrawals | High turnover of participating employers |

### Materiality Considerations

**Plan-Level Materiality:**
Calculate materiality based on total plan assets, not per employer.

**Employer-Level Considerations:**
- Consider if employer-level testing is appropriate
- Identify employers that are individually significant
- Consider disaggregated approach for certain procedures

### Planning Documentation

Document in your planning memo:
- [ ] Plan structure (MEP type or PEP)
- [ ] List of all participating employers
- [ ] Participant count by employer
- [ ] Contribution formulas by employer
- [ ] Investment structure
- [ ] PPP information (if PEP)
- [ ] Key service provider relationships
- [ ] Changes in participating employers during year
- [ ] Prior year issues or findings

---

## Unique Audit Procedures

### PPP Registration Verification (PEPs Only)

| Step | Procedure | W/P Ref |
|------|-----------|---------|
| 1 | Obtain PPP registration documentation | ___ |
| 2 | Verify PPP is registered with DOL | ___ |
| 3 | Verify PPP acknowledgment of fiduciary status | ___ |
| 4 | Review PPP's administrative capabilities | ___ |
| 5 | Evaluate PPP's fiduciary oversight | ___ |

**Checking Registration:**
PPPs register on [Form PR](https://www.dol.gov/sites/dolgov/files/EBSA/employers-and-advisers/plan-administration-and-compliance/reporting-and-filing/form-pr/form.pdf). Obtain the filing and its acknowledgment ID from the PPP and compare it with Schedule MEP and with DOL's filing search, reached from the [EBSA reporting and filing page](https://www.dol.gov/agencies/ebsa/employers-and-advisers/plan-administration-and-compliance/reporting-and-filing).

### Participating Employer Procedures

| Step | Procedure | W/P Ref |
|------|-----------|---------|
| 1 | Obtain complete list of participating employers | ___ |
| 2 | Verify adoption agreements for each employer | ___ |
| 3 | Document employer-specific plan provisions | ___ |
| 4 | Identify employers added during the year | ___ |
| 5 | Identify employers withdrawn during the year | ___ |
| 6 | For withdrawals, verify proper asset distribution | ___ |
| 7 | Document employer-specific compensation definitions | ___ |
| 8 | Document employer-specific eligibility rules | ___ |

### Contribution Testing - Multi-Employer Considerations

| Step | Procedure | W/P Ref |
|------|-----------|---------|
| 1 | Understand contribution formula(s) by employer | ___ |
| 2 | Obtain contribution data by employer | ___ |
| 3 | Reconcile total contributions to trust | ___ |
| 4 | Select sample across multiple employers | ___ |
| 5 | Test contributions per employer's formula | ___ |
| 6 | Test timeliness of contributions by employer | ___ |
| 7 | Document any employers with contribution issues | ___ |

**Sampling Considerations:**
- Stratify sample by employer
- Ensure coverage of significant employers
- Consider employer-specific risk factors

### Compliance Testing - Multi-Employer Approach

| Test | Testing Approach |
|------|------------------|
| ADP/ACP | Tested separately for each employer ([IRM 7.11.7](https://www.irs.gov/irm/part7/irm_07-011-007)) |
| Coverage (410(b)) | Must be tested separately for each employer |
| Top-Heavy | Tested separately for each employer |
| 415 Limits | Applied per participant, combining annual additions from all participating employers |
| 401(a)(17) Compensation | Applied separately for each employer |

**Procedures:**

| Step | Procedure | W/P Ref |
|------|-----------|---------|
| 1 | Obtain compliance testing results | ___ |
| 2 | Confirm ADP/ACP was run separately for each employer (with its controlled group) | ___ |
| 3 | Review HCE/NHCE determination by employer | ___ |
| 4 | Review key employee determination by employer | ___ |
| 5 | Verify coverage testing by employer | ___ |
| 6 | Review top-heavy testing by employer | ___ |
| 7 | Verify 415 compliance per participant across all employers | ___ |
| 8 | Document any compliance failures and corrections | ___ |

### Employer Withdrawal Procedures

When an employer withdraws from a MEP/PEP:

| Step | Procedure | W/P Ref |
|------|-----------|---------|
| 1 | Identify all employer withdrawals during year | ___ |
| 2 | Obtain withdrawal documentation | ___ |
| 3 | Verify participant notification | ___ |
| 4 | Test proper calculation of distributable amounts | ___ |
| 5 | Verify assets transferred or distributed correctly | ___ |
| 6 | Confirm proper accounting treatment | ___ |
| 7 | Review for any prohibited transactions | ___ |

### New Employer Onboarding

| Step | Procedure | W/P Ref |
|------|-----------|---------|
| 1 | Identify all employers added during year | ___ |
| 2 | Obtain adoption agreements | ___ |
| 3 | Verify proper eligibility determination | ___ |
| 4 | Test initial contributions for accuracy | ___ |
| 5 | Verify proper participant enrollment | ___ |
| 6 | Test rollover contributions (if applicable) | ___ |

---

## Pooled Plan Provider (PPP) Responsibilities

### Required PPP Functions

Under the SECURE Act, a PPP must:

| Responsibility | Description |
|----------------|-------------|
| Named fiduciary | PPP is named fiduciary for the plan |
| Plan administrator | PPP is the plan administrator |
| Registration | Must register with DOL |
| Acknowledgment | Must acknowledge fiduciary status |
| Administrative duties | Responsible for plan administration |
| Investment selection | Responsibility for investment menu (may delegate) |

### PPP Registration Requirements

PPPs must file registration with DOL including:
- PPP identifying information
- Acknowledgment of fiduciary status
- Statement regarding administrative duties
- PEPs administered (reported by supplemental filing as each begins operating)

### Auditing PPP Functions

| Step | Procedure | W/P Ref |
|------|-----------|---------|
| 1 | Verify PPP registration status | ___ |
| 2 | Review PPP's fiduciary acknowledgment | ___ |
| 3 | Evaluate PPP's administrative capabilities | ___ |
| 4 | Review PPP's oversight of service providers | ___ |
| 5 | Evaluate PPP's investment selection process | ___ |
| 6 | Review PPP's procedures for employer onboarding | ___ |
| 7 | Review PPP's procedures for compliance monitoring | ___ |
| 8 | Evaluate PPP's procedures for "bad apple" employers | ___ |

### SOC 1 Reports

If the PPP or its service providers have SOC 1 reports:

| Step | Procedure | W/P Ref |
|------|-----------|---------|
| 1 | Obtain SOC 1 reports for PPP | ___ |
| 2 | Obtain SOC 1 reports for recordkeeper | ___ |
| 3 | Obtain SOC 1 reports for custodian | ___ |
| 4 | Evaluate report period coverage | ___ |
| 5 | Review auditor's opinion | ___ |
| 6 | Evaluate relevant control objectives | ___ |
| 7 | Review and test CUECs | ___ |
| 8 | Document any exceptions noted | ___ |

---

## Financial Statement Presentation

### Statement of Net Assets Available for Benefits

The statement presents total plan assets without segregation by employer:

```
STATEMENT OF NET ASSETS AVAILABLE FOR BENEFITS
December 31, 20XX

Assets:
  Investments, at fair value:
    Mutual funds                               $XX,XXX,XXX
    Common/collective trusts                    XX,XXX,XXX
      Total investments                        XX,XXX,XXX

  Receivables:
    Employer contributions                         XXX,XXX
    Participant contributions                       XX,XXX
    Notes receivable from participants           X,XXX,XXX
      Total receivables                          X,XXX,XXX

    Total assets                               XX,XXX,XXX

Liabilities:
  Administrative expenses payable                   XX,XXX
    Total liabilities                               XX,XXX

Net assets available for benefits              $XX,XXX,XXX
```

### Statement of Changes in Net Assets

```
STATEMENT OF CHANGES IN NET ASSETS AVAILABLE FOR BENEFITS
Year Ended December 31, 20XX

Additions:
  Investment income:
    Net appreciation in fair value             $ X,XXX,XXX
    Dividends and interest                         XXX,XXX
      Total investment income                    X,XXX,XXX

  Contributions:
    Employer                                     X,XXX,XXX
    Participant                                  X,XXX,XXX
    Rollover                                       XXX,XXX
      Total contributions                        X,XXX,XXX

      Total additions                           XX,XXX,XXX

Deductions:
  Benefits paid to participants                  X,XXX,XXX
  Administrative expenses                           XX,XXX
      Total deductions                           X,XXX,XXX

Net increase                                     X,XXX,XXX

Net assets available for benefits:
  Beginning of year                             XX,XXX,XXX
  End of year                                  $XX,XXX,XXX
```

### Required Note Disclosures

In addition to standard disclosures, MEP/PEP financial statements should include:

#### Plan Description Note

Include disclosure of:
- Multiple employer/pooled employer nature
- Number of participating employers
- PPP information (for PEPs)
- Material employer-specific provisions

**Example Disclosure:**

> **Description of Plan**
>
> The XYZ Pooled Employer Plan (the "Plan") is a pooled employer plan as defined by the SECURE Act. The Plan is administered by ABC Pooled Plan Provider, LLC (the "PPP"), which serves as the named fiduciary and plan administrator. As of December 31, 20XX, 47 unrelated employers participate in the Plan, covering approximately 3,200 participants.
>
> Each participating employer has executed an adoption agreement specifying employer-specific provisions, including the contribution formula and eligibility requirements. Common provisions across all employers include...

#### Employer-Specific Information (If Material)

If specific employers represent a significant portion of plan assets:

> Employer contributions by the five largest participating employers represented approximately XX% of total employer contributions for the year.

### Supplemental Schedules

**Schedule of Assets (Held at End of Year):**
- Presented at plan level (not by employer)
- Party-in-interest investments marked with asterisk
- Include loans to participants

**Schedule of Delinquent Contributions:**
- List late contributions by employer
- Use the DOL column format: not corrected, corrected outside VFCP, pending in VFCP, fully corrected under VFCP
- Keep withholding and deposit dates in the workpapers

---

## Form 5500 Reporting

### Filing Requirements

| Item | MEP | PEP |
|------|-----|-----|
| Who files | Plan administrator | PPP (as plan administrator) |
| Filing type | Single Form 5500 | Single Form 5500 |
| Plan number | Single plan number | Single plan number |
| Employer listing | Required on Schedule MEP | Required on Schedule MEP |

### Key Form 5500 Lines

**Part I - Annual Report Identification:**
- Line A: check the "multiple-employer plan" box (a PEP is reported as a type of multiple-employer plan and identified as a PEP on Schedule MEP)

**Part II - Basic Plan Information:**
- Line 1: plan name, three-digit plan number, effective date
- Line 2: plan sponsor name and EIN (the PPP, for a PEP)
- Line 3: plan administrator (the PPP, for a PEP)
- Lines 5 and 6: participant counts for all employers combined, including line 6g(1) (balances at beginning of year) and 6g(2) (balances at end of year)

**Schedule MEP (all multiple-employer pension plans, including PEPs, association plans and PEO plans):**
- Added starting with 2023 plan-year forms; also attached to Form 5500-SF filings
- Each participating employer's name and EIN
- Each employer's share of total contributions and its aggregate account balances
- For PEPs only, Part III: PPP questions, including the Form PR filing identifier

Source: [2025 Schedule MEP](https://www.dol.gov/sites/dolgov/files/ebsa/employers-and-advisers/plan-administration-and-compliance/reporting-and-filing/form-5500/2025-schedule-mep.pdf) and [2025 Form 5500 instructions](https://www.dol.gov/sites/dolgov/files/EBSA/employers-and-advisers/plan-administration-and-compliance/reporting-and-filing/form-5500/2025-instructions.pdf). Check the form for the year being filed.

### Reconciliation to Financial Statements

| Form 5500 Line | Financial Statement Line | Notes |
|---------------|-------------------------|-------|
| Schedule H line 1l, column (a) - Net assets BOY | Net assets BOY | Should agree or be reconciled |
| Schedule H line 1l, column (b) - Net assets EOY | Net assets EOY | Should agree or be reconciled |
| Schedule H Line 4i | Schedule of Assets | Should agree |
| Schedule MEP | N/A (employer detail) | No F/S equivalent; compare totals to plan totals |

---

## Common Issues and Challenges

### Issue 1: Late Contributions by Individual Employers

**Challenge:** Different employers remit contributions at different times; some may be late.

**Audit Considerations:**
- Track contribution timing by employer
- Document late remittances by employer
- Consider if individual employer's late contributions are material to the plan
- Ensure proper disclosure in Schedule of Delinquent Contributions

**Resolution:**
- Report on Schedule of Delinquent Contributions
- Consider implications for prohibited transaction reporting
- Evaluate need for lost earnings correction

### Issue 2: Employer Withdrawal Mid-Year

**Challenge:** An employer withdraws from the MEP/PEP during the audit year.

**Audit Considerations:**
- Verify proper notice to participants
- Test asset distribution calculations
- Verify no assets were commingled after withdrawal
- Consider audit scope for withdrawn employer period

**Procedures:**
1. Obtain withdrawal documentation
2. Verify participant notifications
3. Test final account balance calculations
4. Trace asset distributions
5. Verify proper Form 5500 reporting

### Issue 3: Varied Contribution Formulas

**Challenge:** Each employer has different contribution formulas making testing complex.

**Audit Considerations:**
- Document each employer's formula
- Stratify sample by formula type
- Test calculations per applicable formula
- Consider automated testing vs. manual

**Approach:**
```
Employer A: 100% match on first 3% deferred
Employer B: 50% match on first 6% deferred
Employer C: 3% safe harbor non-elective

Testing must verify correct formula applied to correct employer's participants
```

### Issue 4: Allocation of Administrative Expenses

**Challenge:** How expenses are allocated among employers affects fairness.

**Audit Considerations:**
- Understand expense allocation methodology
- Evaluate reasonableness of allocation
- Test allocation calculations
- Consider prohibited transaction implications

**Common Allocation Methods:**
| Method | Description | Considerations |
|--------|-------------|----------------|
| Per capita | Equal per participant | Simple but may disadvantage small employers |
| Pro rata (assets) | Based on employer's % of assets | Benefits smaller employers |
| Per employer | Flat fee per employer | Disadvantages smaller employers |
| Usage-based | Based on transactions/services | Complex to administer |

### Issue 5: Compliance Testing Complexity

**Challenge:** Most tests are per employer, but 415 and service counting look across all employers.

**Audit Considerations:**
- Understand which approach is used for each test
- Verify approach is consistent with plan document
- Test HCE/NHCE classification by employer
- Ensure failed tests are properly corrected

**Testing Matrix:**

| Test | Testing Level | Notes |
|------|--------------|-------|
| ADP/ACP | Per employer | Required |
| Coverage (410(b)) | Per employer | Required |
| Top-Heavy | Per employer | Required |
| 415 Limits | Per participant, all employers combined | Required |
| 401(a)(17) | Per employer | Required |

### Issue 6: Data Integration Issues

**Challenge:** Multiple employers use different payroll systems.

**Audit Considerations:**
- Understand data flow from each employer
- Identify reconciliation controls
- Test data accuracy across systems
- Consider increased substantive testing

**Procedures:**
1. Understand data feeds from each payroll system
2. Test reconciliation of contributions
3. Test accuracy of census data
4. Evaluate data integrity controls

### Issue 7: One Bad Apple Situations (MEPs)

**Challenge:** One employer's compliance failure could affect the entire plan.

**Audit Considerations:**
- Identify any compliance failures by employer
- Evaluate corrective action taken
- Consider impact on plan qualification
- Document in management letter

**Statutory Relief:**
IRC 413(e) can protect the other employers in a PEP or a common-interest MEP if the plan document has the required terms and they are followed:
- The noncompliant employer's portion is spun off or otherwise removed
- Other employers are not affected
- Noncompliant employer bears consequences alone

---

## MEP/PEP Audit Program

### Pre-Engagement Phase

| Step | Procedure | Done By | Date | W/P Ref |
|------|-----------|---------|------|---------|
| 1 | Determine plan type (MEP, ARP, or PEP) | ___ | ___ | ___ |
| 2 | Identify PPP (if PEP) | ___ | ___ | ___ |
| 3 | Obtain list of participating employers | ___ | ___ | ___ |
| 4 | Calculate total participant count | ___ | ___ | ___ |
| 5 | Confirm audit requirement | ___ | ___ | ___ |
| 6 | Assess engagement risk | ___ | ___ | ___ |
| 7 | Issue engagement letter | ___ | ___ | ___ |

### Planning Phase

| Step | Procedure | Done By | Date | W/P Ref |
|------|-----------|---------|------|---------|
| 8 | Obtain plan document and adoption agreements | ___ | ___ | ___ |
| 9 | Document employer-specific provisions | ___ | ___ | ___ |
| 10 | Calculate materiality | ___ | ___ | ___ |
| 11 | Identify significant employers | ___ | ___ | ___ |
| 12 | Document PPP responsibilities (if PEP) | ___ | ___ | ___ |
| 13 | Obtain SOC 1 reports | ___ | ___ | ___ |
| 14 | Prepare PBC list | ___ | ___ | ___ |

### PPP/MEP Sponsor Procedures

| Step | Procedure | Done By | Date | W/P Ref |
|------|-----------|---------|------|---------|
| 15 | Verify PPP registration (if PEP) | ___ | ___ | ___ |
| 16 | Review PPP fiduciary acknowledgment | ___ | ___ | ___ |
| 17 | Evaluate PPP administrative capabilities | ___ | ___ | ___ |
| 18 | Review SOC 1 reports and test CUECs | ___ | ___ | ___ |

### Employer Change Testing

| Step | Procedure | Done By | Date | W/P Ref |
|------|-----------|---------|------|---------|
| 19 | Identify employers added during year | ___ | ___ | ___ |
| 20 | Test new employer onboarding | ___ | ___ | ___ |
| 21 | Identify employers withdrawn during year | ___ | ___ | ___ |
| 22 | Test withdrawal asset distributions | ___ | ___ | ___ |

### Contribution Testing

| Step | Procedure | Done By | Date | W/P Ref |
|------|-----------|---------|------|---------|
| 23 | Obtain contribution summary by employer | ___ | ___ | ___ |
| 24 | Reconcile to trust statements | ___ | ___ | ___ |
| 25 | Select sample stratified by employer | ___ | ___ | ___ |
| 26 | Test contributions per employer formula | ___ | ___ | ___ |
| 27 | Test timeliness by employer | ___ | ___ | ___ |
| 28 | Document late contributions by employer | ___ | ___ | ___ |

### Compliance Testing Review

| Step | Procedure | Done By | Date | W/P Ref |
|------|-----------|---------|------|---------|
| 29 | Obtain compliance test results | ___ | ___ | ___ |
| 30 | Verify testing approach (ADP/ACP, coverage and top-heavy per employer) | ___ | ___ | ___ |
| 31 | Review ADP/ACP testing | ___ | ___ | ___ |
| 32 | Review 410(b) coverage by employer | ___ | ___ | ___ |
| 33 | Review top-heavy testing by employer | ___ | ___ | ___ |
| 34 | Review 415 limit testing across all employers | ___ | ___ | ___ |
| 35 | Document failures and corrections | ___ | ___ | ___ |

### Other Substantive Testing

| Step | Procedure | Done By | Date | W/P Ref |
|------|-----------|---------|------|---------|
| 36 | Complete investment testing (per audit scope) | ___ | ___ | ___ |
| 37 | Test benefit payments (stratify by employer) | ___ | ___ | ___ |
| 38 | Test participant data (stratify by employer) | ___ | ___ | ___ |
| 39 | Test participant loans | ___ | ___ | ___ |
| 40 | Test administrative expenses | ___ | ___ | ___ |
| 41 | Test expense allocation methodology | ___ | ___ | ___ |

### Completion

| Step | Procedure | Done By | Date | W/P Ref |
|------|-----------|---------|------|---------|
| 42 | Prepare financial statements | ___ | ___ | ___ |
| 43 | Include appropriate MEP/PEP disclosures | ___ | ___ | ___ |
| 44 | Prepare supplemental schedules | ___ | ___ | ___ |
| 45 | Read draft Form 5500 and Schedule MEP before dating the report | ___ | ___ | ___ |
| 46 | Obtain management representations | ___ | ___ | ___ |
| 47 | Issue audit report | ___ | ___ | ___ |

---

## Appendix: Glossary of MEP/PEP Terms

| Term | Definition |
|------|------------|
| Adopting Employer | An employer that joins a MEP or PEP through an adoption agreement |
| Association Retirement Plan (ARP) | A MEP sponsored by a bona fide employer association |
| Commonality/Nexus | A shared characteristic (industry, geography, etc.) required for traditional MEPs |
| One Bad Apple Rule | Rule that one employer's compliance failure can disqualify the entire plan, unless IRC 413(e) relief applies |
| Participating Employer | An employer whose employees participate in a MEP/PEP |
| Pooled Employer Plan (PEP) | A type of MEP under SECURE Act administered by a PPP |
| Pooled Plan Provider (PPP) | The entity that administers a PEP and serves as named fiduciary |
| Spinoff | Transfer of one employer's assets out of a MEP/PEP |

---

## Document History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024 | Initial release |
| 1.1 | December 2026 | Corrected per-employer testing, 415 aggregation, one-bad-apple relief, 80-120 rule, and Schedule MEP |

---

*This guide provides general information about MEP and PEP audits. Each engagement should be evaluated based on its specific facts and circumstances. Consult with firm leadership and specialists for complex situations.*

# Changelog & Annual Update Log

This document tracks all updates to the Ultimate 401(k) Understanding Information Database, including annual regulatory updates, new features, and content additions.

---

## How to Use This Changelog

- **Annual Updates**: Each year (typically Q4), this database is updated with new IRS limits, regulatory changes, and audit guidance
- **Version Numbers**: Major.Minor.Patch (e.g., 2.1.0)
  - Major: Significant restructuring or annual regulatory update
  - Minor: New documents or features
  - Patch: Bug fixes, corrections, minor updates

---

## December 2026 Accuracy Review

Corrections and updates across every document and template in the database. Main changes:

**New pages**

- `docs/401k-limits-quick-reference.md`: all dollar limits, thresholds, penalties and fees for 2024-2027, and which year's number to use
- `docs/401k-rmd.md`: required minimum distributions, with examples, beneficiary rules and audit steps
- `docs/401k-tax-treatment.md`: how 401(k) money is taxed going in and coming out
- `docs/401k-choosing-an-auditor.md`: how a plan sponsor selects and evaluates a plan auditor

**Corrections**

- **ERISA section 103(a)(3)(C) ("limited scope") audits**: report examples now follow SAS 136 (AU-C 703), with a two-part opinion instead of a disclaimer
- **Audit requirement**: added the small-plan waiver conditions (29 CFR 2520.104-46), corrected the 80-120 rule explanation, the Form 5500 line numbers, and the July 1 short-plan-year example
- **Penalties**: DOL late Form 5500 penalty is up to $2,739 per day with no cap; $250 per day (maximum $150,000) is the separate IRS penalty
- **Correction programs**: Rev. Proc. 2026-34 (EPCRS), 2026 VCP fees, VFCP Self-Correction Component
- **Checked against the official documents**: 2024-2027 limits, distribution caps, VCP and DFVCP fees, and EPCRS rules were compared with the IRS notices, Rev. Proc. 2026-34 and DOL pages. This corrected the 2025 long-term care cap ($2,600), filled in amounts that had been marked "not confirmed," and restored the 0% QNEC rule for failures of 3 months or less, which an earlier draft wrongly described as eliminated
- **Roth catch-up**: based on prior-year FICA wages, not HCE status
- **Case Study 13**: two custodians can each certify their own part of the year
- **DOL rules**: 2024 Retirement Security Rule shown as vacated (March 2026); cryptocurrency release 2022-01 shown as rescinded; cash-out limit, hardship, loan and missing-participant rules updated
- **SECURE 2.0**: section numbers, effective dates and amendment deadlines corrected
- **Distributions**: annual payments required within the 10-year rule in some cases; pro-rata treatment of nonqualified Roth 401(k) payments; RMD ages by birth date
- **State page**: state auto-IRA program names, thresholds and dates updated
- **80-120 rule**: one name used throughout (29 CFR 2520.103-1(d))
- **README**: every page is now listed; starting points added by reader
- **Calculations**: ADP refund, loan payment, sample size, QNEC, lost earnings and other worked examples recomputed

#### 2026 and 2027 IRS Limits

| Limit | 2025 | 2026 | 2027 |
|-------|------|------|------|
| Elective Deferral (402(g)) | $23,500 | $24,500 | $25,500 |
| Catch-Up (50+) | $7,500 | $8,000 | $8,500 |
| Enhanced Catch-Up (60-63) | $11,250 | $11,250 | $11,750 |
| Annual Addition (415) | $70,000 | $72,000 | $75,000 |
| Compensation (401(a)(17)) | $350,000 | $360,000 | $375,000 |
| HCE Threshold (pay in this year, for next year's testing) | $160,000 | $160,000 | $170,000 |
| Key Employee (Officer) | $230,000 | $235,000 | $245,000 |
| Roth catch-up wage threshold (prior-year FICA wages) | N/A | $150,000 | $155,000 |

Sources: [Notice 2025-67](https://www.irs.gov/pub/irs-drop/n-25-67.pdf) (2026) and [Notice 2026-66](https://www.irs.gov/pub/irs-drop/n-26-66.pdf) (2027).

---

## Version 2.2.1 - December 2025

### 🆕 New Case Studies Added

Added two new critical audit scenarios based on practitioner feedback:

**Case Study 13: Mid-Year TPA Change with Partial Certification**
- Addresses scenario where TPA changes mid-year (e.g., 9th month)
- Former TPA provides certification for partial year only
- New TPA cannot provide certification for remaining months
- Guidance on hybrid audit approach (limited scope + full scope) (*corrected December 2026*)
- Sample audit report with Emphasis of Matter paragraph
- Note disclosure templates

**Case Study 14: Amended Adoption Agreement Without Determination Letter**
- Addresses plan amendments without updated IRS Determination Letter
- When a new Determination Letter IS vs. IS NOT required
- Pre-approved plan (Volume Submitter/Prototype) discretionary amendments
- Anti-cutback (IRC 411(d)(6)) compliance analysis
- Management representation language
- Financial statement disclosure requirements

---

## Version 2.1.0 - November 2025

### 🆕 State-Specific Considerations (NEW)

Added comprehensive state-by-state coverage for 401(k) audits:

- `401k-state-specific-considerations.md` (~630 lines)

**Covers all 50 states including:**
- State income tax treatment of 401(k) contributions and distributions
- States with no income tax (9 states)
- Retirement income exclusions by state
- Mandatory vs. voluntary state tax withholding
- State-mandated retirement programs (CalSavers, OregonSaves, etc.)
- Unclaimed property / escheatment laws (dormancy periods, due diligence)
- Community property states (9 states + Alaska opt-in)
- State payroll and wage law impacts
- State privacy laws (CCPA, CPRA, and 16 other states)
- State-by-state quick reference table

---

## Version 2.0.0 - November 2025

### 🆕 2025 Plan Year Updates

This release updates all content for the **2025 plan year** (audits performed in 2026).

#### 2025 IRS Limits

| Limit | 2024 | 2025 | Change |
|-------|------|------|--------|
| Elective Deferral (402(g)) | $23,000 | **$23,500** | +$500 |
| Catch-Up (50+) | $7,500 | $7,500 | — |
| Enhanced Catch-Up (60-63) | N/A | **$11,250** | NEW |
| Annual Addition (415) | $69,000 | **$70,000** | +$1,000 |
| Compensation (401(a)(17)) | $345,000 | **$350,000** | +$5,000 |
| HCE Threshold (pay in this year, for next year's testing) | $155,000 | **$160,000** | +$5,000 |
| Key Employee (Officer) | $220,000 | **$230,000** | +$10,000 |

#### SECURE 2.0 Provisions Effective in 2025

The following SECURE 2.0 provisions are in effect for 2025 plan years (student loan matching, PLESAs and Starter 401(k)s were first available in 2024):

| Provision | Description | Audit Impact |
|-----------|-------------|--------------|
| **Mandatory Auto-Enrollment** | New 401(k) plans must auto-enroll at 3-10% | Verify auto-enrollment for new plans established after 12/29/2022 |
| **Enhanced Catch-Up (Ages 60-63)** | $11,250 catch-up limit for ages 60-63 | Test for proper limit application |
| **Long-Term Part-Time (2-Year)** | Employees with 500+ hours for 2 consecutive years eligible | Test eligibility for LTPT employees |
| **Student Loan Matching** | Employers can match student loan payments | Test if employer elected this provision |
| **Emergency Savings (PLESA)** | Pension-linked emergency savings accounts | Verify proper PLESA administration if adopted |
| **Starter 401(k) Plans** | New simplified plan option available | N/A for existing plan audits |

### 🆕 New Documents Added

#### Phase 1 - Core Audit Resources (Added November 2025)
- `401k-calculation-templates.md` - Materiality, sampling, ADP/ACP worksheets
- `401k-engagement-letters.md` - Limited scope, full scope, first-year letters
- `401k-management-representations.md` - Comprehensive rep letter templates
- `401k-full-scope-audit-program.md` - Complete investment testing procedures
- `401k-mep-pep-audits.md` - MEP and PEP audit guidance
- `401k-fraud-risk-assessment.md` - AU-C 240 compliant framework

#### Phase 2 - Reference Materials (Added November 2025)
- `401k-glossary.md` - 150+ terms from A-Z
- `401k-flowcharts-decision-trees.md` - 15 visual decision guides
- `401k-case-studies.md` - 12 illustrative scenarios
- `401k-quality-control.md` - QC checklists and procedures

#### Phase 3 - Resources & Maintenance (Added November 2025)
- `401k-external-resources.md` - Official links (DOL, IRS, AICPA)
- `CHANGELOG.md` - This document

### 📋 2025 Audit Season Checklist

For audits of **2025 plan years** (performed in 2026):

- [ ] Update audit programs for 2025 limits
- [ ] Verify SECURE 2.0 compliance for applicable provisions
- [ ] Test auto-enrollment for plans established after 12/29/2022
- [ ] Test enhanced catch-up contributions for ages 60-63
- [ ] Test long-term part-time employee eligibility (2-year rule)
- [ ] Inquire about student loan matching adoption
- [ ] Inquire about PLESA adoption
- [ ] Update financial statement templates for 2025
- [ ] Review Form 5500 changes for 2025 plan year

### ⚠️ Key Audit Alerts for 2025

1. **Catch-Up Contribution Complexity**: With the new enhanced catch-up for ages 60-63, testing becomes more complex. Verify:
   - Participants age 50-59: $7,500 catch-up limit
   - Participants age 60-63: $11,250 catch-up limit
   - Participants age 64+: $7,500 catch-up limit

2. **High-Earner Roth Catch-Up Requirement**: Originally effective 2024, delayed to **2026**. It applies to participants whose prior-year FICA wages from the employer sponsoring the plan exceed the threshold ($150,000 of 2025 wages for 2026), not to HCEs as such. For 2025, all catch-up contributions could still be pre-tax. (*Corrected December 2026; earlier versions said "HCEs."*)

3. **Automatic Enrollment Testing**: For plans established after December 29, 2022:
   - Initial deferral: 3-10%
   - Annual escalation: 1 percentage point per year to at least 10%, maximum 15%
   - Exceptions: Small employers (10 or fewer employees), new employers (<3 years), church plans, governmental plans

4. **Long-Term Part-Time Testing**:
   - 2024 plan year: 3 consecutive years with 500+ hours
   - 2025 plan year and later: 2 consecutive years with 500+ hours
   - Test eligibility for LTPT employees

---

## Version 1.0.0 - Initial Release (2024)

### Initial Content

The database was initially created with comprehensive coverage of:

#### Part 1: Plan Fundamentals (8 documents)
- 401k-plan-basics.md
- 401k-plan-types.md
- 401k-contribution-rules.md
- 401k-investment-options.md
- 401k-vesting.md
- 401k-distributions.md
- 401k-loans.md
- 401k-rollovers.md

#### Part 2: Plan Administration (6 documents)
- 401k-plan-documents.md
- 401k-fiduciary.md
- 401k-erisa.md
- 401k-administration.md
- 401k-service-providers.md
- 401k-participant-communications.md

#### Part 3: Audit Complete Guide (9 documents)
- 401k-audit-overview.md
- 401k-audit-requirements.md
- 401k-audit-preparation.md
- 401k-audit-process.md
- 401k-audit-testing.md
- 401k-internal-controls.md
- 401k-audit-findings.md
- 401k-audit-reports.md
- 401k-compliance-testing.md

#### Part 4: Limited Scope Resources (7 documents)
- 401k-limited-scope-audit.md
- 401k-limited-scope-audit-program.md
- 401k-certification-evaluation-checklist.md
- 401k-sample-financial-statements.md
- 401k-sample-supplemental-schedules.md
- 401k-audit-timeline.md
- 401k-first-year-audit.md
- 401k-predecessor-auditor.md

#### Part 5: Regulatory & Compliance (4 documents)
- 401k-form-5500.md
- 401k-prohibited-transactions.md
- 401k-correction-programs.md
- 401k-secure-2-0.md

#### Part 6: Special Topics (1 document)
- 401k-cybersecurity.md

---

## Planned Future Updates

*These lists were written in 2025. Items marked done were covered in December 2026; the others have not been confirmed complete.*

### Version 2.1.0 (Planned Q1 2026)
- [ ] Update for any late 2025 IRS guidance
- [ ] Add 2025 Form 5500 changes and instructions
- [ ] Update sample financial statements for 2025
- [ ] Add any new DOL guidance or enforcement priorities

### Version 3.0.0 (Planned Q4 2026)
- [x] 2026 plan year limits update (see December 2026 above)
- [x] High-earner (FICA wage) Roth catch-up requirement implementation
- [x] SECURE 2.0 provisions effective 2026
- [x] Plan amendment deadline guidance (12/31/2026)

---

## Annual Update Checklist

Use this checklist each year to ensure the database stays current:

### Q4 Annual Update (October-November)

#### IRS Limits
- [ ] Update elective deferral limit (402(g))
- [ ] Update catch-up contribution limits
- [ ] Update annual addition limit (415)
- [ ] Update compensation limit (401(a)(17))
- [ ] Update HCE threshold (and the lookback-year table)
- [ ] Update Roth catch-up FICA wage threshold
- [ ] Update key employee threshold
- [ ] Update Social Security wage base
- [ ] Enter new figures in `docs/401k-limits-quick-reference.md` first, then in the other pages with limit tables

#### SECURE 2.0 Provisions
- [ ] Identify newly effective provisions
- [ ] Update audit procedures for new requirements
- [ ] Add testing guidance for new provisions

#### Regulatory Updates
- [ ] Review DOL guidance issued during year
- [ ] Review IRS notices and revenue procedures
- [ ] Check DOL and IRS penalty amounts and VCP fees
- [ ] Review AICPA audit alerts
- [ ] Update Form 5500 changes

#### Database Maintenance
- [ ] Verify all external links are active
- [ ] Update document version dates
- [ ] Add new case studies if applicable
- [ ] Update changelog

---

## SECURE 2.0 Implementation Timeline

### Already Effective (2023-2024)
| Provision | Effective Date |
|-----------|---------------|
| RMD age increase to 73 | 2023 |
| Roth employer contributions | 2023 |
| Roth SIMPLE/SEP | 2023 |
| Expanded EPCRS self-correction | December 29, 2022 (formal procedures: Rev. Proc. 2026-34, October 22, 2026) |
| Student loan matching (optional) | 2024 |
| Emergency savings (PLESA, optional) | 2024 |
| 529-to-Roth IRA rollovers (an IRA rule, not a plan feature) | 2024 |
| Starter 401(k) plans (optional) | 2024 |
| No lifetime RMDs from Roth 401(k) accounts | 2024 |

### Effective 2025
| Provision | Effective Date |
|-----------|---------------|
| **Mandatory auto-enrollment (new plans)** | 2025 |
| **Enhanced catch-up (ages 60-63)** | 2025 |
| **Long-term part-time (2-year rule)** | 2025 |
| Increased SIMPLE limits (certain employers) | 2024 |

### Effective 2026+
| Provision | Effective Date |
|-----------|---------------|
| Catch-up must be Roth for high earners (prior-year FICA wage test) | 2026 |
| Plan amendment deadline, discretionary amendments (non-governmental, non-bargained plans; [required amendments may be later](https://www.irs.gov/retirement-plans/employee-plans-news)) | 12/31/2026 |
| At least one paper benefit statement a year required, unless an exception applies | 2026 |
| Long-term care premium distributions (optional) | Distributions after December 29, 2025 |
| Saver's Match replaces Saver's Credit | 2027 |
| RMD age increase to 75 | 2033 |

---

## Version History Summary

| Version | Date | Summary |
|---------|------|---------|
| (unnumbered) | Dec 2026 | Accuracy review of all documents; four new pages; 2026 and 2027 limits; SAS 136 reports, penalties, EPCRS and case study corrections |
| 2.2.1 | Dec 2025 | Added Case Studies 13 & 14 (TPA change, Determination Letter scenarios) |
| 2.2.0 | Nov 2025 | Added 80+ footnote disclosure templates (1,450+ lines) |
| 2.1.0 | Nov 2025 | Added state-specific considerations (all 50 states) |
| 2.0.0 | Nov 2025 | 2025 plan year update; added 10 new documents; added external resources and changelog |
| 1.0.0 | Nov 2025 | Initial release with 35 core documents |

---

## Contributing Updates

When updating this database:

1. **Always update CHANGELOG.md** with changes made
2. **Update version numbers** in affected documents
3. **Verify IRS limits** against official IRS announcements
4. **Test all external links** before committing
5. **Update the README.md** table of contents and the [Limits Quick Reference](docs/401k-limits-quick-reference.md)

---

## Contact & Feedback

For corrections or suggestions:
- Review the contributing guidelines in README.md
- Submit issues through the repository

---

*This changelog is maintained as part of the Ultimate 401(k) Understanding Information Database. Last updated: December 2026.*

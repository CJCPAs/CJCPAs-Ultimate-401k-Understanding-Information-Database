# Terminated Participants in 401(k) Plans

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

## Overview

Managing terminated participants is a critical aspect of 401(k) plan administration. When employees leave, plans must properly handle their accounts, process distributions, calculate vesting, manage forfeitures, and comply with regulatory requirements. This guide covers the main steps in managing terminated participants' accounts.

## Table of Contents

1. [Terminated Participant Overview](#terminated-participant-overview)
2. [Termination Processing](#termination-processing)
3. [Vesting Calculations](#vesting-calculations)
4. [Distribution Options](#distribution-options)
5. [Automatic Cash-Outs](#automatic-cash-outs)
6. [Missing Participants](#missing-participants)
7. [Forfeiture Processing](#forfeiture-processing)
8. [Required Minimum Distributions](#required-minimum-distributions)
9. [Death Benefits](#death-benefits)
10. [Audit Considerations](#audit-considerations)

---

## Terminated Participant Overview

### Types of Terminations

| Type | Description | Special Considerations |
|------|-------------|----------------------|
| Voluntary resignation | Employee quits | Standard distribution rules |
| Involuntary termination | Layoff, discharge | Same distribution rules |
| Retirement | Normal, early, late | May have special provisions |
| Death | During employment | Beneficiary distributions |
| Disability | Unable to work | May have earlier distribution |
| Military leave | Active duty | USERRA protections |

### Key Terminology

| Term | Definition |
|------|------------|
| Vested balance | Amount participant owns |
| Non-vested balance | Amount subject to forfeiture |
| Distribution | Payment from plan |
| Rollover | Tax-free transfer to another plan/IRA |
| Forfeiture | Non-vested amount returned to plan |
| Cash-out | Small balance forced distribution |

### Regulatory Framework

| Regulation | Requirement |
|------------|-------------|
| IRC 401(a)(14) | Distribution timing |
| IRC 411 | Vesting requirements |
| ERISA 203 | Vesting standards |
| IRC 402 | Distribution taxation |
| 29 CFR 2550.404a-2 | Fiduciary safe harbor for automatic IRA rollovers of small balances |
| 29 CFR 2550.404a-3 | Fiduciary safe harbor for distributions from **terminated** plans when participants do not elect, including missing participants |

---

## Termination Processing

### Termination Workflow

```
Employee Termination
        ↓
HR Notifies Plan Administrator
        ↓
Update Employment Status
        ↓
Calculate Vested Balance
        ↓
Process Forfeitures (if any)
        ↓
Provide Distribution Options
        ↓
Process Distribution Request
        ↓
Tax Reporting (1099-R)
```

### Data Requirements

| Data Element | Purpose |
|--------------|---------|
| Termination date | Vesting, distribution timing |
| Employment status | Active vs. terminated |
| Reason for termination | May affect distribution options |
| Final compensation | Calculations, testing |
| Hours through termination | Vesting service |
| Current address | Communications, tax reporting |

### Timeline Requirements

| Action | Deadline |
|--------|----------|
| Update status | Promptly (many plans use an internal target such as 30 days) |
| Provide distribution notice | Reasonable time after termination |
| Process distribution request | Per plan document and recordkeeper procedures |
| Issue 1099-R | January 31 following distribution year |

### Termination Notice to Participant

Must inform terminated participant of:
- Account balance
- Vested percentage
- Distribution options
- Timing requirements
- Tax consequences
- Rollover options

---

## Vesting Calculations

### Vesting Fundamentals

#### Always 100% Vested

| Contribution Type | Reason |
|-------------------|--------|
| Employee deferrals (pre-tax) | IRC requirement |
| Employee deferrals (Roth) | IRC requirement |
| Rollover contributions | Participant's own money |
| Safe harbor contributions | Safe harbor requirement (QACA may use a cliff of up to 2 years) |
| QNEC/QMAC | Testing requirement |

#### Subject to Vesting Schedule

| Contribution Type | Typical Schedule |
|-------------------|------------------|
| Employer match | 3-year cliff or 6-year graded |
| Profit sharing | 3-year cliff or 6-year graded |
| Other employer contributions | Per plan document |

### Vesting Calculation Methods

#### Cliff Vesting

```
3-Year Cliff Vesting:
Years 0-2: 0% vested
Year 3+: 100% vested

Example:
Employee with 2.5 years of service
Employer match balance: $10,000
Vested amount: $0 (0%)
```

#### Graded Vesting

```
6-Year Graded Vesting:
Year 2: 20%
Year 3: 40%
Year 4: 60%
Year 5: 80%
Year 6+: 100%

Example:
Employee with 4 years of service
Employer match balance: $10,000
Vested amount: $6,000 (60%)
```

### Service Counting

#### Year of Service

Typically 1,000 hours in computation period:

| Computation Period | Hours Requirement |
|-------------------|-------------------|
| Initial period | 12 months from hire |
| Subsequent periods | Plan year or anniversary |

#### Break in Service Rules

| Type | Definition |
|------|------------|
| 1-year break | Less than 501 hours in computation period |
| 5-year break | 5 consecutive 1-year breaks |

**Effect of Breaks:**
- After five consecutive 1-year breaks, later service need not increase vesting in the earlier account, and the non-vested part may be forfeited
- Rule of parity: if the participant had **no** vested employer money, prior service may be disregarded once consecutive breaks are at least the greater of five or the years of prior service
- See [Vesting](401k-vesting.md#breaks-in-service)

### Vesting Calculation Workpaper

```
VESTING CALCULATION

Participant: John Smith
Termination Date: October 15, 2024

Service Calculation:
- Hire date: March 1, 2020
- Termination date: October 15, 2024
- Years of service: 4.63 years
- Vesting service: 4 years (completed years, elapsed-time method; an
  hours-based plan may give a different count)

Account Balances at Termination:
                        Balance    Vested%   Vested Amount
Employee pre-tax        $45,000    100%      $45,000
Employee Roth           $12,000    100%      $12,000
Employer match          $15,000     60%       $9,000
Profit sharing           $8,000     60%       $4,800
                        -------              -------
Total                   $80,000              $70,800

Forfeiture Calculation:
Total balance:          $80,000
Vested balance:         $70,800
Forfeiture:              $9,200
```

---

## Distribution Options

### Distribution Events

Participant may receive distribution upon:

| Event | Description |
|-------|-------------|
| Termination of employment | Separation from service |
| Death | To beneficiary |
| Disability | IRS definition |
| Plan termination | Full distribution required |
| Age 59½ | In-service distribution, if the plan allows |
| Hardship | If permitted and qualified |

### Distribution Methods

| Method | Description |
|--------|-------------|
| Lump sum | Full account balance |
| Partial distribution | Portion of balance |
| Installments | Periodic payments |
| Annuity | Life income (if available) |
| Direct rollover | Tax-free to IRA/qualified plan |

### Distribution Form Requirements

| Form | Requirement |
|------|-------------|
| Distribution election | Participant's choice |
| Spousal consent | If the plan is subject to QJSA rules, required for any form other than the joint and survivor annuity, **including a rollover**, above the cash-out limit |
| Tax withholding | 20% mandatory on eligible rollover distributions not directly rolled over |
| Direct rollover notice | Required explanation |
| Special tax notice | IRC 402(f) notice |

### Direct Rollover Option

Plan must offer direct rollover to:

| Destination | Available |
|-------------|-----------|
| Traditional IRA | Yes |
| Roth IRA | Yes (taxable if pre-tax) |
| Employer's plan | If accepts rollovers |
| 403(b) | If it accepts rollovers |
| Governmental 457(b) | If it accepts rollovers |

### Tax Considerations

| Distribution Type | Tax Treatment |
|-------------------|---------------|
| Pre-tax distribution | Ordinary income |
| Roth distribution | Tax-free if qualified |
| Direct rollover | No current tax (pre-tax money to a Roth account is taxable) |
| Indirect rollover | 20% withholding, 60 days to complete |
| Early distribution | 10% additional tax if under 59½, unless an exception applies. One common exception: leaving the employer in or after the year you turn 55 |

---

## Automatic Cash-Outs

### Small Balance Force-Out

Plans may force distribution of small balances:

| Balance | Treatment |
|---------|-----------|
| $0 | No distribution needed |
| $1,000 or less | May pay to the participant in cash |
| Over $1,000 up to the plan's limit | **Must** roll to an IRA if no election |
| Over the plan's limit | Cannot force out without consent |

The plan's limit can be as high as **$7,000** for distributions after December 31, 2023 (SECURE 2.0 Section 304). It is optional: a plan may keep $5,000 or a lower limit, so check the plan document. Sources: IRC 401(a)(31)(B); [Milliman summary](https://www.milliman.com/en/insight/client-action-bulletin-secure-2-mandatory-cash-out-limit).

### Automatic Rollover Rules

When automatic IRA rollover required:

| Requirement | Description |
|-------------|-------------|
| IRA provider | Must select qualified provider |
| Investment | Principal preservation (typically) |
| Fees | Must be reasonable |
| Notice | Must notify participant |

### Cash-Out Process

```
Cash-Out Workflow:

Termination
    ↓
Determine Vested Balance
    ↓
Below Cash-Out Threshold?
    ↓
Yes → Send Distribution Notice
    ↓
Wait for Election Period (30-180 days)
    ↓
No Election Received?
    ↓
If over $1,000 up to plan limit (max $7,000) → Automatic IRA Rollover
If $1,000 or less → Cash Distribution
```

### Notice Requirements

Before cash-out:

| Notice | Content |
|--------|---------|
| Distribution options | All available choices |
| Tax consequences | Withholding, penalties |
| Rollover rights | Direct rollover option |
| Election period | Time to make election |
| Default treatment | What happens if no election |

---

## Missing Participants

### Definition of Missing Participant

Participant is "missing" when:
- Mail or email is returned undeliverable
- A current address cannot be found
- Checks go uncashed or the person does not respond, even at a good address ("nonresponsive")

### DOL Guidance on Missing Participants

There is **no DOL safe harbor list of search steps for ongoing plans**. In January 2021 the DOL issued non-binding *Best Practices for Pension Plans*, and FAB 2021-01, an enforcement policy that lets terminating defined contribution plans use the PBGC Missing Participants Program.

#### Common Search Steps

| Step | Description |
|------|-------------|
| 1 | Check related plan records |
| 2 | Check employer and payroll records |
| 3 | Contact designated beneficiary and emergency contacts |
| 4 | Use free electronic search tools and public records |
| 5 | Certified mail to last known address |
| 6 | Use commercial locator service (weigh cost against the balance) |

Repeat searches periodically. One failed search does not end the duty.

#### Search Documentation

```
MISSING PARTICIPANT SEARCH LOG

Participant: Jane Doe
SSN: XXX-XX-1234
Last Known Address: 123 Main St, Anytown, USA

Search Actions:
Date        Action                          Result
------------------------------------------------------
1/15/24     Certified mail to last address  Returned unclaimed
1/25/24     Checked employer HR records     No updated info
2/1/24      Free online search (various)    No results
2/15/24     Commercial locator service      No results
3/1/24      Contact emergency contact       Unable to reach

Conclusion: Participant deemed missing after reasonable search
Next Steps: Hold in plan per fiduciary decision
```

### Options for Missing Participant Funds

| Option | Description |
|--------|-------------|
| Hold in plan | Maintain account in plan and keep searching |
| Transfer to IRA | For balances within the plan's cash-out limit, or on plan termination |
| State unclaimed property fund | Voluntary, for balances of $1,000 or less, if [FAB 2025-01](https://www.dol.gov/agencies/ebsa/employers-and-advisers/guidance/field-assistance-bulletins/2025-01) conditions are met |
| PBGC program | For terminating plans |
| Federally insured bank account | Limited cases on plan termination under 29 CFR 2550.404a-3 |

Do **not** forfeit a vested balance because someone is missing unless the plan document allows it and restores the benefit when the person is found. A 100% withholding "distribution" to the IRS is not an acceptable solution.

### Escheatment Considerations

| Factor | Consideration |
|--------|---------------|
| ERISA preemption | ERISA generally preempts state escheat law for ongoing ERISA plans; get counsel's advice before sending plan money to a state |
| State laws | May still apply to money that has left the plan; vary by state |
| Due diligence | Search first and document it |
| Plan document | May address process |

---

## Forfeiture Processing

### When Forfeitures Occur

Forfeitures typically occur when:
- A participant with no vested balance terminates (a "deemed cash-out", if the plan so provides)
- Participant takes cash-out before fully vested
- After specified break in service period

### Forfeiture Timing

Per plan document, typically:

| Timing | Description |
|--------|-------------|
| Upon distribution | When vested balance distributed |
| After break period | After 5 consecutive 1-year breaks |
| Upon cash-out | Upon distribution of vested portion |

### Use of Forfeitures

Plan document specifies use:

| Use | Description |
|-----|-------------|
| Reduce employer contributions | Offset future contributions |
| Allocate to participants | Pro-rata allocation |
| Pay expenses | Reasonable plan expenses |
| Combination | Any combination above |

### Forfeiture Timing Rules

Proposed IRS regulations (REG-122286-18) would require forfeitures to be used within 12 months after the end of the plan year in which they arise. They were still proposed as of late 2026 ([summary](https://q3adv.com/401k-forfeiture/)). Use forfeitures promptly and follow the plan document.

### Forfeiture Tracking

```
FORFEITURE ACCOUNT RECONCILIATION

Beginning Balance (1/1/24):        $25,000

Current Year Forfeitures:
- Williams, Mary (7/22/24)         $5,400
- Johnson, Robert (11/3/24)        $3,800
- Smith, John (11/29/24)           $9,200
Total Forfeitures:                 $18,400

Use of Forfeitures:
- Reduce employer match           ($30,000)
- Pay audit fees                   ($8,000)
Total Used:                       ($38,000)

Ending Balance (12/31/24):          $5,400
```

---

## Required Minimum Distributions

### When RMDs Begin

For terminated participants:

| Situation | Required Beginning Date |
|-----------|------------------------|
| More-than-5% owner | April 1 after the year reaching RMD age |
| Everyone else | April 1 after the later of the year reaching RMD age or the year of termination |

The second RMD is due by December 31 of that same year. Roth accounts in the plan have no RMDs during the participant's life (from 2024).

### RMD Ages

| Birth Year | RMD Age |
|------------|---------|
| Before July 1, 1949 | 70½ |
| July 1, 1949 through 1950 | 72 |
| 1951-1959 | 73 |
| 1960+ | 75 |

### RMD Processing

| Step | Action |
|------|--------|
| 1 | Identify participants subject to RMD |
| 2 | Calculate RMD amount |
| 3 | Notify participant |
| 4 | Process distribution |
| 5 | Issue 1099-R |

### RMD Calculation

```
RMD Calculation:

Participant: Robert Johnson
Age at year-end: 75
Account Balance (12/31/prior year): $500,000

Uniform Lifetime Table factor (age 75): 24.6

RMD = $500,000 / 24.6 = $20,325

Minimum distribution required: $20,325
```

### RMD Penalties

| Issue | Penalty |
|-------|---------|
| Failure to take RMD | 25% excise tax on the shortfall, owed by the participant |
| Timely correction | Reduced to 10%; report on Form 5329, which can also request a waiver |

---

## Death Benefits

### Death Before Distribution

When participant dies:

| Step | Action |
|------|--------|
| 1 | Verify death (death certificate) |
| 2 | Identify beneficiary |
| 3 | Notify beneficiary of options |
| 4 | Process beneficiary claim |
| 5 | Distribute per beneficiary election |

### Beneficiary Categories

These are the longest periods tax law allows. A plan may pay faster, and many pay only a lump sum; a beneficiary can usually move the money by direct transfer to an inherited IRA. See the [2024 final RMD regulations](https://www.federalregister.gov/documents/2024/07/19/2024-14542/required-minimum-distributions).

| Category | Distribution Options |
|----------|---------------------|
| Surviving spouse | Rollover to own account, remain in plan, lump sum |
| Non-spouse designated | 10-year rule or immediate distribution |
| Eligible designated beneficiary | Life expectancy distributions |
| Non-designated (estate) | 5-year rule, or the participant's remaining life expectancy if death was after RMDs were required to begin |

### Eligible Designated Beneficiaries

| Type | Description |
|------|-------------|
| Surviving spouse | Married at death |
| Minor child | Of participant (not grandchild); life expectancy payments until age 21, then a 10-year period |
| Disabled | IRS definition |
| Chronically ill | IRS definition |
| Not more than 10 years younger | Age proximity |

### Death Benefit Distribution Rules

#### Spouse Beneficiary

| Option | Description |
|--------|-------------|
| Roll to own IRA | Treat as own |
| Remain in plan | If permitted |
| Lump sum | Full distribution |
| Stretch | Life expectancy distributions |

#### Non-Spouse Beneficiary (Post-SECURE Act)

| Type | Distribution Period |
|------|---------------------|
| Eligible designated | Life expectancy |
| Designated (not eligible) | 10-year rule; annual RMDs also apply in years 1-9 if death was on or after the required beginning date |
| Non-designated | 5-year rule, or the participant's remaining life expectancy if death was after the required beginning date |

---

## Audit Considerations

### Terminated Participant Testing

Auditors test terminated participants for:

| Area | Testing Focus |
|------|---------------|
| Status | Proper termination coding |
| Vesting | Accurate vesting calculation |
| Distributions | Proper processing |
| Forfeitures | Correct timing and use |
| Missing participants | Proper search procedures |
| RMDs | Timely distributions |

### Sample Testing Procedures

```
TERMINATED PARTICIPANT AUDIT TEST

Participant: Sarah Miller
Termination Date: June 30, 2024

Test Items:
1. Verify termination date per HR records ✓
2. Verify status updated in plan records ✓
3. Calculate vesting:
   - Service: 3.5 years
   - Schedule: 6-year graded
   - Expected: 40% ✓
4. Verify forfeiture calculation ✓
5. Verify distribution processed correctly ✓
6. Verify 1099-R issued ✓
7. Trace distribution to bank statement ✓

Conclusion: No exceptions
```

### Common Audit Findings

| Finding | Description |
|---------|-------------|
| Incorrect vesting | Wrong service calculation |
| Late forfeitures | Not processed timely |
| Missing distributions | Cash-outs not processed |
| Improper forfeiture use | Used contrary to plan |
| Missing participant issues | Inadequate search |
| RMD failures | Not distributed timely |

### Documentation Requirements

Keep records supporting Form 5500 filings for at least 6 years (ERISA 107). Keep records needed to determine benefits (ERISA 209), such as vesting, elections and payment proof, for as long as they may be relevant, which can be much longer:

| Document | Purpose |
|----------|---------|
| Termination records | Verify termination date |
| Vesting calculations | Support vested amounts |
| Distribution elections | Participant authorization |
| 1099-R forms | Tax reporting |
| Forfeiture records | Track forfeiture amounts and use |
| Search documentation | Missing participant efforts |

---

## Best Practices

### Process Improvements

| Practice | Benefit |
|----------|---------|
| Automated status updates | Timely processing |
| Vesting calculators | Accurate calculations |
| Distribution tracking | Complete processing |
| Missing participant procedures | Documented search efforts |
| Regular reconciliation | Identify issues early |

### Monitoring and Reporting

| Report | Frequency |
|--------|-----------|
| Terminated participant list | Monthly |
| Pending distributions | Weekly |
| Forfeiture activity | Monthly |
| Missing participant status | Quarterly |
| RMD tracking | Monthly (for applicable participants) |

### Common Issues and Solutions

| Issue | Solution |
|-------|----------|
| Late termination updates | Automated HR feed |
| Vesting errors | Systematic calculations |
| Distribution delays | Clear procedures and deadlines |
| Forfeiture timing | Calendar reminders |
| Missing participants | Proactive address verification |

---

## Related Resources

- [Distributions](401k-distributions.md)
- [Vesting](401k-vesting.md)
- [Participant Data Management](401k-participant-data.md)
- [Administration](401k-administration.md)
- [Audit Testing](401k-audit-testing.md)
- [Required Minimum Distributions](401k-rmd.md)
- [Tax Treatment](401k-tax-treatment.md)

---

*Last Updated: December 2026*

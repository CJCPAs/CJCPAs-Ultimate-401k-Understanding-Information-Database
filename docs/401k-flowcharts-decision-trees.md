# 401(k) Audit Flowcharts & Decision Trees

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

Visual guides and decision trees for navigating complex 401(k) audit decisions. These flowcharts cover audit scope determination, testing procedures, compliance issues, and reporting decisions.

"Limited scope audit" is the older name for what AU-C Section 703 (SAS 136) calls an **ERISA Section 103(a)(3)(C) audit**. This page uses both names.

---

## Table of Contents

1. [Audit Scope Determination](#audit-scope-determination)
2. [Audit Requirement Decision Tree](#audit-requirement-decision-tree)
3. [Limited Scope vs Full Scope](#limited-scope-vs-full-scope)
4. [Certification Evaluation](#certification-evaluation)
5. [Contribution Testing Flow](#contribution-testing-flow)
6. [Distribution Testing Flow](#distribution-testing-flow)
7. [Compliance Testing Decision Tree](#compliance-testing-decision-tree)
8. [ADP/ACP Test Failure Response](#adpacp-test-failure-response)
9. [Audit Finding Classification](#audit-finding-classification)
10. [Opinion Modification Decisions](#opinion-modification-decisions)
11. [Late Contribution Evaluation](#late-contribution-evaluation)
12. [Participant Loan Compliance](#participant-loan-compliance)
13. [Prohibited Transaction Identification](#prohibited-transaction-identification)
14. [Form 5500 Reconciliation](#form-5500-reconciliation)
15. [First-Year Audit Decision Flow](#first-year-audit-decision-flow)

---

## Audit Scope Determination

### When Is an Audit Required?

```
                           ┌─────────────────────────┐
                           │ Count participants with │
                           │ account balances at BOY │
                           └───────────┬─────────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
                    ▼                  ▼                  ▼
            ┌───────────┐      ┌───────────────┐   ┌─────────────┐
            │  < 100    │      │   100 - 120   │   │    > 120    │
            │           │      │               │   │             │
            └─────┬─────┘      └───────┬───────┘   └──────┬──────┘
                  │                    │                  │
                  ▼                    ▼                  ▼
          ┌──────────────┐    ┌────────────────┐   ┌─────────────┐
          │ NO AUDIT     │    │ Apply 80-120   │   │ AUDIT       │
          │ if waiver    │    │ Rule (below)   │   │ REQUIRED    │
          │ terms met*   │    │                │   │             │
          └──────────────┘    └────────────────┘   └─────────────┘
```

BOY = beginning of plan year. For a plan's first year, count at the **end** of the year.

*Under 100 is not automatically audit-free. A small plan must also meet the waiver conditions in [29 CFR 2520.104-46](https://www.law.cornell.edu/cfr/text/29/2520.104-46): generally at least 95% of assets in qualifying investments, or a fidelity bond covering the non-qualifying assets, plus extra summary annual report disclosures.

### Audit Requirement Decision Tree

This is the **80-120 rule**, [29 CFR 2520.103-1(d)](https://www.law.cornell.edu/cfr/text/29/2520.103-1): a plan with 80 to 120 participants at the start of the year may file in the same category (large or small) as the year before. In practice the numbers that usually change the answer are **100** and **120**.

```
                      ┌──────────────────────────┐
                      │ Did the plan file as a   │
                      │ LARGE plan last year?    │
                      └────────────┬─────────────┘
                                   │
               ┌───────────────────┴───────────────────┐
               │                                       │
               ▼                                       ▼
       ┌───────────────┐                       ┌───────────────┐
       │   YES         │                       │   NO          │
       │   (Large      │                       │   (Small      │
       │    Plan)      │                       │    Plan)      │
       └───────┬───────┘                       └───────┬───────┘
               │                                       │
               ▼                                       ▼
    ┌────────────────────┐              ┌──────────────────────┐
    │ Current Year       │              │ Current Year         │
    │ Participants?      │              │ Participants?        │
    └──────────┬─────────┘              └───────────┬──────────┘
               │                                    │
    ┌──────────┴──────────┐             ┌──────────┴──────────┐
    │                     │             │                     │
    ▼                     ▼             ▼                     ▼
  ≥100                  <100          ≤120                  >120
    │                     │             │                     │
    ▼                     ▼             ▼                     ▼
 ┌──────┐           ┌──────┐       ┌──────┐             ┌──────┐
 │AUDIT │           │  NO  │       │  NO  │             │AUDIT │
 │REQ'D │           │AUDIT │       │AUDIT │             │REQ'D │
 │      │           │(elect│       │(stay │             │      │
 │(stay │           │small)│       │small)│             │      │
 │large)│           │      │       │      │             │      │
 └──────┘           └──────┘       └──────┘             └──────┘
```

**Key thresholds:**
- **100** = Point where large plans can drop to small (under 100 = small by count)
- **80-99** = A plan that filed as large last year is small by count but may elect to keep filing as large. If it does, it cannot use the small-plan audit waiver
- **121** = Point where small plans must become large (over 120 = audit required)

**Key Points (Updated 2023):**
- Count only participants **with account balances** (not all "eligible" employees)
- Count at beginning of plan year (for existing plans)
- For first-year plans, count at **end** of plan year
- Include terminated participants with balances
- Exclude eligible employees who have not enrolled ($0 balance)
- "No audit" always assumes the 29 CFR 2520.104-46 waiver conditions are met

---

## Limited Scope vs Full Scope

### Determining Audit Scope

```
                    ┌────────────────────────────────┐
                    │ Are plan investments (all or   │
                    │ some) held at a qualifying     │
                    │ bank, trust or insurance co.?  │
                    └───────────────┬────────────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
                    ▼                               ▼
               ┌─────────┐                     ┌─────────┐
               │   YES   │                     │   NO    │
               └────┬────┘                     └────┬────┘
                    │                               │
                    ▼                               ▼
    ┌───────────────────────────┐           ┌──────────────┐
    │ Did the institution       │           │ FULL SCOPE   │
    │ provide a certification?  │           │ AUDIT        │
    └─────────────┬─────────────┘           │ REQUIRED     │
                  │                         └──────────────┘
      ┌───────────┴───────────┐
      │                       │
      ▼                       ▼
 ┌─────────┐             ┌─────────┐
 │   YES   │             │   NO    │
 └────┬────┘             └────┬────┘
      │                       │
      ▼                       ▼
 ┌────────────────┐     ┌──────────────┐
 │ Does the cert  │     │ FULL SCOPE   │
 │ meet all DOL   │     │ AUDIT        │
 │ requirements?  │     │ REQUIRED     │
 └───────┬────────┘     └──────────────┘
         │
  ┌──────┴──────┐
  │             │
  ▼             ▼
┌───┐         ┌───┐
│YES│         │NO │
└─┬─┘         └─┬─┘
  │             │
  ▼             ▼
┌──────────┐  ┌──────────────┐
│103(a)(3) │  │ FULL SCOPE   │
│(C) AUDIT │  │ AUDIT        │
│ ALLOWED  │  │ REQUIRED     │
└──────────┘  └──────────────┘
```

**Notes:**
- Plan management, not the auditor, makes the election and must first determine that it is permissible. The auditor evaluates that determination
- If only some investments are certified, the election can still cover those. Audit the non-certified investments in full
- The election covers investment information only. Contributions, distributions, participant data and loans are always audited

---

## Certification Evaluation

### Is the Certification Valid?

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CERTIFICATION EVALUATION                          │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
              ┌─────┤ 1. QUALIFYING INSTITUTION│─────┐
              │     └─────────────────────────┘     │
              │                                     │
              ▼                                     ▼
      ┌───────────────┐                     ┌───────────────┐
      │ Is certifying │                     │ Is it a:      │
      │ entity one of:│                     │ - Recordkeeper│
      │ - Bank        │  ───► NO ──────────►│ - Broker/Dlr  │
      │ - Trust Co    │                     │ - Mutual Fund │
      │ - Ins Carrier │                     └───────┬───────┘
      └───────┬───────┘                             │
              │                                     ▼
              │ YES                         ┌───────────────┐
              │                             │ NOT QUALIFYING│
              ▼                             │ → FULL SCOPE  │
      ┌───────────────┐                     └───────────────┘
      │ 2. REGULATED? │
      │ By federal or │
      │ state agency? │
      └───────┬───────┘
              │
      ┌───────┴───────┐
      │               │
      ▼               ▼
    ┌───┐           ┌───┐
    │YES│           │NO │────► FULL SCOPE REQUIRED
    └─┬─┘           └───┘
      │
      ▼
┌─────────────────────────┐
│ 3. REQUIRED CONTENT     │
│ Does cert include:      │
│ □ Fair value of assets  │
│ □ Investment income     │
│ □ Realized gains/losses │
│ □ Unrealized gains/loss │
│ □ Transactions          │
│ □ States that it is     │
│   COMPLETE and ACCURATE │
└───────────┬─────────────┘
            │
    ┌───────┴───────┐
    │               │
    ▼               ▼
  ┌───┐           ┌───┐
  │ALL│           │NO │────► REQUEST CORRECTED CERT
  └─┬─┘           └───┘      OR FULL SCOPE
    │
    ▼
┌─────────────────────────┐
│ 4. PERIOD COVERAGE      │
│ Does cert cover entire  │
│ plan year?              │
└───────────┬─────────────┘
            │
    ┌───────┴───────┐
    │               │
    ▼               ▼
  ┌───┐           ┌───┐
  │YES│           │NO │────► FULL SCOPE FOR
  └─┬─┘           └───┘      UNCERTIFIED PERIOD
    │
    ▼
┌─────────────────────────┐
│ 5. SIGNED & DATED       │
│ By authorized official? │
└───────────┬─────────────┘
            │
    ┌───────┴───────┐
    │               │
    ▼               ▼
  ┌───┐           ┌───┐
  │YES│           │NO │────► REQUEST PROPER
  └─┬─┘           └───┘      SIGNATURE
    │
    ▼
┌──────────────────────────┐
│  ✓ VALID CERTIFICATION   │
│  103(a)(3)(C) Allowed    │
└──────────────────────────┘
```

---

## Contribution Testing Flow

### Testing Participant Contributions

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CONTRIBUTION TESTING FLOW                         │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ 1. OBTAIN POPULATION    │
                    │ All contribution        │
                    │ remittances for year    │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │ 2. RECONCILE TO TRUST   │
                    │ Total contributions per │
                    │ remittances = Trust?    │
                    └───────────┬─────────────┘
                                │
                ┌───────────────┴───────────────┐
                │                               │
                ▼                               ▼
           ┌─────────┐                     ┌─────────┐
           │ AGREES  │                     │ DIFFERS │
           └────┬────┘                     └────┬────┘
                │                               │
                │                               ▼
                │                    ┌─────────────────────┐
                │                    │ INVESTIGATE         │
                │                    │ Document variance   │
                │                    │ Determine if error  │
                │                    └─────────────────────┘
                │
                ▼
    ┌─────────────────────────┐
    │ 3. SELECT SAMPLE        │
    │ (Per sampling plan)     │
    └───────────┬─────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      FOR EACH SAMPLE ITEM                            │
└─────────────────────────────────────────────────────────────────────┘
                │
    ┌───────────┴───────────┐
    │                       │
    ▼                       ▼
┌───────────────┐    ┌───────────────┐
│ PARTICIPANT   │    │ EMPLOYER      │
│ DEFERRALS     │    │ CONTRIBUTIONS │
└───────┬───────┘    └───────┬───────┘
        │                    │
        ▼                    ▼
┌───────────────┐    ┌───────────────┐
│ a. Verify     │    │ a. Understand │
│    election % │    │    formula    │
│                    │    (match,    │
│ b. Trace to   │    │    profit     │
│    payroll    │    │    sharing)   │
│                    │               │
│ c. Recalculate│    │ b. Recalculate│
│    deferral   │    │    per formula│
│    amount     │    │               │
│               │    │ c. Verify     │
│ d. Verify     │    │    allocation │
│    posting    │    │    to account │
└───────┬───────┘    └───────┬───────┘
        │                    │
        └────────┬───────────┘
                 │
                 ▼
    ┌─────────────────────────┐
    │ 4. TEST TIMELINESS      │
    └───────────┬─────────────┘
                │
                ▼
    ┌─────────────────────────┐
    │ Days from pay date to   │
    │ deposit in trust?       │
    └───────────┬─────────────┘
                │
    ┌───────────┴───────────┐
    │                       │
    ▼                       ▼
┌───────────────┐    ┌───────────────┐
│ Plan < 100    │    │ All other     │
│ AND ≤ 7       │    │ deposits      │
│ business days │    │               │
└───────┬───────┘    └───────┬───────┘
        │                    │
        ▼                    ▼
┌───────────────┐    ┌───────────────┐
│ SAFE HARBOR   │    │ EVALUATE      │
│ (Document)    │    │ (See Late     │
└───────────────┘    │ Contribution  │
                     │ Decision Tree)│
                     └───────────────┘
```

---

## Distribution Testing Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                     DISTRIBUTION TESTING FLOW                        │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ 1. OBTAIN POPULATION    │
                    │ All distributions for   │
                    │ the plan year           │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │ 2. RECONCILE TO TRUST   │
                    │ AND FORM 5500           │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │ 3. SELECT SAMPLE        │
                    └───────────┬─────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    FOR EACH DISTRIBUTION                             │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │ A. VERIFY ELIGIBILITY   │
                    │                         │
                    │ What triggered the      │
                    │ distribution?           │
                    └───────────┬─────────────┘
                                │
    ┌───────────┬───────────────┼───────────────┬───────────────┐
    │           │               │               │               │
    ▼           ▼               ▼               ▼               ▼
┌────────┐ ┌────────┐     ┌────────┐     ┌────────┐     ┌────────┐
│TERMIN- │ │RETIRE- │     │DEATH   │     │HARDSHIP│     │IN-     │
│ATION   │ │MENT    │     │        │     │        │     │SERVICE │
└───┬────┘ └───┬────┘     └───┬────┘     └───┬────┘     └───┬────┘
    │          │              │              │              │
    ▼          ▼              ▼              ▼              ▼
┌────────┐ ┌────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│Verify  │ │Verify  │   │Verify    │   │Verify    │   │Verify age│
│term    │ │retire- │   │death     │   │hardship  │   │and plan  │
│date    │ │ment    │   │certif.   │   │documen-  │   │allows    │
│in HR   │ │date/age│   │& benefi- │   │tation    │   │          │
│records │ │        │   │ciary     │   │meets IRS │   │          │
└───┬────┘ └───┬────┘   └────┬─────┘   │safe      │   └────┬─────┘
    │          │             │         │harbor    │        │
    └──────────┴─────────────┴─────────┴──────────┴────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │ B. VERIFY AUTHORIZATION │
                    │                         │
                    │ □ Signed distribution   │
                    │   form on file?         │
                    │ □ Spousal consent       │
                    │   (if required)?        │
                    │ □ Proper approvals?     │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │ C. VERIFY VESTING       │
                    │                         │
                    │ □ Calculate YOS         │
                    │ □ Apply vesting sched   │
                    │ □ Verify vested balance │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │ D. VERIFY CALCULATION   │
                    │                         │
                    │ □ Vested balance        │
                    │ □ Outstanding loans     │
                    │ □ Net distribution      │
                    │ □ Tax withholding       │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │ E. VERIFY 1099-R        │
                    │                         │
                    │ □ Matches distribution  │
                    │ □ Proper code used      │
                    │ □ Withholding reported  │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │ F. DOCUMENT RESULTS     │
                    └─────────────────────────┘
```

---

## Compliance Testing Decision Tree

### Which Tests Are Required?

```
┌─────────────────────────────────────────────────────────────────────┐
│                 COMPLIANCE TESTING REQUIREMENTS                      │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ Is the plan a SAFE      │
                    │ HARBOR 401(k)?          │
                    └───────────┬─────────────┘
                                │
                ┌───────────────┴───────────────┐
                │                               │
                ▼                               ▼
           ┌─────────┐                     ┌─────────┐
           │   YES   │                     │   NO    │
           └────┬────┘                     └────┬────┘
                │                               │
                ▼                               ▼
    ┌─────────────────────┐        ┌─────────────────────┐
    │ EXEMPT FROM:        │        │ ALL TESTS REQUIRED: │
    │ □ ADP Test          │        │ □ ADP Test          │
    │ □ ACP Test (match)  │        │ □ ACP Test          │
    │ □ Top-Heavy (only if│        │ □ Top-Heavy Test    │
    │   no other $ go in) │        │ □ Coverage (410b)   │
    │                     │        │ □ 415 Limits        │
    │ STILL REQUIRED:     │        │ □ 401(a)(17) Limit  │
    │ □ Coverage (410b)   │        │                     │
    │ □ 415 Limits        │        │                     │
    │ □ 401(a)(17) Limit  │        │                     │
    └─────────────────────┘        └─────────────────────┘

                        ┌───────────────────────────┐
                        │     TOP-HEAVY TEST        │
                        └─────────────┬─────────────┘
                                      │
                                      ▼
                        ┌─────────────────────────────┐
                        │ Key Employee accounts       │
                        │ > 60% of total plan assets? │
                        └─────────────┬───────────────┘
                                      │
                      ┌───────────────┴───────────────┐
                      │                               │
                      ▼                               ▼
                 ┌─────────┐                     ┌─────────┐
                 │   YES   │                     │   NO    │
                 │TOP-HEAVY│                     │NOT TOP- │
                 └────┬────┘                     │HEAVY    │
                      │                          └─────────┘
                      ▼
           ┌─────────────────────────┐
           │ Minimum contribution    │
           │ required for non-key    │
           │ employees (3% of comp)  │
           └─────────────────────────┘
```

A safe harbor plan escapes top-heavy testing only if its sole contributions are elective deferrals and safe harbor contributions ([IRS](https://www.irs.gov/retirement-plans/is-my-401k-top-heavy)). Employee after-tax contributions are always ACP tested.

---

## ADP/ACP Test Failure Response

```
┌─────────────────────────────────────────────────────────────────────┐
│                  ADP/ACP TEST FAILURE RESPONSE                       │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ Did the plan FAIL the   │
                    │ ADP or ACP test?        │
                    └───────────┬─────────────┘
                                │
                ┌───────────────┴───────────────┐
                │                               │
                ▼                               ▼
           ┌─────────┐                     ┌─────────┐
           │ PASSED  │                     │ FAILED  │
           │         │                     │         │
           │Document │                     └────┬────┘
           │results  │                          │
           └─────────┘                          ▼
                              ┌──────────────────────────────┐
                              │ CORRECTION OPTIONS:          │
                              │                              │
                              │ ① Distribute excess to HCEs  │
                              │ ② Make QNEC to NHCEs         │
                              │ ③ Combination of both        │
                              │ ④ Recharacterize (if allowed)│
                              └──────────────┬───────────────┘
                                             │
                                             ▼
                    ┌─────────────────────────────────────────────┐
                    │             CORRECTION DEADLINES            │
                    └─────────────────────────────────────────────┘
                                             │
         ┌───────────────────────────────────┴───────────────────┐
         │                                                       │
         ▼                                                       ▼
┌─────────────────────────┐                     ┌─────────────────────────┐
│   CORRECTIVE            │                     │   QNEC                  │
│   DISTRIBUTION          │                     │   CONTRIBUTION          │
│                         │                     │                         │
│   Deadline:             │                     │   Deadline:             │
│   2½ months after       │                     │   12 months after       │
│   plan year end         │                     │   plan year end         │
│   (March 15 for         │                     │   (Dec 31 for           │
│   calendar year)        │                     │   calendar year)        │
│                         │                     │                         │
│   Tax consequences:     │                     │   Employer deduction:   │
│   - Taxable to HCE      │                     │   - Deductible when     │
│   - 10% excise tax on   │                     │     contributed         │
│     EMPLOYER if later   │                     │                         │
└─────────────────────────┘                     └─────────────────────────┘
                                             │
                                             ▼
                    ┌─────────────────────────────────────────────┐
                    │     WHAT IF DEADLINE IS MISSED?             │
                    │                                             │
                    │  ► After 12 months: correct under EPCRS     │
                    │    (Rev. Proc. 2026-34)                     │
                    │  ► Self-correct (SCP) if eligible, or file  │
                    │    under VCP and pay the user fee           │
                    └─────────────────────────────────────────────┘
```

---

## Audit Finding Classification

### Classifying Internal Control Deficiencies

```
┌─────────────────────────────────────────────────────────────────────┐
│              INTERNAL CONTROL DEFICIENCY EVALUATION                  │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ Is there a deficiency   │
                    │ in internal control?    │
                    └───────────┬─────────────┘
                                │
                ┌───────────────┴───────────────┐
                │                               │
                ▼                               ▼
           ┌─────────┐                     ┌─────────┐
           │   NO    │                     │   YES   │
           │         │                     │         │
           │(Document│                     └────┬────┘
           │  clean) │                          │
           └─────────┘                          │
                                                ▼
                              ┌────────────────────────────────────┐
                              │ Evaluate LIKELIHOOD of misstatement│
                              │                                    │
                              │ Could the deficiency result in a   │
                              │ misstatement?                      │
                              └─────────────────┬──────────────────┘
                                                │
                    ┌───────────────────────────┴─────────┐
                    │                                     │
                    ▼                                     ▼
           ┌────────────────┐                    ┌────────────────────────┐
           │ Remote         │                    │ Reasonable possibility │
           │ likelihood     │                    │ (reasonably possible   │
           │                │                    │ or probable)           │
           └───────┬────────┘                    └───────────┬────────────┘
                   │                                         │
                   ▼                                         ▼
           ┌────────────────┐              ┌────────────────────────────────┐
           │ Deficiency     │              │ Evaluate MAGNITUDE of the      │
           │ (use judgment  │              │ potential misstatement, alone  │
           │ on whether to  │              │ and combined with other        │
           │ communicate)   │              │ deficiencies                   │
           └────────────────┘              └───────────────┬────────────────┘
                                                           │
                    ┌──────────────────────────────────────┤
                    │                                      │
                    ▼                                      ▼
           ┌─────────────────────┐            ┌─────────────────────────┐
           │ Less than material, │            │ MATERIAL                │
           │ but important       │            │ misstatement might not  │
           │ enough to merit     │            │ be prevented, or caught │
           │ attention           │            │ and corrected in time   │
           └──────────┬──────────┘            └────────────┬────────────┘
                      │                                    │
                      ▼                                    ▼
           ┌─────────────────────┐            ┌─────────────────────────┐
           │ SIGNIFICANT         │            │ MATERIAL WEAKNESS       │
           │ DEFICIENCY          │            │                         │
           │                     │            │ Requires written        │
           │ Communicate in      │            │ communication to those  │
           │ writing to those    │            │ charged with governance │
           │ charged with        │            │                         │
           │ governance          │            │ Consider effect on risk │
           └─────────────────────┘            │ assessment and testing  │
                                              └─────────────────────────┘
```

Based on AU-C Section 265, paraphrased. A material weakness in controls does not by itself modify the opinion on the financial statements; a material misstatement or lack of evidence does.

---

## Opinion Modification Decisions

### Determining the Appropriate Audit Opinion

```
┌─────────────────────────────────────────────────────────────────────┐
│                    AUDIT OPINION DECISION TREE                       │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ Is this an ERISA        │
                    │ 103(a)(3)(C) audit?     │
                    └───────────┬─────────────┘
                                │
                ┌───────────────┴───────────────┐
                │                               │
                ▼                               ▼
           ┌─────────┐                     ┌─────────┐
           │   YES   │                     │   NO    │
           └────┬────┘                     │(Full    │
                │                          │ Scope)  │
                ▼                          └────┬────┘
    ┌─────────────────────┐                     │
    │ Use the TWO-PART    │                     │
    │ opinion in AU-C 703 │                     │
    │ (not a disclaimer). │                     │
    │ The election is NOT │                     │
    │ a scope limitation. │                     │
    │ Now evaluate the    │                     │
    │ rest of the audit:  │                     │
    └──────────┬──────────┘                     │
               │                                │
               └────────────────┬───────────────┘
                                │
                                ▼
                  ┌───────────────────────────────┐
                  │ Are there MATERIAL            │
                  │ misstatements in the          │
                  │ financial statements?         │
                  └───────────────┬───────────────┘
                                  │
                  ┌───────────────┴───────────────┐
                  │                               │
                  ▼                               ▼
             ┌─────────┐                     ┌─────────┐
             │   NO    │                     │   YES   │
             └────┬────┘                     └────┬────┘
                  │                               │
                  ▼                               ▼
     ┌────────────────────────┐    ┌────────────────────────────┐
     │ Is there a SCOPE       │    │ Are the misstatements      │
     │ LIMITATION?            │    │ PERVASIVE?                 │
     └────────────┬───────────┘    └─────────────┬──────────────┘
                  │                              │
      ┌───────────┴───────────┐      ┌───────────┴───────────┐
      │                       │      │                       │
      ▼                       ▼      ▼                       ▼
 ┌─────────┐             ┌─────────┐ ┌─────────┐       ┌─────────┐
 │   NO    │             │   YES   │ │   NO    │       │   YES   │
 └────┬────┘             └────┬────┘ └────┬────┘       └────┬────┘
      │                       │           │                 │
      ▼                       ▼           ▼                 ▼
┌──────────────┐   ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ UNMODIFIED   │   │ Is limitation│ │ QUALIFIED    │ │ ADVERSE      │
│ OPINION      │   │ pervasive?   │ │ OPINION      │ │ OPINION      │
│              │   └──────┬───────┘ │              │ │              │
│ (Clean)      │          │         │ "Except for" │ │ F/S do NOT   │
│              │    ┌─────┴─────┐   │ language     │ │ present      │
└──────────────┘    │           │   │              │ │ fairly       │
                    ▼           ▼   └──────────────┘ └──────────────┘
               ┌────────┐  ┌────────┐
               │   NO   │  │   YES  │
               └────┬───┘  └────┬───┘
                    │           │
                    ▼           ▼
             ┌──────────────┐ ┌──────────────┐
             │ QUALIFIED    │ │ DISCLAIMER   │
             │ OPINION      │ │ OF OPINION   │
             │              │ │              │
             │ "Except for" │ │ Unable to    │
             │ scope        │ │ express      │
             │ limitation   │ │ opinion      │
             └──────────────┘ └──────────────┘
```

**Two-part opinion for an ERISA Section 103(a)(3)(C) audit (paraphrased from AU-C 703):**
1. Amounts and disclosures *other than* those agreed to or derived from the certified investment information are presented fairly, in all material respects, in accordance with GAAP
2. The certified investment information in the statements agrees to, or is derived from, in all material respects, the information the qualified institution certified

A disclaimer is only for a real, pervasive lack of evidence, such as missing payroll or participant records.

---

## Late Contribution Evaluation

```
┌──────────────────────────────────────────────────────────────────┐
│                 LATE CONTRIBUTION DECISION TREE                  │
└────────────────────────────────┬─────────────────────────────────┘
                                 │
                                 ▼
            ┌─────────────────────────────────────────┐
            │ Did the plan have fewer than 100        │
            │ participants at start of the plan year, │
            │ AND was the money deposited within      │
            │ 7 business days of withholding?         │
            └────────────────────┬────────────────────┘
                                 │
              ┌──────────────────┴──────────────────┐
              │                                     │
              ▼                                     ▼
         ┌─────────┐                           ┌─────────┐
         │   YES   │                           │   NO    │
         └────┬────┘                           └────┬────┘
              │                                     │
              ▼                                     ▼
      ┌───────────────┐          ┌─────────────────────────────────────┐
      │ TIMELY        │          │ Was it deposited as soon as the     │
      │ (safe harbor) │          │ employer could REASONABLY separate  │
      │               │          │ it from its general assets?         │
      │ Document      │          │ Compare with the employer's own     │
      └───────────────┘          │ fastest or usual deposit times.     │
                                 └──────────────────┬──────────────────┘
                                                    │
                          ┌─────────────────────────┴─────┐
                          │                               │
                          ▼                               ▼
                     ┌─────────┐          ┌───────────────────────────────┐
                     │   YES   │          │   NO: LATE                    │
                     └────┬────┘          │                               │
                          │               │ 1. Deposit it; calculate and  │
                          ▼               │    deposit lost earnings      │
                  ┌───────────────┐       │ 2. Report on Form 5500 line   │
                  │ TIMELY        │       │    4a and Schedule of         │
                  │               │       │    Delinquent Contributions   │
                  │ Document the  │       │ 3. It IS a prohibited         │
                  │ reasoning     │       │    transaction: file Form     │
                  └───────────────┘       │    5330 unless exempt         │
                                          │ 4. Consider VFCP or its Self- │
                                          │    Correction Component       │
                                          └───────────────────────────────┘
```

The 7-business-day safe harbor does **not** apply to plans with 100 or more participants. For them, a deposit on day 5 can still be late if the employer usually manages day 2. The 15th business day of the following month is an outer limit, never a safe harbor (29 CFR 2510.3-102).

---

## Participant Loan Compliance

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PARTICIPANT LOAN TESTING                          │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ Does plan allow loans?  │
                    └───────────┬─────────────┘
                                │
                ┌───────────────┴───────────────┐
                │                               │
                ▼                               ▼
           ┌─────────┐                     ┌─────────┐
           │   NO    │                     │   YES   │
           └────┬────┘                     └────┬────┘
                │                               │
                ▼                               │
    ┌─────────────────────┐                     │
    │ N/A - Document      │                     │
    │ no loans allowed    │                     │
    └─────────────────────┘                     │
                                                ▼
                              ┌────────────────────────────────────┐
                              │        FOR EACH SAMPLED LOAN       │
                              └─────────────────┬──────────────────┘
                                                │
    ┌───────────────────────────────────────────┴───────────────────┐
    │                           │                                   │
    ▼                           ▼                                   ▼
┌─────────────┐          ┌─────────────┐                  ┌─────────────┐
│ AMOUNT TEST │          │ TERM TEST   │                  │ REPAYMENT   │
│             │          │             │                  │ TEST        │
│ Maximum =   │          │ Maximum 5   │                  │             │
│ LESSER of:  │          │ years       │                  │ Level       │
│             │          │ (or longer  │                  │ amortization│
│ • 50% of    │          │  for home   │                  │ required    │
│   vested    │          │  purchase)  │                  │ (quarterly  │
│   balance   │          │             │                  │  at minimum)│
│             │          │             │                  │             │
│ • $50,000*  │          └──────┬──────┘                  └──────┬──────┘
│             │                 │                                │
└──────┬──────┘                 │                                │
       │                        │                                │
       ▼                        ▼                                ▼
┌─────────────────┐    ┌─────────────────┐             ┌─────────────────┐
│ *$50,000 reduced│    │ Is loan term    │             │ Are payments    │
│  by highest     │    │ ≤ 5 years?      │             │ level and at    │
│  outstanding    │    │ (or proper home │             │ least quarterly?│
│  loan in past   │    │  exception)     │             │                 │
│  12 months      │    │                 │             │                 │
└────────┬────────┘    └────────┬────────┘             └────────┬────────┘
         │                      │                               │
  ┌──────┴──────┐       ┌───────┴───────┐              ┌────────┴───────┐
  │             │       │               │              │                │
  ▼             ▼       ▼               ▼              ▼                ▼
┌────┐        ┌────┐  ┌────┐          ┌────┐        ┌────┐           ┌────┐
│PASS│        │FAIL│  │PASS│          │FAIL│        │PASS│           │FAIL│
└──┬─┘        └──┬─┘  └──┬─┘          └──┬─┘        └──┬─┘           └──┬─┘
   │             │       │               │             │                │
   │             │       │               │             │                │
   └─────────────┴───────┴───────────────┴─────────────┴────────────────┘
                                         │
                                         ▼
                               ┌───────────────────┐
                               │ ANY FAILURES?     │
                               └─────────┬─────────┘
                                         │
                         ┌───────────────┴───────────────┐
                         │                               │
                         ▼                               ▼
                    ┌─────────┐                     ┌─────────┐
                    │   NO    │                     │   YES   │
                    │         │                     │         │
                    │Document │                     └────┬────┘
                    │clean    │                          │
                    └─────────┘                          ▼
                                          ┌────────────────────────────┐
                                          │ DEEMED DISTRIBUTION        │
                                          │ (unless corrected in time) │
                                          │                            │
                                          │ • Taxable to participant   │
                                          │ • 10% penalty if < 59½     │
                                          │ • Report on Form 1099-R    │
                                          │ • Try cure period or EPCRS │
                                          │   correction first         │
                                          └────────────────────────────┘
```

The amount limits apply to the new loan plus any existing loans. The $50,000 is reduced only by the amount by which the highest balance in the past 12 months exceeds the current balance. A plan may also allow up to $10,000 even if that is more than 50%. See [Loans](401k-loans.md#maximum-loan-amount).

A failed tax test (IRC 72(p)) is not automatically a prohibited transaction. A loan becomes one if it fails ERISA 408(b)(1), for example a below-market rate or a loan offered only to owners. Missed payments may be cured up to the end of the calendar quarter after the quarter of the miss, if the plan allows ([IRS](https://www.irs.gov/retirement-plans/issue-snapshot-plan-loan-cure-period)).

---

## Prohibited Transaction Identification

```
┌─────────────────────────────────────────────────────────────────────┐
│              PROHIBITED TRANSACTION IDENTIFICATION                   │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ Is there a transaction  │
                    │ with a PARTY-IN-        │
                    │ INTEREST?               │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────────────────────────────┐
                    │ PARTIES-IN-INTEREST include:                    │
                    │                                                 │
                    │ • Fiduciaries                                   │
                    │ • Service providers                             │
                    │ • Employer (plan sponsor)                       │
                    │ • Employee organizations (unions)               │
                    │ • 50% owners                                    │
                    │ • Relatives of above                            │
                    │ • Entities owned/controlled by above            │
                    └─────────────────────────┬───────────────────────┘
                                              │
                              ┌───────────────┴───────────────┐
                              │                               │
                              ▼                               ▼
                         ┌─────────┐                     ┌─────────┐
                         │   NO    │                     │   YES   │
                         │         │                     │         │
                         │Not PT   │                     └────┬────┘
                         └─────────┘                          │
                                                              ▼
                                            ┌────────────────────────────┐
                                            │ Is the transaction one of: │
                                            │                            │
                                            │ □ Sale/exchange of property│
                                            │ □ Loan or extension of     │
                                            │   credit                   │
                                            │ □ Furnishing goods/services│
                                            │ □ Transfer of plan assets  │
                                            │ □ Use of plan assets by/   │
                                            │   for party-in-interest    │
                                            └─────────────┬──────────────┘
                                                          │
                                          ┌───────────────┴───────────────┐
                                          │                               │
                                          ▼                               ▼
                                     ┌─────────┐                     ┌─────────┐
                                     │   NO    │                     │   YES   │
                                     │         │                     │         │
                                     │Not PT   │                     └────┬────┘
                                     └─────────┘                          │
                                                                          ▼
                                                        ┌────────────────────────────┐
                                                        │ Does an EXEMPTION apply?   │
                                                        └─────────────┬──────────────┘
                                                                      │
                                          ┌───────────────────────────┴──────────────┐
                                          │                                          │
                                          ▼                                          ▼
    ┌─────────────────────────────────────────────────────────────┐            ┌─────────┐
    │                    COMMON EXEMPTIONS                         │            │   NO    │
    │                                                              │            │EXEMPTION│
    │ □ 408(b)(1): Loans to participants (if meets requirements)   │            └────┬────┘
    │ □ 408(b)(2): Reasonable compensation for services            │                 │
    │ □ 408(b)(8): Bank and insurance company pooled funds         │                 │
    │ □ 408(c)(2): Reasonable compensation for fiduciaries         │                 │
    │ □ 408(c)(1): Receipt of benefits as a participant            │                 │
    │ □ 408(e): Purchase of employer securities (limitations)      │                 │
    │ □ Class exemptions (e.g., PTEs for specific transactions)    │                 │
    └─────────────────────────────────┬────────────────────────────┘                 │
                                      │                                              │
                      ┌───────────────┴───────────────┐                              │
                      │                               │                              │
                      ▼                               ▼                              ▼
                 ┌─────────┐                     ┌─────────┐              ┌─────────────────┐
                 │EXEMPTION│                     │EXEMPTION│              │ PROHIBITED      │
                 │APPLIES  │                     │ DOES    │              │ TRANSACTION     │
                 │         │                     │ NOT     │              │                 │
                 │Document │                     │ APPLY   │              │ • Report on     │
                 │exemption│                     └────┬────┘              │   Schedule G    │
                 │relied on│                          │                   │ • Excise tax    │
                 └─────────┘                          │                   │   under IRC 4975│
                                                      │                   │ • Correction    │
                                                      └─────────────────► │   required      │
                                                                          └─────────────────┘
```

---

## Form 5500 Reconciliation

```
┌─────────────────────────────────────────────────────────────────────┐
│                    FORM 5500 RECONCILIATION                          │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────────────────────────────┐
                    │         COMPARE AUDITED F/S TO FORM 5500        │
                    └─────────────────────────┬───────────────────────┘
                                              │
    ┌─────────────────────────────────────────┴─────────────────────────┐
    │                             │                                     │
    ▼                             ▼                                     ▼
┌───────────────┐         ┌───────────────┐                   ┌───────────────┐
│ NET ASSETS    │         │ CONTRIBUTIONS │                   │ BENEFITS PAID │
│               │         │               │                   │               │
│ F/S Net Assets│         │ F/S Total     │                   │ F/S Benefits  │
│     vs        │         │ Contributions │                   │ Paid          │
│ Sch H Line 1l │         │     vs        │                   │     vs        │
│               │         │ 5500 Sch H    │                   │ 5500 Sch H    │
│               │         │ Line 2a       │                   │ Line 2e       │
└───────┬───────┘         └───────┬───────┘                   └───────┬───────┘
        │                         │                                   │
        ▼                         ▼                                   ▼
┌──────────────┐          ┌──────────────┐                    ┌──────────────┐
│   AGREE?     │          │   AGREE?     │                    │   AGREE?     │
└──────┬───────┘          └──────┬───────┘                    └──────┬───────┘
       │                         │                                   │
   ┌───┴───┐                 ┌───┴───┐                           ┌───┴───┐
   │       │                 │       │                           │       │
   ▼       ▼                 ▼       ▼                           ▼       ▼
 ┌───┐   ┌───┐             ┌───┐   ┌───┐                       ┌───┐   ┌───┐
 │YES│   │NO │             │YES│   │NO │                       │YES│   │NO │
 └─┬─┘   └─┬─┘             └─┬─┘   └─┬─┘                       └─┬─┘   └─┬─┘
   │       │                 │       │                           │       │
   ▼       │                 ▼       │                           ▼       │
  ┌─┐      │                ┌─┐      │                          ┌─┐      │
  │✓│      │                │✓│      │                          │✓│      │
  └─┘      │                └─┘      │                          └─┘      │
           ▼                         ▼                                   ▼
    ┌──────────────────────────────────────────────────────────────────────┐
    │                        DIFFERENCES NOTED                              │
    │                                                                       │
    │   COMMON RECONCILING ITEMS:                                           │
    │                                                                       │
    │   1. Timing differences (contributions in transit)                    │
    │   2. Classification differences (loans as investments vs receivables)│
    │   3. Benefit payments vs distributions (include corrective distrib.) │
    │   4. Transfer activity (plan-to-plan transfers)                       │
    │   5. Deemed distributions (defaulted loans)                           │
    └──────────────────────────────────┬───────────────────────────────────┘
                                       │
                                       ▼
                         ┌─────────────────────────────────┐
                         │ Can ALL differences be          │
                         │ explained and documented?       │
                         └───────────────┬─────────────────┘
                                         │
                         ┌───────────────┴───────────────┐
                         │                               │
                         ▼                               ▼
                    ┌─────────┐                     ┌─────────┐
                    │   YES   │                     │   NO    │
                    │         │                     │         │
                    │Document │                     └────┬────┘
                    │recon    │                          │
                    │note     │                          ▼
                    └─────────┘              ┌─────────────────────────┐
                                             │ INVESTIGATE             │
                                             │                         │
                                             │ • Error in F/S?         │
                                             │ • Error in Form 5500?   │
                                             │ • Request correction    │
                                             │ • Document resolution   │
                                             └─────────────────────────┘
```

---

## First-Year Audit Decision Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                     FIRST-YEAR AUDIT DECISIONS                       │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │ Why is this a           │
                    │ first-year audit?       │
                    └───────────┬─────────────┘
                                │
    ┌───────────────────────────┼───────────────────────────┐
    │                           │                           │
    ▼                           ▼                           ▼
┌─────────────┐         ┌─────────────┐             ┌─────────────┐
│ NEW PLAN    │         │ FIRST AUDIT │             │ CHANGE OF   │
│             │         │ AFTER       │             │ AUDITORS    │
│ Plan was    │         │ GROWTH      │             │             │
│ established │         │             │             │ New auditor │
│ and hit     │         │ Exceeded    │             │ replacing   │
│ audit       │         │ 100         │             │ predecessor │
│ threshold   │         │ threshold   │             │             │
└──────┬──────┘         └──────┬──────┘             └──────┬──────┘
       │                       │                           │
       ▼                       ▼                           ▼
┌──────────────────┐  ┌──────────────────┐    ┌──────────────────────┐
│ UNIQUE           │  │ UNIQUE           │    │ UNIQUE               │
│ CONSIDERATIONS:  │  │ CONSIDERATIONS:  │    │ CONSIDERATIONS:      │
│                  │  │                  │    │                      │
│ □ No prior audit │  │ □ May have       │    │ □ Contact            │
│ □ No opening     │  │   unaudited      │    │   predecessor        │
│   balance audit  │  │   prior years    │    │ □ Review prior       │
│ □ Verify plan    │  │ □ Opening        │    │   workpapers         │
│   qualified      │  │   balances from  │    │ □ Understand reason  │
│ □ Test from      │  │   prior Form     │    │   for change         │
│   inception      │  │   5500           │    │ □ Prior year         │
│                  │  │ □ Consider prior │    │   workpapers         │
│                  │  │   year testing   │    │   available          │
└────────┬─────────┘  └────────┬─────────┘    └──────────┬───────────┘
         │                     │                         │
         └─────────────────────┴─────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────────────────┐
                    │      OPENING BALANCE PROCEDURES     │
                    └─────────────────┬───────────────────┘
                                      │
                                      ▼
                    ┌─────────────────────────────────────────────────┐
                    │ 1. Obtain prior year financial statements      │
                    │    (audited or unaudited)                      │
                    │                                                 │
                    │ 2. Reconcile opening balances to:               │
                    │    • Prior year closing balances                │
                    │    • Prior year Form 5500                       │
                    │    • Trust statements                           │
                    │                                                 │
                    │ 3. For NEW PLANS: Verify initial contributions  │
                    │    and participant accounts from inception      │
                    │                                                 │
                    │ 4. For PREDECESSOR AUDITS: Review prior year    │
                    │    workpapers if access granted                 │
                    │                                                 │
                    │ 5. Perform substantive testing on opening       │
                    │    balances sufficient to support opinion       │
                    └─────────────────────────────────────────────────┘
                                      │
                                      ▼
                    ┌─────────────────────────────────────┐
                    │ Can opening balances be verified    │
                    │ to auditor's satisfaction?          │
                    └─────────────────┬───────────────────┘
                                      │
                      ┌───────────────┴───────────────┐
                      │                               │
                      ▼                               ▼
                 ┌─────────┐                     ┌─────────┐
                 │   YES   │                     │   NO    │
                 │         │                     │         │
                 │Proceed  │                     └────┬────┘
                 │with     │                          │
                 │audit    │                          ▼
                 └─────────┘              ┌─────────────────────────┐
                                          │ Consider:               │
                                          │                         │
                                          │ • Expanded procedures   │
                                          │ • Scope limitation      │
                                          │ • Qualified opinion     │
                                          │ • Decline engagement    │
                                          └─────────────────────────┘
```

---

## Quick Reference: Decision Tree Index

| Decision Area | Key Question | See Section |
|--------------|--------------|-------------|
| Audit Required? | 100+ participants with account balances? | [Audit Requirement](#audit-requirement-decision-tree) |
| Limited vs Full Scope | Valid certification available? | [Limited vs Full](#limited-scope-vs-full-scope) |
| Valid Certification | Meets all DOL requirements? | [Certification Evaluation](#certification-evaluation) |
| Late Contribution | Deposited as soon as reasonably possible? | [Late Contribution](#late-contribution-evaluation) |
| Loan Compliance | Meets 72(p) requirements? | [Loan Compliance](#participant-loan-compliance) |
| Prohibited Transaction | Transaction with party-in-interest? | [PT Identification](#prohibited-transaction-identification) |
| Finding Classification | Material weakness or significant deficiency? | [Finding Classification](#audit-finding-classification) |
| Opinion Type | Any modifications needed? | [Opinion Modification](#opinion-modification-decisions) |
| First-Year Audit | What additional procedures needed? | [First-Year Audit](#first-year-audit-decision-flow) |

---

## Document History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024 | Initial release |
| 1.1 | December 2026 | Corrected opinion tree (no disclaimer for 103(a)(3)(C) audits), 80-120 rule, deficiency classification, late deposit, loan and exemption trees |

---

*These flowcharts are designed as quick reference guides. Professional judgment should always be applied when making audit decisions. Consult firm guidance and professional standards for complex situations.*

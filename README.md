# Fair Lending Risk Assessment

**Lauren Atkens | AI-assisted independent simulation | December 2026**

An illustrative assessment of a fictional digital lender from application through servicing. This sample demonstrates risk identification, prioritization, control recommendations and analysis of synthetic approval outcomes. It is not a study of an employer, evidence of a real disparity, or a legal opinion.

[Full case study](https://laurenly1.github.io/atkportfolio/work/fair-lending/) · [Assessment brief (PDF)](https://laurenly1.github.io/atkportfolio/fair-lending.pdf) · [Full synthetic dataset (CSV)](https://laurenly1.github.io/atkportfolio/synthetic-fair-lending-applications.csv)

## Approach

1. Map risks across application, underwriting, pricing, adverse-action notices, servicing and change management.
2. Prioritize risks by hypothetical impact and uncertainty about controls; identify proposed control owners.
3. Compare approval rates of two abstract fictional cohorts in one illustrative credit band.
4. Treat any observed difference as a screening signal, document limitations and propose follow-up.

## Illustrative results

| Cohort | Applications | Approved | Approval rate |
| --- | ---: | ---: | ---: |
| A | 20 | 15 | 75% |
| B | 20 | 11 | 55% |

Difference: 20 percentage points. Approval-rate ratio (B/A): 0.55 ÷ 0.75 ≈ 0.73. These are descriptive results only, not a significance test or a regulatory conclusion.

## Risk register

| Risk | Priority | Proposed control or test | Proposed owner |
| --- | --- | --- | --- |
| Unequal access or inconsistent underwriting | High | Review criteria and overrides; compare comparable applicants | Credit + Compliance |
| Inconsistent pricing or terms | High | Review offers accounting for relevant credit factors; document overrides | Credit Risk |
| Adverse-action notice defects | High | Reconcile dates and reasons against completed applications | Servicing + Compliance |
| Unequal servicing treatment | High | Sample assistance, complaints and escalation decisions | Servicing |
| Weak change oversight | Medium | Document approval, testing and monitoring for model/policy changes | Product + Compliance |

## Proposed monitoring and escalation

- Verify data quality, decision criteria, legitimate credit factors and override documentation before further analysis.
- Escalate unexplained differences to the fictional Compliance/Credit owners; track corrective actions and retest after any approved changes.
- Review change approvals and periodic monitoring evidence. Use counsel-approved data collection and access methods.

## Work products

- [Risk register excerpt](risk-register.csv) — editable five-risk register reflecting the published case.
- [Full risk register (CSV)](https://laurenly1.github.io/atkportfolio/fair-lending-risk-register.csv)
- [Synthetic applications (CSV)](https://laurenly1.github.io/atkportfolio/synthetic-fair-lending-applications.csv)
- [Assessment brief (PDF)](https://laurenly1.github.io/atkportfolio/fair-lending.pdf)

## References and limitations

- [CFPB Regulation B § 1002.4 — General rules](https://www.consumerfinance.gov/rules-policy/regulations/1002/4/)
- [CFPB Compliance management review examination procedures](https://www.consumerfinance.gov/compliance/supervision-examinations/compliance-management-review-examination-procedures/)

All 40 records, risk ratings and owners are fictional. Groups A and B are abstract cohorts, not demographic or protected-class categories. The small constructed sample cannot establish causation, discrimination or compliance. No production testing, investigation or remediation was performed.

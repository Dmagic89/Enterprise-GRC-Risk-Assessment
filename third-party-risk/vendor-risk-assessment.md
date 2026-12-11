# Third-Party Vendor Risk Assessment

## 1. Assessment Overview

- **Organization:** NorthStar Financial Services
- **Vendor:** Simulated Payroll Service Provider
- **Risk ID:** RISK-004
- **Assessment Date:** December 9, 2026
- **Assessment Type:** Pre-Onboarding Third-Party Risk Assessment
- **Business Function:** Payroll Processing
- **Risk Owner:** Director of Human Resources
- **Control Owner:** Vendor Security and Compliance Team

## 2. Assessment Objective

Evaluate the vendor's cybersecurity controls, data protection practices, regulatory exposure, and ability to securely process sensitive employee information before establishing a business relationship.

## 3. Assessment Scope

The assessment included:

- Vendor security questionnaire review
- SOC 2 Type II report review
- Identity and access management
- Vulnerability and patch management
- Incident response and breach notification
- Data retention and secure disposal
- Contractual security requirements

## 4. Identified Security Findings

| Finding ID | Security Finding | Potential Business Impact |
|---|---|---|
| TPR-001 | Breach notification permitted within 30 days | Delayed incident response and potential regulatory exposure |
| TPR-002 | No guaranteed secure data deletion following contract termination | Unauthorized data retention and privacy exposure |
| TPR-003 | Unclear historical breach disclosures | Insufficient visibility into vendor security history |
| TPR-004 | Three terminated employees retained system access for 14 days | Unauthorized access and insider threat exposure |
| TPR-005 | Four critical vulnerabilities remained unpatched for 60 days, exceeding the vendor's 15-day policy | Increased exposure to exploitation and unauthorized access |

## 5. Risk Evaluation

| Assessment | Inherent Risk | Current Assessed Vendor Risk |
|---|---|---|
| Likelihood | 4 — Likely | 4 — Likely |
| Impact | 5 — Severe | 5 — Severe |
| Risk Score | 20 | 20 |
| Risk Rating | Critical | Critical |

The current assessed vendor risk remains Critical because corrective actions have not been independently validated.

This rating represents the potential risk associated with engaging the vendor. NorthStar has not onboarded the vendor or transferred sensitive employee information.

## 6. Required Corrective Actions

If the vendor is reconsidered, the following requirements must be satisfied:

- Establish contractual breach notification within 48 hours of discovery, or sooner where legally required.
- Provide clarification and documentation regarding historical security incidents.
- Revoke employee access immediately upon effective termination.
- Remediate critical vulnerabilities within established policy requirements.
- Implement documented data retention and secure deletion requirements.
- Provide certificates of destruction when applicable.
- Establish contractual audit rights and data protection obligations.
- Conduct root cause analysis for identified control failures.
- Provide supporting evidence demonstrating effective remediation.

## 7. Evidence Requirements

The following evidence must be reviewed before reconsidering vendor approval:

- IT remediation and change management tickets
- Updated security policies and contractual agreements
- Employee termination records and account disablement logs
- Updated vulnerability scan results
- Root cause analysis documentation
- Historical security incident disclosures
- Data retention and secure deletion procedures
- Evidence demonstrating sustained control effectiveness

Vendor statements alone are insufficient to validate remediation.

## 8. Final Risk Treatment Decision

**Recommended Risk Treatment:** Avoid

**Vendor Onboarding Recommendation:** Reject

**Risk Status:** Rejection Recommended — Pending Management Approval

The vendor demonstrated multiple security control deficiencies, including failure to comply with its own vulnerability remediation policy and inadequate employee access termination procedures.

These findings, combined with delayed breach notification requirements and insufficient data deletion guarantees, present an unacceptable level of potential risk to sensitive employee information.

NorthStar should pursue alternative payroll service providers with stronger security governance and demonstrated control effectiveness.

## 9. Next Steps

- Communicate assessment findings to management and procurement.
- Obtain formal approval of the vendor rejection recommendation.
- Confirm that no sensitive employee information has been transferred.
- Document the final procurement decision.
- Evaluate alternative payroll vendors.

**Decision Deadline:** December 12, 2026

## 10. NIST CSF 2.0 Alignment

| Control Reference | Description |
|---|---|
| GV.SC-05 | Establish cybersecurity requirements within supplier agreements. |
| GV.SC-06 | Perform due diligence before entering third-party relationships. |
| GV.SC-07 | Identify, assess, document, and monitor supplier cybersecurity risks. |

## Disclaimer

This assessment is part of a simulated enterprise cybersecurity governance, risk, and compliance portfolio project. All vendor findings and organizational details are fictional and intended for educational and professional development purposes.

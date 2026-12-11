# SOC 2 Type II Report — Security Findings Review

## 1. Assessment Overview

- **Organization:** NorthStar Financial Services
- **Vendor:** Simulated Payroll Service Provider
- **Review Date:** December 9, 2026
- **Report Type:** SOC 2 Type II
- **Assessment Period:** 12 months
- **Associated Risk:** RISK-004
- **Review Purpose:** Third-party security due diligence prior to vendor onboarding

## 2. Assessment Objective

Evaluate the effectiveness of the vendor's security controls, identify reported control exceptions, assess potential business risks, and determine whether additional remediation is required before vendor approval.

## 3. Control Review Summary

| Control Area | Reported Results | Assessment |
|---|---|---|
| Multi-Factor Authentication | No exceptions reported | Favorable |
| Data Encryption | No exceptions reported | Favorable |
| Security Awareness Training | No exceptions reported | Favorable |
| Employee Access Termination | Control exceptions identified | Unsatisfactory |
| Vulnerability Management | Control exceptions identified | Unsatisfactory |

## 4. Finding SOC2-001 — Delayed Employee Access Revocation

### Observation

Three terminated employees retained system access for 14 days following their termination.

### Risk

Failure to revoke access promptly could result in unauthorized system access, insider threats, sensitive data exposure, or unauthorized modification of information.

### Recommended Corrective Actions

- Revoke employee access immediately upon effective termination.
- Establish a coordinated termination process between Human Resources and IT.
- Implement automated account disablement where appropriate.
- Perform periodic access reviews.
- Investigate the root cause of delayed access revocation.

### Evidence Required

- Employee termination records
- Account disablement timestamps
- Identity and access management logs
- Updated employee offboarding procedures
- Remediation tickets
- Evidence of subsequent successful termination control testing

### Validation Status

Pending — Vendor claims remediation has been completed, but supporting evidence has not been provided.

## 5. Finding SOC2-002 — Critical Vulnerability Remediation Failure

### Observation

Four critical vulnerabilities remained unpatched for 60 days despite the vendor's established 15-day remediation policy.

### Risk

Failure to remediate critical vulnerabilities within established deadlines increases exposure to potential exploitation, unauthorized access, operational disruption, and sensitive data compromise.

### Recommended Corrective Actions

- Remediate all outstanding critical vulnerabilities.
- Enforce established vulnerability remediation deadlines.
- Implement automated remediation tracking and escalation.
- Require formal approval for remediation exceptions.
- Conduct root cause analysis to identify process failures.
- Monitor ongoing compliance with vulnerability management policies.

### Evidence Required

- Updated vulnerability scan results
- Patch deployment records
- IT remediation tickets
- Vulnerability remediation timestamps
- Updated vulnerability management procedures
- Root cause analysis documentation
- Historical remediation performance reports

### Validation Status

Pending — Vendor claims remediation has been completed, but supporting evidence has not been provided.

## 6. Control Effectiveness Assessment

The identified findings demonstrate weaknesses in the operating effectiveness of the vendor's access management and vulnerability management controls.

Although security policies and procedures exist, the reported exceptions indicate that these controls did not consistently operate as intended during the assessment period.

Additional evidence is required to determine whether corrective actions have addressed both the individual findings and their underlying causes.

## 7. Overall Assessment

- **Current Assessed Vendor Risk:** Critical
- **Risk Score:** 20/25
- **Remediation Validation:** Pending
- **Recommended Risk Treatment:** Avoid
- **Vendor Onboarding Recommendation:** Reject

The vendor's reported control exceptions, combined with previously identified contractual security concerns, create an unacceptable level of potential risk.

Vendor onboarding should not proceed. Management and procurement should evaluate alternative payroll service providers.

## 8. NIST CSF 2.0 Alignment

| Reference | Control Area |
|---|---|
| PR.AA-01 | Identity and credential management |
| PR.AA-05 | Access permissions and authorization management |
| ID.RA-01 | Vulnerability identification and documentation |
| PR.PS-02 | Software maintenance and vulnerability remediation |
| GV.SC-07 | Third-party cybersecurity risk assessment and monitoring |

## Disclaimer

This document represents a simulated SOC 2 Type II findings review developed for educational and professional portfolio purposes. No actual SOC 2 audit report, vendor information, or employee data was used. Findings are based on a fictional assessment scenario.

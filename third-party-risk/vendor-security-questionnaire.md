# Third-Party Vendor Security Questionnaire

## 1. Assessment Overview

- **Organization:** NorthStar Financial Services
- **Vendor:** Simulated Payroll Service Provider
- **Assessment Type:** Pre-Onboarding Security Due Diligence
- **Assessment Date:** December 9, 2026
- **Business Function:** Payroll Processing
- **Assessment Status:** Completed

## 2. Data Classification

The proposed vendor would process sensitive employee information, including:

- Employee names and addresses
- Social Security numbers
- Dates of birth
- Salary and compensation information
- Bank account and routing numbers

**Data Sensitivity:** High

## 3. Vendor Security Questionnaire

| Security Question | Vendor Response | Assessment |
|---|---|---|
| How long has the company been operating? | 12 years | Informational |
| Is a SOC 2 Type II report available? | Yes | Requires review |
| Is multi-factor authentication implemented? | Yes | Favorable |
| Is sensitive data encrypted at rest? | Yes | Favorable |
| Is sensitive data encrypted in transit? | Yes | Favorable |
| Where is sensitive data stored? | United States | Informational |
| How frequently is penetration testing performed? | Annually | Favorable |
| Have any security breaches occurred? | No reported breaches | Requires clarification |
| How quickly are customers notified of a breach? | Within 30 days | Security concern |
| Is secure data deletion guaranteed after contract termination? | No guarantee provided | Security concern |

## 4. Initial Security Concerns

### Finding VQ-001: Delayed Breach Notification

The vendor's 30-day notification window could delay NorthStar's ability to investigate security incidents, contain threats, and meet applicable reporting obligations.

**Recommendation:** Require contractual notification within 48 hours of discovering an incident affecting NorthStar data, or sooner where legally required.

### Finding VQ-002: Data Retention and Deletion

The vendor does not guarantee secure deletion of sensitive employee information following contract termination.

**Recommendation:** Establish contractual data retention and secure deletion requirements, including documented exceptions for legally required retention and a certificate of destruction.

### Finding VQ-003: Incident History Transparency

The vendor's response of "no reported breaches" does not establish whether security incidents have occurred.

**Recommendation:** Request clarification of historical security incidents, reporting practices, and any incidents affecting customer information.

## 5. Initial Assessment Recommendation

Defer final vendor approval until identified concerns have been addressed and supporting security documentation has been reviewed.

The vendor's SOC 2 Type II report must be evaluated before a final onboarding recommendation is issued.

## Disclaimer

This questionnaire represents a simulated third-party security assessment conducted for educational and professional portfolio development purposes. No actual vendor or employee information was used.

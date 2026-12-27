# Cybersecurity Risk Register

## 1. Purpose

The purpose of this risk register is to document identified cybersecurity risks, evaluate their potential impact, prioritize mitigation strategies, and establish accountability for risk management.

## 2. Risk Assessment Methodology

Each risk is evaluated using two factors:

- Likelihood: The probability that a risk will occur.
- Impact: The potential consequences to the organization.

Risk Score = Likelihood x Impact

## 3. Likelihood Rating

| Score | Rating | Description |
| --- | --- | --- |
| 1 | Rare | Highly unlikely to occur |
| 2 | Unlikely | Possible but not expected |
| 3 | Possible | Could occur under certain conditions |
| 4 | Likely | Expected to occur under foreseeable conditions |
| 5 | Almost Certain | Highly probable or recurring |

## 4. Impact Rating

| Score | Rating | Description |
| --- | --- | --- |
| 1 | Negligible | Minimal operational impact |
| 2 | Minor | Limited operational disruption |
| 3 | Moderate | Noticeable financial or operational damage |
| 4 | Major | Significant operational, financial, or reputational damage |
| 5 | Severe | Extensive damage or critical business disruption |

## 5. Risk Classification

| Risk Score | Classification |
| --- | --- |
| 1-4 | Low |
| 5-9 | Medium |
| 10-16 | High |
| 17-25 | Critical |

## 6. Identified Risks

| Risk ID | Risk Description | Likelihood | Impact | Score | Priority |
| --- | --- | --- | --- | --- | --- |
| R-001 | Excessive employee access to sensitive information | 5 | 5 | 25 | Critical |
| R-002 | Unencrypted sensitive and payment card data | 5 | 5 | 25 | Critical |
| R-003 | Lack of disaster recovery planning | 4 | 5 | 20 | Critical |
| R-004 | Lack of reliable data backups | 4 | 5 | 20 | Critical |
| R-005 | Lack of intrusion detection capabilities | 4 | 5 | 20 | Critical |
| R-006 | Inadequate password policies | 4 | 4 | 16 | High |
| R-007 | Lack of centralized password management | 4 | 4 | 16 | High |
| R-008 | Lack of separation of duties | 4 | 4 | 16 | High |
| R-009 | Inadequate asset inventory and classification | 4 | 4 | 16 | High |
| R-010 | Inconsistent legacy system maintenance | 3 | 4 | 12 | High |
| R-011 | Potential compliance deficiencies | 4 | 5 | 20 | Critical |

## 7. Risk Treatment and Accountability

| Risk ID | Recommended Mitigation | Proposed Risk Owner | Status |
| --- | --- | --- | --- |
| R-001 | Implement RBAC, least privilege, and MFA | Security Manager | Open |
| R-002 | Encrypt sensitive data at rest and in transit | Systems Administrator | Open |
| R-003 | Develop and test a disaster recovery plan | IT Manager | Open |
| R-004 | Implement geographically separated and immutable backups | Systems Administrator | Open |
| R-005 | Implement IDS and evaluate SIEM integration | Security Operations Lead | Open |
| R-006 | Implement modern password security requirements | Security Manager | Open |
| R-007 | Deploy centralized enterprise password management | IT Manager | Open |
| R-008 | Establish separation of duties and access reviews | Security Manager | Open |
| R-009 | Establish centralized asset inventory and classification | Asset Manager | Open |
| R-010 | Establish scheduled maintenance and patch management | Systems Administrator | Open |
| R-011 | Conduct compliance gap assessments and remediation | Compliance Manager | Open |

## 8. Risk Treatment Strategies

### Risk Mitigation

Implement security controls to reduce the likelihood or impact of identified risks.

### Risk Avoidance

Discontinue activities that introduce unacceptable cybersecurity risks.

### Risk Transfer

Transfer appropriate financial exposure through insurance or contractual arrangements.

### Risk Acceptance

Formally acknowledge and accept residual risks when they fall within the organization's approved risk tolerance.

## 9. Proposed Remediation Timeline

| Priority | Proposed Remediation Target |
| --- | --- |
| Critical | Immediate action with initial remediation within 30 days |
| High | Within 60 days |
| Medium | Within 90 days |
| Low | Within 180 days |

Adjust remediation deadlines based on regulatory obligations, technical dependencies, available resources, and business requirements.

## 10. Risk Monitoring

- Review critical risks weekly.
- Review high-priority risks every two weeks.
- Review medium-priority risks monthly.
- Review low-priority risks quarterly.
- Update the risk register following significant incidents.
- Reassess risks following infrastructure changes.
- Document mitigation progress and supporting evidence.
- Recalculate residual risk after implementing controls.

## 11. Risk Status Definitions

| Status | Description |
| --- | --- |
| Open | Risk identified but not yet addressed |
| In Progress | Mitigation activities underway |
| Mitigated | Controls implemented and effectiveness verified |
| Accepted | Residual risk formally accepted |
| Transferred | Appropriate risk exposure transferred |
| Closed | Risk resolved or no longer applicable |

## 12. Risk Register Maintenance

The risk register should remain a living document that supports continuous cybersecurity risk management.

Each risk should have a designated owner, documented mitigation strategy, remediation target, and periodic reassessment.

## Disclaimer

This risk register was developed for a simulated cybersecurity portfolio project.

Risk scores, classifications, remediation timelines, and ownership assignments are illustrative estimates. They have not been independently validated against an actual production environment.

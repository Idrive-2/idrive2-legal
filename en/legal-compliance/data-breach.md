# Data Breach Policy

> **Document:** P-05 — Revision 00  
> **Status:** Active

PART A: INTERNAL INCIDENT RESPONSE & BREACH MANAGEMENT POLICY

IDRIVE2 OPERATIONAL & GOVERNANCE DOCUMENT

## 1. Purpose

This Data Breach Response & Notification Policy ("Policy") establishes the internal rules, procedures, and governance controls for identifying, assessing, containing, escalating, investigating, documenting, and responding to suspected or confirmed personal data breaches affecting the iDrive2 platform.

This Policy is intended to support:

-   Timely incident containment

-   Lawful and proportionate breach assessment

-   Escalation and decision-making

-   Regulatory and user notification where required

-   Forensic preservation and remediation; and

-   Consistent governance of security incidents involving personal data

This Policy applies to:

-   Employees

-   Contractors

-   Vendors and service providers

-   System administrators

-   Infrastructure providers; and

-   Any authorized personnel with access to systems, records, logs, or personal data processed within the Platform environment

This Policy operates together with the:

-   Privacy Notice

-   Data Retention Policy

-   Learner Terms & Conditions

-   Instructor Terms & Conditions

-   Safety & Conduct Policy

-   Dispute Resolution Policy; and

-   Any other incorporated policy, security procedure, contractual obligation, or operational runbook relevant to incident response, auditability, record preservation, or regulatory compliance

This Policy is intended to support compliance with the Personal Data Protection Law of the Kingdom of Bahrain ("PDPL") and related legal, regulatory, contractual, and operational obligations.

Nothing in this Policy expands the role of iDrive2 beyond that of a digital marketplace platform.

## 2. Definitions

For the purposes of this Policy:

Personal Data Breach means any accidental, unlawful, unauthorized, or otherwise impermissible access to, acquisition of, disclosure of, alteration of, loss of, destruction of, compromise of, or unavailability of personal data processed within the iDrive2 Platform environment.

Security Incident means any event that may affect confidentiality, integrity, availability, security, or lawful processing of data or systems, whether or not it ultimately qualifies as a Personal Data Breach.

Confirmed Awareness means the point at which iDrive2 has a reasonable factual basis to conclude that a Personal Data Breach has occurred, even if all details are not yet known.

High-Sensitivity Data may include, where applicable, ID information, identity documents, Instructor licence data, vehicle compliance documents, payment-related references, contact data, or any other data category presenting elevated identity, fraud, safety, or regulatory risk.

## 3. Scope And Platform Context

iDrive2 operates a digital marketplace platform facilitating discovery, visibility, booking coordination, subscription administration, verification workflows, dispute handling, and related platform governance functionality.

Accordingly, this Policy applies only to:

-   Personal data processed within the Platform environment

-   Platform-controlled records, logs, systems, and technical infrastructure

-   Platform-related vendor or processor incidents affecting iDrive2 data; and

-   Internal access, misuse, compromise, or disclosure involving Platform data

For the avoidance of doubt, this Policy does not make iDrive2 responsible for:

-   Independently maintained off-platform records retained by Instructors, Learners, advertisers, or other users outside the Platform environment; or

-   Security practices of third parties acting independently of iDrive2 except to the extent iDrive2 is legally responsible for a contracted processor relationship

## 4. Breach Classification Levels

Incidents involving personal data shall be classified using a risk-based approach.

**Level 1 -- Low Impact**

A Level 1 incident may include:

-   No confirmed exposure of personal data

-   Unsuccessful access attempts

-   Minor internal configuration issues

-   Brief technical disruption without meaningful risk to personal data; or

-   Incidents presenting no reasonably likely user harm

Regulatory notification will generally not be required, but the incident must still be documented.

**Level 2 -- Moderate Impact**

A Level 2 incident may include:

-   Limited exposure of personal data

-   Impact affecting a small and identifiable group of users

-   Data categories not ordinarily considered highly sensitive

-   No clear evidence of misuse at the time of assessment; and

-   A low to moderate risk of harm, fraud, or material user impact

A documented risk assessment is required. Regulatory notification shall be evaluated based on the facts, risk profile, and applicable law.

**Level 3 -- High Impact**

A Level 3 incident may include:

-   Confirmed or likely compromise of High-Sensitivity Data

-   Large-scale user impact

-   Elevated risk of identity theft, fraud, misuse, discrimination, or significant harm

-   Material operational disruption affecting data integrity or availability

-   Significant reputational, legal, or regulatory exposure; or

-   Circumstances requiring immediate executive escalation

Executive escalation is mandatory. Regulatory notification will normally be strongly considered and, where required by law, must be made within the applicable legal timeframe.

## 5. Detection Sources

Potential incidents may be identified through one or more of the following sources:

-   Automated monitoring alerts

-   Security Information and Event Management (SIEM), audit-log, or anomaly-detection systems

-   Authentication or privileged access alerts

-   Support escalations or user complaints

-   Vendor or processor notification

-   Internal audit findings

-   Security reviews

-   Penetration test findings

-   Malware or endpoint detection tools; or

-   Reports from staff, contractors, or authorized users

All suspected incidents must be logged immediately through the designated internal incident reporting mechanism.

## 6. Escalation And Timing Rules

Upon becoming aware of a suspected or confirmed incident involving personal data, iDrive2 shall act without undue delay. Unless operationally impossible, the following internal targets shall apply:

-   Immediate internal escalation upon detection or receipt of a credible report

-   Preliminary triage assessment within twenty-four (24) hours

-   Initial classification and risk review within forty-eight (48) hours where reasonably feasible; and

-   Regulatory notification within seventy-two (72) hours of Confirmed Awareness where notification is required by applicable law and feasible within that timeframe

Where notification is delayed, the reason for delay shall be documented.

These internal targets guide operational response and do not prevent faster action where risk, severity, or law requires it.

## 7. Incident Response Procedure

**Step 1 -- Containment**

iDrive2 may take immediate containment measures including:

-   Disabling affected access

-   Revoking compromised credentials, sessions, tokens, or API keys

-   Isolating impacted systems or environments

-   Blocking malicious IP addresses or sessions

-   Pausing vulnerable integrations or automated workflows

-   Restricting privileged access; and

-   Activating emergency technical controls necessary to reduce ongoing exposure

**Step 2 -- Investigation**

iDrive2 shall investigate the incident to the extent reasonably possible, including:

-   Identifying the source, vector, and apparent root cause

-   Identifying affected systems, accounts, and records

-   Determining whether personal data was actually or likely affected

-   Identifying categories of data involved

-   Estimating the number of affected individuals or accounts

-   Determining whether data was encrypted, masked, or otherwise protected

-   Assessing whether misuse, exfiltration, deletion, corruption, or prolonged unavailability occurred; and

-   Preserving relevant forensic logs, metadata, and evidence

**Step 3 -- Risk Assessment**

A documented risk assessment shall consider where relevant:

-   The type and sensitivity of data involved

-   The volume of records or individuals affected

-   Whether the data was encrypted, masked, tokenized, or otherwise protected

-   The likelihood of identity theft, fraud, harassment, discrimination, or reputational harm

-   The likelihood of misuse or public disclosure

-   The duration and scope of the incident

-   Whether affected individuals can take mitigating action; and

-   Legal, contractual, and regulatory implications

**Step 4 -- Decision and Escalation**

Based on the risk assessment, iDrive2 shall determine:

-   The final or interim classification level

-   Whether regulatory notification is required

-   Whether affected users should be notified

-   Whether the incident requires executive review

-   Whether a vendor, processor, insurer, legal adviser, or external specialist should be engaged; and

-   Whether legal hold, evidentiary preservation, or enhanced monitoring is required

**Step 5 -- Documentation**

A Formal Incident Report shall be prepared and retained in accordance with the Data Retention Policy. It shall include where available:

-   Date and time of detection

-   Source of detection

-   Summary of the incident

-   Systems affected

-   Classification level

-   Categories of data affected

-   Estimated number of affected individuals

-   Containment measures taken

-   Notification decisions and timing

-   Remediation measures implemented; and

-   Corrective and preventative actions

Incident-related records must be preserved in line with lawful retention, forensic, dispute, and legal-hold requirements.

## 8. Regulatory Notification

Where required under the PDPL, regulatory direction, court order, or other applicable legal obligation, iDrive2 shall notify the competent data protection authority or other competent authority without undue delay and, where feasible, within the legally required timeframe.

Any such notification may include, where known and lawful to disclose:

-   The nature of the breach

-   The categories of personal data affected

-   The approximate number of affected individuals or accounts

-   The likely consequences or risks arising from the breach

-   Containment and mitigation measures taken or proposed; and

-   Contact details for follow-up

Notification may be supplemented as further facts become available.

iDrive2 shall not publicly disclose exploit methods, forensic details, access pathways, or technical vulnerability details except where required by law or reasonably necessary for lawful response.

## 9. User Notification

Affected users shall be notified where:

-   Applicable law requires user notification

-   Competent authority direction requires notification

-   High-Sensitivity Data is compromised; or

-   iDrive2 reasonably determines that a material risk of harm, fraud, misuse, or other adverse effect exists

User notification shall be made without undue delay once sufficiently reliable facts are available to support meaningful notice.

Where issued, a user notification may include:

-   A clear description of the nature of the incident

-   The categories of data involved

-   The date range or period of exposure, where known

-   Actions already taken by iDrive2

-   Practical steps the affected user should take

-   Any support or contact channel provided by iDrive2; and

-   Any other information required by law or reasonably necessary to reduce harm

Notifications shall not include sensitive exploit details, system architecture details, investigative techniques, or information that would materially increase security risk.

## 10. Privacy, Access Control, And Investigation Confidentiality

Investigation, review, and remediation activities may require access to:

-   Booking records

-   Account records

-   Communication records within the Platform

-   Authentication logs

-   Privileged access logs

-   Audit trails

-   System metadata; and

-   Related technical or evidentiary records

Such access shall be governed by:

-   The PDPL

-   The iDrive2 Privacy Notice

-   Role-based access controls

-   Least-privilege principles

-   Need-to-know restrictions

-   Justification-based access where applicable; and

-   Audit trail generation

Access to sensitive records used in breach investigation shall remain restricted and logged. Access to sensitive records used in breach investigation shall remain restricted, justified, and logged in accordance with this Policy, the Privacy Notice, and the Data Retention Policy.

## 11. Vendor And Processor Obligations

Any vendor, processor, cloud provider, contractor, or external service provider handling or accessing Platform data must:

-   Notify iDrive2 without undue delay and in any event no later than twenty-four (24) hours after becoming aware of a suspected or confirmed incident affecting Platform data

-   Provide all reasonably relevant technical details then available

-   Preserve logs, metadata, and forensic evidence

-   Cooperate fully with investigation, containment, remediation, and notification processes

-   Not make any public statement concerning the incident without iDrive2's authorization unless legally required; and

-   Assist iDrive2 in meeting lawful notification, containment, and remediation requirements

Failure to comply may result in:

-   Contractual breach consequences

-   Suspension or termination of access

-   Indemnity claims

-   Recovery action; or

-   Escalation to legal or regulatory review where appropriate

## 12. Legal Hold, Record Preservation, And Forensic Retention

Where a breach or suspected breach may give rise to legal, regulatory, audit, dispute, fraud, or enforcement consequences, iDrive2 may place relevant records under legal hold or preservation hold.

During such hold:

-   Deletion or anonymisation shall be suspended for affected records

-   Access shall be restricted to authorized personnel

-   Audit logging shall remain active

-   Preservation instructions shall override standard deletion schedules; and

-   Affected records shall remain protected until formal release of the hold

This should be interpreted consistently with the Data Retention Policy.

## 13. Post-Incident Remediation

Following containment and initial response, iDrive2 shall take proportionate remedial action, which may include:

-   Root cause analysis

-   Patching vulnerabilities

-   Rotating credentials, secrets, or keys

-   Reviewing permissions and privileged access

-   Reconfiguring systems or monitoring rules

-   Improving logging and alerting

-   Retraining personnel

-   Updating internal controls, workflows, or vendor requirements

-   Updating the risk register; and

-   Commissioning further technical testing where appropriate

Serious incidents shall be reviewed at executive level.

## 14. Record Keeping

All personal data breach incidents, including low-impact incidents and near misses involving personal data risk, shall be documented.

Records shall include where applicable:

-   Incident reference number

-   Detection date and time

-   Reporting source

-   Affected systems

-   Incident classification

-   Categories of data involved

-   Regulatory notification decision

-   User notification decision

-   Containment measures

-   Remediation status; and

-   Course and lessons learned

Incident records shall be retained in accordance with the Data Retention Policy and any applicable legal-hold or evidentiary requirement.

## 15. Non-Compliance And Internal Enforcement

Failure by employees, contractors, admins, vendors, or authorized users to comply with this Policy may result in:

-   Internal disciplinary action

-   Retraining requirements

-   Suspension or restriction of access

-   Contractual breach consequences

-   Management escalation

-   Investigation

-   Enhanced monitoring; or

-   Regulatory cooperation or reporting where required by applicable law

PART B PUBLIC BREACH NOTICE STATEMENT

IDRIVE2 DATA BREACH RESPONSE COMMITMENT

iDrive2 is committed to protecting personal data processed through the Platform.

If iDrive2 becomes aware of a confirmed personal data breach affecting Platform data, iDrive2 will respond in accordance with its internal breach response procedures and applicable law.

This may include where appropriate:

-   Immediate containment measures

-   Internal investigation and risk assessment

-   Preservation of relevant records and forensic evidence

-   Notification to competent authorities where required by applicable law; and

-   Notification to affected users where required by applicable law, directed by a competent authority, or where iDrive2 reasonably determines that a material risk of harm exists

iDrive2 applies technical and organizational safeguards designed to protect personal data, including where applicable:

-   Encryption at rest and in transit

-   Role-based access control

-   Least-privilege access restrictions

-   Audit logging for privileged and sensitive access

-   Monitoring and alerting controls; and

-   Incident response and remediation procedures

Because investigations must be conducted carefully and lawfully, iDrive2 may not be able to disclose all details immediately. Public or user-facing notices may be updated as additional verified information becomes available.

For data protection concerns or breach-related inquiries, users may contact: <info@iDrive2app.com>

## 16. Contact

Any questions, complaints, or claims relating to the Platform or Mobile App may be directed to:

Email: <info@iDrive2app.com>

Website: [www.iDrive2app.com](http://www.iDrive2app.com)

Submission of an inquiry or complaint through the above contact channel does not constitute formal legal notice, service of process, or initiation of legal proceedings. Formal legal notices must be served in accordance with applicable law to: **Condor Gulf Technologies, Kingdom of Bahrain**

iDrive2 will review and respond to inquiries within a reasonable timeframe; however, response times may vary depending on the nature and complexity of the matter.

Nothing in this section limits any rights or remedies available under applicable law.

## 17. Policy Updates

iDrive2 may update this Policy from time to time to reflect changes in the Platform, business operations, service features, legal or regulatory requirements, or operational practices.

Where required by applicable law or where iDrive2 considers the update to be material, iDrive2 will provide reasonable prior notice through one or more appropriate channels, which may include in-app notification, website publication, account notice, or email communication, where applicable.

Updated versions of this Policy shall become effective on the effective date stated in the revised version, unless otherwise required by applicable law.

Any update shall apply prospectively only and shall not retroactively affect rights, obligations, completed transactions, or concluded matters prior to the effective date, unless required by applicable law.

Continued access to or use of the Platform after the effective date constitutes acceptance of the updated Policy to the extent permitted by applicable law.

If a user does not agree to an updated Policy, the user must discontinue use of the Platform before the update takes effect.

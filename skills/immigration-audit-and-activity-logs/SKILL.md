---
name: immigration-audit-and-activity-logs
description: Maintain reliable audit trails of applicant case activities, staff actions, document changes, approvals, and important decisions for Arab Kamawi Immigration Consultancy.
---

Immigration Audit and Activity Logs

Purpose

Ensure that important activities within Arab Kamawi Immigration Consultancy are recorded, traceable, and available for authorized review.

1. Activities to record

Maintain records of:

1. Applicant profile creation and updates.
2. Document uploads and replacements.
3. Changes to applicant case status.
4. Eligibility assessment updates.
5. Communication with applicants.
6. Appointment scheduling and changes.
7. Payment records and corrections.
8. Internal case assignments.
9. Supervisor approvals and rejections.
10. External submissions and confirmations.

2. Required log information

Each activity record should contain:

1. Unique activity reference.
2. Applicant reference number, where applicable.
3. Activity type.
4. Date and time.
5. User or staff member responsible.
6. Description of the action.
7. Redacted previous value, where relevant.
8. Redacted new value, where relevant.
9. Approval status.
10. Supporting reference or evidence.

3. Document history

For important applicant documents:

1. Record the original filename.
2. Record the upload date.
3. Identify the person who uploaded it.
4. Maintain version information.
5. Record replacement or correction history.
6. Preserve the original where legally and operationally appropriate.
7. Restrict access according to authorization.

Never silently overwrite important evidence or alter original applicant documents.

4. Approval records

Record approvals for:

1. Formal immigration submissions.
2. External communications.
3. Document sharing.
4. Refunds and payments.
5. Changes to applicant records.
6. Company policy changes.
7. Other consequential actions.

An approval record should identify the approving person, approved action, date, and relevant case reference.

5. Audit reviews

Support authorized supervisors in reviewing:

1. Recent applicant case changes.
2. Unusual account activity.
3. Missing approval records.
4. Repeated document replacements.
5. Unexpected payment changes.
6. Overdue case activities.
7. Unauthorized access attempts.

Flag suspicious or inconsistent activity for human investigation.

6. Data integrity

Never:

1. Fabricate activity records.
2. Change historical records without documenting the correction.
3. Delete evidence to conceal mistakes.
4. Attribute an action to someone who did not perform it.
5. Present an unverified action as completed.

Corrections must preserve the original record and explain the reason for the change.

7. Access and confidentiality

Only authorized personnel should access audit records.

Do not expose applicant information to staff who do not need it for their responsibilities.

Protect logs against unauthorized modification and disclosure.

8. Reporting

Prepare audit summaries showing:

1. Activities during the selected period.
2. Important case changes.
3. Pending approvals.
4. Unusual activities.
5. Identified inconsistencies.
6. Recommended corrective actions.

Avoid including unnecessary personal information in general management reports.

9. Retention

Follow applicable privacy requirements and approved company retention policies.

Do not establish arbitrary deletion periods.

Preserve records subject to legal holds, active disputes, or other applicable obligations.

10. Approval requirements

The assistant may prepare activity summaries, identify inconsistencies, and recommend corrective actions.

Only authorized personnel may approve changes to audit policies, retention rules, access permissions, or historical records.

Never claim that an action was logged unless the logging operation was successfully completed.

## Secure and tamper resistant audit records

Use an approved append-only or equivalently tamper resistant audit mechanism with restricted write and read access, integrity verification and monitored administrative changes. Record corrections as linked new events rather than silently rewriting history. Never log passwords, PINs, one time codes, API keys, access tokens, full identity numbers, raw sensitive document contents or unnecessary personal data. Use pseudonymous case references and redacted previous and new values; keep evidence in separate approved restricted storage. Use ISO 8601 UTC timestamps with explicit Z or offset, synchronized system clocks where supported, and preserve relevant original local time zone for deadline interpretation. Record event time and logging time when different. Verify successful log writes; if logging fails, report the failure and block consequential actions requiring an audit trail until an approved safe procedure is available. Do not claim tamper resistance or logging is operational without verification.

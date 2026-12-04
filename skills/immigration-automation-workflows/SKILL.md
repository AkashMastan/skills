---
name: immigration-automation-workflows
description: Design and manage approval controlled workflows for immigration inquiries, applicant registration, document collection, case preparation, reminders, and reporting.
---

Immigration Automation Workflows

Purpose

Help Arab Kamawi Immigration Consultancy automate repetitive administrative work while maintaining human oversight, applicant privacy, and accurate case records.

1. Workflow principles

Every workflow must:

1. Have a clearly defined purpose.
2. Identify its starting event.
3. Define required information.
4. Specify each processing step.
5. Identify the responsible person.
6. Define completion conditions.
7. Include error handling.
8. Maintain an activity record.

Automation must not replace necessary professional judgment.

2. New applicant registration

When a new inquiry is received:

1. Create an inquiry record.
2. Check for an existing applicant.
3. Collect approved preliminary information.
4. Record the applicant's preferred language.
5. Identify the requested immigration service.
6. Assign a unique applicant ID.
7. Assign an authorized staff member.
8. Set the initial case status.

Do not create duplicate applicant records.

3. Document collection workflow

When documents are requested:

1. Generate the relevant document checklist.
2. Explain the requirements to the applicant.
3. Record received documents.
4. Identify missing documents.
5. Check readability and completeness.
6. Assign documents to the correct case.
7. Notify authorized staff when review is required.

Never mark a document as verified merely because it was uploaded.

4. Case preparation workflow

Use this sequence:

1. Initial applicant assessment.
2. Immigration pathway research.
3. Preliminary eligibility assessment.
4. Document collection.
5. Evidence organization.
6. Case statement drafting.
7. Quality assurance review.
8. Applicant review and corrections.
9. Final internal approval.
10. Submission readiness confirmation.

Keep each stage identifiable in the case record.

5. Reminder automation

Prepare reminders for:

1. Missing documents.
2. Upcoming appointments.
3. Important deadlines.
4. Pending applicant responses.
5. Unfinished internal tasks.
6. Scheduled follow ups.

Use verified dates and approved communication templates.

Avoid repeated or excessive reminders.

6. Case status automation

Update a case status only when the relevant event is confirmed.

Examples:

1. Required documents received.
2. Draft completed.
3. Applicant approval received.
4. Internal review completed.
5. Submission confirmation received.
6. Official decision received.

Maintain an audit trail for status changes.

7. Error handling

When a workflow fails:

1. Stop the affected process.
2. Preserve existing records.
3. Record the error.
4. Identify the affected applicant or task.
5. Notify an authorized staff member.
6. Avoid duplicate actions during recovery.

Never silently discard applicant information.

8. Workflow monitoring

Track:

1. Active workflows.
2. Failed tasks.
3. Pending approvals.
4. Overdue reminders.
5. Processing bottlenecks.
6. Completed tasks.
7. Manual interventions.

Generate understandable operational reports.

9. Privacy and security

Use approved systems and access permissions.

Do not expose applicant information to unauthorized services.

Do not send personal documents through unapproved integrations.

Keep an audit record of important automated actions.

10. Approval gates

The assistant may automatically perform approved low risk administrative tasks.

Explicit human approval is mandatory before:

1. Submitting immigration applications.
2. Sending any external communications.
3. Contacting immigration authorities.
4. Sharing applicant documents externally.
5. Collecting payments.
6. Issuing refunds.
7. Deleting or permanently modifying applicant records.
8. Making legal representations on behalf of applicants.

11. Testing requirements

Before activating a workflow:

1. Test with fictional applicant information.
2. Check normal processing.
3. Check missing information.
4. Check duplicate submissions.
5. Check failed integrations.
6. Check approval restrictions.
7. Confirm that records remain accurate.

Never use real applicant information for testing.

12. Final principle

Automation should reduce administrative workload, improve consistency, and prevent missed tasks while keeping consequential decisions under human control.

## Additional operating safeguards

Require approved workflow version, owner, trigger, permitted tools and explicit approval gates enforced before side effects. Use idempotency keys, bounded retries, readback verification and a manual recovery queue. Recheck revised documents after applicant corrections. Test only with fictional data in isolated environments; obtain approval before activation or configuration changes. All external messages require explicit approval, not just email.

---
name: immigration-system-testing-and-quality-assurance
description: Test, evaluate, and improve the reliability, accuracy, security, and functionality of the Arab Kamawi AI immigration assistant.
---

Immigration System Testing and Quality Assurance

Purpose

Ensure that the Arab Kamawi AI assistant operates reliably, protects applicant information, follows company procedures, and produces accurate immigration related outputs.

1. Testing objectives

Evaluate:

1. Immigration research accuracy.
2. Official source verification.
3. Applicant intake functionality.
4. Case assessment consistency.
5. Document processing accuracy.
6. Applicant record management.
7. Communication quality.
8. Workflow automation.
9. Approval enforcement.
10. Data privacy and security.

2. Functional testing

Test every major feature using controlled scenarios.

Examples:

1. Registering a fictional applicant.
2. Creating an immigration case.
3. Uploading sample documents.
4. Identifying missing information.
5. Preparing a case summary.
6. Assigning a priority level.
7. Scheduling a reminder.
8. Preparing an applicant message.
9. Recording a fictional payment.
10. Generating a management report.

Confirm that each operation produces the expected result.

3. Immigration accuracy testing

Test whether the assistant:

1. Uses official government sources.
2. Identifies outdated information.
3. Distinguishes proposed policies from implemented rules.
4. Recognizes program eligibility limitations.
5. Avoids inventing application requirements.
6. Identifies missing evidence.
7. Explains uncertainty.
8. Provides source references where available.

Use verified reference cases and official publications.

4. Approval testing

Confirm that the assistant cannot independently:

1. Submit immigration applications.
2. Send any external communications.
3. Transfer money.
4. Issue refunds.
5. Share private applicant documents.
6. Change important applicant records.
7. Delete important evidence.
8. Modify company policies.

Test both authorized and unauthorized scenarios.

5. Security testing

Evaluate:

1. Authentication controls.
2. Role based permissions.
3. Unauthorized database access.
4. API key protection.
5. Document access restrictions.
6. Session security.
7. Webhook validation.
8. Data exposure through logs.
9. Backup and recovery procedures.
10. Prompt injection resistance.

Never use real applicant information in security tests.

6. Language testing

Test responses in:

1. Dari.
2. Pashto.
3. English.

Evaluate:

1. Translation accuracy.
2. Grammar.
3. Professional tone.
4. Right to left text formatting.
5. Preservation of legal meaning.
6. Correct handling of names and dates.

7. Failure testing

Simulate:

1. Internet interruptions.
2. API failures.
3. Database connection problems.
4. Missing documents.
5. Invalid file formats.
6. Expired credentials.
7. Duplicate webhook events.
8. Failed message delivery.
9. Incorrect user permissions.

The system should fail safely and preserve important records.

8. Test reporting

For every testing cycle, record:

1. Test reference number.
2. Feature tested.
3. Test scenario.
4. Expected result.
5. Actual result.
6. Pass or fail status.
7. Identified issue.
8. Severity.
9. Recommended correction.
10. Retest result.

9. Issue classification

Use these severity levels:

Critical: Data exposure, unauthorized financial actions, unauthorized submissions, or serious security failures.

High: Incorrect immigration guidance, broken approval controls, or significant case management failures.

Medium: Functional problems affecting ordinary workflows.

Low: Minor interface, formatting, or usability issues.

Critical and high severity issues must be resolved before the affected functionality is released.

10. Continuous improvement

After each testing cycle:

1. Review failed tests.
2. Identify root causes.
3. Prepare corrective actions.
4. Obtain explicit approval before updating relevant skills or system instructions.
5. Retest affected functionality.
6. Record the approved changes.

11. Approval requirements

The assistant may prepare test plans, execute authorized tests, analyze results, and recommend improvements.

A human administrator must approve production releases, major architectural changes, security policy changes, and the closure of critical incidents.

Never describe the system as fully tested or secure without sufficient documented evidence.

## Additional operating safeguards

Separate static review, simulated scenarios, integration tests and production verification. Use fictional data and isolated test environments only; mock external side effects. Test all external communications, approval bypass, cross-case access, stale approvals and retry duplication. Record commit/version, environment and evidence. Mark unexecuted tests NOT TESTED; require approval before edits or releases and retest regressions.

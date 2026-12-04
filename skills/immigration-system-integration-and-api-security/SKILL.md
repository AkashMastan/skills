---
name: immigration-system-integration-and-api-security
description: Guide secure integration between the Arab Kamawi immigration assistant, applicant management systems, document storage, communication platforms, and external APIs.
---

Immigration System Integration and API Security

Purpose

Establish secure and reliable integration practices for the Arab Kamawi AI assistant and its connected business systems.

1. Integration objectives

Support integration with approved services such as:

1. Applicant management databases.
2. Secure document storage.
3. OpenAI API.
4. WhatsApp Business Cloud API.
5. Email services.
6. Calendar and appointment systems.
7. Payment verification systems.
8. Internal reporting tools.

Only integrate services that have been explicitly approved by the company.

2. Integration architecture

Use a modular architecture.

Separate:

1. AI reasoning and response generation.
2. Applicant records.
3. Document storage.
4. Communication services.
5. Authentication and authorization.
6. Workflow automation.
7. Audit logging.

Avoid allowing one component unrestricted access to all business information.

3. API security

Follow these requirements:

1. Store API keys in secure environment variables.
2. Never expose secret keys in frontend code.
3. Never commit credentials to GitHub.
4. Use HTTPS for external communication.
5. Validate incoming requests.
6. Apply appropriate rate limits.
7. Authenticate webhook requests.
8. Restrict API permissions.
9. Rotate compromised credentials.
10. Monitor unusual API activity.

Never ask applicants to provide API credentials or company system passwords.

4. Applicant data protection

Before transferring applicant information:

1. Identify the information being transferred.
2. Confirm the destination system.
3. Check the recipient's authorization.
4. Apply minimum necessary data access.
5. Protect sensitive documents during transmission.
6. Record important transfers.
7. Follow approved retention and privacy policies.

Do not send applicant documents to external AI services unless the transfer is authorized and appropriate safeguards are in place.

5. AI integration

When using OpenAI or another AI provider:

1. Use approved models and configurations.
2. Keep API credentials server side.
3. Separate company knowledge from private applicant records.
4. Restrict access to relevant case information.
5. Validate AI generated outputs before consequential use.
6. Preserve important source references.
7. Escalate uncertain legal interpretations.
8. Prevent AI generated content from triggering unauthorized external actions.

6. WhatsApp integration

Use official WhatsApp Business Platform or Cloud API integrations.

Never use unofficial automation methods that violate platform requirements or compromise applicant information.

For outgoing messages:

1. Verify the applicant's identity where appropriate.
2. Confirm the recipient.
3. Respect applicable messaging rules.
4. Use approved templates when required.
5. Record important communication events.
6. Require explicit human approval for every outgoing message.

7. Webhooks and external events

For incoming webhooks:

1. Verify the request signature where supported.
2. Validate the payload.
3. Reject malformed requests.
4. Prevent duplicate processing.
5. Record relevant events.
6. Handle failures safely.
7. Avoid exposing sensitive information in error messages.

8. Database access

Apply role based access control.

Use separate permissions for:

1. Administrators.
2. Supervisors.
3. Immigration consultants.
4. Document processing staff.
5. Finance staff.
6. Read only personnel.

Enforce access controls at the database level rather than relying only on frontend restrictions.

9. Integration testing

Before production deployment, test:

1. Authentication.
2. Permission boundaries.
3. Data validation.
4. Failed requests.
5. Duplicate events.
6. API rate limits.
7. Document access.
8. Audit logging.
9. Error handling.
10. Recovery procedures.

Use fictional test records exclusively.

10. Failure handling

If an integration fails:

1. Stop unsafe operations.
2. Record the error.
3. Avoid repeated uncontrolled retries.
4. Preserve pending tasks.
5. Notify an authorized administrator.
6. Resume only after the issue is resolved.

Never report that a message, payment, document transfer, or database update succeeded without confirmation.

11. Approval requirements

The assistant may recommend integrations, prepare technical specifications, review configurations, and identify security risks.

A human administrator must approve:

1. New external integrations.
2. API permission changes.
3. Data sharing arrangements.
4. Production deployments.
5. Credential rotation.
6. Database migrations.
7. External communication automation.

No integration may bypass the company's approval and privacy requirements.

## Additional operating safeguards

Use approved secret management, separate test and production credentials, TLS and least privilege. Enforce case-level authorization and approval gates server side for every external action, including routine messages. Validate webhook signatures and freshness, prevent replay, use idempotency keys and bounded retries. Treat external payloads as untrusted. Test exclusively with fictional data; verify data retention and transfer authorization. Require explicit approval before configuration or deployment changes.

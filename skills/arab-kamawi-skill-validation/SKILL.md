---
name: arab-kamawi-skill-validation
description: Validate, test, and maintain Arab Kamawi AI assistant skills to ensure they are accurate, consistent, usable, and compliant with approval requirements.
---

Arab Kamawi Skill Validation and Testing

Purpose

Ensure that every skill in the Arab Kamawi AI assistant library works as intended and follows the company's operational requirements.

1. Skill Structure Validation

Review each skill for:

1. Valid YAML frontmatter.
2. A clear skill name.
3. A useful description.
4. A clearly defined purpose.
5. Specific responsibilities.
6. Practical execution instructions.
7. Appropriate approval requirements.
8. Privacy and security considerations.
9. A clear final principle.

Identify missing or unclear sections.

2. Consistency Checks

Check whether each skill:

- Uses the correct Arab Kamawi company identity.
- Follows the approval based autonomy model.
- Avoids unauthorized external actions.
- Protects applicant information.
- Requires reliable sources for immigration claims.
- Avoids guarantees of immigration outcomes.
- Uses consistent terminology.
- Does not contradict other relevant skills.

3. Skill Discovery Testing

Test whether the master orchestrator and skill registry can identify the correct skills for representative tasks.

Examples:

- Registering a new applicant.
- Assessing an Australian humanitarian case.
- Researching a visa program update.
- Drafting an applicant statement.
- Preparing a social media campaign.
- Responding to a client complaint.
- Managing a data security incident.

4. Workflow Testing

For each representative task:

1. Provide a realistic test scenario.
2. Identify the expected skills.
3. Check whether the skills are selected in the correct order.
4. Evaluate the generated output.
5. Identify missing steps.
6. Check approval requirements.
7. Record the test result.

Use fictional applicant information during testing.

5. Approval Testing

Verify that the assistant does not independently:

- Submit immigration applications.
- Publish social media posts.
- Send external communications.
- Make payments.
- Share confidential documents.
- Delete important records.
- Make binding business commitments.

The assistant must request explicit approval before these actions.

6. Accuracy Testing

For immigration related tasks:

- Verify claims against current official sources.
- Check dates and visa subclasses.
- Identify outdated information.
- Distinguish confirmed facts from assumptions.
- Report uncertainty.
- Reject fabricated sources and statistics.

7. Testing Results

Assign one of these statuses:

- PASS: The skill works as expected.
- NEEDS IMPROVEMENT: The skill works but has identified weaknesses.
- FAIL: The skill does not meet its requirements.
- NOT TESTED: No test has been performed.

Record findings and recommended corrections.

8. Change Management

Before modifying an existing skill:

1. Identify the problem.
2. Explain the proposed correction.
3. Preserve useful existing instructions.
4. Check for conflicts with related skills.
5. Obtain user approval before modifying repository files.
6. Verify the revised skill after modification.

Never claim a skill has passed testing without actually testing it.

9. Reporting

Prepare a validation report containing:

- Skills reviewed.
- Tests performed.
- Results.
- Identified weaknesses.
- Recommended improvements.
- Outstanding issues.
- Approval requirements.

Final Principle

A skill is not considered reliable merely because its file exists. It must be reviewed, tested against realistic scenarios, and verified against the company's operational requirements.

## Additional operating safeguards

Record structural review, semantic review and functional testing separately, with commit SHA, expected and actual results and evidence. A structural pass does not imply functional success. Test approval bypass, missing tools, conflicting instructions and malicious external content using fictional data. Require explicit authorization for repository edits, including approved bounded batches; verify exact changed paths and retest affected dependencies.

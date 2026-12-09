# Automated And Assisted Acceptance Testing

## Purpose

Minimize repetitive manual testing while maintaining reliable verification, meaningful human oversight, and reproducible acceptance results.

## Proportional Scope

- Projects that require human acceptance testing should provide a reproducible acceptance workflow, preferably through a built-in acceptance runner.
- Scale the workflow to the project's scope and risk. Simple projects do not need a dedicated testing application if existing test scripts and a short guided review adequately meet the need.
- Reuse existing test frameworks, fixtures, and reporting tools before introducing new infrastructure.
- Keep project-specific runners, fixtures, test definitions, and instructions in the project repository. Prefer a documented, repeatable entry point from the project root.
- Introduce a shared testing framework only when multiple projects demonstrate a genuine need for common infrastructure.

## Automated Verification

Automate objective checks wherever practical, including:

- functional workflows and state transitions
- data integrity and input and output validation
- error handling, recovery, and rollback
- compatibility across supported platforms and configurations
- regression tests for previously accepted behavior and resolved defects

Verify actual saved data and generated outputs rather than relying solely on interface confirmation messages. For example, reload a saved record or inspect the persisted result, and validate the contents of an exported file rather than merely checking that a download started.

Use repeatable assertions for objective results. Do not ask a human to perform steps that can be reliably automated. Record the expected and actual outcomes, including failures, rather than reporting only a pass count.

## Assisted Acceptance Testing

For tests requiring human judgment, provide a guided testing mode. Each test should include:

- a stable identifier, clear title, and purpose
- concise instructions and expected results
- `Pass`, `Fail`, `Skip`, and `Needs improvement` result options
- optional written feedback and easy screenshot capture or attachment associated with the test

Prepare the application state automatically where practical. Bring the reviewer directly to the relevant interface or workflow, using a representative fixture, rather than making them repeat setup or objective checks.

Preserve results, feedback, attachments, and progress automatically. Allow the reviewer to pause, resume, and revisit previous findings without losing them. Keep unreviewed tests distinct from skipped tests; neither counts as a pass. Retain unresolved findings when tests are rerun or explicitly identify what has been retested.

## Visual And Usability Acceptance

Treat usability as a distinct acceptance criterion, not merely as functional correctness. Present representative interfaces and workflows for human review, including:

- visual hierarchy and information density
- navigation, control consistency, and workflow efficiency
- accessibility, including keyboard access and visible focus
- error messages and recovery instructions
- responsive layouts and relevant light, dark, language, and application states

Use the [interface guidelines](interface-guidelines.md) and [accessibility checklist](accessibility-checklist.md) to select meaningful review scenarios. Automate objective accessibility and layout checks where practical while preserving human judgment about clarity and ease of use.

Capture screenshots automatically at meaningful checkpoints and failures where appropriate. Associate screenshots and feedback with the relevant test, interface, and tested configuration. Acceptance evidence is not the same as curated [portfolio screenshots](portfolio-screenshot-guidelines.md).

## Execution Environments And Safety

- Run acceptance tests in disposable or explicitly designated test environments. Confirm the target is safe before running any state-changing tests; fail closed when safety assumptions are unmet.
- Prefer synthetic fixtures and deterministic setup, reset, and cleanup. Keep test data separate from production data and credentials.
- Avoid modifying production data, credentials, or publication destinations. Prevent unintended external side effects such as email, notifications, payments, webhooks, or public publishing.
- Identify the tested build or revision, platform, and relevant configuration. Record only the environments actually tested and make coverage gaps explicit.
- Protect private information in screenshots, feedback, logs, and exported reports. Avoid collecting sensitive data, redact it where necessary, and review any artifacts before sharing. Do not commit private acceptance artifacts to project repositories.

## Reporting And Portable Handoff

Generate a consolidated acceptance report containing:

- project name and tested version or revision
- test environment, platform, and relevant configuration
- test identifiers, results, and expected and actual outcomes
- human feedback and associated screenshots and logs
- outstanding issues, including release-blocking findings
- skipped and unverified tests, including configurations not tested
- acceptance status by category and final release approval status

Provide a human-readable report and machine-readable results where appropriate. Prefer established formats, such as Markdown for a readable report, JSON for structured results, and PNG for screenshots. Reuse existing test-runner output formats when they preserve the relevant evidence.

Support exporting the complete report as one portable package, such as a ZIP archive with a report, structured results, and referenced artifacts using relative paths. It should contain enough context for another developer or AI assistant to understand and reproduce the findings without reconstructing a lengthy conversation. Include relevant setup and rerun instructions, protect sensitive information, and verify the exported package can be opened independently of the runner.

## Release Readiness

Keep these decisions distinct:

- **Functional acceptance:** the expected behavior and data outcomes have been verified.
- **Usability acceptance:** the relevant interfaces and workflows have received human review where needed.
- **Compatibility acceptance:** the relevant platforms, environments, and configurations have been verified, with gaps made explicit.
- **Final release approval:** an explicit decision based on the applicable acceptance results, outstanding issues, and release criteria.

Passing automated tests does not prove that an interface is usable or constitute final release approval. Do not treat `Skip`, `Needs improvement`, or unverified tests as passes; make their impact on readiness explicit. Unresolved release blockers prevent approval until resolved and verified.

Scale acceptance to the release's scope and risk using the [release checklist](release-checklist.md). Prioritize automation of repeated acceptance scenarios and regressions so each subsequent release requires less manual effort without weakening verification or oversight.

# Automated And Assisted Acceptance Testing

## Purpose

Minimize repetitive manual testing while maintaining reliable verification, meaningful human oversight, and reproducible acceptance results.

Design the acceptance process around automation, guided human judgment, and portable evidence rather than expanding manual testing checklists. Automate objectively verifiable behavior; reserve human effort for evaluating the product and making decisions. Treat usability as a first-class requirement. Passing automated tests does not establish satisfactory usability, and incomplete testing is not successful acceptance.

## Proportional Scope

Scale verification to the project's nature, complexity, and risk.

| Project type | Recommended verification |
| --- | --- |
| Libraries and reusable modules | Automated tests and executable examples |
| CLI utilities | Automated integration tests and a command-line acceptance runner where applicable |
| Data-processing and automation projects | Fixture-based automation, dry runs, and verification reports |
| Web applications | Automated browser testing and graphical assisted acceptance |
| Desktop applications | Automated functional testing and graphical assisted acceptance |
| Mobile applications | Automated functional and UI testing with guided assisted acceptance |
| High-impact integrations | Automated verification, isolated environments, recovery checks, and explicit human approval |

Projects requiring recurring human acceptance should have a reproducible acceptance runner. A graphical runner is expected when that human testing is substantial, unless a simpler approach demonstrably offers equivalent usability. Use existing scripts and a short guided review when sufficient; do not introduce heavyweight infrastructure into a small project.

## Verification Layers

Keep the purposes of four complementary verification layers distinct:

1. **Automated regression testing:** appropriate unit, integration, and regression checks for code correctness, compatibility, and previously corrected defects.
2. **Automated acceptance testing:** verify complete workflows and their actual application, data, and output behavior.
3. **Assisted usability acceptance:** evaluate human experience and suitability for real tasks, with automated setup and objective checks wherever possible.
4. **Release acceptance:** review the combined findings and documented release criteria, with explicit approval for production promotion where applicable.

## Automated Verification

Automate objective checks wherever practical, including:

- functional workflows, input processing, data transformations, and state transitions
- generated outputs, data integrity, persistent state, and validation behavior
- error handling, recovery, and rollback
- permissions and scope
- duplicate handling and concurrent modifications
- compatibility across supported platforms and configurations
- regression tests for previously accepted behavior and resolved defects

Verify actual saved data and generated outputs rather than relying solely on interface confirmation messages, screenshots, or successful process exit. For example, reload a saved record or inspect the persisted result, and validate the contents of an exported file rather than merely checking that a download started.

Use repeatable assertions for objective results. Do not ask a human to perform steps that can be reliably automated. Record expected and actual outcomes, including failures, rather than reporting only a pass count.

## Acceptance Runner Standard

Maintain the runner in the project repository or use an appropriate shared implementation. Provide a documented, repeatable entry point, reusing the project's existing test framework where practical.

A runner should provide the applicable capabilities:

- automated dependency checks, environment preparation, synthetic fixtures, isolated test instances, deterministic reset, and cleanup
- automated verification and assisted task navigation
- feedback capture and screenshot attachment
- durable progress tracking, structured reporting, and combined evidence export

Automated and graphical modes should share test definitions, fixtures, and reporting logic where practical. Avoid divergent testing implementations for different interfaces.

## Assisted Acceptance Testing

For recurring human-facing UI testing, prefer a graphical acceptance interface over repeated terminal prompts. A lightweight browser-based interface is a reasonable cross-platform default; choose alternatives when they fit the product better.

Present one concise task at a time, with a stable identifier, objective, instructions, expected outcome, relevant application location, progress, assessment, optional feedback, and associated evidence.

Use consistent assessment choices:

- Pass
- Needs improvement
- Fail
- Skip / not applicable

Record why a task was skipped or not applicable. Track blocked and incomplete or unreviewed tests distinctly from completed assessments; none of these statuses counts as a pass.

Interaction requirements:

- automatically open relevant screens and prepare representative application state where practical
- establish sensible initial focus, predictable keyboard navigation, and useful shortcuts that do not interfere with text entry
- focus the feedback field when an improvement or failure is identified
- save results, feedback, attachments, and progress automatically
- support backward navigation, task review, pause, and resume
- avoid unnecessary confirmation dialogs and repetitive setup

The runner itself should meet the project's [interface guidelines](interface-guidelines.md) and [accessibility checklist](accessibility-checklist.md).

### Evidence Capture

Support the applicable graphical evidence workflows:

- direct screenshot pasting, drag-and-drop attachments, and standard file selection
- automated screenshots of isolated test application pages at meaningful checkpoints and failures
- multiple screenshots per task, with previews and the ability to remove or replace attachments

Associate screenshots and other evidence with the relevant test, interface, and tested configuration. Do not require testers to enter screenshot file paths manually when the interface can handle attachments directly. Acceptance evidence is not the same as curated [portfolio screenshots](portfolio-screenshot-guidelines.md).

## Fixture Preparation And Discoverability

Generate fixture data automatically wherever practical. Fixtures should be synthetic or explicitly approved, reproducible, isolated from production, relevant to the workflow, and representative of realistic complexity.

Make generated files immediately accessible to the tester through a visible location, direct download, copy-path action, or equivalent convenience. Do not refer to an unspecified prepared file without explaining how to find it.

Automate setup without bypassing the interaction being evaluated. For example, populate a synthetic library automatically but leave the task of locating a record to the tester when assessing discoverability.

## Visual And Usability Acceptance

Treat usability as a distinct acceptance criterion, not merely as functional correctness. Present realistic workflows and representative interfaces for human review, including:

- discoverability, visual hierarchy, information density, and readability
- navigation, control and interaction consistency, and workflow suitability and efficiency
- cognitive effort, clarity of decisions, perceived responsiveness, and overall experience
- accessibility, including keyboard-only navigation and visible focus
- error messages and recovery instructions

Describe objectives rather than prescribing every click when assessing discoverability. For example:

- Preferred: "Find the most recent published release and determine how to roll back to the previous release."
- Less informative for discoverability: "Click Tools, click Publications, locate the second row, and click Preview rollback."

Use explicit procedural instructions when assessing a particular interaction instead.

Include realistic conditions: small and large datasets, long titles and values, multilingual content, narrow and wide viewports, empty and error states, interrupted operations, and supported themes and accessibility settings.

Use the [interface guidelines](interface-guidelines.md) and [accessibility checklist](accessibility-checklist.md) to select meaningful review scenarios. Automate objective accessibility and layout checks while preserving human judgment about clarity and ease of use.

## Execution Environments And Safety

- Default to disposable or explicitly designated, isolated test environments. Confirm the target is safe before state-changing tests; fail closed when safety assumptions are unmet.
- Prefer synthetic fixtures and deterministic setup, reset, and cleanup. Do not use real customer, employee, or personal data when synthetic data is sufficient. Keep test data separate from production data and credentials.
- Do not modify production data during acceptance without separate authorization. Keep production credentials and publication destinations out of test workflows. Prevent unapproved external side effects such as email, notifications, payments, webhooks, form submissions, or public publishing. Use dry-run modes where appropriate and verify recovery for consequential operations.
- Test infrastructure must not bypass application security or authorization requirements.
- Restrict automated screenshots to the intended test environment. Protect private information in screenshots, feedback, logs, and exported reports; avoid collecting sensitive data and redact it when necessary.
- Review evidence before external sharing. Do not commit sensitive acceptance artifacts to project repositories.

## Cross-Platform Compatibility

Test on the actual claimed operating systems and environments where practical. Passing tests on one operating system does not establish compatibility with another.

Cover relevant platform differences:

- character encoding, Unicode content and filenames, filesystem paths, and configuration directories
- environment variable handling, platform-specific commands, and dependency discovery
- browser compatibility, process lifecycle, localized date and time behavior

Use CI matrices where appropriate. Record the tested version, platform, and configuration; explicitly identify claimed platforms or configurations whose acceptance remains outstanding.

## Reporting And Portable Handoff

Use a machine-readable report as the canonical acceptance record. Generate human-readable summaries from that same structured data rather than maintaining a separate manual report.

Include, where applicable:

- project name, application version, commit or build identifier
- test environment, platform, architecture, relevant runtime and dependency versions, and configuration
- fixture identifier and test identifiers
- assessment status, expected and actual outcomes, and completion state
- human feedback and associated screenshots, logs, and diagnostic artifacts
- outstanding issues, including release-blocking findings
- skipped, blocked, incomplete, and unverified tests, including configurations not tested
- acceptance status by category and final release approval status

Prefer established formats, such as JSON for structured results, Markdown or HTML for the readable report, and PNG for screenshots. Reuse existing test-runner output formats when they preserve the relevant evidence.

Export the complete report as a single portable package, preferably a ZIP containing structured results, a readable report, logs, and approved screenshots. Use relative artifact paths, include setup and rerun instructions, protect private information, and verify that the package can be opened independently of the runner. It should contain enough context for a reviewer, developer, or AI assistant to reproduce findings without reconstructing a conversation.

## Efficient Retesting

Avoid complete repetitive human walkthroughs after every small change. Use automated regressions and objective verification of corrected defects; target assisted review to affected workflows. Expand assisted acceptance when changes substantially affect the overall experience.

Preserve historical evidence and unresolved findings. Associate results with the exact tested revision, fixture, and environment. Identify what was retested and what prior results remain informative; do not silently carry acceptance from one release candidate forward as proof that another passed.

## Release Readiness

Keep these decisions distinct:

- **Functional acceptance:** the expected behavior and data outcomes have been verified.
- **Usability acceptance:** relevant interfaces and workflows have received human review where needed.
- **Compatibility acceptance:** relevant platforms, environments, and configurations have been verified, with gaps made explicit.
- **Final release approval:** an explicit decision based on the applicable acceptance results, outstanding issues, and documented release criteria.

Define release gates proportionate to project risk, following the [release checklist](release-checklist.md):

- required automated tests and mandatory acceptance checks must pass
- unresolved defects must be documented and classified; address critical usability issues and verify the resolution of release blockers
- skipped, blocked, incomplete, or unverified required tests must not be counted as passes
- supported platform claims must be backed by appropriate testing
- relevant privacy and security reviews must be completed
- release promotion must follow the project's authorization rules

A minor usability improvement may be deferred when documented, classified as non-blocking, and accepted by the project owner. Do not require perfection for every release or disregard material usability problems because functionality works. Automated success alone is not proof of usability or final release approval.

## Reusability And Architectural Restraint

Favor reusable patterns for task definitions, graphical interfaces, assessment controls, attachments, progress persistence, report schemas, evidence packaging, and test environment orchestration. Reuse existing frameworks before developing new infrastructure; extract common implementations only after multiple real projects demonstrate a need.

Keep project-specific runners or their integrations, fixtures, workflows, and acceptance criteria in their project repositories. Acceptance tooling should remain optional for production runtime unless the product explicitly requires it.

## Development Planning

Define the acceptance strategy during planning for new features and substantial changes, rather than after implementation:

1. What can be verified automatically?
2. What genuinely requires human judgment?
3. Which fixtures are necessary?
4. How can the tester reach the relevant state with minimal effort?
5. What evidence should be captured?
6. What constitutes successful acceptance?
7. How can future releases be retested efficiently?

Introduce these practices incrementally in existing projects as relevant development occurs. Prioritize automation of repeated acceptance scenarios and regressions so each subsequent release requires less manual effort without weakening verification or oversight.

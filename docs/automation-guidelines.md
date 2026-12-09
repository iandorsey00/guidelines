# Automation Guidelines

## Purpose

Reduce repetitive manual work through reliable, maintainable, and verifiable automation. Keep the human in control of meaningful decisions while minimizing unnecessary intervention. These principles apply to development, testing, operations, and assisted workflows regardless of the tools or platforms involved.

## Code First, Not Code Only

- Prefer code-driven automation wherever practical. Use supported APIs, SDKs, command-line tools, documented file formats, or existing scripts instead of manually repeating interface actions.
- Start with the simplest supported method that achieves the intended result. Reuse established capabilities before writing a new integration or building a dedicated app.
- Prefer structured inputs and outputs over screen scraping, copied text, or parsing human-oriented messages. Use stable identifiers instead of display labels when available.
- Use the graphical interface when it is the only suitable supported path, when the actual interface behavior needs verification, or when the task requires visual or human judgment. Code first does not mean bypassing access controls, relying on undocumented internals, or manipulating data outside its supported contract.
- When interface automation is necessary, prefer semantic controls and stable accessibility or DOM identifiers over fixed screen coordinates or image matching. Wait for observable state changes instead of relying on fixed delays. Verify the live interface when the actual presentation is what matters.
- Use AI for interpretation, planning, and ambiguous decisions where it adds value. Prefer deterministic code for repeatable transformations, validation, and other well-defined operations. Validate AI-generated outputs before using them for consequential actions.

## Choose The Right Scope

- Identify the desired outcome, inputs, constraints, and success criteria before automating the steps. Simplify the underlying process where possible rather than reproducing an inefficient manual workflow.
- Start with a small representative case. Establish that the normal path works before adding unattended operation, bulk processing, or complex scheduling.
- Prioritize frequently repeated, time-consuming, or error-prone tasks. Do not add infrastructure whose ongoing maintenance costs more than the work it replaces.
- Turn a proven repeated workflow into a reusable script or documented entry point. Keep project-specific implementation in its project repository; extract shared infrastructure only when there is demonstrated cross-project need.
- Leave uncertain or judgment-dependent decisions to the appropriate human. Automatically prepare the context and evidence needed for that decision instead of transferring routine setup work to the reviewer.

## Repeatability And Recovery

- Document prerequisites, supported environments, inputs, outputs, configuration, and one repeatable execution command where practical. Use explicit targets and predictable defaults; fail clearly if prerequisites or configuration are missing.
- Separate planning and validation from state-changing execution where appropriate. Offer a preview or dry-run mode for bulk or consequential changes, and ensure it does not cause external side effects.
- Prefer idempotent operations: rerunning completed work should not duplicate records, messages, files, or other side effects. Where an operation cannot be idempotent, record durable completion state and reconcile ambiguous outcomes before retrying.
- Use bounded retries for transient failures only when retrying is safe. Detect timeouts, partial failures, and conflicting changes explicitly. Do not mistake an unknown outcome for a failed action that can safely be repeated.
- For longer workflows, save progress at meaningful checkpoints and allow safe resume. Verify the resumed context and avoid redoing completed work unnecessarily.
- Provide a recovery or rollback path proportional to the risk. Preserve original data where practical and verify recovery behavior before relying on it.

## Scheduling And Unattended Execution

- Choose a scheduling mechanism appropriate to the actual runtime. Consider device availability, sleep, restarts, network interruptions, time zones, and daylight-saving changes rather than assuming an ideal execution environment.
- Define what happens after a missed run. Use a catch-up mechanism when it makes sense; avoid blindly replaying stale operations.
- Prevent overlapping or duplicate runs when they could conflict. Define execution limits and a way to pause or disable the automation.
- Use explicit non-interactive inputs and approved, securely managed credentials when unattended execution is required. Do not remove necessary safeguards just to avoid prompts.
- Record the last attempted and last successful run, the outcome, and actionable failures. Surface important failures or prolonged gaps in expected runs through appropriate notifications without exposing sensitive information.

## Verify Actual Outcomes

- Define success in terms of the result, not the number of actions performed, a success notification, or the absence of an exception.
- Validate inputs before acting and verify actual saved state, generated files, or other outputs after acting. Check completeness and integrity, especially for bulk operations.
- Distinguish success, failure, partial completion, skipped work, and unverified outcomes. Provide meaningful exit codes and structured results where practical; retain concise human-readable summaries.
- Test representative inputs, edge cases, interrupted runs, and safe retries. Use synthetic fixtures and designated test destinations. For workflows requiring human acceptance, follow the [acceptance testing guidelines](acceptance-testing-guidelines.md).
- Review logs and evidence when automation reports a failure or unexpected result. Fix the cause rather than suppressing the symptom or repeatedly rerunning the same operation.

## Safety, Authorization, And Privacy

- Verify the intended target, environment, account scope, and authorization before changing state. Use least privilege and respect supported access paths and service limits.
- Treat irreversible, destructive, externally visible, or otherwise consequential actions differently from routine reversible work. Require authorization appropriate to the action and preserve meaningful review or approval boundaries; do not turn a draft, preview, or test into a real action accidentally.
- Keep development and testing separate from production data, credentials, and external destinations. Use disposable environments or clearly designated test resources where practical.
- Store credentials in approved credential managers or secure runtime configuration. Do not embed them in scripts, expose them in command output, or commit filled configuration files.
- Minimize sensitive data in logs, screenshots, generated reports, and debugging artifacts. Prefer metadata-only environment checks when sufficient, synthetic examples, and redacted evidence when sharing is necessary.
- Keep exact personal paths, hostnames, account details, secret locations, private workflow records, and raw operational artifacts out of shared documentation and repositories. Publish reusable, sanitized guidance and safe templates instead.

## Related Standards

- [Engineering guidelines](engineering-guidelines.md): maintainability, security, and project boundaries
- [CLI guidelines](cli-guidelines.md): predictable automation interfaces and machine-readable output
- [Standards-first development](standards-first.md): portable formats and reproducible behavior
- [Acceptance testing guidelines](acceptance-testing-guidelines.md): objective verification, guided review, and acceptance evidence

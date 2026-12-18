# Automation Guidelines

## Purpose

Reduce repetitive manual work through reliable, maintainable, and verifiable automation. Keep the human in control of meaningful decisions while minimizing unnecessary intervention. These principles apply to development, testing, operations, and assisted workflows regardless of the tools or platforms involved.

## Code First, Not Code Only

- Prefer code-driven automation wherever practical. Use supported APIs, SDKs, command-line tools, documented file formats, or existing scripts instead of manually repeating interface actions.
- Use the simplest supported implementation that reaches the target automation level. Reuse established capabilities before writing a new integration or building a dedicated app.
- Prefer structured inputs and outputs over screen scraping, copied text, or parsing human-oriented messages. Use stable identifiers instead of display labels when available.
- Use the graphical interface when it is the only suitable supported path, when the actual interface behavior needs verification, or when the task requires visual or human judgment. Code first does not mean bypassing access controls, relying on undocumented internals, or manipulating data outside its supported contract.
- When interface automation is necessary, prefer semantic controls and stable accessibility or DOM identifiers over fixed screen coordinates or image matching. Wait for observable state changes instead of relying on fixed delays. Verify the live interface when the actual presentation is what matters.
- Use AI for interpretation, planning, and ambiguous decisions where it adds value. Prefer deterministic code for repeatable transformations, validation, and other well-defined operations. Validate AI-generated outputs before using them for consequential actions.

## Choose The Right Scope

- Identify the desired outcome, inputs, constraints, and success criteria before automating the steps. Simplify the underlying process where possible rather than reproducing an inefficient manual workflow.
- Start with a small representative case to verify the workflow on the way to its target level. Establish that the normal path works before adding unattended operation, bulk processing, or complex scheduling.
- Prioritize frequently repeated, time-consuming, or error-prone tasks. Reuse infrastructure to keep the chosen automation maintainable.
- Turn a proven repeated workflow into a reusable script or documented entry point. Keep project-specific implementation in its project repository; extract shared infrastructure only when there is demonstrated cross-project need.
- Leave uncertain or judgment-dependent decisions to the appropriate human. Automatically prepare the context and evidence needed for that decision instead of transferring routine setup work to the reviewer.
- Where a workflow still requires human review, automate the steps around it at the highest feasible level. Account for the actual runtime, permissions, required checks, and recovery needs.

## Five Levels Of Automation

Use these levels to describe how a workflow currently runs and to choose a target. Scope the assessment to a defined workflow, such as importing a batch of files. Different stages in a broader process can operate at different levels.

| Level | How the workflow runs | Example |
| --- | --- | --- |
| 1. Manual | A person initiates, performs, and verifies the work. | An operator inspects, imports, and checks each file by hand. |
| 2. Assisted | A tool prepares information or validates inputs. A person performs the main operation and verifies the outcome. | A tool flags invalid files, and the operator imports and checks the rest. See [Multilingual Form Discovery And Guided Entry](multilingual-form-guided-entry.md) for a form workflow. |
| 3. Supervised | A tool performs the main operation with a planned human review or approval during each run. | A tool stages and previews the batch, then imports it after the operator approves. |
| 4. On demand | A person starts a run within an authorized scope. The tool completes and verifies routine work, surfacing exceptions for review. | An operator starts the import. The tool validates files, imports eligible records, and reports the results. |
| 5. Unattended | A schedule or event starts the run within an authorized scope. The tool verifies outcomes, handles recoverable failures safely, and alerts a person when intervention is needed. | New files trigger the import. The tool verifies saved records, prevents duplicates, and alerts the operator about unresolved failures. |

Implement the highest feasible level for each workflow stage. A level is feasible when the project has permission and a supported execution path, can verify results and recover from failures, and can preserve required human decisions and approvals. Establish a reliable path incrementally and carry it through to the highest level those conditions allow. Record the constraint when a stage has to stay at a lower level. Before relying on unattended execution, verify that the automation can detect missed or failed runs and has a clear path for pausing and recovery.

## Reproducible Implementation

- Keep reusable automation in version control and review changes as code. Separate workflow logic from environment-specific configuration, credentials, and runtime state.
- Use deterministic, testable steps with explicit inputs, outputs, and dependencies. Pin dependency versions where practical and document any external service or platform requirements.
- Validate configuration and inputs before side effects occur. Check required access, capacity, and other relevant preconditions without exposing sensitive values.
- Prefer small composable steps and stable interfaces over one large opaque script. Make one step runnable and testable independently when that helps maintenance or recovery.
- Use established formats and the application's supported interfaces. Keep human-readable instructions and machine-readable results; avoid requiring an AI assistant or a particular graphical session to reproduce a deterministic operation when ordinary code can do it.

## Idempotency, Retries, And Recovery

- Document prerequisites, supported environments, inputs, outputs, configuration, and one repeatable execution command where practical. Use explicit targets and predictable defaults; fail clearly if prerequisites or configuration are missing.
- Separate planning and validation from state-changing execution where appropriate. Offer a preview or dry-run mode for bulk or consequential changes, and ensure it does not cause external side effects.
- Prefer idempotent operations: applying the same logical operation again should leave the intended state unchanged rather than duplicate records, messages, files, or other side effects. Idempotency does not mean suppressing errors or skipping verification.
- For example, setting a record to a specified value can be safely repeatable, whereas incrementing a value or sending a new message on every run requires explicit duplicate prevention.
- Use stable operation or record identifiers, supported idempotency keys, existing-state checks, and appropriate atomic updates or uniqueness constraints where available. Distinguish a retried operation from a genuinely new one. Protect against concurrent attempts rather than relying only on a separate read-before-write check.
- Where an operation cannot be idempotent, record durable completion state and reconcile ambiguous outcomes before retrying. A timeout after submitting an operation does not establish whether the operation took effect.
- Use bounded retries for transient failures only when retrying is safe. Set timeouts, use backoff and jitter when appropriate, respect service-provided retry intervals, and stop retrying permanent errors or unsafe operations.
- Detect partial failures and conflicting changes explicitly. Retain failed items for investigation or selective replay without repeating successful work. Never silently drop failed items or mark an unknown outcome as successful.
- For longer workflows, save progress at meaningful checkpoints and allow safe resume. Verify the resumed context and avoid redoing completed work unnecessarily.
- Provide a recovery or rollback path proportional to the risk. Preserve original data where practical and verify recovery behavior before relying on it.

## Scheduling And Unattended Execution

- Choose a scheduling mechanism appropriate to the actual runtime. Consider device availability, sleep, restarts, network interruptions, time zones, and daylight-saving changes rather than assuming an ideal execution environment.
- Define what happens after a missed run. Use a catch-up mechanism when it makes sense; avoid blindly replaying stale operations.
- Prevent overlapping or duplicate runs when they could conflict. Define execution limits and a way to pause or disable the automation.
- Use explicit non-interactive inputs and approved, securely managed credentials when unattended execution is required. Do not remove necessary safeguards just to avoid prompts.
- Make dependencies, expected run frequency, and escalation ownership clear. Provide a documented way to inspect status, replay safe work, or intervene manually.

## Logging, Monitoring, And Observability

An automation should be able to explain what happened, what the outcome was, and what needs attention without relying on a live conversation or watching the run.

- Use structured logs where practical, with timestamps, severity, a run or correlation identifier, step or operation, outcome, and actionable error context. Identify the automation version and relevant non-sensitive configuration. Use a consistent timestamp convention.
- Record start, completion, duration, and significant state changes. Summarize attempted, succeeded, failed, skipped, and unverified items where applicable. Retain the last attempted and last successful run separately.
- For unattended or important workflows, monitor failure rates, execution duration, stale or missed runs, and relevant backlog or data freshness. A scheduler reporting success is not proof that the intended results were produced.
- Provide actionable alerts for significant failures, repeated failures, prolonged gaps, and human intervention needs. Avoid redundant notifications and alert fatigue; distinguish expected skips from failures.
- Use logs for diagnosis, not as the sole source of truth for completion or deduplication. Keep durable workflow state separate and add metrics or tracing when complexity and risk warrant them.
- Set reasonable log retention, rotation, access controls, and storage limits. Never log credentials or tokens. Minimize sensitive input payloads and private records, redact at the source, and review diagnostic exports before sharing.
- Keep operational evidence accessible to authorized reviewers and useful for reproducing failures. For a simple script, a concise run summary and useful exit code may suffice; do not require a monitoring platform for every automation.

## Verify Actual Outcomes

- Define success in terms of the result, not the number of actions performed, a success notification, or the absence of an exception.
- Validate inputs before acting and verify actual saved state, generated files, or other outputs after acting. Check completeness and integrity, especially for bulk operations.
- Distinguish success, failure, partial completion, skipped work, and unverified outcomes. Provide meaningful exit codes and structured results where practical; retain concise human-readable summaries.
- Test representative inputs, edge cases, interrupted runs, safe retries, and repeat execution without duplicate effects. Where relevant, simulate overlapping runs, ambiguous outcomes, missed schedules, and unavailable dependencies. Verify recovery and alert behavior as well as the normal path.
- Use synthetic fixtures and designated test destinations. For workflows requiring human acceptance, follow the [acceptance testing guidelines](acceptance-testing-guidelines.md).
- Review logs and evidence when automation reports a failure or unexpected result. Fix the cause rather than suppressing the symptom or repeatedly rerunning the same operation.

## Safety, Authorization, And Privacy

- Verify the intended target, environment, account scope, and authorization before changing state. Use least privilege and respect supported access paths and service limits.
- Treat irreversible, destructive, externally visible, or otherwise consequential actions differently from routine reversible work. Require authorization appropriate to the action and preserve meaningful review or approval boundaries; do not turn a draft, preview, or test into a real action accidentally.
- Keep development and testing separate from production data, credentials, and external destinations. Use disposable environments or clearly designated test resources where practical.
- Store credentials in approved credential managers or secure runtime configuration. Do not embed them in scripts, expose them in command output, or commit filled configuration files.
- Minimize sensitive data in logs, screenshots, generated reports, and debugging artifacts. Prefer metadata-only environment checks when sufficient, synthetic examples, and redacted evidence when sharing is necessary.
- Keep exact personal paths, hostnames, account details, secret locations, private workflow records, and raw operational artifacts out of shared documentation and repositories. Publish reusable, sanitized guidance and safe templates instead.

## Operational Readiness Checklist

Before relying on an automation, check the applicable items in proportion to its scope and risk:

- [ ] A clear purpose, supported execution path, documented inputs, outputs, and configuration.
- [ ] Safe targets, appropriate authorization, protected credentials, and human approval boundaries.
- [ ] Verified results and tested normal, failure, retry, and recovery paths.
- [ ] Idempotency or explicit duplicate prevention and reconciliation for non-idempotent operations.
- [ ] Bounded retries, timeouts, and safe interruption or resumption where relevant.
- [ ] Useful logs, run summaries, and monitoring or alerts appropriate to unattended execution.
- [ ] A documented owner, maintenance path, and way to pause, disable, or roll back when needed.
- [ ] Private data excluded from committed code, shared examples, and diagnostic artifacts.

## Related Standards

- [Engineering guidelines](engineering-guidelines.md): maintainability, security, and project boundaries
- [CLI guidelines](cli-guidelines.md): predictable automation interfaces and machine-readable output
- [Standards-first development](standards-first.md): portable formats and reproducible behavior
- [Acceptance testing guidelines](acceptance-testing-guidelines.md): objective verification, guided review, and acceptance evidence

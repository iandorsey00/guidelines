# Engineering Guidelines

## Purpose

Use this document to keep engineering and release behavior consistent across projects.

These rules should stay implementation-neutral and AI-implementation-neutral unless a specific tool, framework, or workflow detail is genuinely necessary.

This repo should define the stable default. Project repos or local overlays may add person-specific or implementation-specific guidance when it helps, but shared standards should remain the baseline wherever practical.

## Core Principles

- Shared guidance should be durable, practical, and easy to reuse.
- Prefer implementation-neutral and AI-implementation-neutral rules in this repo.
- Keep app-specific implementation details inside app repositories.
- Keep person-specific preferences and local workflow overlays separate from shared defaults unless they are broadly reusable.
- Treat good security as a central engineering philosophy, not a final pass or special-case concern.
- Optimize for maintainability, repeatability, and low ambiguity.
- Write docs so both humans and Codex can apply them quickly.
- Standards are good and should be used wherever practical.

## Problem Framing and Existing Solutions

Before starting a new project, take a short discovery pass. Scale the effort to the cost and commitment of the project.

1. State who has the problem, what they are trying to accomplish, and what makes the current workflow difficult. Reframe the problem by asking what would achieve the desired outcome if the proposed app or feature were optional.
2. Check what already exists. Look at relevant apps, open-source projects, and ways to improve the current workflow. Consider adopting one tool, extending it, or combining tools. Try the closest options on a representative task when practical.
3. Compare the options against the essential workflow, constraints, and preferences. When several tools cover parts of the idea, identify the specific gap, such as repeated handoffs, lost data, or a missing capability. Weigh the effort of combining tools against the cost of building and maintaining a new one.
4. Record the outcome, the closest alternatives, and the reason for the chosen approach. If a new build makes sense, start with the smallest version that tests whether closing the gap improves the workflow.

## Shared Shorthand

- `RC` = proportional release cycle: documentation, security review, relevant tests, versioning when appropriate, commit, and push
- `FRC` = full release cycle using every available release gate
- `CP` = review, commit, and push without an implied release
- `release` or `rrc` = Recommended Release Cycle (`RRC`). Assess the changes, choose `RC` or `FRC`, briefly explain the choice, and perform it.
- `DSR` = legacy alias for `RRC`
- `PIH` = please implement handoff: use the supplied handoff to carry out the requested work, verify the result, and report any unresolved items
- `ELG` = everything looks good: a positive assessment or acknowledgment of the work or proposal under review
- `DELG?` = does everything look good?: request a proportionate, evidence-based review of the work or proposal under discussion

Use `release` to delegate the choice of release depth. Use shorthand when the team knows it or the project documents it.

`PIH` is an implementation request, not just a request to summarize or plan. Follow the handoff's scope and applicable project guidelines. It does not imply a commit, push, or release unless those actions are requested or included in the handoff.

`DELG?` calls for a candid assessment rather than reassurance. Check relevant requirements, changes, risks, and test results; perform additional practical checks when needed. Report findings in priority order, distinguish verified results from assumptions, and identify anything not checked. If no issues are found, say so without implying that unverified areas passed.

`ELG` applies only to the scope actually reviewed. An assistant should support a positive assessment with concise evidence and disclose material limitations. Neither `ELG` nor `DELG?` alone authorizes a commit, push, deployment, release, or other consequential action; use the appropriate explicit instruction.

For routine work, verify the result before reporting completion and briefly state what passed, what remains, and any decision needed. This reduces the need to ask `DELG?` after every change. Use shorthand and plain-language equivalents interchangeably; add new shorthand only when repeated use justifies it.

## What Belongs Here

- shared interface and engineering guidance
- cross-project conventions
- release and process expectations that apply broadly
- Codex collaboration defaults
- guidance that should remain useful across different tools, stacks, and AI workflows
- rules for separating shared guidance from project-specific implementation

## What Belongs In App Repos

- deployment scripts and operational runbooks tied to one project
- framework-specific implementation details
- environment-specific setup steps
- reusable project scripts that only matter inside that app
- release notes and deployment details unique to that app

Project-specific scripts may live in app repos when they are reusable inside that project, even if they should not be promoted to shared guidance.

## Overlays And Exceptions

- Use shared standards by default.
- Add project-specific overlays only when the product, stack, deployment target, or team workflow truly requires them.
- Add person-specific overlays only when they improve execution without weakening the shared baseline.
- Keep overlays additive where possible. They should clarify local practice, not replace stable shared guidance without reason.
- When an exception becomes broadly useful across projects, promote it back into shared guidance.

## Documentation Conventions

For durable file formats and cross-tool workflows, use the [standards-first guide](standards-first.md) to define and check the portable contract.

- Keep shared docs concise, opinionated, and scannable.
- Prefer practical defaults over exhaustive policy.
- Update shared docs when a convention should apply across multiple projects.
- Keep implementation-neutral product guidance separate from implementation-specific scripts and ops.
- Refresh documentation when behavior, conventions, or workflows change enough to make docs stale.

## Release Expectations

- Treat release work as an explicit activity, not an implied side effect.
- If asked for `RC`, run a release cycle proportional to the scope and risk of the changes.
- If asked for `FRC`, run every available release gate.
- If asked for `CP`, review the intended diff, commit, and push without implying versioning, deployment, or comprehensive release testing.
- If asked to `release`, run `rrc` or `RRC`, or use legacy `DSR`, assess the current changes, choose `RC` or `FRC`, briefly explain the choice, and perform it.
- Every release cycle should include diff hygiene, review for secrets and unintended files, relevant automated tests, documentation updates where behavior or usage changed, version consistency checks when a version changes, and intentional commit and push.
- Deployment does not need to use the same mechanism across apps, but it should meet the same shared standard: documented, repeatable, secure, verifiable, and recoverable.
- Record app-specific release mechanics in the app repo, not here.
- Prefer predictable versioning and repeatable release steps.

## Automation

Follow the [automation guidelines](automation-guidelines.md). Prefer supported code-driven methods, including APIs, CLI tools, and scripts, over repetitive interface interaction when they can achieve the same verified result. Use interface automation or human judgment when it is the appropriate way to complete or verify the task.

Make repeated operations reproducible, safe to retry or resume, and verifiable against actual outcomes. Keep the scope proportional, preserve meaningful approval boundaries, and separate project-specific implementation and private runtime configuration from reusable shared guidance.

## Acceptance Testing

Use the [automated and assisted acceptance testing guidelines](acceptance-testing-guidelines.md) for reproducible acceptance workflows. Make objective verification automated wherever practical, including checks of actual persisted data and generated outputs. Reserve guided human review for judgment, particularly usability, and keep it separate from final release approval.

Plan acceptance during development of new features and substantial changes: identify automated checks, human judgments, fixture preparation, evidence, success criteria, and efficient retesting. Adopt these practices incrementally in existing projects.

Keep the acceptance workflow proportional to project scope and risk. Reuse existing testing infrastructure, keep project-specific runners or integrations and synthetic fixtures in app repos, and favor a graphical runner when recurring human acceptance is substantial. Use one canonical structured acceptance record to generate readable, privacy-safe reports and portable evidence.

## Security Hygiene

Security should be built into normal engineering decisions from the start, including architecture, defaults, credential handling, deployment, and maintenance.

- Run a security review for meaningful changes, especially around auth, data handling, dependencies, configuration, and deployment.
- Apps with logins should generally provide a `robots.txt` unless there is a clear reason not to.
- Never commit secrets.
- Never commit machine-specific filled environment files.
- Do not commit personal information, private experiment records, or raw experiment artifacts to project repositories. Exceptions may be made for developer-relevant experiments whose inclusion is intentional and whose materials contain no personal or confidential information. Prefer synthetic or sanitized examples.
- Commit only safe templates such as `.env.example` when needed.
- Keep dependency and access decisions conservative by default.
- Prefer the least privilege and least exposure that still supports the product.
- Prefer secure credential flows that reduce unnecessary repeated password entry when an approved, safer persistent mechanism exists, such as platform keychains, credential managers, passkeys, or short-lived authenticated sessions.
- Reduce avoidable security friction, but not by weakening core protections or expanding access beyond what is needed.

## Shared Identity And Session Boundary

Use this guidance when multiple related apps share one account or login system.

Core rule:
- Treat the shared auth service as the source of truth for identity, sessions, account active or inactive state, lightweight shared preferences, and app-access grants.
- Keep app-specific authorization and product behavior inside each downstream app.

The shared auth layer may own:
- email identity
- password hashes or login credentials
- session issuance and revocation
- password setup and login-challenge flows
- account active or inactive state
- app access grants
- lightweight shared preference values

Downstream apps should keep owning:
- product-specific authorization
- workflow rules
- app-specific settings
- app-specific rendering and UI implementation

Answer the boundary this way:
- shared auth answers who the user is, whether the account is active, whether the user can enter a given app, and which shared presentation values should follow them
- each app answers what that user can do inside the product

Do not let a shared auth service quietly turn into a general policy engine or broad profile platform unless that expansion is deliberate and documented.

## Shared Workspace Boundary

When two or more related apps truly share the same workspace concept, centralizing workspace identity can make sense.

Core rule:
- Centralize shared workspace identity and membership truth only when the workspace really means the same thing across apps.
- Do not centralize all downstream authorization just because the workspace list is shared.

A shared system may own:
- workspace identity
- workspace slug or stable key
- workspace name and basic description
- shared workspace membership
- a small shared membership-role model when the role meaning is genuinely the same across apps

Downstream apps should usually keep:
- app-specific workspace fields
- app-specific permissions
- workflow rules tied to the workspace
- product-specific settings and behavior

Preferred model:
- one shared workspace list
- one shared membership source
- app-local authorization decisions

If a downstream app needs a local workspace shell for app-specific fields, that is acceptable. In that model, the shared system remains the long-term source of truth for workspace identity and membership, while the app keeps local fields that do not generalize.

## Shared Account Preferences Surface

When a shared auth layer owns cross-app preferences such as locale, theme, and accent, it should expose a small signed-in user surface for those values.

Recommended model:
- admins see the full auth or account-management dashboard
- non-admin users see a lightweight account-preferences surface
- that surface should stay intentionally small

Good candidates:
- locale
- theme preference
- accent color

Avoid expanding this surface into:
- app-specific notification settings
- product-specific layout choices
- workspace-scoped preferences
- a broad profile-management system

If a downstream app uses shared login, prefer moving shared preference controls out of that app's local settings and pointing users to the shared account surface instead.

## Shared Mail Boundary

When related apps share one account system, keep auth mail and product mail distinct even if they use the same sending domain.

Recommended split:
- the shared auth service sends identity and access mail
- each app sends its own product or workflow mail

Examples of shared-auth mail:
- password setup
- verification codes
- invite or access-grant messages
- login and account-access flows

Examples of app-local mail:
- ticket activity
- workflow reminders
- workspace events
- product-specific operational notifications

This boundary should be logical, not necessarily infrastructural. Different senders on the same verified domain are acceptable. A clean architecture does not require separate paid subdomains.

## Shared Preference Management

Use this guidance when multiple related apps share the same account system and should feel like part of one family without forcing identical layouts or a single global frontend implementation.

This guidance is about shared preference values and compatibility, not about centralizing every UI detail.

Core rule:
- Shared systems may own preference values.
- Each app should still own its own rendering, layout, and CSS implementation.
- Prefer shared values, compatible enums, consistent root attributes, and app-local CSS variables and component styling.
- Avoid forcing one app's full stylesheet onto every other app, turning a shared auth service into a broad profile platform, or centralizing app-specific presentation logic.

Shared preference scope:
- A lightweight shared account or auth service may own a small set of cross-app preference values when they improve continuity across related apps.
- Good shared preference candidates are locale, theme preference, and accent color.
- Keep app-specific notification settings, workspace-specific settings, per-product layout choices, product-specific feature flags, and broad profile customization systems out of scope unless there is a strong cross-app reason.

Locale guidance:
- When related apps share an account system, locale may be stored centrally.
- Use one shared locale enum across related apps where practical.
- Let the shared system store the preferred locale value.
- Let each app read the shared locale first while keeping its own translation files, copy structure, and UI wording implementation.
- Example locale values: `ZH_CN`, `EN`.

Theme guidance:
- Theme preference may be shared centrally when related apps should preserve a consistent light, dark, or system-mode choice.
- Use a small shared enum.
- Let each app apply the chosen value through its own root attributes and CSS.
- Keep rendering implementation local to each app.
- Recommended theme values: `SYSTEM`, `LIGHT`, `DARK`.
- Recommended rendering model: apply `data-theme` on the root `html` element and let each app derive its own CSS variables from that attribute.

Accent guidance:
- Accent color may be shared centrally when related apps should preserve a single accent choice across the family.
- Use one shared accent enum across related apps.
- Let the shared system store the selected accent.
- Let each app read the shared accent value first and map it into its own CSS variables and component styling.
- The shared system should define the accent value, not mandate identical page design.
- Recommended accent values: `BLUE`, `CYAN`, `TEAL`, `GREEN`, `LIME`, `YELLOW`, `ORANGE`, `RED`, `PINK`, `PURPLE`.
- Shared default accent should be `BLUE` unless a product has a documented reason to deviate.
- Example token mapping: blue `#2563eb`, cyan `#0891b2`, teal `#0f766e`, green `#16a34a`, lime `#65a30d`, yellow `#ca8a04`, orange `#ea580c`, red `#dc2626`, pink `#db2777`, purple `#7c3aed`.

Cookie guidance:
- If related apps live on the same parent domain, shared preference cookies are acceptable for low-risk cross-app continuity.
- Use neutral cookie names rather than app-specific names when practical.
- Set them on the parent domain when deployment makes that practical.
- Let apps read the shared cookie first and fall back to local values if needed during migration.
- Example neutral cookie names: `mini_locale`, `mini_theme`, `mini_accent`.

Rendering boundary:
- Preferred model: shared system stores the value, shared system may emit a neutral shared cookie, each app reads the shared value, each app applies root attributes such as `data-theme` and `data-accent`, and each app renders its own CSS variables and components.
- This preserves continuity across apps, implementation flexibility, calmer long-term maintenance, and clear product boundaries.

Design boundary:
- Shared preference management should define values, not enforce one universal visual implementation.
- Apps may share the same accent value but use it differently.
- Apps may share the same theme value but keep different layouts.
- Apps may share the same locale but keep separate translation systems.
- Standardize systems, not sameness.

Recommended default:
- For small related self-hosted apps, centralize locale, theme, and accent values when there is a shared account system.
- Keep CSS variables and UI rendering app-local.
- Keep the shared preference surface intentionally small.
- Expand only when there is a clear cross-app need.

Anti-drift rule:
- Do not let shared preference handling quietly become a broad shared profile platform.
- If the shared system starts accumulating many unrelated settings, separate true cross-app account preferences from app-local user settings and workspace or product-specific configuration.
- The shared layer should stay calm, minimal, and durable.

## Prisma Database Management

Use this guidance for small self-hosted apps that use Prisma and need calmer, safer database management without enterprise-heavy process.

Core rule:
- Do not let production database location, connection behavior, or migration behavior depend on accidental defaults. Be explicit.

Recommended practices:
- Require an explicit `DATABASE_URL` in production.
- Avoid repo-root SQLite defaults such as `file:./dev.db` for deployed environments.
- If SQLite is still used in production, place it in a dedicated app-data path outside the repo working tree.
- Use one shared helper or config path for resolving database URLs instead of repeating fallback strings across app code and scripts.
- Keep uploads and other derived storage paths clearly separated from the app code directory.
- Make backup targeting obvious by using stable database and data-directory paths.
- Ignore local database files and local data directories in git.
- Keep development examples and production examples distinct.
- Prefer production env examples that show a durable external path, not a local dev shortcut.

SQLite guidance:
- SQLite is acceptable for small single-server apps when concurrency is modest, operational simplicity matters, backups are understood, and restore steps are documented.
- If SQLite is used in production, choose a durable file path, make backup and restore steps explicit, avoid ambiguous working-directory-relative paths, and document how related file storage is resolved.

Prisma-specific guidance:
- Prisma runtime, seeds, cron scripts, and admin or bootstrap scripts should all resolve the database URL the same way.
- Do not let one script quietly talk to a different database because it carries its own fallback.
- Keep schema management and runtime database targeting aligned.
- If a release changes database shape destructively, document the exact one-time deploy step clearly.
- Prefer calm, explicit migration notes over hidden assumptions.

Example pattern:
- local development: `DATABASE_URL="file:./data/app-name.db"`
- production: `DATABASE_URL="file:/path/to/app-data/app-name.db"`

Anti-patterns:
- `file:./dev.db` as an implicit production fallback
- multiple hard-coded fallback database URLs across different scripts
- storing the production SQLite file in the repo root
- relying on deploy-time working-directory quirks
- mixing production data location with build artifacts or transient app files

Operational standard:
- Database location should be easy to explain, easy to back up, and easy to verify.
- A new operator should be able to answer where the database lives, what env var points to it, what scripts touch it, how it is backed up, and how it is restored.

## Small-App Infra Baseline

Treat this as a lightweight minimum viable operations standard for small self-hosted apps, not enterprise policy.

The baseline should combine:
- offsite backups
- tested backups, not just successful backup jobs
- disposable or rebuildable hosts where practical
- rehearsed rebuild and recovery steps
- security defaults that do not make solo maintenance unnecessarily painful

Defaults:
- Classify each app as `rebuildable`, `config-backed`, or `data-backed`.
- Define explicit `RPO` and `RTO` targets, even for solo projects.
- Keep one documented bootstrap path for rebuilding a server from scratch.
- Document per-app build, deploy, health-check, and rollback steps.
- Require at least one offsite backup destination independent from the primary server.
- Keep a separate infrastructure-backup stream for host config and recovery metadata, not only app-data backups.
- Prefer pull-based infra backups into an off-host location you control when that reduces dependence on the server being healthy.
- Verify infra backups with an automated dry-restore check that confirms the archive is readable, expected files are present, and extraction succeeds.
- Add retention pruning so backup automation does not quietly create an unbounded pile of snapshots.
- Rehearse disaster recovery instead of assuming documentation alone is sufficient.
- Disable SSH password auth and root login by default.
- Prefer SSH host aliases that describe the machine or role, especially when a host serves more than one app.
- Pair security hardening with friction-reducing habits such as stable SSH aliases and copy-pasteable bootstrap commands.
- Verify guidance automatically when possible, then add live checks near the actual infrastructure.
- When reviewing a user environment, default to metadata-only safety checks and avoid inspecting secret-bearing contents unless explicitly necessary.
- Schedule automation for times when the user device is realistically available, and prefer a load or login catch-up path when supported instead of assuming an ideal overnight schedule.

## Public Vs Private Infra Guidance

Keep public guidance focused on reusable operating principles.

Keep private details out of this repo, including:
- exact hostnames and IPs
- secret locations and credential names
- personal machine paths
- recovery ordering that exposes private architecture in unnecessary detail

## Git Expectations

- Keep commits intentional and understandable.
- Separate unrelated work where practical.
- Push only when the branch is in a coherent state.
- Do not bury significant product, security, or release changes inside vague commits.
- Keep shared-guidance changes especially clear because they affect future work.

## Codex Collaboration Conventions

- Start from shared guidance before inventing new local conventions.
- Prefer reusable patterns over one-off decisions.
- When a rule is app-specific, document it in the app repo instead of mutating shared guidance prematurely.
- Do not bind shared guidance too tightly to one AI tool's quirks, prompt style, or execution model.
- Keep output high-signal, practical, and easy to apply.
- Write human-readable, self-documenting code. Use descriptive names, straightforward control flow, and clear structure so readers can follow what the code does.
- Comment frequently as you write or revise code. Use concise comments to explain why a decision was made, what a non-obvious block is doing, and which assumptions, invariants, workarounds, or edge cases matter. Add missing context to nearby code and update comments when behavior changes.
- Provide a copy-ready code block for routine, low-risk commands the user can run directly when that saves a chat turn or credits. State where to run it, what it does, and what to expect. Carry out the work when the user asks for execution.
- Default toward cleaner, calmer, more consistent, and more reusable solutions when ambiguity exists.
- Flag exceptions clearly when deviating from shared guidance.

## Decision Rule

When deciding whether guidance belongs here or in an app repo, use this test:
- if it should apply across multiple current or future apps, put it here
- if it depends on one stack, one deployment target, one AI workflow, one person, or one product workflow, keep it in the app repo or a local overlay

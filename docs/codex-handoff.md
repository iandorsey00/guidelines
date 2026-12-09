# Codex Handoff

## Purpose

Use this document at the start of a ChatGPT Codex thread to load the most important repo guidance into context quickly.

This is a fast handoff layer, not the full source of truth. The full guidance remains in the other documents in this repo.

## What This Repo Is

This repo is the shared standards baseline for Ian Dorsey projects.

It exists to:
- keep interface and design choices consistent across apps
- keep engineering and release behavior consistent across apps
- stay implementation-neutral where practical
- stay AI-implementation-neutral where practical
- allow project-specific overlays only when they are genuinely needed

Primary current consumers:
- MiniTickets
- MiniAuth
- GeoCompare Web

## Core Working Rule

Start from shared standards. Do not invent project-local patterns unless the app clearly needs an exception.

When in doubt, prefer:
- cleaner
- calmer
- more consistent
- more reusable
- more implementation-neutral

## Interface Summary

Design philosophy:
- useful first
- make usability a high priority in every design, including tradeoffs about appearance, density, and customization
- modern, contemporary, minimal
- only what is needed and nothing that is not
- restrained, calm, deliberate
- standardize systems, not sameness

Primary inspirations:
- Helvetica-era modernism
- Massimo Vignelli
- Apple interface guidance and design philosophy

Secondary influences:
- Dieter Rams
- Michael Bierut

Visual defaults:
- support light and dark mode following system preference
- build the base interface from restrained shades of gray
- use neutral surfaces with restrained accent usage
- default accent color is blue unless a product has a documented reason to deviate
- accent swatches should be circles when they appear
- define semantic color roles for backgrounds, surfaces, text, separators, accent interactions, focus, selection, and status states
- allow apps to tune exact values while preserving intentional roles and contrast in both themes
- favor progressive disclosure over exposing everything at once
- reduce clutter before reducing space
- remove dividers and borders that do not carry meaning
- establish container hierarchy with spacing, alignment, and typography before surfaces, borders, or shadows

Typography defaults:
- Helvetica when legally and practically available
- otherwise Inter for Latin UI text
- Noto Sans CJK or platform equivalent for Chinese text
- use a small shared type scale with role-based consistency
- do not force identical page-title placement across apps

Wordmark defaults:
- for Ian Dorsey app wordmarks, prefer a restrained Helvetica-era stack: `"Helvetica Neue"`, Helvetica, Arial, sans-serif
- default wordmark baseline: `700` weight, `-0.06em` tracking, `0.92` line-height, and `clamp(2.8rem, 7vw, 5.2rem)` sizing
- avoid overly heavy or overly tight defaults such as `800` weight and `-0.08em` tracking unless a mark clearly needs it
- ensure broader heading resets do not override the wordmark letter spacing
- avoid importing a separate webfont only for the wordmark unless the app already uses it systemwide
- render alpha or beta labels as small superscript-like marks near the wordmark, using the same type family and weight

Icon defaults:
- prefer Lucide for interoperability and consistency
- icons are optional and functional, not decorative
- use more icons in action-heavy products
- use fewer icons in data-heavy or map-heavy products
- for Lucide-style glyph favicons and app icons, default to a `272 px` maximum glyph dimension and `40 px` production stroke on a `512 x 512` artboard unless a product clearly needs an exception
- provide `favicon.ico` in addition to PNG icons, and keep a `512 x 512` PNG for app icons and Apple touch icons

Form-control defaults:
- both boxed inputs and bottom-line-only inputs are allowed depending on use case
- default to clear, low-noise, highly legible controls
- use bottom-line-only fields only when the workflow stays simple and usability remains strong

Header default:
- use the standard GeoCompare-Web-style page header as a default pattern, not a mandatory identical composition
- keep the header calm, top-aligned, lightly descriptive, and structurally consistent across pages
- allow product-specific composition, such as MiniTickets, when it better supports the workflow while preserving shared hierarchy and rhythm

State and interaction defaults:
- design significant interfaces across default, focus, pressed, disabled, pending, empty, error, partial-failure, success, unavailable, offline, and permission-denied states where applicable
- check unusually long English and Chinese content and both narrow and wide layouts
- prevent duplicate submissions during pending actions
- use brief, purposeful motion and respect `prefers-reduced-motion`
- do not leave reachable states to accidental browser or framework behavior

Cross-app review default:
- compare related apps at shared mobile, laptop, and wide-desktop widths
- include light and dark mode, representative interface states, and supported languages
- review hierarchy, spacing, typography roles, controls, accent restraint, state behavior, and clutter without forcing identical layouts

Portfolio screenshot default:
- give each visual app a small, repeatable portfolio capture method proportional to its complexity
- keep a screenshot manifest and instructions in `docs/portfolio/README.md`, curated PNGs in `docs/portfolio/screenshots/`, and an app-local capture script where practical
- prefer one `portfolio:capture` or ecosystem-equivalent command from the app root and use `PORTFOLIO_URL` as the neutral URL override when needed
- use one primary screenshot for a simple app; use three to six distinct scenes for an app with several important surfaces
- treat portfolio screenshots as curated demonstrations, not visual-regression baselines
- default automated desktop captures to a fixed `1440 x 1000` viewport, `2x` output, explicit light mode, locale, timezone, and reduced motion unless the product needs a documented variation
- add mobile, dark-mode, or bilingual scenes only when they materially represent the product
- use ordered descriptive filenames and meaningful alt text
- derive a `1440 x 720` `social-preview.png` from the strongest representative scene when useful
- review and refresh screenshots after substantial visual or workflow changes, not automatically for every routine release

Demo-mode screenshot default:
- authenticated or data-backed apps should use deterministic synthetic fixtures or a controlled demo mode for populated screenshots
- keep demo data isolated from production data and credentials
- disable email, notifications, payments, webhooks, and other external side effects
- never weaken production authentication or authorization for screenshot capture
- require explicit safe activation, fail closed when safety assumptions are unmet, and document one reset or seed path
- never publish personal information, secrets, private hostnames, access tokens, or machine-specific details

Shared metrics to preserve where practical:
- type scale
- spacing scale
- control heights
- icon sizes
- tap target sizes
- radius options

## Writing Summary

Copy should be:
- plain
- direct
- calm
- helpful
- short

Rules:
- prefer clear verbs and concrete nouns
- keep labels consistent across apps
- avoid clever phrasing in functional UI
- translate bilingual interfaces for meaning, not literal symmetry
- write errors so recovery is obvious

Saved-message rule:
- for routine same-page save outcomes, use the shared confirmation copy
- Chinese: `你的更改已保存。`
- English: `Your changes have been saved.`
- keep the treatment calm, use one page-level message, and place it below the page header above the first primary panel
- do not create custom variants unless the result changes what the user needs to do next

## Accessibility Summary

Treat accessibility as a default quality bar.

Always check:
- contrast in light and dark mode
- visible focus states
- keyboard access
- clear labels
- sufficient tap targets
- no color-only meaning
- understandable errors and status states

## CLI Summary

CLI tools should be:
- standardized
- accessible
- keyboard-first
- predictable
- automation-friendly where practical

Rules:
- use clear command and flag naming
- make `--help` useful and complete
- keep output readable without relying on color
- provide actionable errors and consistent exit-code behavior
- avoid surprise prompts in automation contexts
- prefer secure credential handling and avoid unnecessary repeated password entry

## Engineering Summary

For files or workflows that need to travel across tools, start with [standards-first development](standards-first.md). Prefer an established format, publish a worked example, and test the promised behavior. Use shared fixtures and an independent implementation when promising equivalent results across implementations.

For repeatable work, follow the [automation guidelines](automation-guidelines.md): prefer supported APIs, CLIs, and scripts over repetitive interface actions; use the interface when needed, verify actual outcomes, make retries and recovery safe, and preserve human approval and privacy boundaries.

Shared standards:
- implementation-neutral by default
- AI-implementation-neutral by default
- security-minded by default
- durable and reusable across projects
- practical and high-signal

Shorthand:
- `RC` = proportional release cycle: documentation, security review, relevant tests, versioning when appropriate, commit, and push
- `FRC` = full release cycle using every available release gate
- `CP` = review, commit, and push without an implied release
- `RRC` = assess the changes, choose `RC` or `FRC`, briefly explain the choice, and perform it
- `DSR` = legacy alias for `RRC`
- `PIH` = please implement handoff: carry out the supplied handoff, verify the result, and report unresolved items; no implied commit, push, or release
- `ELG` = everything looks good: positive assessment limited to the reviewed scope; no implied release or authorization
- `DELG?` = does everything look good?: perform a proportionate, evidence-based review and report findings, limitations, and unverified areas

Verify routine work before reporting completion rather than waiting to be asked `DELG?`. See [shared shorthand](engineering-guidelines.md#shared-shorthand) for the full definitions and approval boundaries.

Rules:
- shared guidance belongs here
- stack-specific, project-specific, person-specific, or AI-workflow-specific details belong in the app repo or a local overlay
- standards should be used wherever practical
- write human-readable, self-documenting code with descriptive names, straightforward control flow, and clear structure
- comment frequently in new and edited code to explain intent, decisions, assumptions, and surprising behavior. Fill gaps in nearby code and keep comments accurate as behavior changes
- offer copy-ready blocks for routine, low-risk commands when direct use saves a turn or credits. Include where to run the command and what to expect. Execute it when asked
- overlays should be additive, not replacements for the shared baseline without reason
- never commit secrets or machine-specific filled env files
- keep personal information, private experiment records, and raw experiment artifacts out of project repos. Include developer-relevant experiment materials only when the inclusion is intentional and the materials contain no personal or confidential information. Prefer synthetic or sanitized examples
- prefer secure credential handling that avoids unnecessary repeated password entry when approved tools like keychains, credential managers, passkeys, or short-lived sessions are available

Cross-app boundary defaults:
- a shared auth system may own identity, sessions, account active or inactive state, app-access grants, and a small shared preference surface
- downstream apps should keep app-specific authorization, workflow rules, and product-local settings
- if workspaces are truly shared across apps, centralize workspace identity and membership truth, but keep downstream authorization local
- if shared login is enabled, move shared preference controls such as locale, theme, and accent into the shared account surface rather than duplicating them in each app
- keep auth mail in the shared auth layer and product mail in each product, even when both use the same verified sending domain

## Acceptance Testing Summary

Follow the [automated and assisted acceptance testing guidelines](acceptance-testing-guidelines.md). Minimize repetitive manual testing while preserving human judgment and reproducible results.

- for projects needing human acceptance, provide a reproducible workflow, preferably a built-in runner; scale it to scope and risk, using existing scripts when sufficient
- automate objective workflows, data integrity, input and output validation, state changes, errors, recovery, rollback, compatibility, and regressions wherever practical; verify actual saved data and generated outputs, not just confirmation messages
- prepare representative application states automatically before guided human review; give each test a purpose, concise instructions, expected results, `Pass`, `Fail`, `Skip`, and `Needs improvement` options, optional feedback, and screenshot capture or attachment
- preserve testing progress automatically and allow pause, resume, and revisiting previous findings
- review usability separately from functional correctness, including hierarchy, density, navigation, controls, accessibility, errors, efficiency, and responsive layouts; capture screenshots at meaningful checkpoints and failures where appropriate
- use disposable or designated test environments, synthetic fixtures, deterministic setup and cleanup, and no production data, credentials, or publication side effects; protect private information in evidence and reports
- consolidate project/version, environment/platform/configuration, expected and actual outcomes, results, feedback, screenshots, logs, outstanding issues, release blockers, and skipped or unverified tests into a human-readable report and machine-readable results where appropriate; support a single portable export package
- distinguish functional, usability, and compatibility acceptance from explicit final release approval; passing automated tests alone is not proof of usability or release readiness
- keep runners, fixtures, and documentation in app repos; reuse existing frameworks and automate repeated acceptance scenarios before introducing shared infrastructure, which requires demonstrated need across projects

## Small-App Infra Summary

For small self-hosted apps, use a lightweight minimum viable ops baseline:
- classify apps as `rebuildable`, `config-backed`, or `data-backed`
- define `RPO` and `RTO` targets
- keep at least one offsite backup destination independent from the primary server
- maintain a separate infra-backup stream for host config and recovery metadata
- verify backups with dry-restore checks, not only successful backup jobs
- add retention pruning
- keep one bootstrap path for rebuilding a server from scratch
- document build, deploy, health-check, and rollback steps
- rehearse recovery instead of assuming docs are enough
- disable SSH password auth and root login by default
- use security defaults that reduce avoidable maintenance friction

Privacy boundary:
- keep exact hostnames, IPs, secret locations, credential names, personal machine paths, and architecture-revealing recovery detail in private guidance, not public guidance

## Prisma Database Summary

For small Prisma apps:
- require an explicit `DATABASE_URL` in production
- avoid repo-root SQLite defaults such as `file:./dev.db` in deployed environments
- if SQLite is used in production, place it in a durable app-data path outside the repo working tree
- make runtime, seeds, cron scripts, and bootstrap scripts resolve the database URL the same way
- keep database paths, upload paths, and other derived storage clearly separated from app code
- make database location easy to explain, back up, verify, and restore
- keep development examples and production examples distinct

SQLite in production is acceptable for small single-server apps when concurrency is modest and the file location, backup path, and restore story are explicit.

## Shared Preference Summary

For related apps with a shared account system:
- shared systems may own preference values, but each app should own its own rendering, layout, and CSS
- prefer shared values, compatible enums, consistent root attributes, and app-local CSS variables
- keep the shared preference surface small: locale, theme, and accent are the default candidates
- keep app-specific notification settings, layout choices, feature flags, and broader profile customization out of the shared layer unless there is a strong cross-app reason
- use shared enums where practical, such as locale `ZH_CN` and `EN`, theme `SYSTEM`, `LIGHT`, and `DARK`, and a small shared accent set
- let each app read the shared value, apply root attributes like `data-theme` and `data-accent`, and render its own CSS variables and components
- standardize systems, not sameness
- do not let shared preference management quietly become a broad profile platform

## How Codex Should Use This Repo

At the start of a project or thread:
1. Read this file first.
2. For a new project, reframe the problem around the desired outcome and check existing apps, workflows, and tool combinations. Identify what the closest options leave unresolved and start with the smallest build that tests whether closing that gap helps. See [Problem Framing and Existing Solutions](engineering-guidelines.md#problem-framing-and-existing-solutions).
3. Use this handoff to set default design, writing, engineering, and release assumptions.
4. Open the full docs only for the sections needed by the task.
5. Keep decisions aligned with shared standards unless the app requires an explicit exception.
6. If creating an exception, document it in the app repo rather than mutating shared guidance too early.

## Source Documents

For fuller detail, use:
- `docs/interface-guidelines.md`
- `docs/content-style-guide.md`
- `docs/accessibility-checklist.md`
- `docs/engineering-guidelines.md`
- `docs/automation-guidelines.md`
- `docs/acceptance-testing-guidelines.md`
- `docs/release-checklist.md`
- `docs/cli-guidelines.md`
- `docs/portfolio-screenshot-guidelines.md`

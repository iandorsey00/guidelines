# Interface Guidelines

## Purpose

Use this document to keep products visually and behaviorally consistent across apps.

The target outcome is a calm, modern interface language that feels clear, capable, and restrained. Prefer continuity over novelty.

## Design Principles

- Design for usefulness first. The interface should help people complete tasks with low friction.
- Make usability a high priority in every design. Help people find what they need and understand their options. Protect usability when making tradeoffs about appearance, density, or customization.
- Use only what is needed. Remove decoration, noise, and optional complexity unless it clearly improves comprehension.
- Prefer clarity over customization. Minimal customization is good when it does not reduce usability.
- Make hierarchy obvious. Users should be able to tell what matters at a glance.
- Use progressive disclosure. Hide advanced or rarely needed controls until they are relevant.
- Be consistent across apps. Similar actions and patterns should look and behave the same.
- Respect system behavior. Follow platform expectations, including system light and dark mode.
- Standardize systems, not sameness. Reuse shared rules for typography, spacing, density, controls, and behavior without forcing identical page compositions across different products.

## Visual Tone

Core references:
- Helvetica-era modernism
- Massimo Vignelli
- Apple interface guidance and design philosophy
- restrained functionalism, with Dieter Rams and Michael Bierut as secondary influences

Desired qualities:
- usable
- modern
- contemporary
- minimal
- forward-thinking
- calm
- deliberate

Avoid:
- flashy visual effects
- decorative clutter
- overly branded UI
- dense control surfaces shown by default
- novelty that fights comprehension

## Typography

- Prefer Helvetica when it is legally and practically available.
- For open-source Latin UI typography, default to Inter.
- For Chinese text, default to Noto Sans CJK or the platform equivalent.
- Use a sans-serif system with neutral tone, strong legibility, and minimal personality drift.
- Keep type hierarchy tight and intentional. Fewer sizes, fewer weights, clearer roles.
- Use body text sizes and line heights that remain comfortable on mobile.
- Define a small shared type scale across apps, but do not require every app to use the same page-title treatment.
- Standardize role-based typography such as page title, section title, body, secondary text, label, and caption. Let exact placement respond to the product's needs.

## Iconography

- Prefer Lucide icons for cross-app consistency and interoperability.
- Use icons to support comprehension, not as decoration.
- Pair icons with labels when meaning may be ambiguous.
- Choose simple, contemporary shapes with restrained stroke-based styling.
- Do not require icons everywhere. Use them when they improve scanning, recognition, or action clarity.
- In data-heavy or map-oriented products, icons should stay sparse and functional. In action-heavy products, they can play a larger supporting role.

## Brand Typography / Wordmark Guidance

For Ian Dorsey app wordmarks, prefer a restrained Helvetica-era treatment.

Recommended default:
- `font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;`

Wordmark defaults:
- `font-size: clamp(2.8rem, 7vw, 5.2rem);`
- `font-weight: 700;`
- `letter-spacing: -0.06em;`
- `line-height: 0.92;`

Rules:
- avoid overly heavy or overly tight text marks, especially for short rounded names
- treat `800` weight and `-0.08em` tracking as likely too heavy or too tight for the default shared baseline
- ensure no broader heading reset overrides the wordmark letter spacing
- avoid importing a separate webfont only for the wordmark unless the app already uses it systemwide
- if cross-platform fidelity matters more than live text, create a proper SVG or vector wordmark
- for alpha and beta labels, prefer a small superscript-like mark near the wordmark, using the same type family and weight, so the label does not distort the primary wordmark

Favicon and browser-icon support:
- provide `favicon.ico` in addition to PNG icons
- keep a `512 x 512` PNG for app icons and Apple touch icons
- include a Windows-friendly `.ico` for Chrome and Edge favicon consistency
- recommended favicon links:
  - `<link rel="icon" href="/favicon.ico" sizes="any">`
  - `<link rel="icon" type="image/png" sizes="512x512" href="/assets/app-icon.png">`
  - `<link rel="apple-touch-icon" href="/assets/app-icon.png">`

## Standard App Icon Baseline

For simple monogram-based app icons, use this default production baseline unless a product clearly needs an exception.

Specifications:
- artboard: `512 x 512 px`
- background: rounded rectangle with a solid field or subtle gradient from the product or family palette
- corner radius: `112 px`
- foreground: monogram, initials, or simple app mark in a contrasting color
- typeface: `Inter ExtraBold` when using a monogram
- starting type size: `280 pt` when using a monogram
- tracking: `-30` when using a monogram
- interior icon longest dimension: start at `272 px`
- stroke width: start at `40 px`
- placement: visually centered around `(256, 256)`

Rules:
- treat numeric specs as a production baseline, then adjust by eye for optical balance and small-size legibility
- treat the numeric center as a starting point, then optical-center by eye if needed
- prioritize small-size legibility over typographic or geometric purity
- use a monogram only when it remains unmistakable at small sizes
- allow modest variation in interior size or stroke width when icon complexity requires it
- simplify shape before shrinking padding too aggressively
- check foreground and background contrast using the app icon color rules below
- use quiet, simple geometry and a clear silhouette
- approve the final icon based on favicon-size recognizability, not only the `512 x 512` master
- export from the design source as a clean production asset

Recommended output:
- source design file in the design tool of choice
- production asset as `PNG 512 x 512`
- optional `SVG` only if export fidelity is reliable

## Glyph App Icon Baseline

For simple glyph-based app icons such as locks, maps, tickets, or similar single-symbol marks, use this default production baseline unless a product clearly needs an exception.

Specifications:
- artboard: `512 x 512 px`
- background: rounded rectangle with a solid field or subtle gradient from the product or family palette
- corner radius: `112 px`
- foreground: single glyph in a contrasting color
- preferred source icon style: Lucide or a visually compatible equivalent
- standard maximum glyph dimension: `272 px`
- standard production stroke width: `40 px`
- stroke caps: round
- stroke joins: round

Rules:
- keep the glyph optically centered rather than mathematically rigid
- treat `272 px` on the longest glyph dimension as the default family baseline, so the greater of width or height should be `272 px`
- allow slight optical adjustment by eye only if a specific symbol needs correction for balance or small-size legibility
- keep the layers of a mark aligned to one recognizable silhouette
- round inner corners when that improves consistency with the outer container and does not reduce legibility
- preserve strong negative space so the symbol still reads at `32 x 32` and `16 x 16`
- use the shared color and platform rules below to keep the mark and its field distinct
- treat `40 px` as the default shared family baseline for Lucide-style favicon and app-icon strokes unless a product has a clear reason to deviate

Recommended output:
- source design file in the design tool of choice
- production asset as `PNG 512 x 512`
- verify readability at `32 x 32` and `16 x 16` before final export

## App Icon Color

- Give the icon a dominant field and one clear focal mark. Use secondary colors, highlights, or layers to explain parts of that mark or give the artwork depth. A few distinct colors can help related objects read at a glance.
- If a source palette is vivid, use quieter shades or tints of its hues for app icons. Record the chosen digital colors as sRGB hex values.
- For a gradient, start with two nearby colors from the same palette and one direction of light. Give related icons the same light direction so they feel like a family.
- Give sister apps a shared tile, palette, light direction, and layer treatment. Distinguish each app by its primary mark. VeraFlow uses opposing transfer arrows, and VeraData uses a checked record card. Both use the same translucent card treatment.
- Use brand colors for the app mark. Choose interface accents and status colors for their roles in the interface.

### Layered And Compact Exports

- Use the full artwork at launcher, store, and other display sizes that can show its details. Keep the primary silhouette clear when adding translucent layers, rim highlights, or soft shadows.
- At `32 × 32 px`, keep the recognizable mark, the shared tile, and its main accents. Simplify shading and internal detail where they crowd the design.
- At `16 × 16 px`, use a solid field and reduce the mark to its essential strokes. Keep a color accent when it helps recognition. A record card can reduce to an outline and a larger checkmark, while the transfer mark keeps both arrows.
- Aim for at least `4.5:1` contrast for the primary mark in compact exports. Inspect the actual `16 × 16` and `32 × 32` frames on light and dark surfaces. Confirm that neighboring icons remain distinct in grayscale and that fine lines still have visible separation.

### Provisional App Icon Palette

**Status: Provisional.** These sRGB values describe the current VeraFlow and VeraData icon family. Use them as a starting point and review them in the intended platform appearances before wider adoption.

| Role | sRGB values | Use |
| --- | --- | --- |
| Full-size blue tile | `#275892` → `#10284F` | Gradient from the upper left to the lower right |
| Tile light and rim | `#41CAF7`, `#B6E8FF` | Subtle upper-left light and a translucent edge |
| Record-card surface and edge | `#A5EAFF` → `#2999F8`, `#9DDCFF` | Translucent card field and outline |
| Record-card details | `#D1F3FF`, `#07182C` | Light field details and a soft dark shadow |
| Cyan mark | `#A2F2FF` → `#28D1FF` | Transfer arrow or record fields |
| Amber mark | `#FFB054` → `#FFE3B7` | Return arrow or verification accent |
| Compact tile | `#193F70` | Solid shared field for small versions |
| Compact cyan and amber | `#64DFFF`, `#FFD08F` | Main strokes and high-contrast accents |

### Apple Platform Inspiration

- Follow Apple's emphasis on a simple silhouette, one focal point, and an optically centered mark with room around it. Subtle tonal depth can give the field character while keeping the mark easy to recognize.
- Keep the same mark and visual weight across delivery sizes and platform appearances. Use the platform's padding, opacity, and masks for each export. Where the platform applies its own mask, give it full-bleed artwork and keep the mark within its safe area.
- Preview icons alongside others on the Home Screen and in the Dock when applicable. Check the platform's supported light, dark, and tinted appearances. [Apple Human Interface Guidelines for app icons](https://developer.apple.com/design/human-interface-guidelines/app-icons)

## Color And Accent Usage

- Support both light and dark mode by default, following system preference unless a product has a strong reason not to.
- Build the base interface from a restrained range of grays rather than from large fields of accent color.
- Use neutral surfaces and typography as the foundation.
- Default accent color should be blue unless a product has a documented reason to deviate.
- Reserve accent color for actions, focus states, selection, status emphasis, and moments that benefit from guidance.
- Do not let accent color dominate the interface.
- Where appropriate, inherit the MiniTickets accent approach: present, recognizable, restrained.
- When accent color swatches appear, render them as circles by default.

## Semantic Color Roles

Define color by purpose before choosing exact values. Each app may tune its palette, but should provide intentional light- and dark-mode values for:

- page background
- primary and raised surfaces
- primary, secondary, and disabled text
- subtle and strong separators
- accent and accent interaction states
- focus
- selection
- success, warning, and destructive states

Use semantic tokens or an equivalent shared naming model so components do not depend on arbitrary gray or accent values. Verify every role for contrast and distinguishability in both themes. Shared roles should create predictable behavior without requiring identical hex values across products.

## Spacing And Density

- Favor generous spacing over dense packing.
- Group related content clearly.
- Reduce visual noise before reducing spacing.
- Default to comfortable density on mobile and laptop screens.
- Tight layouts are acceptable only when they improve scanning without feeling cramped.
- Define a small shared spacing system across apps so rhythm feels related even when layouts differ.

## Layout And Hierarchy

- Build layouts around one primary action or task at a time.
- Let pages breathe. Avoid filling space just because it exists.
- Use strong section hierarchy and predictable alignment.
- Keep navigation simple and stable.
- Prefer obvious page structure over clever layout moves.
- Standardize alignment logic and spacing rhythm before standardizing exact header position or page chrome.

## Container Hierarchy

Separate and group content using the quietest effective method, in this order:

1. spacing
2. alignment
3. typography
4. surface or background contrast
5. borders or dividers when the first four are insufficient
6. shadows only when elevation or overlap must be communicated

Do not place every section in a card by default. Containers should clarify structure or interaction, not compensate for weak hierarchy. Remove borders, dividers, backgrounds, and shadows that do not carry meaning.

## Standard Page Header

Use the standard GeoCompare-Web-style header as the default pattern unless a product has a clear reason to deviate. Standardize its hierarchy and rhythm, not an identical branded composition.

Characteristics:
- page title aligned at the top of the content area
- concise supporting text only when it adds orientation
- calm spacing below the header before the first primary panel
- shared save or status messages placed directly beneath the header when used
- no decorative chrome unless it improves comprehension

The header should feel steady, quiet, and structural rather than branded or ornamental.

Products with a different information architecture, such as MiniTickets, may use a different header composition when it better supports the primary workflow. Preserve the shared type roles, spacing rhythm, and status-message placement where practical.

## Forms And Controls

- Keep forms calm and direct.
- Show only the controls needed for the current step.
- Use clear labels, useful defaults, and inline help where needed.
- Make destructive or irreversible actions distinct.
- Prefer standard controls over custom-styled novelty components.

For shared-account products:
- if a shared auth or account system owns cross-app preferences, signed-in non-admin users should get a small account-preferences surface rather than a dead-end page
- keep that surface focused on genuinely shared values such as language, theme, and accent
- keep admin-only management clearly separate from ordinary user preference controls

## Lists And Detail Views

- Lists should optimize for scanning, comparison, and next action.
- Detail views should surface the most important information first.
- Secondary metadata should be visible but not dominant.
- Use consistent row rhythm, spacing, and affordances across products.

## Mobile Behavior

- Design mobile intentionally, not as a desktop layout squeezed smaller.
- Preserve clear hierarchy, tap comfort, and text readability.
- Collapse secondary actions before compromising primary flow.
- Treat responsive behavior as product design, not only layout adjustment.

## Responsive Design

- Adapt task flow, not only layout.
- Preserve the primary action and most important information at every screen size.
- Stack or reflow content before shrinking text below comfortable reading sizes.
- Collapse, group, or hide secondary controls before degrading the main workflow.
- Use max content widths where readability benefits from restraint.
- Avoid horizontal scrolling except when the interaction genuinely requires it.
- Let spacing and density adjust with screen size, but keep the interface calm and readable.
- Treat map-heavy, data-heavy, and form-heavy screens as separate responsive cases rather than forcing one pattern everywhere.
- Make responsive states feel intentionally designed, not like accidental leftovers from the desktop layout.

## State-Complete Design

Design the complete interaction, not only the ideal populated screen. For each significant page, flow, and reusable control, consider:

- default
- hover, focus, pressed, selected, and disabled where applicable
- loading, saving, and other pending states
- empty and first-use states
- validation and error states
- partial failure
- success
- unavailable, offline, or permission-denied states where relevant
- unusually long English and Chinese content
- narrow mobile and wide desktop layouts

States that cannot occur do not need artificial designs. States that can occur should not be left to accidental browser or framework behavior.

## Interaction And Motion

- Give interactive controls clear hover, focus, pressed, disabled, and pending behavior where applicable.
- Prevent duplicate submissions while an action is pending.
- Keep status changes understandable to keyboard and assistive-technology users.
- Use motion to explain appearance, disappearance, hierarchy, or spatial change.
- Keep transitions brief, subtle, and consistent.
- Respect `prefers-reduced-motion` and provide a calm reduced-motion experience.
- Avoid motion added only to make an interface feel lively.

## Cross-App Visual Review

Review related apps against a small shared screenshot set instead of requiring identical compositions. Include, where applicable:

- narrow mobile, typical laptop, and wide desktop widths
- light and dark mode
- empty and populated states
- pending, error, and success states
- English and Chinese content

Compare hierarchy, spacing, typography roles, control treatment, accent restraint, state behavior, and visual clutter. Use the review to find drift and weak patterns, not to erase product-specific layout decisions.

Treat usability review as a distinct acceptance criterion, even when automated functional checks pass. Use the [assisted acceptance testing guidelines](acceptance-testing-guidelines.md#visual-and-usability-acceptance) to prepare representative states and capture findings against each interface or workflow.

## Accessibility Expectations

- Meet accessibility requirements by default, not as cleanup.
- Maintain strong contrast in both light and dark mode.
- Ensure keyboard access, visible focus, and clear interaction states.
- Avoid relying on color alone to communicate meaning.
- Write labels and actions so they are understandable out of context.

## Copy And Labeling

- Use plain, direct language.
- Prefer short labels that describe the action or object clearly.
- Avoid filler text, internal jargon, and clever phrasing.
- When products are bilingual, prioritize consistency of meaning across languages over literal symmetry.

## Do

- reduce interfaces to the essential
- hide advanced functionality until needed
- use consistent spacing, hierarchy, and action patterns
- design for both human calm and fast comprehension
- make light and dark mode feel equally intentional
- remove visual separators that do not carry meaning

## Avoid

- exposing every possible option at once
- adding visual treatment without functional benefit
- mixing icon styles or type voices
- over-customizing controls at the cost of usability
- letting one app drift into a different design language without a clear reason
- using borders, dividers, and containers as a substitute for hierarchy

## Shared Metrics

Define a small set of shared metrics across apps:

- type scale
- spacing scale
- corner radius options
- control heights
- max content widths where relevant
- icon sizes
- minimum tap target sizes

Starter set:
- body text: default to 14-16px equivalent depending on platform and density
- section and page titles: use consistent role-based sizing across apps, but allow product-specific placement
- spacing: define a compact shared scale such as 4, 8, 12, 16, 24, 32
- control heights: define a small range and reuse it consistently
- icon sizes: keep to a small set such as small, default, and large
- tap targets: maintain mobile-friendly minimum target sizes

Do not over-specify:

- exact page-header position for every app
- identical navigation structures
- one mandatory card or panel style
- icons on every page or every primary action

Use shared metrics to create family resemblance. Use product-specific composition to serve the actual workflow.

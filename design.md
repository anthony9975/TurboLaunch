---
name: TurboLaunch Orbital Modernism - Desert Orbit
source: TurboLaunch Frontend Dark Mode Updated v2
colors:
  surface: '#171918'
  surface-blue: '#171918'
  surface-lowest: '#eeece5'
  surface-low: '#202422'
  surface-container: '#292e2b'
  surface-high: '#343a36'
  surface-highest: '#424943'
  on-surface: '#edece6'
  on-surface-muted: '#aeb3aa'
  outline: '#7d857d'
  outline-soft: '#4a514c'
  primary: '#244440'
  primary-deep: '#132a28'
  on-primary: '#edece6'
  action: '#c86b43'
  action-deep: '#9f5138'
  information: '#57968f'
  attention: '#c6a33a'
  success: '#748c54'
  success-soft: '#dce4cf'
  warning: '#c6a33a'
  warning-soft: '#eee2b7'
  error: '#a44f3d'
  error-soft: '#ead4cd'
  app-chrome: '#101211'
  panel-border: '#3d443f'
  grid-line: 'rgba(255,255,255,0.025)'
typography:
  display:
    fontFamily: Avenir Next, Avenir, Century Gothic, Futura, Helvetica Neue, Arial, sans-serif
    fontWeight: '500-650'
    lineHeight: '0.95-1.08'
    letterSpacing: '-0.025em to -0.055em'
  interface:
    fontFamily: Inter, Helvetica Neue, Helvetica, Arial, sans-serif
    fontSize: 14px
    fontWeight: '400-700'
    lineHeight: '1.55'
  label-caps:
    fontFamily: Inter, Helvetica Neue, Helvetica, Arial, sans-serif
    fontSize: '8-10px'
    fontWeight: '700-800'
    lineHeight: '1.0-1.3'
    letterSpacing: '0.11em-0.19em'
  document-preview:
    fontFamily: Georgia, serif
    fontSize: 11px
    lineHeight: '1.75'
spacing:
  unit: 8px
  content-gap: '18-24px'
  page-padding-desktop: '34px 44px 64px'
  page-padding-mobile: '30px 20px 55px'
  max-width: 1560px
  sidebar-width: 264px
  topbar-height: 70px
  contextual-panel-width: 310px
shape:
  structural-radius: 4px
  control-radius: 3px
  circular-exceptions: avatars, status dots, orbital graphics, progress rings
  border: '1-2px tonal dark outline'
elevation:
  ambient: '0 18px 46px rgba(0, 0, 0, 0.30)'
  default-panels: 'flat; use borders and tonal separation before shadows'
---

# TurboLaunch Design Guide

## 1. Product Intent

TurboLaunch should feel like a **trusted mission coordination workspace** shaped by the visual language of aerospace operations, technical publications, and mid-century launch graphics. It is not a generic form portal and should not resemble a consumer productivity app.

The product centralizes campaign intake, UDS document development, review, approvals, knowledge, and operational visibility in one role-aware application. It should help users move from incomplete mission information to a structured, validated, reviewable UDS package with less manual transcription and fewer disconnected email or document workflows.

The interface must balance two ideas:

- **Operational authority:** controlled, traceable, role-aware, and suitable for consequential work.
- **Orbital optimism:** distinctive, energetic, and memorable without becoming playful or theatrical.

## 2. Experience Principles

### Authoritative, not bureaucratic

The interface should communicate precision, control, and institutional trust while remaining approachable. Use strong hierarchy, direct language, disciplined alignment, and explicit workflow states rather than dense administrative screens.

### Guided complexity

Users should not be exposed to every field or rule at once. The app should reveal requirements progressively, explain why information is needed, and branch based on prior answers.

### Enter once, reuse everywhere

Mission, vehicle, telemetry, safety, schedule, and stakeholder data should be captured as structured records and reused across campaigns, recommendations, generated documents, reviews, and metrics.

### Context should travel with the user

Help, guidance, comments, validation results, and expert questions should automatically include the current campaign, section, role, and workflow state.

### Decisions must be visible

Open issues, approvals, conflicts, comments, version history, and ownership should be easy to locate. The product should distinguish blocking issues from follow-up work.

### Role-aware by default

Navigation, campaign visibility, priorities, actions, and summaries should adapt to the active role without creating separate products for each stakeholder group.

### Graphic energy must support meaning

Muted orange, turquoise, mustard, and olive accents should identify action, stage, status, or ownership. Decorative orbital forms may provide identity, but they must never obscure content or compete with operational decisions.

## 3. Primary Users and Role Views

The mockup establishes four primary role perspectives:

- **Launch Service Provider (LSP):** focused on completing a campaign, resolving intake flags, and generating a compliant draft.
- **Program Support Manager (PSM):** focused on portfolio coordination, stakeholder orchestration, unresolved requirements, and signoff readiness.
- **Range Safety:** focused on hazards, safety-critical decisions, review comments, and disposition status.
- **Scheduling / DOS:** focused on launch windows, asset conflicts, availability, and approved requirements.

Role switching demonstrates the intended behavior: roles may see different navigation items, campaign scopes, dashboard priorities, and action counts while sharing the same core data model.

## 4. Information Architecture

The application is organized around six primary destinations.

### Mission Desk

The home workspace for the active user. It should summarize:

- Current campaign or portfolio focus
- Campaign status and key statistics
- Major workflow progression
- Next required actions
- Readiness score and unresolved items
- Recent changes or activity
- Contextual access to guidance

### Campaigns

The authoritative campaign directory and single source of truth. It should support:

- Search and filtering
- Status, owner, progress, and next-action visibility
- Role-based campaign access
- Quick entry into campaign details or intake
- Portfolio-level scanning for PSM and operational roles

### Guided Intake

A structured, branching workflow for mission requirements. The prototype uses five high-level steps:

1. Mission profile
2. Launch vehicle
3. Telemetry
4. Safety and assets
5. Review and submit

The intake should combine structured fields, selectable cards, conditional sections, imported source data, inline guidance, compatibility scoring, validation, and save-and-continue behavior.

### Collaborative Review

A document-centered workspace for reviewing generated UDS content. It should combine:

- Document outline and section status
- Rendered document view
- Inline comment references
- Open and resolved comments
- Version selection
- Change history
- Comparison tools
- Audit trail
- Signoff requests and approval state

### Knowledge Center

A searchable, filterable repository for range guidance and onboarding. It should include:

- Topic filters
- Featured guidance
- Quick links and directories
- Context-aware expert questions
- Facility, asset, building, organization, standard, and POC directories
- Map-based access to operational information

Knowledge should also be available as a contextual drawer from other workflows so users do not have to leave their current task.

### Program Metrics

An outcome-oriented view for program leadership and operational stakeholders. It should emphasize:

- Cycle time
- Adoption
- Completion and throughput
- Stage-level delays
- Comparative trends
- Evidence of reduced rework or manual coordination

Metrics should communicate program health, not merely raw activity counts.

## 5. Core Workflow

The intended end-to-end product flow is:

1. **Create or open a campaign.**
2. **Complete guided intake** using dynamic branching and reusable structured data.
3. **Receive recommendations and validation** for assets, telemetry, scheduling, safety, and completeness.
4. **Resolve blocking conflicts** or assign follow-up actions with owners and dates.
5. **Generate a standardized draft** from the structured campaign data.
6. **Collaborate in the review workspace** through comments, versioning, comparisons, and approvals.
7. **Request signoff and lock the approved package.**
8. **Retain an immutable history and audit trail.**
9. **Surface performance and cycle-time outcomes** in program metrics.

The app should preserve continuity between these stages. Users should never feel that intake, document review, and campaign management are separate systems.

## 6. Brand and Style

### Brand personality

The V2 visual identity is **Orbital Modernism - Desert Orbit**: a disciplined blend of aerospace mission control, technical publication design, and restrained mid-century orbital graphics. The dark theme should feel operational, calm, and highly legible while retaining a distinctive launch-program identity.

The personality is:

- Mission-focused
- Technically literate
- Calm under pressure
- Warm without becoming decorative
- Confident without appearing militaristic
- Distinctive without reducing usability

### Design style

The style is **Dark Operational Editorial**. The main traits are:

- Near-black application chrome and a charcoal technical-grid canvas
- Deep green-black and dark teal mission surfaces
- Off-white primary typography with muted sage-gray supporting text
- Faded orange for primary action and active workflow emphasis
- Muted turquoise for navigation, information, completion, and contextual guidance
- Mustard gold for attention, in-progress states, and orbital markers
- Olive green for success and resolved states
- Sharp, bordered work surfaces with minimal corner rounding
- Circular orbital diagrams and planetary dots used as restrained identity marks
- Compact, high-tracking labels and strong geometric display typography
- Flat panels separated primarily by tonal contrast and visible outlines

The design should avoid bright neon accents, glassmorphism, soft consumer gradients, excessive pill shapes, large rounded cards, and decorative animation that does not convey system state.

## 7. Color System

### Source of truth

Use the active CSS variables from the V2 HTML as the authoritative palette. The screenshot visually confirms the theme, but production values should come from the HTML tokens rather than sampled screenshot pixels, which can shift because of antialiasing and display capture.

### Core palette

The active V2 palette is the **Desert Orbit** dark theme.

| Role | Token | Value | Usage |
|---|---|---:|---|
| Main canvas | `surface` | `#171918` | Page background and technical-grid field |
| App chrome | `app-chrome` | `#101211` | Primary navigation and persistent shell |
| Low surface | `surface-low` | `#202422` | Page headers, banners, quiet panels |
| Container | `surface-container` | `#292E2B` | Cards, grouped controls, active navigation |
| Raised container | `surface-high` | `#343A36` | Selected regions, avatars, stronger separation |
| Highest dark surface | `surface-highest` | `#424943` | Disabled tracks, secondary controls, tonal emphasis |
| Paper exception | `surface-lowest` | `#EEECE5` | Export/document preview only; avoid as a general app surface |
| Primary text | `on-surface` | `#EDECE6` | Headings, body copy, key metrics |
| Muted text | `on-surface-muted` | `#AEB3AA` | Metadata, helper text, secondary labels |
| Standard outline | `outline` | `#7D857D` | Controls, icons, stronger separators |
| Soft outline | `outline-soft` | `#4A514C` | Hairlines, panel divisions, inactive tracks |
| Mission teal | `primary` | `#244440` | Structural teal surfaces and navigation emphasis |
| Deep mission teal | `primary-deep` | `#132A28` | Campaign hero, knowledge and mission emphasis panels |
| Action orange | `action` | `#C86B43` | Primary CTA, active intake state, urgent workflow emphasis |
| Deep orange | `action-deep` | `#9F5138` | Secondary orange emphasis and subdued warm accents |
| Information turquoise | `information` | `#57968F` | Active navigation, completed stages, guidance, focus cues |
| Attention gold | `attention` | `#C6A33A` | In-progress status, alerts, orbital markers, key highlights |
| Success olive | `success` | `#748C54` | Completed, approved, resolved, healthy state |
| Error clay | `error` | `#A44F3D` | Blocking error and destructive state |
| Panel border | `panel-border` | `#3D443F` | Major card and workspace boundaries |

### Semantic colors

- **Primary action:** `#C86B43`; pair with `#171918` text for filled controls.
- **Information / focus:** `#57968F`; use for active navigation, context, focus, and completed workflow cues.
- **Attention / in progress:** `#C6A33A`; pair with explicit labels such as "In progress" or "Needs attention."
- **Success / resolved:** `#748C54`; always pair with status text or an icon.
- **Error / blocking:** `#A44F3D`; reserve for actual blocking problems, destructive actions, or invalid data.

### Usage rules

1. Dark charcoal and green-black surfaces should carry most of the interface.
2. Off-white is the default readable foreground; muted sage-gray is secondary and must retain sufficient contrast.
3. Orange is the main action color and should identify the next meaningful step, not decorate large reading surfaces.
4. Turquoise communicates navigation, information, focus, completion, and contextual assistance.
5. Mustard gold communicates attention and in-progress state; avoid using it as a generic success color.
6. Olive communicates resolved or healthy state.
7. Use one dominant accent per component. Multiple accents may appear together only in orbital identity graphics or compact status summaries.
8. Do not use color alone to communicate workflow state. Pair every semantic color with text, an icon, shape, or position.
9. General application surfaces remain dark. The off-white paper token is reserved for document exports, print previews, or intentionally paper-like artifacts.
10. Use the 56px low-contrast technical grid on the main canvas at approximately `rgba(255,255,255,0.025)`.

## 8. Typography

### Typeface pairing

The V2 mockup uses a dual sans-serif system:

- **Avenir Next / Avenir / Century Gothic / Futura fallback stack** for display typography, campaign names, metrics, panel headings, and high-identity moments.
- **Inter / Helvetica Neue fallback stack** for interface copy, forms, navigation, tables, metadata, and controls.
- **Georgia** is reserved for the rendered UDS document preview where a formal document voice is useful.

The CSS token may still be named `font-serif`, but the actual V2 display face is geometric sans-serif. Implementation should use semantic token names such as `font-display` and `font-interface` rather than preserving the historical variable name.

### Type hierarchy

- **Page title:** 35-50px, weight 500-650, tight tracking, line height approximately 1.0.
- **Campaign hero title:** 38-58px, weight 500, tight tracking.
- **Panel heading:** 22-29px, weight 500-600.
- **Metric value:** 27-39px, display face.
- **Body interface copy:** 14px default, 1.55 line height.
- **Support copy:** 9-12px depending on density and context.
- **Metadata labels:** 8-10px, 700-800 weight, uppercase, 0.11-0.19em tracking.
- **Document-preview prose:** 11px Georgia, 1.75 line height.

### Typography rules

- Use display typography for orientation and identity, not for dense tables or long form instructions.
- Labels should be short and operational. Do not use uppercase for multi-sentence text.
- Keep body text left aligned.
- Avoid decorative italics; emphasis should come from hierarchy, color, and position.
- Maintain generous line height in guidance and help content.
- Never reduce text below readable scale merely to preserve a desktop layout.

## 9. Layout and Spacing

### Application frame

The desktop application uses:

- A 264px persistent sidebar
- A 70px sticky top bar
- A centered content area with a maximum width of 1560px
- Desktop page padding of approximately 34px top, 44px horizontal, and 64px bottom
- Contextual panels around 310-336px wide
- Responsive breakpoints around 1200px, 980px, and 620px

### Grid behavior

Use a fluid grid with an 8px base spacing unit and 18-24px content gaps. The layout can be asymmetrical and editorial, but the asymmetry must be deliberate and should not weaken scanability.

The page background uses a faint 48px technical grid. This grid is a low-contrast identity layer, not a content alignment grid.

### Repeating layout patterns

- **Dashboard:** large campaign summary plus supporting action and readiness panels
- **Wizard:** navigation rail, main form workspace, and contextual guidance panel
- **Review:** document outline, document canvas, and comments/version panel
- **Knowledge:** article grid with supporting directories and tools
- **Metrics:** summary cards followed by larger trend visualizations

### Spacing rules

- Use 34-44px around major page regions.
- Use 18-24px between related panels.
- Use 28-42px inside large working panels.
- Use 12-18px between compact list items and controls.
- Maintain larger whitespace around page titles and major decisions than around metadata.
- Do not create a separate card for every label-value pair; group related content into coherent work surfaces.

## 10. Elevation and Depth

Depth is communicated through a combination of **tonal layers**, **visible borders**, and **graphic offset shadows**.

### Tonal layers

Use the dark tonal surface ladder to separate the canvas, quiet panels, containers, raised containers, and selected regions. Most everyday panels should rely on tonal contrast and a 1-2px outline.

### Ambient elevation

Use the ambient shadow token `0 18px 46px rgba(0, 0, 0, 0.30)` only for modals, drawers, and genuinely floating command surfaces. Default panels should remain flat.

### Graphic elevation

Use hard offset shadows selectively:

- Page header: no offset shadow; use a `#3D443F` border and restrained orbital artwork
- Campaign hero: approximately 10px turquoise offset
- Interactive article hover: subtle border or small turquoise offset only when it improves affordance
- Stage track and emphasis panels: approximately 8px low-opacity offset

Hard shadows are identity elements and should be limited to one or two focal objects per screen. They must not be applied to every card.

## 11. Shapes and Graphic Motifs

### Structural geometry

- Use 3-4px corner radii for primary controls and panels.
- Use 1-2px near-black borders for major work surfaces.
- Use thicker colored top or left borders to identify a panel's role.
- Avoid large soft rounded cards and excessive pill-shaped containers.

### Circular exceptions

Circles are allowed when they have a clear orbital, status, or identity purpose:

- Brand mark
- Avatar
- Status dot
- Readiness ring
- Milestone node
- Notification dot
- Orbital decoration
- Planetary accent forms

### Orbital graphics

Orbital shapes should use cropped circles, rings, offset dots, and intersecting accent lines. They should sit behind or beside content, never on top of critical text. Keep their opacity and placement consistent so they feel like a system rather than one-off decoration.

## 12. Component Language

### Buttons

- **Primary:** action-orange fill, near-black text, 3px radius, uppercase tracked label.
- **Primary hover:** mustard-gold fill with near-black text.
- **Secondary:** transparent or charcoal fill with a muted gray 1px border and off-white text.
- **Secondary hover:** turquoise border or orange emphasis, depending on action type.
- **Quiet:** no structural fill; use for low-priority navigation or text actions.
- **Danger:** burgundy/error border and label; require explicit confirmation for destructive actions.
- Button labels should describe the actual transition, such as `Generate draft`, `Request signoff`, or `Create checkpoint`.

### Inputs

- Prefer underline-based text inputs in editorial workflows.
- Use a 1px near-black baseline that becomes turquoise on focus.
- Provide a 3px low-opacity turquoise focus halo where space permits.
- Keep labels above fields in compact uppercase text.
- Place hints and validation messages directly beneath the affected control.
- Do not use placeholder text as the only label.

### Cards and panels

- Use charcoal or deep-teal fill with 1-2px tonal borders.
- Apply a colored top or left band to establish category or priority.
- Keep panel corners at 4px.
- Reserve strong offset shadows for hero, header, or hover emphasis.
- Avoid generic white card grids with identical treatment; each panel should have an information role.

### Chips, tags, and status labels

- Use compact sharp-edged boxes with 2-3px radius.
- Use uppercase tracked labels.
- Include a dot, icon, or text description in addition to color.
- Orange, mustard, turquoise, and olive may distinguish states, but semantic mapping must remain stable.

### Navigation

- Sidebar and top navigation background is near-black (`#101211`).
- Active items use a turquoise inset edge or underline and a `#292E2B` surface.
- Notification badges use action orange.
- Supporting descriptions remain muted but legible.
- The top bar uses near-black chrome with a restrained orange indicator and turquoise active-navigation underline.

### Lists and tables

- Separate rows with hairline tonal dividers.
- Use container-colored table headers with small uppercase labels.
- Use serif-free typography for all operational data.
- Hover may reveal a pale parchment highlight.
- Preserve alignment and column rhythm; do not rely on decorative color to organize data.

### Progress and milestones

- Completed track segments and nodes use muted turquoise.
- Active nodes use action orange; mustard identifies in-progress attention where needed.
- Future nodes remain outlined.
- Major stage bars may use a narrow yellow top band.
- Labels must include stage number, stage name, and supporting state or owner.

### Modals, drawers, and toasts

- Use charcoal modal surfaces with off-white text and ambient shadow.
- Use 3-4px corners and visible tonal dark structure.
- Backdrops should use translucent black.
- Toasts should be compact, charcoal, non-blocking, and use a mustard left edge for visibility.
- Drawers should preserve the same page-level typography and spacing system.

## 13. Navigation and Orientation

Navigation should make the user's location and current responsibility obvious.

Key traits:

- Persistent primary navigation with icon, label, and supporting description
- Active-state indicator using a turquoise edge or inset stripe
- Breadcrumb in the top bar
- Campaign and role context visible throughout the experience
- Orange notification badges for pending work
- Command palette for fast navigation and common actions
- Mobile menu behavior when the persistent sidebar is unavailable

The command palette should support quick movement to campaigns, intake, review, and knowledge without forcing users through the full navigation tree.

## 14. Guided Intake Pattern

The intake is a central product pattern and should be implemented as a reusable workflow framework.

### Required traits

- Clear step count and percent complete
- Persistent step rail with complete, active, and future states
- One primary question or decision group at a time
- Plain-language explanation below each question
- Structured inputs with clear labels and hints
- Selectable choice cards for complex categorical decisions
- Conditional fields revealed only when relevant
- Inline import option for prior OR/OD or related source material
- Automatic save state
- Back and save-and-continue controls
- Final review before draft generation

### Context panel

Each step should include a supporting panel that explains:

- Why the information is needed
- How the answer affects downstream support or compliance
- Examples of acceptable input
- Compatibility or completeness status
- Warnings and recommended alternatives

The wizard rail should use near-black structural chrome, the main workspace should use charcoal surfaces, and the context panel should be differentiated with a turquoise top band. Selected choices use orange emphasis and a left-edge selection bar.

Recommendations must be framed as decision support, not automatic approval.

## 15. Validation and Status Language

The product should use a consistent status model across intake, campaigns, review, and metrics.

Recommended state categories:

- Not started
- In progress
- Complete
- In review
- Approved
- Needs attention
- Blocked
- Follow-up assigned
- Resolved
- Locked

Validation should explain:

- What is wrong or incomplete
- Why it matters
- Whether it blocks progress
- Who owns resolution
- What compliant alternatives exist
- What happens next

Do not rely on color alone. Pair color with labels, icons, and concise explanatory text.

## 16. Collaboration, Versioning, and Audit

The review experience should treat the document as a controlled product generated from structured data.

### Collaboration traits

- Comments anchored to document sections or highlighted text
- Open and resolved comment states
- Role and timestamp for each comment
- Context-aware comment creation
- Section-level review status
- Signoff requests routed to required approvers

Orange may identify active review work, mustard may identify comment attention, and olive may indicate resolved state. These colors must be accompanied by explicit text.

### Version-control traits

- Explicit version number and current-state label
- Immutable historical versions
- Ability to create a checkpoint
- Read-only access to previous versions
- Side-by-side or field-level comparison
- Restore by creating a new version rather than overwriting history
- Downloadable version package with metadata and change manifest

### Audit traits

- Chronological event log
- Actor, role, action, time, and affected object
- Exportable audit record
- Clear separation between content changes, comments, approvals, and workflow transitions

## 17. Knowledge and Assistance

Help should be layered rather than confined to a separate help center.

Use four levels of assistance:

1. Field hints and definitions
2. Step-level contextual guidance
3. Searchable knowledge articles and directories
4. Ask-an-expert or PSM support with current context attached

The knowledge experience should feel authoritative and operational. Articles should include topic, ownership, update date, and relevance to the current workflow.

Featured knowledge panels may use deep mission teal with orange, turquoise, and mustard orbital graphics. Reading-heavy article content should remain on charcoal panels with off-white text.

## 18. Interaction and Motion

The interaction model should remain restrained and purposeful:

- Page and panel transitions: 180-300ms fade or short vertical movement
- Selected-state response: immediate
- Drawer movement: approximately 280ms
- Modal entrance: short fade and 12px vertical shift
- Interactive card hover: small negative translation with a hard offset shadow
- Focus state: turquoise outline or halo
- Toast confirmations: short-lived and non-blocking

Avoid celebratory animation, bouncing controls, parallax, or continuous decorative motion. Respect reduced-motion preferences.

## 19. Responsive Behavior

The application is desktop-first because the workflows involve complex forms, documents, tables, and review panels. It must still remain usable at narrower widths.

Responsive priorities:

- Convert the persistent sidebar to an overlay menu below 980px
- Collapse multi-column dashboards into a single column
- Reduce three-column wizard and review layouts to two columns, then stack supporting context below the main workspace
- Convert wide metric grids from four columns to two or one
- Preserve primary actions and current status before secondary details
- Keep tables horizontally scrollable or provide compact alternate views
- Maintain readable document review rather than shrinking the document canvas excessively
- Simplify decorative orbital graphics before reducing content space
- Reduce header artwork and shadow offsets on mobile

## 20. Accessibility Requirements

The production application should include:

- Full keyboard navigation for sidebar, command palette, wizard, tabs, modals, and drawers
- Visible turquoise focus states
- Semantic headings and landmarks
- Accessible labels and descriptions for all fields
- Proper dialog focus trapping and escape behavior
- Status communication that is not color-dependent
- Sufficient contrast across muted text and dark surfaces
- Reduced-motion support
- Screen-reader announcements for validation, saves, role changes, and workflow transitions
- Logical reading order when responsive layouts stack
- Decorative orbital graphics hidden from assistive technology
- Minimum target sizes that remain usable even when the visual control is compact

## 21. Content Style

Interface language should be:

- Direct and operational
- Calm and non-alarmist
- Specific about ownership and next action
- Clear about what is a recommendation versus an approval
- Consistent with UDS, range, mission, asset, telemetry, safety, and scheduling terminology

Use short uppercase labels for metadata and navigation categories, strong geometric headings for orientation, and concise explanatory copy for complex requirements.

Avoid vague labels such as `Submit` when the actual action is `Generate draft`, `Request signoff`, or `Create checkpoint`.

## 22. Production Design-System Priorities

The actual app should formalize reusable components for:

- Application shell and role-aware navigation
- Prototype or environment banner
- Page headers with orbital identity graphics
- Breadcrumbs and top-bar registration stripe
- Buttons and icon controls
- Status chips and badges
- Campaign hero panels
- Major stage progress tracks
- Action lists and readiness summaries
- Wizard rails, steps, fields, choice cards, and conditional groups
- Context and compatibility panels
- Search, filters, and command palette
- Data tables and progress indicators
- Document outline and document canvas
- Comments and review tabs
- Version history, compare, and audit views
- Knowledge cards, directories, and drawers
- Metrics cards and charts
- Modals, backdrops, and toasts
- Orbital motif primitives such as rings, dots, stripes, and offset shadows

Components should be driven by shared tokens and states rather than page-specific styling.

## 23. Data and Security Design Implications

The mockup assumes role-based access and authoritative campaign records. The production design should visibly support:

- Role and organization identity
- Data segregation by campaign and role
- Classification or handling labels where applicable
- Controlled access to documents and comments
- Clear distinction between draft, review, approved, and locked states
- Traceable imports and generated outputs
- Explicit source and update metadata for knowledge records

Sensitive-state design should be treated as a core product behavior rather than an administrative setting added later.

Decorative color must never weaken classification banners, handling labels, warning messages, or approval state visibility.

## 24. MVP Design Scope

A first production release should prioritize the connected workflow over broad feature depth:

1. Role-aware application shell
2. Campaign directory and campaign workspace
3. Five-step guided intake with conditional logic
4. Structured validation and recommendations
5. Draft generation handoff
6. Collaborative review with comments and section states
7. Basic version checkpoints and audit history
8. Searchable knowledge center with contextual links
9. Core readiness and cycle-time metrics
10. Shared V2 design tokens and reusable Orbital Modernism components

Advanced map layers, comprehensive directories, deep comparison tooling, and broad portfolio analytics can follow after the primary intake-to-review workflow is reliable.

## 25. Implementation Guardrails

- Name tokens semantically rather than by historic color names. For example, prefer `color-action` over `cocoa` and `color-information` over `turquoise`.
- Separate functional state colors from decorative accent combinations in code, even when they share a value.
- Keep orbital decoration in reusable pseudo-elements or illustration primitives rather than embedding one-off CSS in every page.
- Preserve a calm default state. Bright accents should appear at focal points, not everywhere simultaneously.
- Use the same 3-4px radius system consistently.
- Use the same border weights, label tracking, and offset-shadow rules across features.
- Build light-theme readiness into the token architecture, but treat the supplied V2 Desert Orbit dark theme as the visual source of truth for the initial implementation.
- Validate all color pairings with automated contrast checks.
- Ensure the production app does not depend on unavailable local fonts; use licensed web fonts or the documented fallback stack.

## 26. Design North Star

TurboLaunch should make a complex, multi-stakeholder documentation process feel **guided, visible, and controlled**, while giving the product a recognizable aerospace identity.

Every screen should help the user answer three questions:

1. Where is this campaign in the process?
2. What needs attention now, and who owns it?
3. How does this action move the UDS package toward an approved, locked state?

The V2 theme should reinforce those answers through strong structure, dark operational surfaces, precise typography, and concentrated Desert Orbit accents - never through decoration alone.

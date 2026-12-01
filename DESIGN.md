---
name: Clear Path
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#434655'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#737686'
  outline-variant: '#c3c6d7'
  surface-tint: '#0053db'
  primary: '#004ac6'
  on-primary: '#ffffff'
  primary-container: '#2563eb'
  on-primary-container: '#eeefff'
  inverse-primary: '#b4c5ff'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#943700'
  on-tertiary: '#ffffff'
  tertiary-container: '#bc4800'
  on-tertiary-container: '#ffede6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dbe1ff'
  primary-fixed-dim: '#b4c5ff'
  on-primary-fixed: '#00174b'
  on-primary-fixed-variant: '#003ea8'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb596'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#7d2d00'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display:
    fontFamily: Plus Jakarta Sans
    fontSize: 2.25rem
    fontWeight: '700'
    lineHeight: 2.75rem
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 1.75rem
    fontWeight: '700'
    lineHeight: 2.25rem
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 1.5rem
    fontWeight: '700'
    lineHeight: 2rem
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 1.25rem
    fontWeight: '600'
    lineHeight: 1.75rem
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 1.125rem
    fontWeight: '400'
    lineHeight: 1.75rem
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 1rem
    fontWeight: '400'
    lineHeight: 1.5rem
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 0.875rem
    fontWeight: '400'
    lineHeight: 1.25rem
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 1rem
    fontWeight: '600'
    lineHeight: 1.5rem
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 0.875rem
    fontWeight: '600'
    lineHeight: 1.25rem
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 0.75rem
    fontWeight: '600'
    lineHeight: 1rem
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 2rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system delivers an approachable, distraction-free digital learning environment engineered specifically for beginner students and early-stage learners. It pairs visual warmth with absolute structural clarity to strip away anxiety, reduce cognitive friction, and celebrate incremental milestones.

### Design Movement: Warm Functional Minimalism
The visual aesthetic balances crisp Nordic clarity with playful, rounded softness. Elements favor generous breathing room over visual density. Interfaces rely on clear visual boundaries, large interactive targets, and direct verbal labeling rather than abstract icons or high-density dashboards.

### Emotional Intent
- **Calm Reassurance:** Interfaces never overwhelm or hurry the student; information is delivered in single-focus chunks.
- **Empowerment & Delight:** Completing a task or lesson triggers crisp, encouraging visual feedback through gentle micro-interactions and affirmative color shifts.
- **Effortless Navigation:** Visual hierarchy is so intuitive that zero onboarding is required to use the interface.

## Colors

The palette centers on an inviting cobalt blue primary paired with an affirmative emerald green secondary to signal progress, success, and reassurance.

### Semantic Roles
- **Primary (`#2563eb`):** Directs the primary flow—lesson progression, active selection states, and principal action buttons.
- **Secondary (`#10b981`):** Reserved exclusively for positive reinforcement—lesson completion, correct answers, streaks, and progress indicators.
- **Surface & Backgrounds:** Kept cleanly tiered using pure white for active focal cards against a soft slate canvas (`#f8fafc`) to maintain depth without dark or muddy tones.
- **Text & Neutral Contrast:** High-contrast charcoal (`#0f172a`) anchors text readability, with slate (`#64748b`) handling secondary details and borders (`#e2e8f0`).

## Typography

Plus Jakarta Sans is utilized across all typographic levels. Its open apertures, geometric balance, and friendly rounded terminals maximize legibility for early learners without appearing juvenile.

### Application Guidelines
- **Headlines:** Use heavy weights (`700`) with tight letter spacing for unit titles and exercise prompts, ensuring students immediately parse the focus of each screen.
- **Body Content:** Kept at a comfortable minimum size of `16px` (`body-md`) with relaxed line heights (`1.5` to `1.6`) to minimize reading fatigue.
- **Labels & Interactive Affordances:** Rendered in `600` weight to guarantee high contrast against interactive pill shapes and buttons.

## Layout & Spacing

The interface employs a single-column, center-anchored fluid grid model (max width `768px` for focused learning tasks; max width `1040px` for multi-card overviews). By restricting wide multivariable grid columns, layout reflow remains linear and deterministic for straightforward frontend/backend templates.

### Spatial Rhythm
- **Lesson Views:** Stacking is purely vertical, anchored with `space-lg` to `space-xl` between sections to force focus onto one concept or question at a time.
- **Touch & Click Padding:** Interactive elements adhere to a minimum bounding box of 48px to eliminate misclicks and accommodate touchscreens.
- **Responsive Adaptations:** Canvas padding compresses from `margin: 2rem` on desktop down to `margin-mobile: 1rem` on handheld devices, keeping horizontal card space usable.

## Elevation & Depth

To maintain high contrast and ensure dead-simple CSS implementation across devices, visual separation uses low-contrast physical outlines and flat tonal layering rather than heavy ambient blur shadows.

### Depth Hierarchy
- **Level 0 (Canvas):** Soft off-white backdrop (`#f8fafc`).
- **Level 1 (Card Surfaces):** Pure white fill (`#ffffff`) framed with a crisp, uniform 1.5px border (`#e2e8f0`).
- **Level 2 (Interactive Focus / Modals):** White fill framed with a 2px primary accent border (`#2563eb`) paired with a tight, crisp offset shadow: `0 4px 0 0 #e2e8f0` (or `0 4px 0 0 #1d4ed8` on buttons) to impart a tactile, stamp-like feel that appeals to tactile interaction.

## Shapes

A uniform roundedness level (`roundedness: 2`) reinforces the gentle, friendly tone of the system. 

- **Cards & Task Containers:** Styled with `rounded-lg` (16px) to eliminate harsh corners and feel like welcoming physical flashcards.
- **Buttons, Badges, & Chips:** Utilize full pill styling (`rounded-full` / 9999px) to invite direct fingertip and mouse engagement.
- **Form Inputs & Toggles:** Match standard component radius (8px to 12px) for consistent alignment.

## Components

### Buttons
- **Primary Action:** Solid cobalt background (`#2563eb`), white bold text, pill-shaped (`rounded-full`), with a subtle bottom bevel border (`#1d4ed8`) that depresses 2px downward on `:active` for intuitive tactile feedback.
- **Success/Next Step:** Emerald green (`#10b981`), deployed when completing a module or proceeding after a correct answer.
- **Secondary / Ghost:** White surface with 1.5px border (`#e2e8f0`), text colored in `#0f172a`.

### Cards & Lesson Tiles
- Designed as self-contained lesson modules.
- White background, 1.5px border (`#e2e8f0`), 16px internal padding, and zero drop shadows.
- Active or hover states lift slightly and highlight with a 2px `#2563eb` stroke.

### Progress Trackers
- A horizontal pill track (`#e2e8f0`) with height `12px` and fully rounded caps.
- Dynamic fill uses `#10b981` (secondary) with smooth CSS transitions on step completion.

### Form Inputs & Checkboxes
- **Inputs:** Crisp white background with an inset 1.5px border (`#cbd5e1`), 12px vertical padding, and an obvious 2px focus ring tinted in `#2563eb`.
- **Selection Choices (Radio/Check cards):** Styled as full-width tappable cards instead of tiny boxes. When selected, the entire container fills with a soft blue tint (`#eff6ff`) and snaps to a 2px `#2563eb` border.

### Status Chips & Badges
- Pill-shaped labels displaying lesson duration, difficulty, or completion tags.
- Backgrounds use pastel tints (`#eff6ff` for blue, `#ecfdf5` for green) with high-contrast text (`#1e40af` and `#065f46`).
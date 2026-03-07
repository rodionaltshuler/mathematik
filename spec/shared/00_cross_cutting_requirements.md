# Cross-Cutting Requirements (Klasse 5 Brandenburg)

This document consolidates:
- explicit requirements from user prompts
- implicit requirements applied during implementation decisions

## 1) Explicit Requirements From Prompts

### 1.1 Scope and curriculum structure
- target group: 5th class of german school in Brandenburg
- requirements are organized in `spec` folder by topic
- when prompt extends functionality, corresponding spec documents must be updated
- one topic per file approach for exercise pages
- continue adding topics without waiting for per-topic confirmation

### 1.2 Delivery model
- each topic is implemented as one standalone local HTML page
- no backend and no build tools required
- language of UI/content is german

### 1.3 Exercise/game baseline
- round-based training with 10 tasks for standard topics
- immediate feedback after answer, including correct result/explanation
- session leaderboard with name input at round end
- leaderboard ranking includes correctness, time, points

### 1.4 Navigation and flow
- provide a main `index.html` to choose a topic
- include all relevant topics (including Känguru page) in the index
- each topic page supports task navigation with:
  - `Zurueck`
  - `Weiter`
- each topic page supports early stop with:
  - `Fertig` (can finish before all tasks are completed)
- each topic page includes return control:
  - `Zur Themenauswahl` linking back to `index.html`

### 1.5 Känguru-specific requirements
- keep Känguru as interactive multiple-choice training
- 12 tasks per round
- random selection from a larger pool
- increase not only quantity but variety of tasks
- include diverse Känguru-near categories (e.g. logic, combinatorics, geometry, number patterns, probability)

### 1.6 UX/UI requirements
- improve UI using best practices
- action buttons must be visually differentiated by function (color/placement hierarchy)
- spacing and style polish for better readability/usability

## 2) Implicit Requirements Followed In Implementation

### 2.1 Interaction and safety semantics
- destructive/terminal actions (e.g. `Fertig`) are visually separated from primary actions
- primary learning action (`Pruefen`) remains most prominent among task actions
- navigation actions are secondary style to reduce accidental misuse

### 2.2 Accessibility and input ergonomics
- visible keyboard focus states (`:focus-visible`) on actionable controls
- adequate touch target sizes for buttons (mobile-friendly minimum sizing)
- consistent spacing between controls to prevent accidental taps

### 2.3 Consistency across pages
- shared UI/UX patterns are preserved across all topic pages
- status region consistently shows progress, correct answers, and time
- end-of-round summary and score model stay consistent per page type

### 2.4 Data and persistence behavior
- leaderboard persistence is session-scoped via browser session storage
- no cross-device sync and no server-side persistence

### 2.5 Content quality guardrails
- task pools are validated for option/answer consistency when expanded
- topic pages keep age-appropriate wording while retaining challenge level
- Känguru pool expansion balances arithmetic with non-routine reasoning

## 3) Canonical File Mapping
- topic index: `index.html`
- standard topic pages: `*_*.html` in project root
- Känguru page: `kangaroo_5th_class.html`
- topic specs: `spec/<topic>/01_*.md`
- this cross-cutting reference: `spec/shared/00_cross_cutting_requirements.md`

# BOSSS — Unified Process Manager Spec

Interactive HTML prototype of the proposed BOSSS admin change: the **Step Form Creator**
is merged into the **Process Manager**. Each process step's form (activities/field groups
and fields) is built in a modal opened directly from the step in the workflow editor.

Key behaviors specced:

- Process Manager is the single entry point; no separate step-form library
- Per-step builder modal: step details, field groups, 16 field types, dropdown/radio
  options (inline or reusable list), live preview
- No draft/publish state — steps are live on save; changes apply to **new step
  assignments only** (in-flight clients keep the version they started with)
- Field keys are internal only, not exposed to admins

View it live via GitHub Pages, or open `index.html` in any browser.

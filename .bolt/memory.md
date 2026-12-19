# Project memory

## Product intent & audience

- Personal GitHub profile README (portfolio/personal brand).
- Premium, Apple-style aesthetic without bloat or over-engineered elements; dislikes exaggerating small details.

## Brand personality & voice

- Premium, polished, restrained; "quietly confident" rather than loud.
- Short, simple, direct messages; no filler or low-value noise.

## Visual design & UX direction

- Apple-inspired look: graphite, warm white; generous restrained spacing; minimal layout retained.
- Reduce clutter: fewer badges, no competing accent-colored elements.
- Must keep: the Rajini picture and the Bruce Lee quote in the banner, unchanged.

## Decisions, constraints & rationale

- Approval gate: show a visual preview first; apply README/banner changes to git only after explicit user approval.
- Prefer system image tools over adding missing image libraries to the project; temporary preview files are removed after use.
- A slate-teal dark accent redesign was proposed and **rejected**; the user requested a full revert. Original README, banner, stats colors, GIFs, badges, activity sections, and refresh settings were restored and verified against backup. No accent changes remain.
- Reverting to the original (even imperfect) state is preferred over keeping unapproved refinements.

## Open questions & assumptions

- No pending changes; slate-teal direction is off the table unless the user raises it again.
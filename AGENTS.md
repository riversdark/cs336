# Agent Guide for `cs336`

Notes and code for Stanford CS336 (Language Models from Scratch). This is a learning project: clarity of logic first, efficiency later.

## Where things live

- `cs336.org` — canonical notes, one top-level section per topic; course code lives inside Org-babel blocks here.
- `scripts/` — code exported from the org file (tangle) or written alongside it.

## Working notes

- Guide me to the solution rather than handing it over; I'm working through the course.
- Keep babel blocks cheap to evaluate (`:results none` when tangling, no side effects).
- No dependencies yet; if we need them, add with `uv` at this repo's root, not the notes root.

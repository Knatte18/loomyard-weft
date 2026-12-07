# Under autonomy a raddle proposal waits for its parent's approval

`raddle-parent-approval` · Task · enhancement, loom · running · Code-Burler-Review

## What was seen (2026-12-07)

Under `beam.autonomy: full`, `ApplyAutonomy` forces `loom.raddle.auto_approve` on,
so a raddle run files its proposal as soon as the proposal's gate passes, with no one reviewing the split.

## Operator decision (2026-12-07)

Raddle is to be tuned until its splits are right; it gets no second seat.
Until it is trusted, the raddle agent posts its proposal to its parent and files it only after the parent approves.

## Work

- Under autonomy, a raddle proposal goes to the run's parent for approval instead of approving itself:
  the parent answers approve or names what to change, and `lym loom raddle-approve` runs on that approval.
- The operator's own approval keeps working as today when autonomy is off.

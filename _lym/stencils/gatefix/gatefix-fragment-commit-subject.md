<!-- This is what every gate fixer says about the commits it makes: their subject, their path limit and the departure trailer.
     gatefix-fragment-commit-rules includes it, and so does the card fixer's job body, which commits only some of its edits.
     It declares no marker and no engine block.
lym-stencil: sha256=9fec578260d05ff1f9364233d5f58e2bcbaa9d671ad911d36acf4456553ab290 build=10a80ec9a514253254384bea069ef9e224b71a1b time=2026-12-18T17:40:13Z -->

- Commit each fix with normal git from your working directory, with the subject `fix: <summary>`, where `<summary>` says what the fix repairs.
  Never commit a path under `_lym`.
- A fix that departs from a PATTERN entry because the entry forbids the way the failures call for records the departure as a `Pattern-Departure:` trailer in that `fix:` commit, in the shape the `## Pattern-Departure trailer` section of `loom-plan-spec.md` defines.

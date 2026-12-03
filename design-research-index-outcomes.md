# Research index and reports state what came of each study

`research-index-outcomes` · Task · enhancement, docs · running · Friction-Reflect

## Seen (2026-12-03)

An outside review of the repository read `docs/research/` reports as LoomYard's current weaknesses.
It cited the 2026-10-28 review-setup audit as if later review rounds still fed on the fixer's text,
though fork-based reviewers and fixers in perch had since fixed that.
A report is written to find a weakness so it can be fixed, and is never rewritten when the code changes,
but nothing beside it says what came of it.

## Idea

- Each line of `docs/research/README.md` ends with the study's outcome:
  what changed because of it, with the landing commit or the slug, or that it was declined or is still open.
- Each report gets one outcome line under its title, pointing at the same commit, so a reader who lands on the report sees it too.
  The report's body stays as it was.
- Start with the reports the outside review cited, and check that each outcome line answers what it said of them:
  `burler/review-setup-audit-2026-10-28` (review feeds on itself, fixed by fork-based reviewers and fixers in perch),
  `loom/plan-writer-bench-2026-11-12` (twill plan against a solo plan),
  `autonomy/stop-classes-2026-11-27` (131 unwanted halts, several classes fixed since),
  and the network traffic it raised, which the pusher's clustered pushes answer.
- A study that lands from now on gets the outcome line in the landing that acts on it.

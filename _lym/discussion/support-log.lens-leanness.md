```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log, looking for content to move to the support log or cut.

- **MEDIUM — D1 Rationale.** D1's rationale argues against an alternative that was not chosen.
  - It says "A core package would add a leaf package with a closed import set and a PATTERN entry for little gain".
  - The spec's compaction rule keeps rejected alternatives out of `## Decisions`, and the support log's first rejected alternative already says the same.
  - Fix: keep only the positive reasons. The tier1 cost sits in a few git edges, the entry allows the rule to stay in the package, and `resolveSender` is the model there.
- **MEDIUM — Constraints, first bullet (today's figures), together with Open risks, first bullet.**
  - The record calls these figures "for scale only" and says the change states the merge base's own, so the plan writer cannot act on them. They are also a perishable snapshot.
  - The first open risk exists only to explain why those figures may drift.
  - D8 and its acceptance bullet already require measuring on the merge base and on the tip.
  - Fix: move the figures to the support log's Turn 1 and drop the open risk.
  - Completeness test passed: the requirement stays in D8.
- **LOW — D7 Rationale, last sentence.** "`internal/creelengine` and `internal/slackengine` build no hub and get no cap" restates a rejected alternative the support log holds. D7's decision text already names the three packages that get a cap, so the sentence can go.
- **LOW — Scope Out, the standing-fakes bullet.** The same point is stated three times:
  - in Scope Out;
  - in the Constraints PATTERN-test-stand-ins bullet ("no new stand-in");
  - in the last bullet of Notes for the plan writer.

  Say it once. Keep the Scope bullet and the Constraint's "no new stand-in"; the Notes bullet can point at the inventory file without restating it.
- **LOW — Auto-mode assumptions, first bullet.** It repeats Scope Out's line on `internal/slackcli`. Keep one: the assumption, since it records the self-pick, and drop the reason from Scope, or the other way round.
- **LOW — Open risks, second bullet.** "Other test-cut runs that land first may change `internal/testkit` kits…" names no action and no entry, run or commit for the parent. It is generic merge hygiene. Cut it, or name the run (`test-cut-dobby-batten` uses `creelfake` through dobbyengine) if it is meant as a risk.
- **LOW — Constraints, the "No PATTERN entry changes" bullet.** The optional `## PATTERN changes` section is absent, which already says this. The line can go, or stay as a one-clause note. It is harmless either way.
- **LOW — D5 Rationale.** "a flow proves that the reads, the rule and the effects wire together" repeats the Goal sentence nearly word for word. Cut it, or replace it with the package-specific reason, such as the facade repeating the store.
- **Emphasis, outside my lens.** D8's acceptance asks for "tier1 git calls … on the run's tip" but does not name where the after-figure comes from. Per the rubric's measurement rule, it should come from `lym gate report`'s `package_costs` of a whole-package tier1 run, not from a cached or partial run. The Constraints bullet I propose moving holds the only mention of `package_costs`. If it moves, carry the source of the figure into D8's acceptance bullet.

I made no further tool calls.

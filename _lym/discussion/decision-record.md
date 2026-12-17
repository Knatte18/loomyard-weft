## Goal

```markdown
## Aim

A third trial of agents started under `lym tenter`, on the three sandbox hubs, before loomyard turns `shuttle.tenting` on.
It follows the plan of `docs/research/area-trial-lyt.md` and `docs/research/area-trial-lyt-steps-4-7.md`,
and checks that the fixes landed since the second trial turn its red steps green.
The report goes to `docs/research/area-trial-sandboxes-round-3.md`, with an entry in `docs/research/README.md`.

## Hubs and steps

- `lyt` (`/home/knatte/Code/lym-test-LYMHUB`), tenting already on:
  step 5, daily use, and step 7, cost, as the earlier plan defines them.
- `cs` (`/home/knatte/Code/lym-csharp-LYMHUB`), a C# hub, and `sbone` (`/home/knatte/Code/lym-sandbox-onerepo-LYMHUB`), a one-repository hub:
  turn `shuttle.tenting` on in each, then steps 1 to 5 of the earlier plan:
  way out first, start, two runs, closed means closed, and daily use.
  Their `_bolt/_tenter/grants.yaml` is lym's shipped agent policy of ec61c79ff, approved by the operator before this run starts.

Run the steps one at a time, and stop a hub's steps at its first red step; the other hubs go on.
Record for each step what ran, what was seen, and green or red.

## Caps

- At most four tasks filed on each hub, twelve in all, each a small darn task on that hub's own code.
- Step 7 times one task twice on `lyt`, once with `shuttle.tenting` on and once off, and no more repeats.
- Every agent of the sandbox hubs runs on the model its hub's config names; this run sets no model.

## Who runs what

- The writer runs every step from its own pane, through `lym` verbs on the sandbox hubs, which `creel.sandbox_hubs` lets it write:
  their board, their hub-wide config and their tasks.
- `lym tenter approve` stays the operator's; a step that needs it stops and asks the parent.
- When the run ends, `shuttle.tenting` stays on in all three hubs unless a step is red, and the report says which it left on.

## Findings

File each finding as a note on loomyard's board, one per finding, as the earlier trials did.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - cs-verify-gate-finished-red-not-stalled (class design, severity MEDIUM, open in rounds 2)
  - sbone-writer-waiting-on-unanswered-question (class design, severity MEDIUM, open in rounds 1, 2)
  - tenting-left-on-despite-red-step-3 (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-411ca4 -->
- Ruled by arbiter on 2026-12-17, on finding F4, at round 1 at Code-Bouncer of run area-trial-sandboxes-round-3: Set \`shuttle.tenting\` to false in the default layer of cs and sbone, since step 3 is red in both, and leave it on in lyt; then make the report's Setup section and \`_lym/landing/summary.md\` say that it is on in lyt only and was turned off in cs and sbone for the red step 3, in place of the text that calls leaving it on a departure from the plan. If a hub refuses the write, quote the refusal in the fixer report and do not state the switch as off there.
<!-- /lym:ruling arbiter-r1-411ca4 -->

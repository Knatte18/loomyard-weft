## Goal

```markdown
## Aim

Move every heddle rule and every orch rule to the place the placement rules in `internal/heddleengine` give it, so each stands once.

## Orch rules

- Today every orch rule sits in this repository's heddle layer: the entries `orch-rules`, `orch-operator-rules` and `operator-profile`.
  Most of them hold for every hub:
  settling at a review's hard cap under full autonomy, the fast lane, the orch note, running `lym loom decision add`, `circling` and `resume` in the background,
  reading project membership with `lym board get`, `land_notice` for "when X lands, do Y", keeping adopted runs paused,
  bench worktrees through `lym fabric add`, never hand-editing a file lym manages, hub-to-hub mail through creel.
  Move those into the orch role text under `contracts/orchrole`.
- What holds for this repository alone stays in a repository entry renamed `repo-orch-rules`:
  `update-plugins.sh`, pushing `main` after `lym gate test --upto 2`, Codex disabled, OSL-1046, the sandbox hubs `lyt`, `cs` and `sbone`.
  `lym orch rules --from` writes that entry, so `orchRulesSlug` in `internal/orchcli/rules.go` moves with it,
  and a hub with an `orch-rules` entry keeps working.
- The operator's own rules go into one operator-layer entry, `operator-rules`:
  the Norwegian words never used, files and machine names in English, "er stuck" as a go-ahead, few broad tests over many narrow ones,
  and naming an entry by its handle and slug with what it does.
  `orch-operator-rules` and `operator-profile` are removed.
- Rules a shipped text already gives, such as release only on a go-ahead and intake only when asked, are dropped.

## Board policy

- Cut the shipped `lym-board-policy` (`internal/heddleengine/board-policy.md`) hard: it is long and disordered.
  Drop the orch's exceptions under halts and full autonomy, which the autonomy stencils give,
  and what the `ly:board` skill already says; keep the policy, each rule once.
  Its "per its autonomy file" names no file that exists: the rules are the stencils under `contracts/stencils/autonomy/`.
- The motif threshold replaces "tapestry-sized work":
  propose a motif only when the work is expected to split into three or more tasks, or its design needs a Discussion with the operator;
  otherwise darn, with profile `solid` when it needs more review.
  The repository entry `motif-threshold` and the copies in the orch entries are removed.
- The policy states each profile `lym board profiles` lists and when to choose it, `lean` and `driver` included,
  naming no model or bound.

## Small overlaps

- The first step of `lym-plan-edits-before-gate` repeats `lym-batching`; leave only what is its own.
- `darn-fragment-make-change.md` tells a writer to file an after measurement as a note; the operator files no after-measurement notes, so drop it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - heddle-store-changes-deferred-no-owner (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-cade22 -->
- Ruled by arbiter on 2026-12-09, on finding F1, at round 1 at Code-Bouncer of run heddle-rules-placement: The heddle store writes are deferred to after landing, which is accepted since writing them earlier drops the shipped rules from the orch until the new lym is installed. The fixer changes only the opening line of _lym/landing/summary.md, "Every rule now stands once, in the place internal/heddleengine/placement-rules.md gives it.", to say each rule stands once in the shipped text, and that the repository and operator heddle entries are applied after landing.
  Follow-up work outside the run, filed as the board note heddle-rules-pla-followup-cade22 (Apply the heddle entry moves after the placement change lands).
<!-- /lym:ruling arbiter-r1-cade22 -->

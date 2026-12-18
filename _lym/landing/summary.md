# State the calls on a run once in a shared run-calls spec

The rules for the calls made on a run while it goes were stated in several places that had drifted apart:
`contracts/orchrole/role-run-calls.md`, the three review-request files beside it,
`loom-template-arbiter.md`, `bouncer-template-escalation.md`, `parent-directive-run-parent.md`,
and the `autonomy-kind-run-post.md` and `autonomy-kind-run-notice.md` kinds.
They now stand once, in a new shipped spec, `contracts/specs/loom-run-calls-spec.md`, and each of those texts points at it.

## What changes

- The spec covers the causes of a review escalation, who settles a run-level call, how a call is recorded before and after the scope closes,
  and what each of the two review roles does at an escalation.
- `lym loom call-rules` prints the hub's copy of the spec.
  It is built on `specverb`, like `lym loom description-rules`: it reads from any worktree of the hub, arms no run and writes nothing.
  `resolvePersistentPreRun` skips run arming for it, and `docs/overview.md` and the `loomcli` package doc list it.
- The spec is registered as `loom-run-calls-spec` in `contracts/specs/specs.go`.
- `loom-template-arbiter.md`, `bouncer-template-escalation.md` and the bouncer decision fragments drop their own statements of these rules.
- `parent-directive-run-parent.md` and `autonomy-kind-run-post.md` now send the reader to `lym loom call-rules`.
- The three review-request files in `contracts/orchrole/` (`role-record-review.md`, `role-code-review.md`, `role-drift-judge.md`)
  are merged into `role-review-request.md`.
  `orch-role.md` points to it while any of the discussion-review, code-review or drift-judge conditions is set, and leaves it unnamed when none is.
  `role-run-calls.md` shrinks to the calls the role itself makes.
  `RenderRoleFile` deletes stale copies of the three removed files.
- The fallback for filing a bug where `lym selfreport create` refuses (filing a board note with `lym board upsert`) is dropped in three texts:
  `autonomy-kind-run-notice.md`, the knock-off paragraph of `orch-role.md`, and `friction-template-reflection.md`.
  The first two now send a bug to `role-findings.md`.
  The third tells the reader to take the way forward the refusal names.
- `contracts/stencils/jobtexts_test.go` gains seven `jobPhraseRows` rows that pin each of these rules to its one owning text.
  `contracts/stencils/jobtexts_list_test.go` loses the repeated-line entry for the two removed review files.

## Design decisions

- The spec is a shipped spec read through a verb because the orch role reads no deployed spec by path, and a spawned session can run the same verb.
- The three review-request files share one file because their instructions were near copies.

## To check by hand

- `autonomy-kind-run-post.md` no longer states the tmux-tier rule itself.
  Its text now reads "Where the rule on a whole run of the tmux tier offers asking the operator, never ask:" and then "name the package's or the one test's run that counts as the proof".
  The Go-hub condition of the old text lives only in the spec's fourth bullet under "Who settles a call".
  That bullet still offers asking the operator for the run.
  Check that a reader of the run-post text alone still gets the old unconditional "never ask".
- Run `lym loom call-rules` and read it against the three review-request flows and the arbiter template's hand-on step
  to confirm no rule from the removed texts was lost.

## Merge danger

**Door:** two-way
**Blast radius:** stencils

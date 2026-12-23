# Remove Webster and build every plan with Weaver

`remove-webster` · Task · enhancement, webster, weaver, loom, shed · starting · Worktree-Create

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md)

## Wanted (operator, 2026-12-23)

Remove Webster.
Every plan is built with Weaver, which has been the shipped default implementer since 2026-12-10.
Weaver behaves as before.

## Move first

Weaver and other parts of lym still use some code in the webster packages.
Find it from the imports of `internal/websterengine`, `internal/webstercore` and `internal/webstercli` outside those three.

- What only Weaver uses moves into `internal/weaverengine`:
  among it the git seam, the run directories, the state reads and the rename tooling check.
- What another part of lym uses moves to the existing package that owns the subject,
  such as `ParseVerifyFailures` and its failure kinds to `internal/failuretrace` or beside it.
- Make no new package and no shared layer: with one implementer there is nothing to share.
- Move a declaration with `lym quarry move`, and move a test only with the code it tests.

`internal/runplan`, `internal/batcher`, `internal/verifytree` and `internal/gatefixer` stay where they are.
In them, remove only what nothing but Webster called.

## Then remove

- The three webster packages with their tests, and the `lym webster` command.
- Webster's row builder, adapter, wiring, overview, run-in-flight check, reports and token counting outside those packages.
- The choice between implementers: the `arras.implementer` key, the guard for a run with two implementers,
  and the profile and recipe settings that name an implementer.
  A hub config that still holds the key or a `webster.yaml` must load,
  and `lym config reconcile` removes both, as it does for other retired keys and modules.
- Webster's stencils, spec, agent role, board label and glossary terms, Merriam among them,
  and every mention in shipped texts, recipes and docs.
  A stencil that Weaver or a gate fixer also renders stays, under a name without `webster`.
- The gate key `webster-fix`, when nothing but Webster reads it.
  The gate key `webster` stays in use: Weaver's `verify_gate` names it, and loomyard's own `gate.yaml` sets its tiers.
  Give it a name without `webster`.
  A hub whose `gate.yaml` or `weaver.yaml` holds the old name must keep its own tiers, or be refused with the new name;
  it must never fall back to the shipped, narrower gate without a word.

Reports under `docs/research/` and `docs/benchmarks/`, and recorded test data, stay as they are.
A finished run that Webster built needs no reader any more.

## Limits

- The change removes code; it adds none beyond what the moves and the retired keys need.
- Write no new test for something being gone. The compiler, the lint tests and Weaver's own tests show what is missing.
- Change no behaviour of Weaver, the gates or landing on the way, and repair nothing else you find; report it.
- Stop and ask the parent when Weaver turns out to need more than about 1,500 lines of Webster's production code,
  or when a rule that guards a run's work exists only in Webster and Weaver has nothing in its place.
- Once built, search the repository for `webster` and `merriam` in any case and account for every hit left.

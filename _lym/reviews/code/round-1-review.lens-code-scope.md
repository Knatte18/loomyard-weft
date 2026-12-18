```yaml
lens: code-scope
outcome: reported
```

code-scope: tracing each change in the diff to the issue's goal points, and each goal point to the changes that build it.

Decisions (the record has a board entry alone, with no `Added after Discussion` entries):
- G1: work out which packages the Code-Bouncer gate covers for the `cmd/lym` reachability guards, and whether a caller change should select them. This is the first failure: `sandboxhub.Permits` lost its only production caller.
- G2: work out which packages it covers for those whose test data depend on changed stencils, and whether a stencil change should select those tests. This is the second failure: `internal/burlerengine` `template_test.go`.

Changes and what they trace to:
- C1: `internal/impactset/assets.go` (new), the `targets.go` call to `embedAssetTestPackages` under `changedOnly`, and the `joined` parameter threaded through `targetsFor` and `impactedFor`. A changed embedded file now adds to a scope-`own` or low-risk set each package whose tests name the embed variable. Traces to G2.
- C2: the `derive_integration_test.go` subtest "a changed embedded file joins the changed-only set...". Forced by C1, since it is C1's test.
- C3: the `targets_test.go` call site passes `nil` for the new parameter. Forced by C1's signature change.
- C4: the `internal/impactset/doc.go` paragraph and the `DeriveChangedTargets` doc line. C1 left both stale, so it forces them.
- C5: the `internal/gatecli/doc.go` line and the `internal/gateslot/template.yaml` exception text for scope `own`. Both describe what the scope-own keys select, so C1 forces them.

Goal points and the changes that build them:
- G2: built by C1, with C2–C5 as its forced edits.
- G1: no code change. The answer is a check of what already exists, recorded in the change description's Design decisions. The guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` was already marked `//lym:guard` and `//lym:only darn-guards upkeep` at the review base (`cmd/lym/testonlycode_linux_test.go:104-105` at e11482f8). Base commits 80bd8b181 ("Run the repository-wide guards after Darn-Write, fixed by a gate fixer") and 73bfd911b ("Run the dead-code guard early...") added that pass. The hub declares the key at `_bolt/_lym/config/gate.yaml:81` (`darn-guards:`). Per `template.yaml:38`, the guard runs after Darn-Write's verify gate and in Weave before Code-Review. A caller change is therefore already covered before review, and the goal asks only to check whether it should select those tests. Leaving G1 without code is a justified answer, not an unbuilt decision.

Findings: none. Every change traces to G2 or is forced by C1, and G1 is answered by the check described above.

Tool calls:
1. `git show` of the base's `cmd/lym/testonlycode_linux_test.go:100-106`, `git log --grep` for the darn-guards commits, and a grep of the hub's `_bolt/_lym/config` for `darn-guards`. My context showed the marker only in the working tree, not at the review base, and did not show whether this hub declares the key.

No throwaway repositories created.

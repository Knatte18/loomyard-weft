```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, command or invariant.

**Pairs checked**
- D1 (tier1 median ≤ 12 s) × D6 (each serial test ≤ 1 s, serial tests never folded): **broken**. Nothing bounds the sum of the serial tests against D1's figure. See I1.
- D1 (6 s per flow) × D6 (1 s per serial test): held. Both are read from the same calls.
- D1 (overlap rule and load rule) × D11 (tasks 1 and 2 make one call "with D1's command and overlap rule"): **broken**. D11 drops D1's load rule, and the alone `-run` calls carry neither rule. See I3.
- D1 (one traced call) × D11 (each task states its own git process count) × the D1/D3/…/D11 criterion: held. Each task's "before" is the previous task's "after".
- D2 (four critical kinds) × D4 (flows) × D5 (stay list) × the D2/D3/D4/D5 criterion: held. "Landing held back from a push behind origin" is D5's named step `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`, present at `parentpush_integration_test.go:699`. "Lost and landed again" maps to D4's lone flow ("a landed commit the parent dropped, landed again"). "Restore that would lose a file" maps to D4's bisect flow. "Guard tripping during a gate" maps to D4's batch flow ("parent lock released during the gate, which moves nothing"). Only the D5 kind is tied by name; the other three are tied by paraphrase, which the criterion lets a reviewer check.
- D3 (extraction bound: the caller runs in kept flows, a cut branch runs only in tier0 rows) × D6 (the fold cuts hub steps whose rules move to `internal/loomcore`): held. D3's first sentence now covers D6's moves.
- D3 (`internal/loomcore` imports only the standard library) × D6 (risk budget from config, entry labels, darn tree scope, subjects paths move there): held. D3 bounds them to the owner's own fact types. Whether the config facts fit is Plan's work.
- D4 (copy a registered template, add no run) × D7 (add a pair only when the template lacks it, outside D4): held. D7 excludes the queue flows.
- D4 (stencils from the per-binary cache) × D7 (replaces `stencilkit.Seed`): held.
- D4 (flaky batch gate in the accepted loss) × D6 (`t.Setenv` file list): held. The flaky test's `t.Setenv("PATH", …)` at `finalize_queue_integration_test.go:1134` leaves with the cut, so D6 needs no entry for it.
- D5 (parallel split flows over the four-pair template) × D7 (template copies, pairs added only when needed): held.
- D5 (split flows share no push backoff) × D6 (pusher family): held. No parent-push step sets an environment variable.
- D6 (serial `t.Setenv` tests) × D7 (template copies and stencil cache): held.
- D6 (1 s bound) × Open risk 4 × the D6 acceptance criterion: **broken**. See I2.
- D7 (registrations) × D8 (call-site cap): held. Registrations count as call sites, and the cap is set at the count the change leaves.
- D8 (cap in task 3) × D11 (order of tasks): held. Tasks 1 and 2 add no cap, and task 3 sets it last.
- D9 (tier2 under D1) × D6 (tier1 serial rule): held. The tier2 `t.Setenv` in `integration_driverbootstrap_test.go:123` is outside D6.
- D10 (preamble update) × D11 (each task makes its own update over its parent branch): held.

**Findings**

I1. MEDIUM, design, `_lym/discussion/decision-record.md:162`
D6 bounds each serial top-level test at 1 s and keeps every `t.Setenv` step a serial test of its own. Go starts top-level parallel tests only after every serial top-level test has returned, so the serial tests' sum adds straight to the package time. The tree holds 12 serial tier1 tests today, 11 of them besides the flaky test D4 cuts. At D6's bound that is up to about 11 s serial, before any parallel flow D1 allows to reach 6 s. D1's 12 s median cannot hold with D6 at its own bound, and the record states no limit on the serial sum and does not reconcile the two. The rationale "the package pays their sum either way" says the sum is paid but never budgets it.
Evidence: the serial tier1 list I produced earlier (arrasrecord, circling, discussionrecord ×2, entrylabels, finalize_queue flaky, hubevents, notifystamp, prepush_skip, prreview_mail, pusher, stencilpins), plus `decision-record.md:40` and `:155`. That test-name scan found `commitstatus_integration_test.go:24-26` as `t.Parallel` in the same function as its `t.Setenv`, but the file's comment says the test itself is serial and only its rows are parallel. So it is a 13th serial tier1 test, and the sum is up to about 12 s, all of D1's figure.
Fix: D6 states a bound on the sum of the serial top-level tier1 tests' `--- PASS` times inside D1's 12 s, or a rule that moves a `t.Setenv` step's variable into a subprocess's env so the step can join a parallel family. `smoke_helpers_test.go:61-62` (`runLoomCLIWithEnvNoFatal`) already does this for a subprocess.

I2. MEDIUM, consistency, `_lym/discussion/decision-record.md:243`
Open risk 4 concedes that a serial test above 1 s alone "cannot meet D6's bound within this record", and hands the task a rule to reopen the bound or the Scope. The D6 acceptance criterion at line 258 still demands every serial test be at most 1 s. The criterion and the risk contradict each other, and the risk is a halt handed downstream on a fact (the serial tests' times since `ba53a2d4d`) that was not measured.
Evidence: `decision-record.md:242-244`, `:257-258`.

I3. LOW, consistency, `_lym/discussion/decision-record.md:212`
D11 has tasks 1 and 2 make D1's call "with D1's command and overlap rule". It omits D1's load rule: a call whose load is above `nproc`, which is 12 on this machine, is made again. The alone `-run` calls that settle the 6 s and 1 s bounds carry neither rule under D1's lines 42–46 or D11. At the loads of 11 to 36 recorded through the study, an alone time can read up to 2.4× high, or a slow test can pass on an idle-machine call nobody checked.
Evidence: `decision-record.md:35-39`, `:42-46`, `:211-213`.

**Tool calls**
- Grep of `internal/loomcore` imports and `riskbudget_integration_test.go`: my context lacked whether the D6 rules that move to `internal/loomcore` need imports a standard-library-only package cannot take. The answer was nothing that breaks the pair.

I created no throwaway repository.

```yaml
lens: bound-breaker
outcome: reported
```

**Claims attacked**

- D1 "only adds to Shape and Registration; every existing caller behaves as before" — held (new field leaves `Shape.name()` and Key lookups unchanged for existing values).
- D2 "the mark is part of the shape's name, which keys the template slot" — **broken**.
- D2 "a one-repository base never shares a key with the two-origin base" — held, but via `Registration.Key`/`slotFor`, not via the shape name.
- D2 check and fold "follow the board's own upstream" on a one-repository hub — held (records store sets `remote.origin.push refs/heads/*:refs/lym/heads/*`; board upstream under `refs/lym/heads/`).
- D2 "two-origin copy runs the same git commands per copy as today" — held as a stated bound; measured by the D2 criterion.
- D2 "closed shape set does not change" — held (a marked shape fails `shapeRegistration`'s outside-Shapes refusal).
- Constraint: one-repository clone writes the warp binding — held (`fabriccore/cloneflow.go:414-415` with `facts.binding()`; SingleRepo branch line 155).
- Constraint: `git push --force origin HEAD` overrides the configured push refspec — held (handler's throwaway run on git 2.53.0 put the commit on `refs/heads/main`).
- Constraint: every hubforge clone pushes its board after CloneAndWire — held (`hub.go:389`).
- Constraint: tier 2 run covers tiers 0 and 1 — held (`gate.yaml` tier2 `LYM_TEST_TIER: 0-2`, `covers: [0, 1]`).
- D3 "CloneSecond from a build function fails" — held (`hub.go:346-348` TempDir + RegisterTeardown; `template.go:354-365` refuse both).
- D3 copy "folds into the first board and pushes … then brings the second hub's board to that pushed tip, so both boards are clean against their upstream" — **broken**.
- D3 "keeping every commit both clones made" — held in content (the amend replaces the tip commit but keeps its tree changes).
- D5 "a copy costs about seven git processes" — held for today's copy; a second-clone copy adds the second board's realign on top, unstated.
- D7 "a measured time shows the run reached the tests instead of Go's test cache" — **broken**.
- D7 / Open risks "the before run of each part's merge base keeps a part's fall its own" — **broken** under a catch-up.
- D8 rationale "moving a per-test pair add into one build function removes more sites than it adds" — **broken** for `internal/fabricengine`.

**Findings**

1. MEDIUM — design — D3, second-clone copy step.
   `CopyRegistered` folds the relocated binding with `git commit --amend` + `push --force` (`template.go:478-479`); the amended commit X′ replaces tip X rather than descending from it. The second hub's board still has X as HEAD and as its packed tracking ref, and relocation rewrote its `.lym-warp` working file, so that checkout is dirty against X. "Brings the second hub's board to that pushed tip" therefore cannot be a fast-forward or a plain pull: a pull meets a diverged branch plus a dirty tree, and `Bolt.Pull` would replay X as a local commit. Fix: D3 names the step as a hard reset of the second board to the fetched X′ and states that the second board's binding file then matches X′. Evidence: `internal/hubforge/template.go:467-480`, `relocateHub` 541-619. (Reasoned from git's amend semantics; the guard refused a throwaway amend experiment.)

2. LOW — consistency — D2 first paragraph.
   The record says the one-repository mark "is part of the shape's name, which keys the template slot". A registration's slot is keyed by `Registration.Key` (`template.go:139`, `slotFor`); the shape name keys only `shapeRegistrations` for the closed set (`template.go:85-91`, 98). Two registrations differing only in the mark — or only in D3's second clone — are kept apart solely because their authors pick different Keys, and a shared Key fails at `template.go:146-147`. Fix: state that Key separates registrations and the shape name only labels failures.

3. MEDIUM — design — D7 measurement mechanism.
   Tier 2 runs `go test` with `-count=1` (`gateslot/doc.go:59`), so Go's test cache never replays a cost line at tier 2. What skips a run over an unchanged tree is the gate's own carry of an earlier green pass, defeated by `lym gate test --no-carry`, which the study's method used (`docs/research/test-git-call-sources.md` method block). The record names the wrong cache and an "uncached" run with no flag that makes it so; a carried before-run on the merge base writes no new `latest` entry and the prescribed command has no way to force one. Fix: name `--no-carry` (and `--host` if it matters) in the command; keep the `measured` time check as the proof.

4. MEDIUM — design — D7 + Open risks, attribution of each part's fall.
   The before run is on the part's original merge base; the after run is on "the part's final tree". If the part's run catches up onto a parent where `git-lookups-in-process` has landed, the final tree contains that landing and the fall includes the lookups saving, so the bound "keeps a part's fall its own" fails. Fix: take the before run on the same parent base the after tree sits on (re-run it after any catch-up), or state the part takes no catch-up before its after run. Evidence: decision-record D7 before/after definitions and the Open risks line.

5. MEDIUM — design — D8 rationale and feasibility for `internal/fabricengine`.
   The package's test files already hold about 66 builder call sites (grep of `hubforge.`/`gitkit.` calls), equal to `builderCallCap = 66` (`builderbudget_test.go:18`). Its pair adds already sit in one helper (`addBroadPairWith`, `broadrig_test.go:120-128`) and its copies in `newBroadHub`, so moving tests onto registrations removes no per-test site, while each registration's Build calling `hubforge.AddPairWith` adds one and any new `CopyRegistered` call adds one; the count rises from the cap and D8 forbids raising it. Fix: D8 states how part 1 stays at or under the cap in this package (e.g. one generic copy helper and pairs only via `Base`), or records the cap trade-off as a decision.

**Tool calls**
- Counted `hubforge.`/`gitkit.` call sites in fabricengine test files and grepped the binding-write action — my context had the cap value but not the current count, nor the one-repo binding-write condition.
- Attempted a throwaway git amend-divergence check — refused by the session guard; nothing ran, no repository created.
- Read `fabriccore/cloneflow.go` 400-418 and listed `.scratch` — to confirm the binding-write condition my context lacked, and that no gitcheck directory of mine existed (only `pushrefspec`).

Throwaway repositories created: none.

```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision that asks for it, and check that every decision is built.

**Per change**

- **C1** — `worktreeseam_integration_test.go:39-45`: the three `NewHub` calls become `CopyHub` calls, and the comment's "built" becomes "copied". This traces to A1 ("move fabriccli's remaining NewHub… calls to copies"). The comment edit is forced by that change.
- **C2** — `reconcile_missingbolt_integration_test.go:42,50`: the two two-repository cases change from `NewHub` to `CopyHub`. This traces to A1.
- **C3** — `hubpull_integration_test.go:55-57,79`: the one-pair template becomes the plain template plus `AddPair(t, h, "task")`. This traces to A1 ("cut the number of distinct template keys"). No other fabriccli test uses `Pairs:`.

**Per decision**

- **G1** (a shared fixture for both packages): A1 overtakes it. A1 narrows the scope to fabriccli's remaining fresh builds, so leaving hubreconcile untouched is consistent with the record. Built by C1–C3 as narrowed.
- **G2** (keep every assertion): no assertion line in the diff changes. Built.
- **G3** (measure each package before and after on the same machine, both numbers in the description): fabriccli has both. hubreconcile has a base figure only; see F1.
- **A1** (move to copies and cut template keys): C1, C2 and C3 build it. The fresh builds that remain have a reason given in the description:
  - the `CloneSecond` calls stand for a second machine;
  - `NewOneRepoHub` stays because no template holds a one-repository hub.
- **A1** (`TestCommand_CloneAndReconcileOverAClonedHub` keeps its own bares): untouched. Built.
- **A1** (four measurement calls): fabriccli has base and after. hubreconcile has no after run (F1).
- **A1** (report and change no code if there is no real gain): the code landed although no package-level gain is shown (F2).
- **A2** (two more fabriccli calls back to back, load beside each): "Change, second run" (load 39–53) and "Base, second run, right after" (load 28–37) are in the description with their loads. The pair does not compare, and the numbers are reported as they stand. Built.

**Findings**

- **F1** — severity LOW, class `scope`, location `_lym/landing/summary.md` (`## Measurements`).
  - A1 requires four measurement calls, including `./internal/hubreconcile` before and after. The description gives hubreconcile's base figure only: "`internal/hubreconcile`, unchanged, took 20.6 s on the base".
  - Evidence: `_lym/discussion/decision-record.md:23` and the summary's last Measurements line.
  - Fix: add the after-change hubreconcile figure, or state that the run was skipped because the package is unchanged.
- **F2** — severity MEDIUM, class `decision`, location `_lym/landing/summary.md` (`## Measurements`).
  - A1 says: "If the measurement shows no real gain, the run reports that and changes no code."
  - The package totals show no gain: change 55.3 s at load 39–53, base 42.6 s at load 28–37. The description says "No package-level gain is claimed", yet the code landed on subtest gains alone (0.54 s against 4.56 s, and 0.73 s against 3.95 s).
  - Whether gains at subtest level count as the "real gain" the record requires is the parent's ruling, not the fixer's.
  - Evidence: `_lym/discussion/decision-record.md:23` and the summary's Measurements tables.
  - Fix: leave the code in place and defer to the parent, which rules whether the subtest gains meet A1's condition.

Tool calls: none. My inherited context already held the record, the diff, the change description and the fabriccli fixture-call grep. I created no throwaway repositories.

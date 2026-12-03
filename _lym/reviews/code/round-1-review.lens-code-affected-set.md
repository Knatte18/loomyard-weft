```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what reads or describes it outside the changed lines and check that it still holds.

**Per change, the set found and whether it is covered:**

1. **Release rule under full autonomy** (`role-autonomy.md` Full autonomy opening and the new section, `board-policy.md` Tasks, `glossary.md` task)
   - `internal/heddleengine/board-policy.md:31-33` (operator approves bundles, with an exception for the orch under autonomy): covered.
   - `board-policy.md:66-70` (research tasks: "A bench, spike or other exploration the operator approves", whose body "states an exact cap on runs"): **not covered**, finding 1.
   - `board-policy.md:50-54` (how a profile is picked): covered, since the new section's profile bullet matches it.
   - `contracts/orchrole/orch-role.md:12-14` (`parent_beam` scope): covered by the new section's "Take only entries whose `parent_beam` is your own worktree".
   - `orch-role.md:40` (release once the operator approves) and `orch-role.md:504-507` (go-ahead rule, with `role-autonomy.md` as the exception): covered.
   - `orch-role.md:386` ("a board note the operator releases"): **not covered**, finding 2.
   - `docs/overview.md:926` (the dobby's triage line asks the orch to bundle bug notes): still true. That passage describes the dobby, not the orch's whole release rule, so it is covered.
   - `.claude/skills/board-policy/SKILL.md:36,43-44` still has the old wording. It is a heddle-rendered copy that git excludes (`.git/info/exclude:14`) and heddle re-renders it, so it is not part of the diff: no finding.
2. **Severe class 2 wording** (`role-autonomy.md:48`): no other file quotes it. Covered.
3. **`[operator] released &lt;slug&gt;:` line** (new section, line 210): `internal/creelengine/slackpost_test.go:22` asserts that prefix, and the prefix is unchanged. Covered.
4. **board-policy Notes bullet "bar the orch's full-autonomy releases under Tasks"** (`board-policy.md:27`): matches the Tasks rule. Covered.
5. **PATTERN and rules**
   - The directive declares no PATTERN changes, so there is nothing to land.
   - `PATTERN-config-key-names`: the diff names no config key.
   - `PATTERN-stencil-ownership` and `PATTERN-heddle-instructions`: the edits sit in the orch role's own file and in heddle's shipped layer, as those entries require. No violation.
6. **Commit message** (964e80c27): no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. Its claims match the diff.

**Findings**

1. **MEDIUM, consistency.** `contracts/orchrole/role-autonomy.md:179-202` releases research notes, but `internal/heddleengine/board-policy.md:66-70` still says otherwise.
   - The new section has the orch promote and release every research note as a `research` darn task, with no operator approval.
   - The board policy still says a bench, spike or exploration runs only when "the operator approves" it, and that its body "states an exact cap on runs: inputs, models, efforts and repeats by number".
   - The diff neither updates that rule nor has the orch check the cap before it releases a research note. A study with an open run count can be released and spend money unbounded.
   - Evidence: `board-policy.md:66-70`, `role-autonomy.md:195,201`.
   - Fix: in the new section, leave a research note whose body states no exact cap on runs, and add the orch's full-autonomy exception to board-policy's research bullet.
2. **LOW, consistency.** `contracts/orchrole/orch-role.md:386` still says a code fix runs "as a board note the operator releases". Under `full` the orch now releases such a note itself, and the diff leaves this line unqualified.
   - Evidence: `orch-role.md:386`, against `role-autonomy.md:146-147`.
   - Fix: say "a board note released as the board's release rules say", or add the full-autonomy exception.

Tool calls:
- A grep of the repo for the changed phrases and the `[operator] released` prefix, to find readers and asserting tests; the context had only the earlier, narrower greps.
- A grep for tests reading these files and for passages claiming only the operator releases or approves, in the orch role files, the heddle docs and `docs/overview.md`; the context lacked `board-policy.md:66` in that light and `orch-role.md:386` in full.

I created no throwaway repositories.

```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the reviewer's proposals that the fixer carried out as written (F1, F4, F5, F6, F7, F8).

1. **MEDIUM — F6 as carried out in D7.** The changed text is "its measured fall plus those named git calls reaches the target" and the matching D7 criterion. The bound still lets a package with no fall at all pass, which is the premise F6 raised.
   - Case: each target is about 40 percent of the package's pair-build column. The named calls are whole per-test fixture builds, at hundreds of git calls per pair build, so a package whose D4-left tests build calls at least equal to its target passes with a fall of 0.
   - `internal/fabricengine` makes this likely now that D3 keeps `squashBoardFlow`'s hubs and second clone per test. Its one-repository helper `newBroadOneRepoHub` (`internal/fabricengine/broadrig_test.go:108`) also stays per test wherever only one test uses a given start hub.
   - The sum puts no bound on the tests that did move. A bound that binds scales the target to what moved, for example a fall of at least 40 percent of the pair-build calls the moved tests had.
2. **MEDIUM — F5 as carried out in D7.** The changed text is "A catch-up of the part's branch onto its parent moves that base, so the part takes the before run again on the new base". No way to run that step is named, and the obvious ways are fenced off.
   - After a catch-up, the part's worktree holds its own change. A before run on the new base needs that base's tree without the change.
   - The run's rules forbid creating another worktree, clone or checkout under `.scratch` (prompt.md line 36) or creating any worktree (line 40). The review-format also treats "a figure that only a build of another commit gives" as something a session cannot produce from its own tree (review-format.md:46-49).
   - The only route left is a commit, a detached switch to the base inside the part's own worktree, then a switch back. D7 names no such step, and I could not verify that the gate accepts a run on a detached HEAD.
3. **LOW — F8 as carried out in D2.** The changed text is "The mark is part of the shape's name, which names the fixture in failures". For a registration the claim is close to empty.
   - A built template's failure name is `registration.Key` (`internal/hubforge/template.go:238`, `hubTemplate{name: registration.Key}`), and every copy and poison failure cites that name.
   - The shape's name reaches a failure only through `shapeRegistration`'s refusal of a shape outside `Shapes` (`template.go:100`), and D2 leaves `Shapes` unchanged. So the mark in the name serves almost nothing, and the sentence says it names the fixture in failures.

F1, F4 and F7: I built no case in which the proposal is wrong. F7's new pin, that origin's `refs/heads/main` stays at the code commit, fails without D2's fold change, because the observed push moves `refs/heads/main`.

Tool calls beyond context:
- A grep of non-test Go sources for `no-carry` and `NoCarry`, to see whether a run without carry still records `package_costs`. My context lacked the gate's cost-recording code. I found no evidence either way, so I raised nothing.

I created no throwaway repositories.

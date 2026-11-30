```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of the part-6 plan's cards. I found 4 defects.

1. **BLOCKING — Card 8 (add flow), the unsupplied-seam refusal.** The `Add` row added to `TestRunRecordVerbs_RefuseAnUnsuppliedSeam` asserts that a refused add records no mutation entry. That cannot hold, because the card places the refusal after the teardown lock.
   - The card keeps `lockPairTeardown` before the flow ("The slug's validation and the pair's teardown lock stay before the flow"). The `FieldSeams` refusal is only the flow's first answer.
   - `lockPairTeardown` appends a `KindFileWritten` entry for the per-slug lock file whenever it creates that file (`internal/fabricengine/teardownlock.go:153-166`). A fresh slug on a hubforge hub always creates it.
   - So the refused add records one entry, and the row's assertion fails. D13 also says the refusal comes "before acting".
   - Fix: run the seam refusal before `lockPairTeardown`, or have the row expect only the lock-file entry.

2. **BLOCKING — Card 2 (workspace builder seam), the new "builder unset" subtest of `TestRegenerateHubWorkspace`.** As written, it removes the echo builder from every sibling subtest.
   - The card makes the parent test sequential and installs the echo builder first, with its restore on `t.Cleanup`. Its subtests stay parallel. The new subtest calls "the echo builder's restore … first".
   - In Go, parallel subtests pause until the parent's body returns and then run together. A sequential subtest runs inline before them. A parallel one runs alongside them.
   - Either way the restore runs before or during the paused siblings, so those that assert a written file run with no builder and fail. The "builder installed" state the siblings need cannot hold.
   - Fix: make that subtest sequential and reinstall the builder after it, or move it to its own sequential top-level test.

3. **BLOCKING — Card 11 (clone flow), teardown on the prime-layout failure.** A failure there no longer tears down the hub, which today's code does.
   - Today `CloneHub` tears the hub down when `lymcwd.Resolve(primeCwd)` fails (`clone.go:721-724`).
   - The card moves that step outside the flow: "`CloneVerdict` returns …; `CloneHub` resolves the prime layout, regenerates the hub workspace file and returns". The teardown is listed only as an answer of `CloneRule` ("A refusal or failure after the hub's creation answers `ActionHubTeardown`").
   - A resolve failure after the flow has ended reaches no teardown and leaves a half-built hub. That breaks D5, and no row reaches the case.
   - Fix: make the prime-layout resolve a field of the flow, read after the binding and shortname writes, so its error answers `ActionHubTeardown`.

4. **MEDIUM — Card 7 (add pre-flight rules), the parent refusals.** The not-found and prime refusals can be pre-empted by read errors, and no engine test reaches them.
   - Today the not-found and prime checks run before the reads `lymcwd.ResolveWorktree`, `HeadRef` and `CurrentSHA` (`addparent.go` `resolveAddParent`). Those reads' errors come only after the two refusals.
   - The card hands `RefuseAddParent` one `AddParentFacts` and says the reads' errors are "returned before the rule as today". If the engine reads everything first, a parent with no worktree at its path hits `ResolveWorktree`'s "resolve the worktree of --parent" error instead of the not-found refusal.
   - The card does not say the reads are skipped once the worktree is absent or is the prime. It also cuts `TestAdd_FromParentPair` to the detached row, so no tier1 row shows a real missing parent reaching the refusal.
   - Fix: state that the reads run only after the not-found and prime facts pass, and keep the missing-parent row in `TestAdd_FromParentPair`.

Tool calls made:
- A grep for `lockPairTeardown`'s recording and for `.vscode` writes in hubforge and testkit, because my context lacked whether a refused add records the lock file.
- A read of `teardownlock.go:152-178`, to confirm that the entry is recorded whenever the lock file is new.

```yaml
lens: forced-edits
outcome: reported
```

I reviewed the plan through the forced-edits lens: what each card's change forces outside the members it names.

**Findings**

1. BLOCKING — Card 3 (merge-rules), `headRefusal` alias. The card makes `headRefusal` a type alias of `webstercore.HeadWording` and says every literal keeps compiling. That is false: an alias of a type in another package can only use its exported fields, and these sites use the unexported fields `resetStep`, `rerun` and `redoMerge`:
   - `internal/websterengine/gitwrap.go:121` (`reportHeadRefusal`, which card 3 lists only under Uses)
   - `internal/websterengine/auditledger.go:86` (`acceptAuditHeadRefusal`, which no card lists)
   - the field reads inside `walkParentMerges` and `parentMergeRefusal` (`gitwrap.go:155`, `:248`)
   
   The fix is to list `internal/websterengine#reportHeadRefusal` and `internal/websterengine#acceptAuditHeadRefusal` under Edit and rewrite their literals and field reads to `HeadWording`'s exported names. The other way is to keep `headRefusal` as the engine's own struct and convert it at the core call.

2. MEDIUM — Card 2 (reset-rules), missing re-sign arrow. The Intent changes `resetRefusal`'s result from `error` to `*webstercore.ResetRefusal`, but `internal/websterengine#resetRefusal` has no arrow. It needs `` -> `func resetRefusal(to ResetTarget, reason, wayForward string) *webstercore.ResetRefusal` ``, or the function keeps returning `error`. There are about 20 call sites in `reset.go` (`:171` … `:457`). A typed-nil `*ResetRefusal` returned through an `error` would read as non-nil there, and the card does not address it.

3. MEDIUM — Cards 18 and 21: three PATTERN backgrounds name tests the cut deletes, and no card lists them.
   - `pattern/PATTERN-run-fsm.md:43` names `TestResetCmd_RecordsTheRunTransitionAtTheNewTip`, which card 18 says card 21 deletes.
   - `pattern/PATTERN-tent-exits.md:75` and `pattern/PATTERN-tent-git-writes.md:171` name `TestResetForTent_MovesOnlyTheOwnBranch` in `internal/webstercli/hostreset_test.go`, which card 18 says card 21 deletes.
   
   Card 21 should list these three files and point each at `TestResetVerbFlow`.

4. MEDIUM — Card 21 (cli-cut), the chdir guard.
   - `cmd/lym#cwdMutationSubjectFiles` (`cmd/lym/cwdmutation_test.go:30`) and its `//lym:watch` line (`:50`) name `internal/webstercli/verbs_test.go` as the chdir-free subject.
   - The new verb-driving files of cards 16–20 (`broadrig_test.go`, `bracketflow_test.go`, `resetflow_test.go`, `wiringflow_test.go`) are not in that set, so the guard stops covering the tests that replace `verbs_test.go`.
   - If `verbs_test.go` is emptied or deleted, the entry goes stale.
   
   No card lists `cmd/lym#cwdMutationSubjectFiles`.

5. LOW — Card 21: a comment goes stale. `cmd/lym#pathRules`'s comment (`cmd/lym/pathrules_test.go:59`) says the proof "lives in the subpath-anchored PersistentPreRunE case in internal/webstercli/verbs_test.go". That is `TestPersistentPreRunE_PlanDirAnchoredAtSubpath`, which card 21 may fold or delete, and no card lists the comment.

6. MEDIUM — Card 15 (engine-cut), the research index. The card updates `docs/research/no-fake-other-modules.md`'s preamble `outcome` but keeps `docs/research/README.md`'s entry as it is. `pattern/PATTERN-research-preamble.md:18` says a change that acts on a study updates the preamble and its index entry in the same change. The index entry at `docs/research/README.md:619-620` repeats the preamble's outcome text. `docs/research/README.md` must move from Uses to Edit, with its outcome line matching the new preamble.

7. LOW — Card 9 (cli-reset-rules). The Intent has the `reset` verb's `RunE` choose the tented mode, but `internal/webstercli#websterCLI.resetCmd`, which holds that `RunE`, is not listed. Either list it under Edit or state that `RunE` stays unchanged and `ChooseResetMode` is called only inside `websterCLI.reset`.

8. LOW — Card 22. Both `Create` heads pin `const builderCallCap = 0` as a placeholder, and the real value is left to the implementer's scan. The literal in the head will not match what lands. Name the head without a value, or name the count the cut card measures.

Every other cited glyph resolves with status found. The rig handle packages fit their files: `websterengine_test` for the engine's rig and `webstercli` for the CLI's.

**Further tool calls**
- `lym quarry resolve` over the cards' Edit and Uses glyphs, twice (the first jq filter printed nothing): to confirm the spellings, which my context had not resolved.
- Combined `quarry resolve` and grep for `headRefusal{` literals and `resetRefusal(` call sites: to find the struct-literal and caller sites the cards' changes force.
- Repository grep for the deleted test names and files outside the two packages, plus `cmd/lym` references: my context held no search beyond the packages themselves.
- Grep of the PATTERN and doc hits, plus reads of `cmd/lym/cwdmutation_test.go:15-48` and `cmd/lym/pathrules_test.go:55-62`: to confirm what each outside reference says.
- Read of the `docs/research/README.md` entry, the preamble of `docs/research/no-fake-other-modules.md` and the rule lines of `pattern/PATTERN-research-preamble.md`: to check card 15's claim that the index entry stays.

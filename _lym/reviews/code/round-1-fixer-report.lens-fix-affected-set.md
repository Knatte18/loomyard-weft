```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, checking that the fix covers every member of each set-premised finding (F1 to F4).

Unchecked findings: none of the set-premised ones. F1, F2, F3 and F4 were each re-searched. F5 is a single sentence, not a set.

no findings

- **F1:** the fragment header, the `stencils.go` doc comment and both `spec.go` doc comments all carry the `tier3` exception. The searches showed no other live description of the reported-failure run.
- **F2:** the branch diff of `*_test.go` against `main` now changes only the two `gatedNoGateStep` constants, so no new prose pin remains.
- **F3:** both definitions of `gatedNoGateStep` hold the prefix, and no live site still has "beyond step 1". The `docs/research` `prompt.md` hit is a captured record.
- **F4:** the fragment has no lower-case "step N" reference left; its remaining "Step 3" mentions mean the template's heading.

Outside my scope, noted only: item 3 of the gated fragment still sends a test the measuring call does not reach through `--tier <its tier>` with no `tier3` carve-out. The fix did not touch that text.

Tool calls:
1. `git grep` for reported-failure wording: failed on a bad pathspec and read nothing. I needed it to find other descriptions of the run (F1).
2. `git diff main...HEAD -- '*_test.go'` plus a grep of test files: my context held only the diff from `50af1ab61`, not from the base (F2).
3. `git grep` for `gatedNoGateStep` and the old line: failed on the same pathspec. I needed it for the repo-wide uses (F3).
4. `git grep` for `step N` and `item N` in `contracts/stencils/darn`: my context lacked the sibling stencils (F4).
5. Rerun of call 3 with `:(exclude)_lym`.
6. Rerun of call 1 with `:(exclude)_lym`.

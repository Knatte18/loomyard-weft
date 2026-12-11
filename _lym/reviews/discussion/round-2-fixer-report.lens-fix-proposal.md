```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 proposal the fixer carried out as proposed, through the fix-proposal lens.

F1, fixed as proposed: I found no concrete case where the proposal is wrong. I checked three things:
- **Reusing D2's copy function for the attempt directory.** Reuse holds per slug. The temp-file cleanup and the report-name exclusion only touch the destination, which is the dobby's own fresh attempt directory, so D4's Bound stays true. The skip list and the mark callback are simply unused there.
- **The leaf-packages constraint.** It matches `pattern/PATTERN-leaf-packages.md` and `internal/friction/leaf_enforcement_test.go`. The package's production imports are only `internal/logger`, `internal/stencil` and `internal/stencilstore`.
- **The run-records bullet.** Naming the function as the writer of both kinds of copy keeps the one-writer line true.

- LOW, in the Constraints' new `PATTERN-leaf-packages` bullet ("the hub friction lock and its polling wait stay in its callers, `battenshed`'s `Land` and the dobby step"): the wording says the dobby step has a polling wait, but it has none. D4 says "The step takes the hub friction directory's lock without waiting; a dobby that does not get it skips the step for that tick." Only `Land` polls (D2). The wording came from the review's fix text. A reader could take it to mean the dobby step waits for the lock. Rewording it as "the lock stays in its callers, and `Land`'s polling wait with it" would fix this.

No throwaway repository created.

Tool calls:
- I read `pattern/PATTERN-leaf-packages.md` lines 90–105 and grepped `internal/friction`'s imports. My context held only the leaf test's allowlist, not the pattern entry or the package's actual imports.

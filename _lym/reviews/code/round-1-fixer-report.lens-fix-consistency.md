```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set (pair.go, the test, dirs.go, summary.md) for agreement with its surroundings.

**Findings**

1. **LOW** — `_lym/landing/summary.md` line 17, "What changes".
   - It says "A fetched build whose probe fails is deleted, and the script goes on as before: the installed server, then the previous one."
   - The F2 fix changed this. With neither an installed nor a previous server, a fetched build that fails its probe on the machine now stops the script with `machine_exit`. A failure that is not on the machine, with neither server, falls through to the final "neither ... passes" stop.
   - The fixer updated the twin sentence under "Design decisions" ("falls back to an installed or previous server ... With neither, a failure on the machine stops the script as before"). Line 17 was left unqualified.
   - Evidence: pair.go:665-670, the `elif [ -x "$server" ] || [ -x "$previous" ]` and `elif [ "$probed" = 2 ]` branches.

2. **LOW** — `docs/gate-farm.md:67-72`, the farmdoc.go:48-55 package doc and the farmssh.go:411-413 help text.
   - They describe the fetch-first order but not the F2 outcomes: the machine-failure stop with no installed server, and the new "could not be put in place" stop.
   - This omits behavior rather than contradicting it, so I rate it LOW.

Nothing else is stale. The F3 header comment (pair.go:700-701), the `startScriptRun` doc comment, the dirs.go comments and the other summary.md edits agree with the code and each other. The new test's `staged` name does not collide with `reset`'s cleanup or `lymdirs.FarmFetchPrefix`.

Throwaway repositories created: none.

Tool calls (3 of 6):
1. `grep` for "start probe" in docs/gate-farm.md and the non-test gatecli files: to find twin messages and docs of the changed stop texts, which my context lacked.
2. `grep` for fetch and fallback wording in docs/gate-farm.md and the gatecli farm files: to find other descriptions of the fetch-first order.
3. `sed` reads of docs/gate-farm.md:64-76, farmdoc.go:44-60 and farmssh.go:408-416: to compare those descriptions with the changed script.

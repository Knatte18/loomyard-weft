```yaml
lens: code-correctness
outcome: reported
```

My lens is code-correctness: I ran each function, branch and error path the diff adds or changes on a concrete input.

**Cases run**

1. `orchReceiver`, listed strand (`hasStrand` true, `listed.Name` = `"tst:b:orch"`): returns the listed name and does no shortname read. Correct. `soleOrchStrand` only picks strands whose name matches orch, so `listed.Name` is never empty.
2. `orchReceiver`, unlisted, prime, shortname `tst`: `FixedStrandName` calls `PrimeName`, which matches the worktree name, so the slug is empty and the name is `"tst:orch"`. Correct, and the same as the old result.
3. `orchReceiver`, unlisted, beam `b`: the slug is `b` and the name is `"tst:b:orch"`. Correct, and it matches `StrandOf` and `orchAgentName`, which share the same prime test as `beamSlug`. `withdrawFirst` withdraws once on that name, and `saveFreshLaunch` passes the same receiver to `withdrawSecond` (`start.go:344`).
4. `orchReceiver`, unlisted, no shortname record: the error comes back before `newCreel`, before any withdraw and before any strand removal, so nothing is left half-done. The way forward is still in the error (`walk.go:79`). The old tail, "then run `lym beam start` again", is gone. That is a wording loss only.
5. `orchReceiver`, unlisted, `PrimeName` fails (git worktree list fails or shows no main entry): the error is returned raw, for example `resolve main worktree: …` or `no main worktree found in "…"`. It has no `orch:` prefix and no way forward, and `relaunchStrand` passes it up unchanged (`start.go:820-823`). The old code had no such path. The state stays consistent because nothing has run yet. A bring-up from a resolved worktree rarely hits this, and other bring-up paths call `PrimeName` the same way. Finding F1.
6. `wireCLI` closure: it captures the `location` parameter. The only assignment of `c.location` in production code is `cli.go:302`, in the same function and with the same value, so the closure and `c.location` cannot drift apart. Correct.
7. The `harness_test.go` stub returns the constant `"tst:orch"`, the prime's name, so the untagged tests that run with no strand listed behave as before. Correct.
8. `TestStart_Refusals`, the row with a name that cannot be formed: with no strands listed, the run reaches `orchReceiver`, the stub's error comes back, and no start, spawn or removal happens. Correct as a seam test. It no longer drives the real `FixedStrandName` refusal; the test-economy check belongs to another lens.
9. `TestOrchInBeam`'s new assertion: `wireCLI` sets the production closure and the test never overrides `fixedOrchStrandName`. With reed listing nothing, the expected calls are `withdraw` from `withdrawFirst`, then `withdraw` and `release` from `withdrawSecond`, all on `tst:b:orch`. The old code would have recorded `tst:orch`, so the assertion fails on the old code. Correct.
10. `filelength_test.go`: the ratchet for `start.go` drops from 1029 to 1017 lines. That is a number only, with no logic to check.

**Findings**

- F1. Severity LOW, class design. Location: `internal/orchroute/walk.go:80-83`, reached through `internal/orchcli/start.go:268`. A new failure path in the unlisted-strand receiver passes `fabricengine.PrimeName`'s error up raw. It has no `orch:` context and no way forward, and the replaced code could not fail this way. Evidence: `walk.go:80-83` returns `err` without wrapping it, `worktreelist.go:114` and `:123` give the raw texts, and `start.go:820-823` passes them up unchanged.

No other correctness defects in the changed code.

**Tool calls**

1. A grep of `internal/orchcli` for `c.location` assignments and for `withdrawSecond` inside `saveFreshLaunch`. My context had neither the reassignment sites nor proof that the second withdraw round gets the same receiver.

I created no throwaway repositories.

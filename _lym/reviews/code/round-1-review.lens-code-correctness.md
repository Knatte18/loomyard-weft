```yaml
lens: code-correctness
outcome: reported
```

Task: check the correctness of every function and branch the diff adds or changes (code-correctness lens).

**Cases run:**

- **`runBuild` (`internal/gatecli/build.go:39-97`):**
  - **Missing `build.dir`, call live:** `cmd.Process` is nil and `ctx.Err()` is nil, so it returns the refusal and `buildDone` stays false. Correct.
  - **`ErrMemoryCap` at start, call live:** it returns `ScopeStartRefusal` and `buildDone` stays false. The data-segment path (`internal/proc/memorycap_linux.go:390-397`) kills the process right after start, so the build did not run, and leaving it undone is right. Correct.
  - **Call cancelled before the shell starts:** `ctx.Err()` is not nil, so it falls through. It sets `buildDone`, writes a failed record and sets `buildFailure`, which is the base behaviour. Correct.
  - **Shell started, exit non-zero or timed out:** it sets `buildDone` and `buildFailure`, so later opted-in tiers report blocked as before. Correct.
  - **Shell started, exit 0:** done, and `ok` is true. Correct.
- **`rerunOnLocalSlots` → `budgetRerun` after a refused build (`farmroute.go:454-458`, `budget.go:267-275`):** the cause becomes a void measurement because `buildFailed` is false, and the call goes on with `buildDone` still false. Correct.
- **`runListed` → `runGreenAware` on the next shared-build tier (`run.go:605`, `652-655`):** `buildFailure` is empty, so the tier is not blocked. It calls `runBuild` again; the refusal returns from the body and the call halts. There is no loop: each tier tries the build at most once, and neither `rerunInSlots` nor `retryTier` builds. Correct.
- **`rerunAfterFarm` with a refused build (`farmroute.go:602-607`):** it reports the refusal and halts, the same as at the base. Correct.
- **`answerHandoff` (`handoff.go:179-186`), with the server's count resolved to `DefaultSlots` when none is named (`cmd/lymfarm/main.go:243`, `254-256`):**
  - `Slots` 0 against a server offering 2: `0 > 2` is false, so it joins. Correct.
  - 1 against 2 joins, 2 against 2 joins, and 3 against 2 drains. Correct.
  - A handoff of another version drains whatever count it names. Correct.
  - A server started with no count offers the resolved default, and a smaller named count joins it. Correct.
  - Two hubs naming 2 and 4 settle on 4 whichever starts first, with no drain loop. Correct.
  - **Mixed versions:** an old exact-match server drains once for a new start, then the new rule holds. It settles after one update. Correct.
- **`offersSlots` (`farmssh.go:327-329`):**
  - Slots 0 is true for any farm, which matches the old behaviour. Correct.
  - A farm offering 4 with the hub at 2 is true, so no start. Correct.
  - A farm offering 2 with the hub at 3 is false, so it starts and the server drains. Correct.
  - A farm reporting 0 with the hub at 3 is false, so it starts, the same as at the base. Correct.
  - A negative count is refused by `gateslot/config.go:493`.
- **`startFarmOverSSH`, explicit start versus background start (`farmssh.go:273`, `416-418`):** the background start depends only on no farm being connected, and `offersSlots` does not touch it. Pair, which sets `evenIfConnected`, always hands off, and the server joins when the hub's count is smaller. Correct.
- **`farmSlotsLine` (`pair.go:227-237`):** it is built after every start outcome that returns, the unreachable case included (`pair.go:266-267`). Slots 0 gives the no-count line, and a count above 0 gives the larger-holds line, both matching `answerHandoff`. Correct.
- **`handOff` notice (`handoff.go:86-87`):** it fires only on `Draining`, which now means another version or more slots, so the wording matches. Correct.

**Findings:** none.

**Tool calls:**
1. Server slot resolution in `internal/farmserve/serve.go` and `cmd/lymfarm/main.go:245-262`, `memorycap_linux.go:380-400` and `pair.go:240-268`: to check whether the server's own count is resolved, when a memory-cap refusal happens relative to the build's start, and pair's start outcomes. My context lacked all three.
2. `DefaultSlots` and `Slots:` in `cmd/lymfarm/main.go`: to confirm that the count a start naming none offers is resolved before the handoff comparison.

I created no throwaway repositories.

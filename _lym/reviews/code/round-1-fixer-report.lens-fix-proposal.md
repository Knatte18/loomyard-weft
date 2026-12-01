```yaml
lens: fix-proposal
outcome: reported
```

Task: apply the fix-proposal lens to the findings fixed as proposed (F1, F4, F5, F6, F7, F8).

1. **LOW, F7.** The changed text is the row `HolderThatIsNoTierRunFreesNow` in `internal/gateslot/chooser_test.go`. The row gives the holder `Started: now.Add(time.Minute)`, a start in the future.
   - The review's proposal was a holder with `Started: now`. That input passes with the `holder.Tier != ""` branch removed, because `expected` is 0 for an empty tier and `remaining` is 0 either way. The proposal as written would not have failed.
   - The fixer made the row fail by using a start that no real holder has, which is a different change from the one proposed. The red-check confirms this: with the branch broken the row gave `LocalFinish:1m40s`, against the wanted 40s.
   - The row is therefore not "fixed as proposed". It should be marked fixed-differently in the fixer-report, naming the future start and why `Started: now` could not fail.
   - The row name says "frees now" but does not say the start is in the future, so a reader may take the artificial start for an oversight. This does not change behaviour.

2. **No findings** for F1, F4, F5, F6 and F8. I tried to build a case where each proposal is wrong:
   - F1: 21 runs at 1000 s and 20 at 10 s make the uncapped and the earliest-20 medians both 1000 s, against 10 s for the latest 20. The red-check with the cap removed failed the row with `LocalFinish:16m40s`.
   - F4: `one-way` was accepted by `lym loom validate-description`.
   - F5: the red-check with the `gate_key` tag set to `yaml:"-"` failed `pool_test.go:206`.
   - F6: the directory listing runs after `Waiters()`, which removes only unheld tickets older than a minute. The fresh crashed ticket therefore stays, so `[2-1-1.lock 2-1-1.yaml]` is deterministic. With the description removal dropped, the test failed with `0-…-1.yaml` and `0-…-2.yaml` left over.
   - F8: the second waiter is cancelled before the blocker is released, so the tie between two equal-priority waiters cannot decide the test. The red-check with a reversed sort failed `priority_test.go:161`.

Tool calls made: none; my context already held every file and result this lens needed.

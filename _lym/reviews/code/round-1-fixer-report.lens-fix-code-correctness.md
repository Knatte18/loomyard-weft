```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens fix-code-correctness).

**MEDIUM**: `carryNudge` and its doc comment (`internal/dobbyengine/nudge.go`), with `nudgeFirst`'s send branch.

`nudge.Place` can name an earlier row visit than the one the nudge was sent at. The result is a false `lym-settle` and a repeat nudge.

- **Cause:** the send stores `Place: stall.Place`. `readRunningStalls` sets `Place` only when a stall first opens (`runstall.go:166-169`) and carries it unchanged afterwards. The idle key is `idle-<row>-<idleSince>` (`runstall.go:183`) and has no history length.
- **Concrete case:** an idle stall opens at `row-X-4`. History grows to 5 on the same row while the agent stays quiet.
  1. At chase time, `nudgeFirst` sends the nudge with `Place` `row-X-4`.
  2. On the next probe tick, `carryNudge` compares that with `row-X-5`. It records a settle, although the run did not move after the nudge, and drops the nudge.
  3. The same unchased stall reaches `nudgeFirst` with `ID == 0` and nudges again.
  4. This repeats on every probe tick while the agent stays quiet.
- **Contradicted text:** the changed comment says the nudge is "kept while the child runs at the row visit it was sent at". `doc.go` and `docs/overview.md` say a settle follows a run that leaves the visit "after the nudge".
- **Origin:** the original commit had the same `Place` assignment, so the fix did not introduce this. It sits in the settle rule the fix rewrote.
- **Possible change:** pass the child's current `stallPlace(child)` from `chaseStall` into `nudgeFirst` and store that as `Place`.
- **Not verified:** I did not run this case, and I did not check how often history grows on one row with no agent activity.

I found nothing else:
- **`nudgeFirst`:** a recorded nudge after a level drop is waited out and reported. A failed reply read still hands on once the wait ends.
- **Changed signatures:** the single callers of `carryNudge`, `chaseStall` and `nudgeFirst` match them, and the first gate run passed.
- **Tests:** the fresh-activity row fails against the old settle-on-stall-gone behaviour. The row-left row failed when the settle on leaving was removed.

Tool calls:
1. `grep` on `runstall.go`: my context did not show how stalls get their `Place`.
2. `Read` of `runstall.go:146-220`: my context did not hold `readRunningStalls`.

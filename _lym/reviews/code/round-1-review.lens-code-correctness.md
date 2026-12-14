```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff's added and changed functions and branches.

**List: each function or branch, the case run, and the result**

- `prkit.SeedRecord`, first write to a path with no file or directory: `WriteJSON` creates the parents (`internal/state/state.go:31`), takes the lock and writes `{number, url}`, so `closed_for_continue` is left out. Correct.
- `prkit.SeedRecord`, rewrite of a record with `ReviewEnded: true`: `EncodeOver` keeps only the keys `Record` does not declare (`internal/state/state.go:92`). `closed_for_continue` is declared (`internal/pullrequest/record.go:46`), so it is written as `true`. Correct.
- `prkit.SeedRecord`, the reverse rewrite from `true` to `false`, a boundary case: omitempty drops the key and `keepUnknown` does not bring the declared key back, so the record does replace the old one, as the doc says. Correct.
- `prkit.SeedRecord`, write failure such as a lock that cannot be taken: the error goes to `t.Fatal` and nothing is swallowed. Correct.
- `RecordSeed` zero value (`Number` 0, `URL` ""): it writes `{"number":0}`. Its reader sees found with `AwaitsWord` true and no URL. That is the real writer's behaviour, and the test never passes a zero value. Correct.
- `seedRun(... loomshed.NamePRReview, shedengine.Yield)`: `runRow` seeds the child status and drives one Yield row. The child stays running with `CurrentProducer` set to PR-Review. `readPullRequest` gets past its row gate, reads the seeded path, finds `AwaitsWord` true and returns #7. The PR item in `inbox.go:117` renders "pull request #7 waits for your word at PR-Review" with its URL. Correct.
- `seedRun` on a board entry with an empty `Handle`: it returns the slug and the pair, the same as before the split. Correct.
- `seedHaltedRun` after the split: the autonomy level is still set before the run is seeded. `seedRun` runs Run-Shed Yield and then Code-Review Stuck, then the halt facts are recorded on entry 0 of the child's status. The order and the data are unchanged. Correct.
- `TestListHubs` negative check for the halted run's record (#6): the halted run is in flight and `inbox.go` does not hide a halted run's PR item. Only `readPullRequest`'s `CurrentProducer != NamePRReview` gate keeps "#6" out, so this check catches a broken gate. Correct.
- `TestListHubs` positive check for #7: a wrong record path gives found false, so no item appears and the check fails. It catches a broken path. Correct.
- `TestListHubs` check after the rewrite, which only asserts that "pull request #7" is absent: the second `get` asserts nothing that is present. It would also pass if that render listed no runs at all, for example if hub two's runs failed to read and showed an empty inbox with status 200. It catches a broken `AwaitsWord` filter only as long as the run is still read. This is a weakness, LOW.
- Hubs panel count 1 → 2: halted item plus PR item. Correct.

**Findings**

1. LOW, design, `internal/viewcli/hubs_test.go:52`: the check after the record rewrite asserts only absence. Nothing shows that the second inbox still lists hub two's runs, so a panel that renders no items passes. Evidence: `hubs_test.go` diff lines 51–54, and `inbox.go:95-123`, where items are built only from the runs that were read. Fix: in the same response, also assert that the halted run's item, or its `&lt;b&gt;`name`&lt;/b&gt;`, is still present.

Tool calls:
- `state.WriteJSON` and `ReviewEnded`'s JSON tag: needed to see whether the seed's rewrite replaces declared keys or keeps them; the manifest did not cover them.
- `writeJSONUnlocked` and `EncodeOver`: needed to see how a write merges with the file it replaces; the manifest did not cover them.

No throwaway repositories created.

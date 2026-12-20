```yaml
lens: fix-proposal
outcome: reported
```

**Task:** fix-proposal check of the four findings fixed as proposed (F1, F3, F4, F5).

no findings

- **F1:** The new step ran and failed with the dirty read broken, then passed once it was restored. No later step depends on the dirtied `docs/note.md`, since each step starts from `reset`.
- **F3:** `end.shortage != ""` asserts what the never-set field asserted before. `gofmt -l` over both packages printed nothing.
- **F4:** `opening` is written only when `boundary` is set. All three rows that set `opening` also set `boundary`, so the new comment holds.
- **F5:** The bare names repeat the type and `iota`, giving the same values as the literals they replace.

Calls made:
- `gofmt -l` and a `grep` in `counters_test.go`: my context lacked a formatting check and the `TestCounters` run loop.
- Read `counters_test.go` lines 482-527: my context lacked the rows that set `opening` and how the loop uses it.

I created no throwaway repositories.

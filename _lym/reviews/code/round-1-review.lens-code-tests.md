```yaml
lens: code-tests
outcome: reported
```

I reviewed the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **`ContractOf` sorts each rule by the widest right it grants** (write, then execute, then read, then sockets) and adds connect rules to `Connect`. Pinned by `TestContractOf` (`internal/areaengine/contract_test.go:15-49`), which compares against literal lists. The expected values are not recomputed through the code under test.
2. **The host-exit table lists every served verb except `attach-scope`, once each.** Pinned by `TestContractOf/HostExitsAreEveryVerbOpenInside` (`contract_test.go:51-70`). A verb added to `servedVerbs` fails it.
3. **The session contract comes from the same `SessionRuleset` the session verb applies.** No test drives `describeSession`. The existing `area show` test, `TestArea` (`internal/areacli/area_test.go:750-768`), checks only `rules`. The contract is output a person reads and no code reads it back, so this gap is no finding.
4. **`show` reads nothing under the hub root and follows no link there.** The new doc lines in `internal/areacli/doc.go` claim this. None: no test would fail if `show` read a file under the hub through a link, and the `describeSession` it calls now does exactly that (handler's defect).

**Findings**

- **MEDIUM, design, `internal/areacli/show.go` `describeSession`:** no test would catch the host-side `area show` reading under the hub root through a link. This is the area's host/inside boundary: a process inside could plant a link or a FIFO at `<task>-weft/.lym-anchor`. Evidence:
  - `show.go:186` calls `lymcwd.NamedWorktree`, which reads with `os.ReadFile` (`internal/lymcwd/lymcwd.go:101-102`, `anchor.go:182-183`).
  - `TestArea` (`area_test.go:756`) runs `area show` with no `--task` and no planted link.
  - The fix itself is the handler's. This finding is only about the missing test.
- **LOW, consistency, `internal/areaengine/contract_test.go:15`:** `TestContractOf` is a new top-level test that rebuilds `TestRuleset`'s exact fixture (the same `areaengine.File` literal and `geometryOfHub()`). It could be a subtest of `TestRuleset` over the `got` that test already computes. Evidence: `ruleset_test.go:56-62` and `:96` against `contract_test.go:19-26`.

Tool calls:
1. Grepped areacli's tests for `show`/`contract` coverage and read `TestRuleset`'s body (`ruleset_test.go:56-118`). My context held only `geometryOfHub` and the test's opening lines, not its fixture or its `area show` callers.

I created no throwaway repositories.

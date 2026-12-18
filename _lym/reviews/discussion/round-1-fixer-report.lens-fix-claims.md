```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens. I checked that every sentence the fix added or rewrote in the decision record holds against the code at HEAD.

**Findings**

1. MEDIUM — D8 rationale, "in `internal/fabricengine` the pair adds and copies already sit in one helper each".
   - The pair adds do sit in one helper, but the copies do not.
   - Besides `newBroadHub` (`internal/fabricengine/broadrig_test.go:104`), `internal/fabricengine/broadreconcile_test.go:349` calls `hubforge.CopyHub(t, hubforge.Shape{Anchor: anchor})` directly.
   - So the fact as stated is false, though its conclusion still holds: registrations add call sites. This claim came from the reviewer's F9 fix.
   - The next clause, "the part routes every copy through one package helper", then needs that second site folded in too, and D8 does not name it.

2. MEDIUM — D6 rationale, "makes a four-package change, which the support log rejects as too large to review as one".
   - The support log rejects only "One run over all seven packages" as "too large to review as one change". It says nothing of a four-package change.
   - So the rationale cites a rejection the support log does not hold.

**Claims checked that hold**
- D3's five second-clone sites and their line numbers, including `squashBoardFlow`'s callers at `broadsquash_test.go` lines 36 and 39. No other `CloneSecond` call exists in the seven packages; the other hits are in out-of-scope packages.
- D2: the slot is keyed by `Registration.Key` (`template.go:139`).
- D7: `--no-carry` exists on `lym gate test` ("run every tier of the call even where its last green run covers the unchanged tree").
- The Constraint's observed push result: `.scratch/pushrefspec/origin.git` holds only `refs/heads/main board-amended`.
- The D1, D2 criterion's `refs/heads/main`: `main` is the template's code branch (`internal/hubforge/hub.go:194`, `:307`).
- D6: parts 2 and 3 each move two packages.

**Not verified:** D7 says a `measured` time shows the gate ran the tests rather than carrying an earlier pass. `lym gate report --help` does not describe a `measured` field, so I could not confirm this. I raise no finding on it.

I created no throwaway repository.

**Tool calls**
- grep of the `hubforge` builder calls in `internal/fabricengine/*_test.go`: my context held only `broadrig_test.go`'s helpers, not every site in the package.
- `lym gate test --help` and `lym gate report --help`: my context did not show whether `--no-carry` exists or what `package_costs` reports.

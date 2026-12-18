```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set, covering sibling docs and each finding's set.

**Sets left unchecked:** none.

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md` against the F5 change to `PATTERN.md`.
   - The description still says: "The `costkit`, `testcost` and `testkit` docs, and the test-speed pattern and its `PATTERN.md` entry, now name the two kits and what stays uncounted."
   - F5 restored the `PATTERN-test-speed` entry to its merge-base text, so `PATTERN.md` no longer names either kit. A `grep` for `execkit|pollkit` finds no hit in it.
   - The clause "and its `PATTERN.md` entry" is now false. An edit there needs `lym loom validate-description` afterwards.
2. **LOW**: `pattern/PATTERN-test-speed.md`, the two lines F3 rewrote (line 123, "No `gitexec` run function…", and line 416, "or one that references `internal/testkit/lymbin`…").
   - Both lines now exceed the 120-character limit of the prose line-break rule.
   - Line 123 can break before "and no `exec.Command`…". Line 416 can break before "or a command of the program `go`…".

The other sets agree with the change:
- **F1:** the `PATTERN.md` isolation entry lists no kit exemptions, so it needs no edit.
- **F3:** the `tierpurity_test.go` header and the comments in `spawnscan.go` match.
- **F4:** `doc.go`, `execkit.go` and the test-speed bullet agree. The `costkit.go` doc states no universal rule that the exception would contradict.
- **F6:** the other `cmd = execkit.Command` site builds only once.

Tool calls, each for something my context lacked:
- `cat _lym/landing/summary.md`: the change description, which I had not seen.
- `grep` for `execkit|pollkit` in docs: every doc site naming the kits, for the F3 and F4 sets.
- `grep` in `lymnet` and the network patterns: whether the new "network module's tests keep `os/exec`" sentence contradicts a rule there; no contradiction found.
- `grep` for `exec.Command` in comments in `testcover`, `tierlint` and `impactset`: twin lists of the banned forms; no hits.
- `grep` for reassigned `execkit.Command` and for the `PATTERN.md` isolation entry: the F6 and F1 sets.
- `grep` around `fixtureprocesses_integration_linux_test.go:55`: whether that site double-counts; it does not.

I created no throwaway repositories.

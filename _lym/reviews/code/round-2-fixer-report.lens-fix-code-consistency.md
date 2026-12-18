```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Scope: I checked the F8/F9 change set (`lymnet/peerservice/doc.go`, `pattern/PATTERN-peer-join.md`) for twin statements that the edits left stale.

- **F9 bullet:** it agrees with the existing statements of the loopback flags in `lymnet/farmserve/doc.go:21`, `lymnet/farmserve/modes.go:182`, `lymnet/farmserve/modes.go:258` and `lymnet/farmserve/peerservice.go:207`. None of them contradicts it.
- **Twin statements of the bind:** `doc.go:11`, `discovery.go:145` and `PATTERN-peer-join.md:10` still state the bind clause without the loopback exception. The review ruled that the exception goes in the PATTERN file only ("and nothing else"), so this is not a finding.
- **F8:** the new sentences in both files say the same thing, and nothing else in the set states the link and release-push reach.

Throwaway repositories created: none.

Tool calls:
1. `grep` for "no other address", "only on this machine's tailnet" and "test-listen" across `*.md` and `*.go`, excluding `_lym`, `.lym` and `.git`. My context lacked any search for twin statements of the bind clause and the flags.

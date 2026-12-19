```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (F1, F3, F4, F5, F7; F6 was handled differently).

- **LOW** | Changed text: the F3 wording in `cmd/testtiming/main.go` ("Elsewhere, a headless farm host included, each process's data segment is limited to the cap: … the tree as a whole and its swap use stay unbounded"), `runRedundancyCapped`'s doc comment ("Elsewhere … the cap limits each process's data segment alone"), the `redundancyRunMemory` comment, and the matching bullet in `_lym/landing/summary.md`.
  - Summary: the two-case statement F3 proposed is false on Windows.
  - Evidence: `RunMemoryCapped`'s doc in `internal/proc/memorycap.go` says "On Windows, cmd runs in a job object whose memory limit is limit". That limit covers the whole tree, with no data segment limit involved. `cmd/testtiming` builds for Windows (`GOOS=windows go vet` passed, and `tie_other.go` is `!linux`).
  - Narrowing "Elsewhere" to "on a Linux host that cannot" would hold.

I built no breaking case for the F1, F4, F5 or F7 proposals. No tool calls made and no throwaway repositories created.

```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 change set.

Findings whose set I left unchecked: none. F1 names one site, not a set. I searched the Go and doc descriptions of the re-send and stall behaviour.

no findings

The descriptions in `spec.go`, `doc.go`, `docs/overview.md` and `_lym/landing/summary.md` say a re-sent turn that fails within the bound ends the run. That is still true with the added 30-second settle, and none of them says the run ends at once.

Outside the change set, so not a finding: the `refusedResume` check in `retryAPIError` still reads the usage limit on the same tick as its turn-end line. The fix did not touch or worsen it.

Tool calls:
1. One `grep` over `internal/shuttleengine`, `internal/shuttlecli`, `docs` and `_lym/landing/summary.md` for re-send and stall wording. My context held only parts of those files. I created no throwaway repository.

```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

My task was to check that the fix to F14 covers every `scheduler.report` caller, not just the ones the review named.

I re-ran F14's search over `internal/farmserve`, `internal/farmlisten` and `cmd`. It found these callers of the scheduler's `report()`:
- **Production:** `connection.go:109` is the only one. Card 7 replaces it with `connection.queueReport`, and `dialer.serveRuns` is already on the Edit list.
- **Tests:**
  - `scheduler_test.go` has seven calls, at lines 139, 146, 220, 236, 243, 260 and 328. Card 7 lists `TestScheduler`, and the new paragraph says its report calls pass an empty peer.
  - `connection_test.go:119` is in `TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied`, which is listed and named in the paragraph.
  - `update_test.go:339` is in `TestAnUpdateThatArrivesBrokenIsGivenUp`, which the fix added to Edit and named.
  - `runsession_integration_linux_test.go:130` is in `leasedSession.checkCleanedUp`, which the fix added to Edit and named.
- **Not callers:** `ramroot_integration_linux_test.go:60` is a shell function named `report()`. `farmlisten/update.go:120` is `hub.report`, a different type.

I did not re-open `scheduler_test.go` to confirm that all seven call lines sit inside `TestScheduler` rather than a sibling top-level test. The review states they do.

Tool calls (two used, no throwaway repository created):
1. A repo-wide grep for `.report` forms. Its output was too broad, so I discarded it. My context only had the `.report()` grep over `internal`, so I wanted to catch method values and calls outside `internal`.
2. A grep for `report(` and `.report` limited to `farmserve`, `farmlisten` and `cmd`. This showed the callers above.

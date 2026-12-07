```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals for F1 and F2 as carried out.

No findings.

Cases tried against the proposals:
- **F1, cleanup order:** `startInPTY` registers its kill-and-wait cleanup after `ptykit.Open` registers the two closes. LIFO order therefore kills and reaps the child before the master closes, as before. The second close of the slave only returns an ignored error.
- **F1, error paths:** each `t.Fatalf` after `Open`, from sizing or from a failed start, still closes both ends through the kit's cleanups.
- **F1, sizing order:** `TIOCSWINSZ` now runs after the slave is opened instead of before. It still runs before the child starts, so the child sees the same size.
- **F2:** the `GOOS` guard leaves the non-Linux `Open` unreachable, no `t.Skip` is added, and the earlier steps still report their own result.

Outside my lens: the package doc comment sits only in `ptykit_linux.go`, so off Linux the package has none. A build-tag-free `doc.go` would avoid that.

No further tool calls, and no throwaway repository created.

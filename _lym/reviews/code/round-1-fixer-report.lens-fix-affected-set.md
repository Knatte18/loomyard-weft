```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran F1's search for texts that still say every recorded hub is read, and found no findings.

I grepped the non-test Go files in `internal/shuttleengine/claudeengine` for "every hub", "per-hub", "hub record names" and similar wording. The sites that matched:

- **Updated or already covering the area case:**
  - `machineusage.go:3` (file header)
  - `machineusage.go:17-18` (`accountUsage` doc)
  - `machineusage.go:103-104` (`knownHubAccountDirs` doc)
  - `machineusage.go:119-120` (`recordedHubAccountDirs` doc)
  - `doc.go:91-96` (package doc): lines 93-94 already say inside an area only the own account directory is read.
- **Not about which hubs are read:**
  - `machineusage.go:20` says "every such hub's per-hub block". "Such" refers back to the hubs of line 17, which line 18 qualifies for areas.
  - `doc.go:43`, `doc.go:88`, `doc.go:194`, `accountswitch.go:20`, `accountverbs.go:148`, `pacing.go:32` and `pacing.go:113` concern registry sharing, who writes the records, or per-hub settings. None of them is about reading usage records.
  - `accountstore.go:41` describes only the marker for a taken per-hub reading.

The fix covers the whole set.

Tool calls (2):
1. `grep` over the package's non-test Go files: to find every text that makes the "every hub is read" claim, which the review named only two sites of.
2. `Read` of `doc.go` lines 84-103: the package doc's usage paragraph was not in my context, and I needed to know whether it still overstated.

No throwaway repository was created.

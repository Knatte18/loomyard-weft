---
round: 2
focus:
  - "internal/dobbyengine/listing.go and internal/battencli/dobbyreads.go (DobbyViewReader.Read and .runs): settle whether the listing record the view reader draws is always written by the dobby process that is live now, so a restarted dobby, a held adopt, a standing anchor move or an older binary never shows another process's runs and verdicts."
  - "internal/battencli/dobbyreads.go (readDobbyRuns, dobbyRunViews and the `acts != nil` guard): settle whether the read-only path starts no pair pusher and settles no code tip, and whether a test would fail if it did."
  - "internal/battencli/dobbyreads.go#dobbyRunViews: settle whether the verdict a listed run carries for a code-tip wait reflects the code tip settled in the same listing."
  - "internal/battencli/dobbyruns_integration_test.go and internal/dobbyengine/passes_test.go: settle whether the reader's driver-lock re-probe, its not-live and missing or undecodable record fallbacks, and recordListing's write-only-when-changed skip and retry after a failed write are each pinned by a test that would fail if the behavior went."
  - "internal/dobbyengine/doc.go passes list: settle whether each bullet's sentences still belong to the bullet they sit under."
  - "pattern/PATTERN-lym-files.md: settle whether its list of `.lym` caches names every cache the diff adds."
---

Round 2 reviews the whole range again; the entries above name where round 1 found the gating and open gaps.

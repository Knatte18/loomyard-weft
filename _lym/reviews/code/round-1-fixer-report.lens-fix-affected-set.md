```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

The fix covers every member I found of the sets the findings rest on.

- **F1, readers and writers of the listing record.**
  - The only non-test reader is `internal/battencli/dobbyreads.go:875`, and it now compares PID and StartTicks.
  - The only writer is `recordListing` at `internal/dobbyengine/listing.go:47`, and it now stamps both.
  - Every other `ReadListing` call is in `passes_test.go`, and each uses the new `Listing` return. The remaining `ListingPath` hits in `driftengine`, `shuttleparity` and `loomcli/driftwiring.go` are a different, unrelated field.
- **F9, caches listed beside `beam/state.json`.**
  - `pattern/PATTERN-lym-files.md:23` is the only live list that names the dobby's `beam/state.json`, and it now adds `beam/listing.json`.
  - `docs/research/loom/lym-state-map-2026-11-15.md` also names `beam/state.json`, but it is a dated research document. By the rubric's measurement-report exception, going stale is expected there, so I don't count it as a finding.

I did not check F2, F3 and F6 through F8 (test or behaviour gaps with no set premise), or F4 and F5 (a single site and a trailer).

Tool calls:
1. `grep` for `ReadListing`, `dobbyengine.Listing`, `ListingPath` and `listing.json` across Go, markdown and YAML files. My context did not show readers or writers outside the files I had read.
2. `grep` for `beam/state.json` across Go and markdown files. My context did not show every list of `.lym` caches.

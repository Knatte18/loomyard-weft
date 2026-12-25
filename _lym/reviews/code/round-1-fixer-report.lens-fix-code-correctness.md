```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** correctness check of the code the fix changed (fix-code-correctness lens).

- **LOW**, `internal/beamcli/dobbycutoff.go` `beamShuttle`: a beam whose shuttle runner fails to build once is never retried.
  - Input: beam `bm-x` is driven and its shuttle config does not load on the first probe.
  - `beamShuttle` caches a `runnerAgentShuttle` for the slug, and that type's `sync.Once` keeps `s.err`.
  - Every later probe reports the same error, even after the config is fixed, and `bm-x`'s cut-off starts stay unfound until the dobby restarts.
  - The dobby's own shuttle already behaves this way, and other worktrees are still listed. The fix is to drop from `c.beams` a shuttle whose `err` is set.

I found nothing else. I traced these cases by reading the code and ran no tests of my own:

- **`CutOffStarts`:** a probe failure on one run directory, `ErrNoSession` and a failed reed status each return the right runs and errors.
- **Terminal records with a standing strand:** they are listed, and `StopStrand` removes the strand without rewriting the outcome.
- **`recordStartFinished` failing:** the start is not launched again, on the resume path too.
- **`StopStrand` on the new adapter:** `cutOffStartStep` only passes it GUIDs from the latest listing, so the map lookup cannot return nil.
- **New test cases:** the parent's runs showed the F1 assertions and the sampler row failing with their fixes removed.

No further tool calls, and no throwaway repositories.

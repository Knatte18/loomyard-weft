---
verdict: APPROVED
findings:
  - id: F1
    carries: F5
    severity: LOW
    class: design
    location: internal/beamcli/dobbydeps.go:610
    summary: Only landings whose parent is the prime mark a trim due, since the Landings seam reads battencli.DobbyLandings over the prime's own geometry; a landing batch into a beam on the same machine never sets CacheTrim.LandedSince, though its builds fill the same machine-wide cache, and the parent ruled marking those landings in scope.
    fix: "Mark a landing since the last trim from every beam on this machine. In internal/dobbyengine/tidy.go countLandings, the mark is set from the fresh slugs of Deps.Landings, which on the prime reads only runs whose parent is the prime. Add a seam the prime's dobby reads for the mark alone, wired in internal/beamcli/dobbydeps.go next to Landings at line 610 for the prime (geom.Slug == \"\"), that reports landings on this machine's names under any parent, and set s.CacheTrim.LandedSince from it in countLandings; keep the landing count, the tidy list and the description records fed by Landings alone. Then state in the build cache trim bullets of internal/dobbyengine/doc.go and in docs/overview.md that a landing into any beam on the machine counts. Unverified: whether battencli exposes a read of landings across every parent; DobbyLandings at internal/battencli/dobbyreads.go:606 reads the runs of one geometry's parents only, so the fixer must find or add that read, for example by calling DobbyLandings once per beam geometry the hub lists."
prior:
  - id: F1
    status: resolved
    answer: loop.go guards CheckBinary on d.teardown == nil && d.cacheTrim == nil, and the trimBuildCache doc and the doc.go bullet say the binary check waits for a trim in flight.
  - id: F2
    status: resolved
    answer: hubCacheTrim returns the bare error when report.Dir is empty, so a locate failure no longer reports a trim of an empty path.
  - id: F3
    status: resolved
    answer: The tick doc and the doc.go bullet now say the trim runs after the landing count whatever hold stands and that a tick an earlier step failed skips it, which matches the early returns in tick before the stepFailed call.
  - id: F4
    status: resolved
    answer: docs/overview.md names the trim in the internal/dobbyengine/ tree line, the internal/buildcache/ line and the beam paragraph's list of the prime dobby's duties.
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: The summary's Blast radius line reads gate.
---

### [LOW] Beam landings never mark a build cache trim due

**Location:** `internal/beamcli/dobbydeps.go:610`

**Issue:**
The prime's `Landings` seam reads `battencli.DobbyLandings` over the prime's own geometry, which counts only runs whose parent is the prime.
`countLandings` in `internal/dobbyengine/tidy.go` sets `CacheTrim.LandedSince` from those slugs alone, so a landing batch into a beam on the same machine never makes the six-hour trim due; only the daily trim covers it.
The parent ruled this in scope, and the code is unchanged since round 1, so the finding carries as fixer work.

## Rejected

- The binary check now waits until the trim's outcome is read, not until the trim ends.
  `d.cacheTrim` stays set after the goroutine has sent its outcome until a tick reaches `trimBuildCache`,
  so a run of ticks that fail before the landing count holds the re-exec onto a changed binary for as long as they keep failing.
  The leftover teardown already behaves this way, since `tearDownLeftovers` drains it only under scheduling after `drivePasses`, and `lym beam stop` with `lym beam start` remains the way out.
  It is not BLOCKING, and this incremental round raises new findings only at BLOCKING, so it stays here for the parent to weigh.
  A fix would test whether the trim is still running, for example `len(d.cacheTrim) == 0` on the buffered channel, rather than whether its outcome was read.
- `hubCacheTrim` error paths: a gate-config read failure, a locate failure and a trim failure each report what happened.
  A README refusal reads `removed 0 entries, 0 MB, from <dir>; build cache trim: <dir> holds no README ...`, which is accurate.
- Blast radius: the cache is the machine-wide `GOCACHE`, so a removal racing a build can also fail builds outside the gate, such as an agent's compile check.
  Such a build passes when run again, as buildcache's package doc says, and round 1 settled on `gate`. `two-way` holds: the trim removes only rebuildable cache entries, and an older binary ignores the new `cache_trim` key in the dobby state record.
- The farm check the goal asks for is borne out: `internal/farmserve/golang.go` puts `GOCACHE` in the RAM root, and `internal/farmserve/trim.go` trims that root.

`go vet` of both changed packages is clean, and `lym gate test ./internal/dobbyengine` passed at tier0.

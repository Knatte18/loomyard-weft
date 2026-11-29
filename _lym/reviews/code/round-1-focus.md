---
round: 1
focus:
  - "Log readers against the shorter bound: find every reader of a gate run's `.log` or of a record's log path (gate report, red-first, card-verify, loom and webster consumers, specs, stencils, help text) and settle whether each still works when the log is gone and its record remains, or when the 4 GiB cap removes a log soon after its run."
  - "Run log sweep (`internal/gateslot/runlog.go`): settle the age and size-cap edges, behaviour under concurrent writers and sweepers, leftover files in the run directory that are neither `.json` nor `.log`, and whether the returned path list stays truthful for a dry run and for an apply with failed removals."
  - "Go cache layout (`internal/buildcache/buildcache.go`): check against the installed toolchain's `cmd/go/internal/cache` source which kinds of entry the cache holds (including any directory-shaped ones), how and when use refreshes mtime, and whether the trim covers the unused entries the board entry wants bounded without removing one a running build needs."
  - "Deletion safety and failure paths of the trim: settle what `go env GOCACHE` can return (`off`, empty, a value that differs by environment, cwd or the gate's own settings), whether the cache located is the one gate builds write, and what the segment reports when locating, listing or removing fails."
  - "`lym cleanup` wiring (`internal/cleanupcli`): settle whether a failure in one half of the `logs` segment hides or skips the other, whether the hub paths and gate config resolve the same from the prime and from a beam, how long the `buildcache` walk runs and whether the context stops it, and whether help, package docs and `docs/` describe every bound."
  - "Test isolation: settle whether any test in any package that reaches `lym cleanup` or `buildcache.Trim` can touch the operator's real build cache or hub, and whether new behaviour (the logs segment's error path, the buildcache segment under the `go` scoper) has coverage."
  - "The board entry asks why the gates write so much new cache per day: read the change description's sampling figures and conclusions against what the diff and its figures bear out, including quoted sizes and the cause attributed to the untrimmed share."
  - "Read `_lym/landing/summary.md` against the rubric's rules on tooling names, merge danger (door and blast radius, given what is deleted and who shares the Go build cache) and claims of agreement or improvement."
  - "Repository rules: check the new package and the changed code against the constraints document (`PATTERN.md`, `pattern/`), including rules on process spawning, logging, test tiers, testmain setup and language-specific behaviour keyed by scoper."
---

Seed focus for round 1, drawn from the board entry, the change description and the diff over the review range.
No finding has been judged; each entry is a question to settle.

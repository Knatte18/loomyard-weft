---
round: 2
focus:
  - "Scoper names: how do internal/buildcache/buildcache.go (the trims table), internal/gateslot/config.go (the red-first mode and the validation) and internal/gatecli/tiers.go spell the scoper values, and does that meet PATTERN-code-conventions?"
  - "internal/buildcache trim behaviour: what happens with no go command on PATH, with GOCACHE=off, with an entry used within MaxUnused whose mtime lags its use, with directory-shaped -d entries (removal and byte count), and with a failed removal or unlistable subdirectory; does each have a test that can fail, and do the package, Trim and MaxUnused docs match?"
  - "internal/gateslot/runlog.go sweepRunLog and SweepRunLog: what does an apply return when a removal or a listing fails, what does the lym cleanup logs segment in internal/cleanupcli/segments.go print from it, and do the tests in internal/gateslot/runlog_test.go cover those paths and the size cap's equality edge without depending on permission bits that do not bind for the test user?"
  - "internal/cleanupcli: can the buildcache skip assertion in cleanup_integration_test.go fail, and does the Long help in cli.go describe each segment readably?"
  - "_lym/landing/summary.md: do the Merge danger door and blast radius cover what the diff can delete (log removal on every gate run record write, trimming of the machine-wide Go build cache), do its claims match the diff, and does any sentence name the tooling or another task?"
---

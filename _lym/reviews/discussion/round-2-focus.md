---
round: 2
exclude_lenses: []
focus:
  - "In _lym/discussion/decision-record.md, do the npm-lock and vitest decisions (D10, D13, D14) rest on observed results or on a stated parent answer? Check offline `npm ci` over a content-only cache, an absent foreign-platform optional tarball, the lock's `os`/`cpu`/`libc` fields, and vitest's JUnit record of a test file that fails to load."
  - "Walk a fresh TypeScript task worktree through the gate, locally and on the farm: what installs `node_modules`, does it keep the farm's no-scripts bound, and what does a kept build tree then store?"
  - "Walk an npm dependency from lock entry to farm cache: which entries are read at every `node_modules/` depth, how `farmwire.Dependency` and `DependencyLayout.heldFiles` name the sha512 tarball and its held marker, and what creates the run's cache directory and link."
  - "For vitest red-first and narrowed runs, which cases read falsely red, unjudged or failed: helpers under test directories, a vitest root other than the tier `dir`, nested tsconfig aliases, and a narrowed share matching no test file? Is each decided or bounded?"
  - "Does any counter-specific or C#-specific branch stay in language-neutral code: farm placement facts in `internal/farmcore` set from `internal/gatecli/farmroute.go`, and the `ParseMintedCSharpID` calls in `internal/planparser/targetdirs.go` and `internal/planglyph/resign.go`?"
---

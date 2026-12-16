# gatecli: read a root-relative test target in a tier's subdirectory

`lym gate test ./services/api`, on a tier with `dir: services/api`, ran no test.
The tier's command ran in `services/api` with the path as typed, and setup failed on `services/api/services/api: directory not found`.

Without `-C`, an explicit target that names nothing in the tier's `dir` is now read from the worktree root.
When the path exists there and lies inside that `dir`, the run gets it relative to the `dir`, so `./services/api` becomes `.`.
A line on stderr names the typed path and the path it was read as, with the tier, or `the marked scope` when that selection did the reading.

Design decisions:

- A path that exists in the tier's `dir` wins over the same path from the worktree root, so calls that worked before are unchanged.
- With `-C`, targets still go in as typed, since the caller named the directory they are relative to.
- A path outside the tier's `dir`, an absolute path, and a word that names no path also go in as typed.
  A leading `./` and a trailing `/...` are kept, except that `./` is dropped when the result is `.`.
- The rewrite is per run, so one call over tiers with different `dir` values gives each its own relative path.
  The marked-scope selection and the importer widening in `changereach.go` read targets the same way.

`targetpath_test.go` covers the path rules and the marked scope.
`TestGateTest_UnsetDirFollowsTheAnchor` now also runs one root-relative target over a tier in a subdirectory and a tier at the root.
The area-trial research note and its index entry record the fix.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli

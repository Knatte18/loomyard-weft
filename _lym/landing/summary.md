# fabricengine: cut comments to contract and reason, align PATTERN rules

`internal/fabricengine`'s comments now keep a function's contract where its name and signature leave it open,
and a non-obvious reason.
Rule detail that belongs to `internal/fabriccore` is removed from them.
No engine behaviour changes: the engine's Go edits are comments and the `gofmt` realignment that follows from them.

| `internal/fabricengine` Go files | before | after |
| --- | --- | --- |
| total lines | 38,806 | 35,041 |
| lines that are only a `//` comment | 8,526 | 4,759 |
| lines in `doc.go` | 804 | 92 |

## Package documentation

`doc.go` is rewritten to document only the package: what it is, the reader, the runner registry, guards, locks,
the mutation record and the seams.

Text that depended on the old `doc.go` goes with it:

- the `doc.go` entries in the allowlists of `cmd/lym/destructiveguard_test.go` and `cmd/lym/uncontainedwrite_test.go`,
  since the new text needs no exemption;
- the pointer to the package documentation for rationale in `docs/overview.md`;
- the pointer in `pattern/PATTERN-lym-files.md` to what settling `internal/fslink`'s unexecuted Windows path takes.
  The entry still says that path has never been executed.

## PATTERN changes

- `PATTERN-fabric-core`: the entry line and background now state that the engine reads a snapshot field once a phase
  unless it must be reread, and that the runner registry holds one runner per action kind.
  The Tests section now says the engine has broad `tier1` flow tests only,
  with no narrow test of one rule, helper or corner, whether or not a core row covers it.
  A rule's corner is a core row, and a new git effect extends the broad test of its family.
  The old rule deleted an engine test only when a core row covered its rule,
  which let a narrow test be argued back in.
- `PATTERN-fabric-core` also drops its statement that fabric's tests import no module above fabric,
  which is left to `PATTERN-fabric-boundary`.
- `PATTERN-gitrepo-client-boundary`: the entry line and background now state that fabric parses no git output;
  `gitrepo` and `dotgit` do.

## Merge danger

**Door:** two-way
**Blast radius:** fabric

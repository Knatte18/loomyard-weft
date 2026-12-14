# Card 6 — quarry-probe

**Create:**
- `plan:internal/lymrelease#ProbeGroup` -> `const ProbeGroup = "quarry"`
- `plan:internal/lymrelease#ProbeVerb` -> `const ProbeVerb = "probe"`
- `plan:internal/lymrelease#ProbeCommitKey` -> `const ProbeCommitKey = "commit"`
- `plan:internal/quarrycli#newProbeCmd` -> `func newProbeCmd() *cobra.Command`
- `plan:internal/quarrycli#runProbe` -> `func runProbe(out io.Writer) int`
- `plan:internal/quarrycli#TestProbe` -> `func TestProbe(t *testing.T)`

**Edit:**
- `internal/quarrycli#Command`
- `internal/quarrycli#TestCommand_ExactChildSet`
- `pattern/PATTERN-cli-cobra.md`
- `docs/overview.md`

**Extends:**
- `internal/lymrelease/doc.go`

**Intent:** Add `lym quarry probe`, the subcommand an install runs on a new `lym` before it replaces the installed one (D6 step 1, D2).

- The probe carries a small Go source through `//go:embed`, in a file whose name does not end in `.go`, so the package does not compile it.
  It writes the source into a directory made by `lymtemp.MkdirTemp`, removed before it returns, under a `.go` name,
  runs `planglyph.TOC` over it, which parses through quarry's tree-sitter grammars, and compares the symbols of the answer with the table of contents the source declares, held as a literal list in the command.
  A parse error or another table of contents exits non-zero with the cause.
  On a pass it prints `buildvcs.Running().Revision`, the build's commit, under the key `lymrelease.ProbeCommitKey` through `output.Ok`.
- `Command` registers `newProbeCmd` and its `PersistentPreRunE` skips the repository resolution for the probe as it does for the bare group, so the probe runs from any directory.
  The verb's `Use` is `lymrelease.ProbeVerb` and its audience is internal; `lymrelease.ProbeGroup` and `ProbeVerb` are the argv an install runs, declared in `lymrelease` because that package must not import `quarrycli`, whose tree-sitter link it would take on.
  `newProbeCmd` also sets `clihelp.SkipStencilSeedAnnotation` to `clihelp.AnnotationEnabled` in its `Annotations`,
  so the root pre-run's seed pass (`cmd/lym/stencilseed.go`) returns before it resolves a hub.
  A binary probed from a hub's worktree so commits none of its stencils or specs to the board.
- `Command`'s `Long`, which names four read-only queries each answered in quarry's own rendering, names the probe as the one internal verb that answers with an envelope;
  `cli.go`'s file comment names the probe beside the four verbs.
- `TestCommand_ExactChildSet` adds `probe` to its want set, and its comment and `cli_test.go`'s file comment stop saying four verbs.

`pattern/PATTERN-cli-cobra.md`'s quarrycli line names `lymrelease`, `lymtemp` and `buildvcs` beside `planglyph`.
`docs/overview.md`'s quarry paragraph, which lists `lym quarry toc|glyphs|resolve|expand` as the verbs, names the internal probe beside those queries.

The lymrelease package doc names the probe's argv and output.
The verb's own code reads its embedded source and writes a temporary directory, and its annotation keeps the root pre-run's board write off,
so the route lets nothing new through.

`TestProbe`, tier0, runs `lym quarry probe` in process through `clihelp.ExecuteIn` from a directory outside any repository and asserts exit 0 and an envelope carrying the `commit` key.
quarrycli already links tree-sitter for its other tests, so the test adds no link; it adds about one second to a tier0 run.

**ImpactSummary:** Adds one internal verb to the quarry group; `Command` keeps its signature for its one caller in `cmd/lym`, and the four queries behave as before.

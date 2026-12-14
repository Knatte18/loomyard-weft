# Card 5 — machine-release-verbs

**Create:**
- `plan:internal/machinecli#runReleaseKey` -> `func runReleaseKey(out io.Writer, d deps) int`
- `plan:internal/machinecli#runReleaseTrust` -> `func runReleaseTrust(out io.Writer, d deps, machine, key string, clear bool) int`
- `plan:internal/machinecli#TestRelease` -> `func TestRelease(t *testing.T)`

**Edit:**
- `internal/machinecli#deps`
- `internal/machinecli#productionDeps`
- `internal/machinecli#newCommand`
- `internal/machinecli/doc.go`
- `pattern/PATTERN-cli-cobra.md`

**Extends:**
- `docs/overview.md`

**Uses:**
- `internal/lymrelease#Dirs`
- `internal/lymrelease#UserDirs`
- `internal/lymrelease#EnsureKey`
- `internal/lymrelease#ReadPin`
- `internal/lymrelease#WritePin`
- `internal/lymrelease#ClearPin`
- `internal/lymrelease#EncodeKey`
- `internal/lymrelease#ParseKey`

**Intent:** Add `lym machine release key` and `lym machine release trust` (D3).

`newCommand` gains a `release` group, a bare group with no audience, holding two operator-audience verbs:

- `key` creates the machine's release key through `lymrelease.EnsureKey` when it has none and prints its public key through `lymrelease.EncodeKey` under `release` in the envelope.
  It refuses on a machine whose pin names another key than its own (or any key while it holds none),
  naming `lym machine release trust --clear` as the way forward, and creates no key then.
- `trust <machine> <public key>` parses the key and writes the pin through `lymrelease.WritePin`, which replaces an earlier pin and clears the refused serials;
  `trust --clear` removes it through `lymrelease.ClearPin` and refuses positional arguments beside the flag.
  A key that does not parse is refused naming the form `lym machine release key` prints.
- Both refuse inside a tent before any read, through a new `deps` seam `inTent func() bool`, `tenting.Inside` in production,
  with a refusal that says the pin and key are the machine's trust root and gives the way forward: run the verb in a shell outside any agent session.
  The verbs add no route a tent lacked: a tent's start already refuses a write grant to the per-user state directory, and a session outside a tent can already replace `lym`.
- `deps` gains `releaseDirs func() (lymrelease.Dirs, error)`, `lymrelease.UserDirs` in production, so tests work in `t.TempDir()`.

The machine group's `Short` and `Long` name the release verbs, and `cli.go`'s file comment, which names the group's verbs, names `release` too; `doc.go` gains a `# Release` section and names the `release` envelope key.
`pattern/PATTERN-cli-cobra.md`'s package-naming list adds `lymrelease` and `tenting` to what `machinecli` calls.
`docs/overview.md`'s machine verbs paragraph and the `internal/machinecli/` line of its package tree name `lym machine release key` and `lym machine release trust`.

`TestRelease`, tier0, runs the command through `clihelp.ExecuteIn(newCommand(d), …)` over a hand-built `deps`, with rows:
`key` and `trust` each refused in a tent with nothing written; `key` creates a key and prints a key `ParseKey` accepts, and a second call prints the same key;
`key` refused while a pin of another key stands, its error naming `trust --clear`; `trust` writes the pin `ReadPin` returns; `trust --clear` removes it.
It adds about half a second to a tier0 run.

**ImpactSummary:** Adds a verb group and two seams to machinecli's deps; productionDeps fills them and existing hand-built deps in tests leave them nil on paths that never call them.

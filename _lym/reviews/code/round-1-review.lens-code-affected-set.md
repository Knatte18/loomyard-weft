```yaml
lens: code-affected-set
outcome: reported
```

Task: affected-set review (code-affected-set lens) of the farm-language-seam diff.

## Affected set per change

- **Protocol rename** (`Toolchain`, `Dependency`, frame names, JSON keys, `ProtocolVersion` 7): pairing_test field pins, the farmlisten relay/socket/state tests that name protocol 7, farmwire doc and farmserve doc. All covered.
- **`Provision`/`CallerToolchain` replace `CallerGo` and `GoVersion/GoRoot`**: gatecli/farm.go, farmlisten socket.go, farmkit `ListenerOptions`, provision integration test, farmlisten doc. All covered.
- **`WorktreeDependencies`/`DependencySource` replace `WorktreeModules`/`ModuleSource`**: gatecli farmchoice.go and farmattempt.go, the farmmodules integration test wording, farmlisten doc. Covered.
  - Not covered: the gatecli package doc (`internal/gatecli/doc.go:541-546`) and the stale comments at `farmattempt.go:85` and `farmroute.go:240`.
- **Runner flag `-go-dir` → `-toolchain-parent`, `commands` mode argument, test root `go` → `toolchains`**: launch.go, namespace_linux.go and cmd/lymfarm `commandsCommand`/`runAttempt`/`serveOptions` are covered.
  - Not covered: the cmd/lymfarm package doc and its usage message (`cmd/lymfarm/main.go:33-34,46,137`).
- **`lymdirs.FarmGoDir` → `FarmToolchainParent` + `FarmToolchainDirName`**: serve.go defaults and `prepareInstallDirs`, rootprep test, serve_test, farmserve doc. Covered.
  - Not covered: the `Run` doc comment (`internal/farmserve/serve.go:133-134`).
- **Tied-child marker format**: gaterun doc and gatecli doc are both updated, and no other reader of the format was found. Covered.
- **Scheduler busy refusal wording, provision refusal wordings, runner "no go program" wording**: the tests that assert them are updated (connection_test, findtoolchain_test, runner integration), and no other assertions were found. Covered.
- **`sharedDirNames`/trim items per language**: ramroot.go, trim.go, trim_test, farmserve doc. Covered.
- **PATTERN-gate-farm entry text ("modules" → "dependencies")**: PATTERN.md and the pattern background both land the same text, matching the entry text rendered in the constraints list. Covered.
- **PATTERN-code-conventions (no hard-coded language)**: not covered (finding 1).
- **Commit trailers**: no `Pattern-Departure:` trailer in the range, and none is needed for the items above.

## Findings

1. **BLOCKING · design** — `internal/farmlisten/dependencies.go:64-72,253-264`, `internal/farmlisten/provision.go:44-73,168-174`, `internal/farmwire/dependency.go:59-102`, `internal/gatecli/farmroute.go:107-112,205-208`, `internal/farmserve/runner.go:108`.
   - The language seam is a table (`languages`) only in farmserve. The hub side and the wire package choose each language's behaviour by `switch`/`if` on `farmwire.LanguageGo`/`LanguageDotnet` literals, and gatecli does the same on `gateslot.ScoperDotnet`.
   - That breaks PATTERN-code-conventions: "A language is a row in a table keyed by its name ... no code path branches on a language literal outside it. A new language is a new row, never a new branch in the callers." (`pattern/PATTERN-code-conventions.md:19-20`).
   - Adding Python would need new branches in at least five functions, against the board entry's "Python fits later without a redesign".
2. **LOW · consistency** — `cmd/lymfarm/main.go:33-34,46,137`.
   - The package doc still describes `lymfarm commands &lt;run directory&gt; &lt;Go directory&gt;`, a `-go-dir` flag and a test root holding `&lt;dir&gt;/go`.
   - The usage refusal's way forward still says `&lt;Go directory&gt;`.
   - The diff renamed the flag to `-toolchain-parent` (`internal/farmserve/launch.go` diff, line 624 of piece 007), and the test directory constant to `toolchains`, whose parent now holds one directory per language.
3. **LOW · consistency** — `internal/farmserve/serve.go:133-134`.
   - The `Run` doc says it "creates the Go directory" and "removes the staging directories an earlier server left in the Go directory".
   - The diff changed `prepareInstallDirs` and `removeToolchainStaging` to act on each language's toolchain directory (piece 009, lines 54-77; piece 008, lines 242-261).
4. **LOW · consistency** — `internal/gatecli/doc.go:541-546`.
   - The farm-run paragraph still says a farm request names "the module versions of the worktree's go.sum", that files are sent "from this machine's module cache", and that the gate runs `go mod download`.
   - It does not cover .NET packages or the `dotnet restore` way forward for a package the hub's folder lacks.
   - The diff updated this doc only at line 504 (piece 011, line 10), so the paragraph the diff's behaviour change touches is left wrong.
5. **NIT · consistency** — `internal/gatecli/farmattempt.go:85` and `internal/gatecli/farmroute.go:240`.
   - "env is that go command's environment" sits beside the renamed `program` field, which may now be `dotnet`.
   - `rerunOnFarm`'s doc says the rerun "neither resends modules", but those are now dependencies.

Outside this lens: the namespace test's disk assertion is now conditional, and its commit carries no `Loosened-Check:` trailer (commit 62277fbb2). That belongs to the tests lens.

No throwaway repositories created.

Tool calls:
1. grep across the repo for stale names (`lymfarm-go`, "Go directory", `-go-dir`, the marker, the old module/frame keys). The context held only the diff and the files in the manifest.
2. Read of the `cmd/lymfarm/main.go` doc and usage, the `farmserve/serve.go` `Run` doc, the go/vstest mentions in `docs/gate-farm.md`, and the module mentions in the gatecli/farmlisten docs. These are lines outside the diff that the grep pointed to.
3. Read of `gatecli/doc.go:535-552`, `farmattempt.go:80-90` and a specs grep, to confirm the extent of the stale farm-request paragraph and the stale struct comment.
4. grep of `_test.go` files for the changed message strings, to check whether any untouched test still asserts an old wording.

```yaml
lens: code-affected-set
outcome: reported
```

**code-affected-set lens:** what the diff's changes force outside the lines it touches.

**Per change, the set found**

| Change | Set checked | Result |
|---|---|---|
| `peerengine`, `lymrelease`, `farmcore` and the release kit moved | imports, comments, `docs/overview.md`, `PATTERN-cli-cobra`, `PATTERN-leaf-packages`, `PATTERN-lym-files`, `docs/languages.md` | covered; only `docs/research` keeps the old names, as historical records |
| `lymdirs` names deleted or aliased, `lymdirs` now imports `netdirs` | uses of the removed names, leaf-import claims in `pattern/`, `lymdirs` doc, overview | covered |
| `UserDirs` takes the state dir, `Machine.TempDir` added | `netstate` callers, install paths through `gatecli`, `farmownuser` and test kits | covered |
| Module tier check `tiercheck` | `impactset`, `tierlint`, `gatecli` docs, `loomshed` and `loomcli` messages, pattern files, plan spec | two misses (findings 3 and 4) |
| Module tests now live in a nested module | whole runs, explicit targets, computed scope, green record, farm dependencies, red-first | red-first not covered (finding 1) |
| Card scope with `DependentPackages` limited to one module | `cardDependents`, `importersOf` | plan card 17 states this limit, so it is not raised |
| Farm names every module's `go.sum` | `farmlisten`, `farmwire`, `langtable`, `farmdoc` comments, `docs/languages.md` | covered |
| New packages in the tree | `docs/overview.md` | partly covered (finding 2) |
| Declared PATTERN changes | the two `PATTERN.md` lines and their background files | both landed with the declared text |
| `Pattern-Departure:` trailers on cards 5, 14 and 15 | each names `PATTERN-tolerant-records`, which does require `internal/state` | they hold |

**Findings**

1. **MEDIUM, design, `internal/gatecli/redfirst.go:373-375`**: red-first cannot judge a test in the nested module.
   - `goModuleOf` (`gomodule.go:136-150`) returns only the root module from tier0 or tier1.
   - `testTargetsOf` (`redfirst.go:652-662`) spells a `lymnet` test package as `./lymnet/<pkg>`.
   - The run sets `run.dir = c.module.dir`, the root. `scopeInvocations` skips `splitNestedTargets` when `request.dir` is set (`tiers.go`, the `scopeTargets` case).
   - So `go test ./lymnet/<pkg>` runs from the root module, which does not contain that package, and the verdict is unjudged.
   - The tests moved from `internal/` could be judged before this diff.
   - `testreach` has no nested-module handling (a grep for `nested|go\.mod` finds nothing). I did not run this.

2. **NIT, consistency, `docs/overview.md`, the `lymnet/` tree entry**: it lists `farmcore`, `lymrelease` and `peerengine` but not `netdirs` or `spawn`, which lym itself imports.

3. **LOW, consistency, `contracts/specs/loom-plan-spec.md:112`**: it says a test file's tier is the one in the opening `tiergate.Require` call. The diff's own `loomshed/testtier.go` message also accepts `tiercheck.Require`, and the spec was not updated.

4. **NIT, consistency, `pattern/PATTERN-test-isolation.md` and `pattern/PATTERN-test-speed.md`**: two sentences left in place now contradict the new module lines beside them.
   - `PATTERN-test-isolation.md` still says every `TestMain` in a package "calls `tmuxkit.Main`".
   - `PATTERN-test-speed.md` still says `{test_targets}` is read from each test's `tiergate.Require`.

**Tool calls**

1. Grep for removed `lymdirs` names, `go.sum` mentions and `tiergate` recognizers: the manifest had no repo-wide search of pattern files, contracts or comments for these.
2. Grep and read of `gomodule.go` and `failurereport.go`: the manifest did not include `goModuleOf` or its users.
3. Read of `redfirst.go` spans, the `PATTERN-leaf-packages` sections and `DependentPackages` callers: needed to trace red-first one step further.
4. Grep of plan cards 17 to 19 for `DependentPackages` and red-first: the manifest had only the plan overview.

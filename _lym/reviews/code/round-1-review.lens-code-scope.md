```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff (829d6a5aa) to the board entry's goal points, code-scope lens.

**Decisions** (the record holds a Goal only, with no `Added after Discussion` entries)

- **G1:** a call whose whole scope matches no package, because the repository holds none, runs no tier command and passes, with a line saying so.
- **G2:** the call stays red when packages exist and the command fails, or when a named target matches nothing.
- **G3:** a change removing the repository's last package must not pass silently.
- **G4:** check whether the other languages' presets have the same fault.
- **G5:** consider an `inert_paths` default for Go.

**Changes and the decision each traces to**

| Change | Traces to |
|---|---|
| `nocode.go` (`withoutCode`, `lacksCode`, `noCodeLine`), its call in `run.go`, `scope.noCode`, and the `tiers.go` planning | G1 |
| Exclusion of `scopeTargets` and `scopeMarked` in `withoutCode` | G2, partly: see S1 |
| `changeStart` and the `TreeFiles` check of the starting commit | G3 |
| Skip of the shared build under `noCode` | G1 and G4, since the presets' builds sit ahead of the tier |
| `runner_extensions`, `Row.IsCodeFile`, YAML rows, extension validation | G4, and forced by G2: without it a repository of only JavaScript tests would pass |
| Clearing `sc.guards` | Forced by G1: no code means no guard test |
| `gatecli/doc.go`, `docs/overview.md`, `docs/languages.md` | Forced by G1 and G4 |
| New rows in `tiers_test.go` and `langtable_test.go`, new step in `scopes_integration_test.go` | Forced by G1–G4 |
| Go file committed in `test_integration_test.go` | Forced by G1: tier0 would otherwise have nothing to run |

No change is unrequested scope.

**Decisions and the changes that build them**

- **G1:** built.
- **G2:** built for explicit targets and scope `marked`, not for a `--card` scope (S1).
- **G3:** built for a call with a parent branch or `--base`. With no parent branch, an already committed removal passes with a line. `doc.go` declares this bound, and a task's Finalize has a parent, so I raise no finding.
- **G4:** built in code for every row that lists source extensions. The change description says no runner was run on an empty repository, so the check rests on documented exit codes. The entry asks only to "check", so I raise no finding.
- **G5:** considered and declined with a reason in the change description. The table has no Go preset to carry the key. No finding.

**Findings**

**S1 — MEDIUM, class `scope`, `internal/gatecli/nocode.go:20` (`withoutCode`)**

- **Summary:** a Go `--card` call whose card names a package that does not exist now passes with nothing run, although G2 says a named target that matches nothing stays red.
- **Evidence:**
  - `CardPackages` keeps a card's directory when a target names Go source, even if the directory holds no `.go` file (`internal/planparser/targetdirs.go:174-178`).
  - `goPackagesScope` puts those packages in `sc.modules` (`internal/gatecli/scope.go:373-384`).
  - `withoutCode` exempts only `scopeTargets` and `scopeMarked`, so `scopeInvocations` returns none at `internal/gatecli/tiers.go:398`, before it reaches the modules.
- **Case (traced, not run):** in a repository with only a `go.mod`, card 1 is to create `lib/lib.go` and its implementer writes nothing. `lym gate test --gate card --card 1` used to run the tier over `./lib` and fail. It now prints "has nothing to run" and exits 0.
- **Undeclared:** `internal/gatecli/doc.go` says only explicit targets, scope `marked` and commands without targets run as before, so it does not name this difference.
- **Fix:** in `withoutCode`, also return `sc` unchanged when `sc.form == scopeCard && len(sc.modules) > 0`. A docs-only Go card has no modules and already runs nothing. Name the case in the function's comment and in the "A repository with no code" section of `doc.go`.

**Tool calls**

1. Read `scopecards.go`, `cardDependents`, `importersOf`, `tagTiers` and `planparser.CardPackages`: my context lacked how a card's packages are derived when their directory does not exist.

No throwaway repository was created.

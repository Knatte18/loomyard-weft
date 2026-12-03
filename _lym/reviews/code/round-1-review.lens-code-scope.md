```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and to the added entry.

**Per change**

- **C1, protocol in `internal/farmwire`.** Covers `Language`, `Toolchain`, `Dependency`, `ProtocolVersion` 7, the frame renames, `Hello.Toolchains`, the cache-layout helpers, and deleting `module.go`. Traces to G1 and A1, which name the protocol bump.
- **C2, farm-side seam in `internal/farmserve`.** Covers `language.go`, `golang.go`, `dotnet.go`, per-language toolchain provisioning, Hello, staging sweep, trim items, the RAM-root shared dirs, the scheduler's message, `findToolchain` and per-language run settings. Traces to G1, G2 and A1.
- **C3, dependency install in `internal/farmserve/dependencies.go`.** Covers held markers installed last and the exec bit kept past the umask (commit 6418f0d17). Traces to G2 (NuGet cache) and A1.
- **C4, hub toolchain in `internal/farmlisten/provision.go`.** Covers `CallerToolchain`, `dotnetRoot`, and the single-SDK filter in `writeToolchainRoot`. Traces to G2 (provision the SDK the hub names).
- **C5, hub dependencies in `internal/farmlisten/dependencies.go`.** Covers `WorktreeDependencies` (go.sum, `packages.lock.json`, `obj/project.assets.json`, download deps) and `DependencySource` reading the hub's global packages folder. Traces to G2 and G3.
- **C6, gate wiring in `internal/gatecli`.** Covers `farmLanguage` from `gate.scoper`, the toolchain in `runFarmListen`, and `worktreeTree` language/program. Forced by C1, C4 and C5.
- **C7, vstest tiers routed to the farm (`farmroute.go`), TRX tiers excluded.** Traces to G2: a .NET hub's tiers count with vstest, so without this no .NET run reaches a farm.
- **C8, prebuild refused for a non-Go run (`runner.go`).** Forced by C2.
- **C9, renames in `internal/lymdirs`, `cmd/lymfarm` flags and `launch.go` runner flag.** Forced by C2.
- **C10, test kit listener default Go toolchain (`farmkit.ListenerOptions`).** Forced by C1, per commit e3e063418.
- **C11, docs.** Covers `docs/gate-farm.md`, `docs/overview.md`, the three packages' `doc.go`, and the PATTERN.md and PATTERN-gate-farm "modules"→"dependencies" wording. Forced by C1–C7. The `gate.tiers.&lt;tier&gt;.farm: false` line also carries G4 and A1.
- **C12, tied-child marker token in `internal/gaterun/child.go`** (and both `doc.go` paragraphs). Traces to no decision.
- **C13, runner's commands process started without the inherited `LYM_GATE_TEST_PID` (`namespace_linux.go`)**, plus its `TestRunnerMode` assertion. Traces to no decision.
- **C14, update probe retried on ETXTBSY (`update.go` `runProbeUntilStarted`, `probeBusy*` constants).** Includes the `farmserve/doc.go` lines and the `update_test.go` / `update_integration_linux_test.go` changes. Traces to no decision.
- **C15, `writableDiskDir` in `namespace_integration_linux_test.go`.** Traces to no decision.
- **C16, `farmkit.RestartListener` retrying past EADDRINUSE**, used in `TestUpdate`. Traces to no decision.
- **C17, test renames, splits and moves for C1–C5.** Forced.

**Per decision**

- **G1, one language seam with Go and .NET each owning the four parts:** C1, C2, C3, C6. Built on the farm side only; the hub's module-source part is not behind the seam (finding 2).
- **G2, .NET SDK provision, NuGet cache, packages from lock and assets files:** C2, C3, C4, C5, C7. Built.
- **G3, packages come from the hub's cache and the farm never reaches a feed:** C5, plus the `dotnet.go` run settings. Built.
- **G4, a Windows-only tier is marked to run locally:** C11. The existing `gate.tiers.&lt;tier&gt;.farm: false` (`run.tier.NoFarm`, an unchanged context line in `farmroute.go`) is documented for this use. Built.
- **G5, the seam fits Python later without a redesign:** partly built; see finding 2.
- **G6, one darn with profile `solid`:** a process point; nothing in the diff should build it.
- **G7, the warm working tree:** withdrawn by A1. No change builds it, which is correct.
- **A1, the added entry (warm tree split off; protocol bump, seam with Go unchanged, .NET provision, NuGet cache, run env, per-tier `farm: false`):** C1–C11. Delivered, and the warm tree is left out.

**Findings**

1. **MEDIUM, scope.** Location: `internal/gaterun/child.go:29-39`; also `internal/farmserve/namespace_linux.go:189-195`, `internal/farmserve/update.go:43-47` and `update.go:446-474`, `internal/farmserve/namespace_integration_linux_test.go:16-36`, `internal/testkit/farmkit/farmkit.go:125-148`.
   - Summary: five robustness fixes trace to no goal point and no `Added after Discussion` entry. They are the marker token, stripping the inherited marker from the commands process, the ETXTBSY probe retry, the writable-disk test helper and the `RestartListener` bind retry.
   - Each fixes a race that exists without the language seam: a pid repeating across PID namespaces, a forked child holding the binary open, a bind conflict, and running the package's tests inside a farm RAM root.
   - The change description lists them under "Farm robustness" as fixes of flaky farm tests (`_lym/landing/summary.md:37-49`). No `Pattern-Departure:` trailer explains them.
   - The `gaterun` token also changes the env-var marker format of every local `lym gate test`, beyond the farm the entry names.
   - Evidence:
     - Commits fb465c4fa, 9e4cfc30d, 3931882cd, 62277fbb2 and 0b77d0fa0 in `git log 9a14cf8..HEAD`.
     - `_lym/discussion/decision-record.md:38-42`: the added entry lists only the protocol bump, seam, .NET provision, NuGet cache, run env and `farm: false`.
   - Fix: defer to the parent. Either rule them in scope with `lym loom circling continue --in-scope`, if the gate needed them to pass, or split them into their own task and revert them here.

2. **MEDIUM, scope.** Location: `internal/farmlisten/dependencies.go:64-72` and `253-264`; also `internal/farmlisten/provision.go:44-73` and `168-174`, `internal/farmwire/dependency.go:59-102`, `internal/gatecli/farmroute.go:107-112`.
   - Summary: G1 asks that each language own its four parts, module source included, and G5 asks that Python fit without a redesign. The hub side has no seam.
   - `WorktreeDependencies`, `DependencySource.Archive`, `CallerToolchain`, `writeToolchainRoot`, `HeldFiles`, `IsDependencyFile` and `IsHeldMarker` each branch on a language literal.
   - A third language therefore needs a new branch in each of them, not one new implementation. That contradicts the change description's claim of "a third `language` implementation and a `Language` constant" (`_lym/landing/summary.md:61-62`).
   - Evidence: board entry `## Idea` bullets 1 and 5; the switch and if branches at the cited lines of diffs 004, 005 and 010. Only `internal/farmserve/language.go:385-413` is a table keyed by language.
   - Fix: give the hub side's per-language parts one table keyed by `farmwire.Language`, as `farmserve`'s `languages` map does. Otherwise correct the change description's Python claim. The rule side (PATTERN-code-conventions "No hard-coded choice") is the affected-set lens's to judge.

No tool calls were made and no throwaway repositories were created.

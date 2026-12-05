```yaml
lens: code-affected-set
outcome: reported
```

**Per change — the set found, covered or not**

1. **`farmwire.TestCachesFlag` / `-test-caches` in `cmd/lymfarm`** — reader: `serveOptions` (`cmd/lymfarm/main.go:210,267`) only; user: gatecli `sharedFarmFlags` (`internal/gatecli/farmrun_integration_linux_test.go:100`). Serve-mode doc block lists it (`main.go:53`). No doc under `docs/` or `pattern/` lists serve test flags (`-test-toolchains` is not listed either). Covered.
2. **`farmserve.Options.SharedCaches` / `ramRoot.linkSharedCaches`** — writer `serveOptions`; reader `prepareRAMRoot` (`serve.go:412`). Consumers of the cache paths reached through the links: Go/dotnet `runSettings` (`golang.go:74-86`, `dotnet.go:73-88`), `missingDependencies` (`language.go:74-97`), each language's `cacheItems` (`golang.go:99`, `dotnet.go:110`, `WalkDir` from the link → no descent), start `sweep` (keeps the link by name, `ramroot.go:96`), the dotnet test reading the NuGet folder via `/proc/<pid>/root` (`farmdotnet_integration_linux_test.go:309`, which sets `ownCaches`). Docs: package `doc.go` and field doc updated. `Options.CacheBoundMB`'s doc (`serve.go:45-46`) still says the bound covers "the root's Go caches", which with `SharedCaches` are no longer counted — minor; that doc already omitted NuGet/tree stores before this change and the `SharedCaches` doc states the trim leaves them alone (finding 1).
3. **`sharedFarmToolchains` removed → `farmSharedDir` + `sharedFarmFlags`** — repo-wide grep: no remaining reference to `sharedFarmToolchains`; both former callers (`farm_integration_linux_test.go:277`, `farmrun_integration_linux_test.go:257`) moved over. `PATTERN-test-isolation` does not describe a shared farm toolchain/cache dir. Covered.
4. **`farmRig.ownCaches`** — one setter (`farmdotnet_integration_linux_test.go:247`) before `startFarm` (`:254`). `getTheModulesItLacks` (`farmmodules_integration_linux_test.go:163-191`) asserts nothing about the farm's module cache content (only host and the caller's own cache), so shared caches do not hide what it checks. Covered.
5. **`lymtemp` `run.remove` → `removeTreeMakingWritable`** — callers of `lymtemp.Remove`: `cmd/lym/main.go`, `cmd/testtiming/main.go`, `tmuxkit.Main`, gatefixer/orchcli/adoptcli/battencli/gatecli TestMains/helpers; none asserts anything the change breaks. Package `doc.go` updated (line 23). The exported `Remove`'s own doc comment (`internal/lymtemp/lymtemp.go:56-58`) does not state the new behaviour (finding 2). `PATTERN-test-isolation` (lines 36, 88, 101) and `PATTERN-lym-files` describe `Remove` only as removing the run directory — not made wrong.
6. **Declared PATTERN changes** — the directive declares none; nothing to raise.
7. **Commit trailers** — the range's one commit carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer; none is required (no existing assertion widened or removed; no bug fix). Covered.

**Findings**

- **LOW · consistency · `internal/farmserve/serve.go:45`** — `Options.CacheBoundMB`'s doc says the bound covers "the root's Go caches"; in non-root mode with `SharedCaches` set, those caches are no longer counted by the trim or the pressure gauge. Evidence: `serve.go:45-46` vs `golang.go:99-109`/`trim.go:126-157` walks stopping at the link.
- **LOW · consistency · `internal/lymtemp/lymtemp.go:56`** — the exported `Remove`'s doc comment still says only "releases and deletes the process's run directory"; the new behaviour (opening read-only directories before removal) is stated only in `doc.go:23` and on the unexported `run.remove` (`run.go:79-81`).

No throwaway repositories created.

Tool calls:
1. Grep for the old/new flag and helper names repo-wide, and for `lymtemp` in `pattern/`/`docs/` — to find callers and docs outside the manifest.
2. Read of `lymtemp.Remove`'s doc, `lymtemp/doc.go` sweep part, the `lymtemp` mentions in `PATTERN-lym-files`/`PATTERN-test-isolation`, and farm mentions under `docs/` — to check whether the changed `Remove` behaviour leaves any of them wrong.
3. Read of `farmserve.Options`' bound/toolchain field docs and `PATTERN-test-isolation`'s farm clauses — to check docs the shared caches/shared dir affect.

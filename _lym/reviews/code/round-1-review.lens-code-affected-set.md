```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches. The set is covered: this lens raises no finding.

**Per change, the set found and whether it is covered**

1. **New `execution.plain` field, set at `run.go:171` from `plainRoot != ""`.**
   - Readers: only `farmBar` (`farmroute.go:143`).
   - Other constructors of `execution`:
     - `run.go:103`, the lint-only path, runs no tier, so it never reaches `farmBar`. Covered.
     - Test fixtures in the package build `execution` without `plain`, so it defaults to false. Those fixtures are not plain-worktree calls, so they are correct.
   - The detached front path (`detachfront.go:284-322`) resolves `plainRoot` on its own and only decides capping. Its runner goes back through `runTest` (`rungate.go:33`, `cli.go:134`), which sets `plain`. Covered.
2. **New `farmBar` case and its message text.**
   - Callers: `runGreenAware` (`run.go:615`) is the only caller. It prints the bar only when `asksForFarm()` is true. In a plain worktree `placeOn` stays empty (`run.go:199` skips setting it), so the line prints only for `--host farm`. That matches doc.go:520 ("A call naming the farm in `--host` … prints why each tier run stays local"). Covered.
   - Tests: `TestFarmBar` row added (`farmroute_test.go:48-49`).
   - Other text: no other test, fixture or doc asserts this message. The farm integration tests and `docs/research/farm-dotnet-live-trial.md` quote only the generic "runs on this machine, not the farm" prefix, which is unchanged. Covered.
3. **`farmBar` doc comment (`farmroute.go:128`) and package doc (`doc.go:506`).**
   - Related doc text, all consistent with the change:
     - doc.go:365-366 already says a plain worktree runs "on this machine".
     - doc.go:507 ("So red-first runs never go…") still refers to the overlay and checkout cases.
     - doc.go:519 ("a tier that must stay local") still reads right.
     - The comment at run.go:198 is consistent.
   - No doc outside `internal/gatecli` (`docs/`, `pattern/`, stencils) mentions plain worktrees or the farm's stay-local cases.
   - `PATTERN-gate-farm` sets transport rules, not placement bars, so it is unaffected. Covered.
4. **Repository rules.**
   - `PATTERN-file-length`: doc.go is listed in the ratchet at 1035 (`cmd/lym/filelength_test.go:43`). It still has 1035 lines because the diff replaced one line in place. run.go has 962 and farmroute.go 365, both under the cap. Compliant.
   - `PATTERN-config-key-names`: the new message names no config key. Not applicable.
   - `PATTERN-refusal-way-forward`: a placement note is not a refusal. Not applicable.
   - Declared PATTERN changes: none are declared, so there is nothing to land.
5. **Commit message.** It carries no `Pattern-Departure:` trailer, and none is needed. The `Root-Cause:` trailer names the missing `farmBar` case, which is the defect the diff removes. Consistent.

**Findings:** none.

**Outside this lens, for the handler:** the new `farmBar` comment gives as its reason "since a farm run ships the tree of a worktree of the hub". But `runFarm` ships `e.request.root` (`farmroute.go:246-247`), and in a plain worktree that is the plain root (`run.go:76-77,109`). That premise is the code-correctness or handler lens's to judge.

**Tool calls**
- Grep for plain-worktree and farm stay-local text outside `internal/gatecli`, plus the `PATTERN-gate-farm` background: the manifest had no doc or pattern search beyond gatecli.
- Grep of `PATTERN-gate-farm` and of the readers of the farm-placement message: needed to find consumers of the changed message.
- `wc -l` on the changed files and a ratchet search: needed for `PATTERN-file-length`, since no line counts were in context.
- Grep of `PATTERN-file-length` for doc.go: needed to find the ratchet file.
- Grep of `cmd/lym/filelength_test.go` for doc.go's entry: needed to confirm the ratchet value of 1035.

I created no throwaway repositories.

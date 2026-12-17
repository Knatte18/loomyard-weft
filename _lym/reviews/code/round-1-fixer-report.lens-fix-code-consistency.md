```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set against its surroundings.

**Sets left unchecked:** none. F7's package list was checked against the parent's `ls lymnet`, with no further search.

1. **MEDIUM** (F1), `internal/gatecli/stepsdoc.go:20`, a twin left unchanged.
   - It still says "The importers are every package of the module whose build or tests reach a changed package".
   - `importersOf` now lists importers across module boundaries, so the sentence states a bound the code no longer holds.
   - Line 25, "a module whose packages cannot be listed adds none and says so", still holds.
   - `scope.go:98-99` and the `changereach.go` header still agree.

2. **MEDIUM** (F4), `cmd/lym/testonlycode_linux_test.go:68-70` against the new `networkNoCaller` reason.
   - The `testOnlyCodeAllowed` comment says of temporary entries: "A named later part adds its first production caller. / Its reason names that part's slug, and that part removes the entry in the change that adds the caller."
   - The network entries' reason is now "; its production caller is not written yet", which names no slug, so they contradict the comment on the list they sit in.
   - The comment needs to allow a reason that says only that the caller is not written yet.

3. **LOW** (F2), field comments in `internal/gatecli/redfirst.go`.
   - `redFirstCall` says "root is the worktree root and module the Go module the tests belong to".
   - `redFirstDiff` says "module the Go module a kind that reads one runs the tests in".
   - A test of a nested module now belongs to, and runs in, that nested module rather than `module`.

4. **LOW** (F5/F6 set), code comments that still name `tiergate.Require` as the only tier check.
   - `internal/gatecli/doc.go:148`: "A test function opening with `tiergate.Require(t, N)` counts for tier N alone, and any other for every tier." This is false for a `tiercheck.Require` test, and `doc.go:713` already says both.
   - `internal/gatecli/stepsdoc.go:47` and `:63`.
   - `internal/impactset/doc.go:58`.
   - The pattern docs, the plan spec and `testtier.go` agree. `PATTERN-test-speed.md:25-26` already names both.

F3: no `//lym:guard` marker remains under `lymnet/`. F4: no `lymnet-farm-layer` mention remains outside `_lym`, `.lym` and `.scratch`.

Tool calls (6), none of which the context already held:
- grep for importer and vet-run wording in gatecli, docs and patterns (F1).
- grep for red-first module users, `gatecli/doc.go` module lines and `testreach/doc.go` (F2).
- grep for `tiergate.Require` and `tmuxkit.Main` mentions (F5, F6).
- grep for `lym:guard` under `lymnet` and for task-name and later-part wording (F3, F4).
- read of the `stepsdoc.go` Importers section, the `computeScope` comment and the red-first lines of `doc.go`.
- read of `PATTERN-test-speed.md:20-36`.

No throwaway repository was created.

```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to the Goal of the decision record.

**Decisions** (the decision record has only a Goal and no `Added after Discussion` entries):
- **G1:** reproduce the failure with a tier test over a hub whose tier sets `dir`.
- **G2:** establish whether the typed path or lym's handling of a package path inside a tier `dir` is wrong.
- **G3:** fix the side that is wrong.

**Per change:**
- **C1** — `internal/gatecli/targetpath.go` (`withRerootedTargets`, `targetsIn`, `rerootTarget`, `pathExists`) and its call in `internal/gatecli/run.go`: rereads explicit targets of listed runs from the worktree root. Traces to G3.
- **C2** — `internal/gatecli/only.go`: `markedScope` rereads the targets against the marked module dir. Traces to G3: a `--gate` key of scope `marked` has the same fault, a path typed from the root resolved under the tier dir.
- **C3** — `internal/gatecli/changereach.go`: `targetsReach` compares importers against the reread targets. Forced by C1; without it, the `--guards` importer vet would compare typed paths against module-relative packages.
- **C4** — `internal/gatecli/doc.go`, `internal/gatecli/stepsdoc.go` and the `-C` help in `internal/gatecli/cli.go`. Forced by C1 and C2, which make the documented "verbatim" behaviour stale.
- **C5** — the outcome line in `docs/research/README.md` and in the preamble of `docs/research/area-trial-lyt-steps-4-7.md`. Forced by PATTERN-research-preamble, because the change acts on that study.
- **C6** — new case in `TestGateTest_UnsetDirFollowsTheAnchor`. Traces to G1, and partly falls short (F1).
- **C7** — `TestTargetsIn` and `TestMarkedScope_TakesATargetFromTheWorktreeRoot` in `internal/gatecli/targetpath_test.go`. Tests for C1 and C2.
- **C8** — the commit message's `Root-Cause:` trailer and the landing summary say lym's handling was wrong. Traces to G2.

**Per decision:**
- **G1:** built by C6, partly (see F1).
- **G2:** built by C8.
- **G3:** built by C1, C2 and C3, with C4, C5 and C7 forced by them.

No change is unrequested scope.

**Findings:**

**F1** — severity LOW, class `scope`
- Location: `internal/gatecli/test_integration_test.go:1752-1766`
- Summary: the reproduction runs over tier0, which sets no `dir` and runs in the hub's anchor, `backend`. G1 asks for a tier that sets `dir`. Tier2 does set `dir: sub` but is not listed in the new call (`--tier 0 --tier 6`). The code path is the same, `inv.dir` through `resolveRunDir`, so the defect is in the form of the proof, not in what it covers.
- Evidence:
  - `internal/gatecli/test_integration_test.go:1704-1708`: the config sets `dir` only on tier6 (`.`) and tier2 (`sub`), and tier0 only gets `shared_build`.
  - `internal/gatecli/test_integration_test.go:1766` (new hunk): `args: "test", "--tier", "0", "--tier", "6", "./backend/pkg"`.
  - Decision record, `## Goal`: "reproduce it with a tier test over a hub whose tier sets `dir`".
- Fix: add tier2 (`dir: sub`) with a target typed from the root, such as `./sub/pkg`, to the new call, or use a tier whose `dir` is set explicitly.

Tool calls: none. Everything came from the inherited context.
Throwaway repositories created: none.

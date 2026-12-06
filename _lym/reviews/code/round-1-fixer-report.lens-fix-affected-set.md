```yaml
lens: fix-affected-set
outcome: reported
```

Findings for lens fix-affected-set:

1. **LOW** — `docs/overview.md:1163`, the `gate.farm.toolchains` paragraph.
   - It still says "a run gets each on PATH and the dependencies the worktree's lock files name in it". That is the claim F10 fixed in `docs/gate-farm.md` for a python extra, which sends its CPython alone with no wheels.
   - The F10 fix covered `docs/gate-farm.md` and `internal/gateslot/template.yaml` (F8), not this twin.
   - Evidence: `grep "lock files name"` finds the unfixed sentence at `docs/overview.md:1163`; the fixed ones are at `docs/gate-farm.md:215-216` and `template.yaml:87`.
   - F9 touched the lines just above it at 1157-1158.

2. **LOW** — `docs/gate-farm.md:223` and `docs/gate-farm.md:231`.
   - They use the leaf key names `a tier's `farm: false`` and `a `results: junit` tier`, which `PATTERN-config-key-names` (per F2) asks to be named in full.
   - F2 fixed only `docs/python-hub.md`, as its `location` said.
   - Evidence: `grep -E '`(shared_build|counter|results|farm): ' docs`.
   - Hits in `docs/dotnet-hub.md`, `docs/research/*` and yaml blocks are other documents or intentional yaml examples.
   - `docs/gate-farm.md:223` and `:231` arguably sit outside this review's scope.

**Checked, no finding:**
- **F1:** the other `CallerToolchain` callers are `farm.go:134` (start), `farm.go:212` (`farmExtraToolchains`, at start), `farmattempt.go:214` and `farmchoice.go:284` (once per gate call). Only `farm.go:151` polls, and it now passes `ProbeContext`. All `runToolchain` callers in `language.go` take the `ctx` through.
- **F16 and F8:** no other "go or dotnet" wording remains in code or docs. The remaining `[dotnet]` hits are examples, not enumerations.

**Left unchecked:** F11 (other formats missing from the sole-parsers list) and F7 (other writers of the state record).

**Calls:** 3 Bash greps, no throwaway repository created.
1. `grep` of `runToolchain` and `CallerToolchain(` callers. Context held no caller list.
2. `grep` of leaf-form tier keys in `docs`. Context held only the `python-hub.md` lines.
3. `grep` of "go or dotnet" variants across `internal`, `docs` and `pattern`.
4. `grep` of `farm.toolchains` and "lock files name". Context held only the spans the fixer read.

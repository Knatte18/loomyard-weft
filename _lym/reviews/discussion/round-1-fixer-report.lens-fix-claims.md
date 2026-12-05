```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked every claim the fix added or rewrote against the code at this worktree's HEAD.

**BLOCKING: D6's new toolchain sentences contradict the code, and the farmBar case built on them adds nothing.**
- **Changed text:** D6, "The listener resolves the toolchain once, at its start, in the anchor path, as `farmlisten.CallerToolchain` does for Go and .NET". Also D6's paragraph on a python-language hub whose listener holds no toolchain, the matching phrase in the D6 tier0 acceptance row, and the support log's F8/F12 line.
- **What is wrong:** a farm run does not use the listener's anchor-path toolchain.
  - Each farm attempt resolves the toolchain again in the worktree: `internal/gatecli/farmattempt.go:183-185` calls `farmlisten.CallerToolchain(ctx, t.language, t.root)`.
  - `farmattempt.go:437` puts that result into `farmRequest.Toolchain`.
  - When that resolution fails, `farmattempt.go:438-439` already keeps the run on this machine, with the reason "this machine's toolchain for the worktree is unknown".
- **Effect:**
  - The original D6 text ("resolves … in the worktree", and "sends no toolchain, and the hub's Python tier runs stay on this machine") matched this path.
  - The rewrite makes D6 wrong where it was right.
  - The proposed `farmBar` case adds nothing, because the existing per-attempt fallback already keeps the run local.
  - The case also needs the gate call to know the listener's state, and no current wire carries that.
- **Underlying cause:** F8's premise, that runs fall back to the farm's own Python, holds only for the listener's start-up toolchain at `internal/gatecli/farm.go:139-144`. The run request does not use that toolchain.

**MEDIUM: D7's new sentence about Windows-only packages claims more than the rule delivers.**
- **Changed text:** D7, "So a Windows-only package and a second version locked under fork markers for another Python version are no dependency, as the farm's install from the export skips them".
- **What is wrong:** the rule reads only "the `marker` of every dependency edge that reaches it".
  - A package reached only through a Windows-only package sits on an edge with no marker, so it stays a dependency.
  - The farm's install from the export skips it, because `uv export` carries the parent's marker down to the transitive line.
- **Effect:** lym's dependency set is larger than the install's. A Windows-only transitive package with no Linux wheel still keeps the run local, which is the case F6 meant to close.
- **Evidence:** the recorded lock's edges, such as `{ name = "colorama", marker = "sys_platform == 'win32'" }` at `/home/knatte/Code/tree-sitter-analyzer/uv.lock:198`, carry a marker only on the direct edge.

**MEDIUM: the new Open risk names a test that cannot observe what it promises.**
- **Changed text:** Open risks, "The tier0 toolchain test's recorded `.venv` and the tier1 farm test observe them first."
- **What is wrong:** the tier0 test runs no uv and copies no CPython; it only reads a recorded fixture. So it cannot observe any of the three facts:
  - a managed-CPython `.venv` linking below `uv python dir`;
  - a copied CPython or `.venv` still running;
  - an offline `--find-links` install.
- **Effect:** only the tier1 farm test exercises them, and that test skips when `uv` is not on PATH.

The other added claims hold:
- the vstest-local case at `internal/gatecli/farmroute.go:180-181`;
- `farmRerunCause`'s no-verdict rerun at `farmroute.go:422-424`;
- `farmPrograms` reading one program per language;
- `gateslot.Config.Inert`;
- the uv 0.13.9 observations and the `uv.lock` keys, which match the parent's recorded command output;
- the farm build keyed by the call id at `farmroute.go:414`;
- dotnet red-first running in a checkout at `internal/gatecli/redfirstdotnet.go:123`.

Calls made:
1. Grepped `redfirstdotnet.go`, `farmroute.go` and `farmattempt*.go` for `checkoutRoot` and `Toolchain`. My context held no call-side toolchain code.
2. Read `farmattempt.go:60-72` and `:178-200`. I needed the call-side `Toolchain` implementation, which my context lacked.
3. Read `farmattempt.go:430-446`. I needed how a farm attempt uses that toolchain and what it does on error.

I created no throwaway repositories.

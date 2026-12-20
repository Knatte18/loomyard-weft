```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch and error path the diff adds or changes in `internal/hardencli/cli_integration_test.go`.

**Branches and the case run for each**

- **`execute` closure (`cli_integration_test.go:64-68`).**
  - Case: any verb, with a buffer that is empty, non-empty or a refusal line.
  - It returns `ExecuteIn`'s exit code and the raw output and drops nothing. Correct.
- **`run` closure (`:70-79`).**
  - Case: empty output, where `TrimSpace` gives `""`, the split gives `[""]` and `Unmarshal` fails, so `Fatalf` reports the raw output.
  - Case: a multi-line output ending in JSON, where the last line parses.
  - Correct. It behaves the same as the base version.
- **`writeSeed` (`:279-284`).**
  - Case: a `WriteSeed` failure, which reaches `Fatalf` with the recipe named.
  - Case: the darn recipe written over a worktree that has no seed.
  - Correct.
- **`writeStubTenter` (`:287-292`).**
  - Case: a write failure, which reaches `Fatal`.
  - Case: the file is rewritten from status 125 to status 0 after the refused start. The tenter process that read it has exited, so there is no busy-text error. Correct.
- **Non-Linux branch (`:96-97`).**
  - Case: `GOOS` other than Linux. No config is set, `wantTenter` is empty, and PATH is untouched.
  - The first `new` deploys once with the zero confinement, and the assertion at `:136` holds. Correct, and it matches the base's `deploys != 1` check.
- **Linux with tenting n/a (`:97-106`, the `KernelEnforces` branch skipped).**
  - Case: `shuttle.tenting` is on and the stub exits 125. `CodeRunConfinement` → `codeRunConfinement` returns the zero confinement without looking tenter up when the state is not `TentingOn` (`internal/shuttleengine/tenter.go:149-150`).
  - One deploy runs with `Tenter == ""`, so `:136` holds.
  - A regression that resolved tenter while n/a would hit the refusing stub, and the step would fail at `:126`. The check can still fail for the reason it names. Correct.
- **Linux where the kernel enforces, refusing step (`:107-117`).**
  - Case: the stub exits 125. `NewSandbox` (`internal/hardenshed/sandbox.go:75-91`) makes the root and a container, then seeds, clones and commits the override.
  - `deployWhenStale` → the `Deploy` closure → `CodeRunConfiner` gets the tenter refusal, which is `ErrRefused` ("tenter refused the start"). `deps.Deploy` never runs, so `deployed` stays empty.
  - The container is removed (`sandbox.go:84-88`), and the hub list is never written (`sandbox.go:109`).
  - The verb exits 1 and its output holds the refusal, so the assertion holds.
  - If this subtest fails, the flow returns at `:116`.
  - Correct.
- **Linux where the kernel enforces, then the first `new` (`:118`, `:123-163`).**
  - Case: the stub is rewritten to exit 0, and `wantTenter` is the stub's path.
  - The one deploy runs inside that stub tenter, so `len(deployed) == 1` and `Tenter == wantTenter`.
  - The refused attempt left no entry in the hub list, so `list` still finds exactly two hubs at `:193`, and `clear`'s `ListSandbox` finds no hub at `:242`.
  - Correct.
- **Later steps under the tenting config and the stub PATH (`:166-250`).**
  - Case: `new --single-repo` deploys a second time inside the stub tenter, which exits 0. No count is asserted there, as in the base.
  - Case: `clear`. `HardenReapDeps` reads neither the tenting config nor tenter (`internal/loomcli/hardenwiring.go:210-240`).
  - Case: the orphan's `sh` is still found on PATH, since the stub directory holds only `tenter`.
  - Correct.
- **The `t.Parallel` removal together with `t.Setenv` (`:41-43`, `:104`).**
  - Neither the test nor a subtest calls `Parallel`, so `t.Setenv` does not panic.
  - The package holds no other test. Correct.
- **Refusal step on the `other` worktree, no seed then a darn seed (`:253-264`).**
  - No seed: `ReadSeed` finds nothing. For `clear`, `Stat` of `other`'s sandbox root reports that it does not exist, so `clear` is refused, as `new` and `list` are.
  - Darn seed: the seed is found but its recipe is not the hardener's. The root is still absent, so all three verbs are refused.
  - Each half tests its own state, and nothing carries over from the hardener worktree, whose root lies under its own anchor.
  - A failure ends the flow at `:263`.
  - Correct.
- **Root step on `other`, a darn seed plus a root (`:266-275`).**
  - Case: after `MkdirAll` of the root, `resolveTarget` takes the found-but-not-hardener path to the clear check and admits `clear`. `new` and `list` are refused.
  - The base reached the same `resolveTarget` branch with no seed, and `HardenReapDeps` does not read the seed.
  - Correct.

**Findings**

None. No branch or error path the diff adds or changes gives a wrong result, swallows or misreports an error, or leaves state inconsistent on a failure path.

**Tool calls**

1. `internal/shuttleengine/tenter.go` `codeRunConfinement`: to see whether resolving the confinement reaches tenter while tenting is n/a. The manifest held only `CodeRunConfinement`, the exported wrapper.
2. `internal/loomcli/hardenwiring.go` `HardenReapDeps` body: to see whether `clear` reads the seed or tenter, since the darn seed now persists into the root step. The manifest held only a grep for tenting there. The same call grepped for the tenting-state seam and found nothing.

I created no throwaway repositories.

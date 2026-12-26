```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set, covering what the diff forces outside the lines it touches.

**Set per change**

1. `numerics` lens prose, `internal/lenses/sets/csharp.yaml`
   - `internal/lenses/config_test.go:249-265` and `:554-566` assert only the lens's name, its fan membership and that it comes last. The prose is not asserted. Covered.
   - The `review-code` and `full` fans refer to it by name. Covered.
   - `docs/languages.md:250` describes lens sets in general and stays true.
   - `docs/dotnet-hub.md`, "The repo-rules lens", quotes no `numerics` prose. Its example fan omits `numerics`, which it already did before this diff.
   - The study body at `energy-analyzer-study.md:39` describes the old lens. PATTERN-research-preamble says the body stays as it was. Covered.
   - No stencil copies the prose.
2. New section "A complexity limit in the build"
   - The only mentions of CA1502 are the study and its index line, and both agree with it.
   - No existing anchor breaks: `docs/languages.md:104` links to `#unused-imports`, which is unchanged.
   - `README.md:257` and `docs/overview.md:1780` link to the whole file. Covered.
3. New section "Where the gates run"
   - It agrees with these on the default value, on `auto` and on how to set the key: `beamsetting.go:123-139`, `internal/dobbyengine/template.yaml:15`, `docs/hub-view.md:266-270` and `pattern/PATTERN-config-layers.md:181`.
   - It does not fully agree with `docs/gate-farm.md:422` or with the guide's own `## Tiers`. See findings 1 and 2.
4. Preambles and index entries of both studies
   - Status, outcome and index line changed together, and the index outcomes open with none of the reserved words. This satisfies PATTERN-research-preamble and the rules `cmd/lym/researchpreamble_test.go` enforces. Covered.
5. PATTERN and commits
   - My directive declares no PATTERN changes.
   - The two commit messages carry no body, trailer or measured claim, so there is nothing to check there.
   - No test was changed or loosened.

**Findings**

1. MEDIUM, `design`, `docs/dotnet-hub.md:277`: "The Finalize gate goes to the farm under `auto` too; only `local` keeps it on the caller's machine" is too absolute, and it contradicts the same guide.
   - A tier with `results: trx`, or a run over several projects, stays on the calling machine whatever the host setting (`docs/dotnet-hub.md:58`). The guide's own example tier is both (lines 45-47).
   - `docs/gate-farm.md:422` lists "A tier a bar keeps here" beside `beam.gate_host: local` as still running here.
   - The code agrees: `farmBar` (`internal/gatecli/farmroute.go`) sets `ResultsFile` and `Invocations` without looking at the gate key.
   - A reader who follows the example would therefore expect Finalize on the farm when it runs locally.
   - Fix: except the tiers that cannot go to the farm.

2. LOW, `design`, `docs/dotnet-hub.md:274`: "A run that cannot go to the farm still runs on the caller's machine" holds for barred tiers, but not for every run under `farm`.
   - With no peer connected or expected, the run fails (`internal/gatecli/farmdoc.go`, "`farm` waits on connected peers alone, and fails when none is connected or expected").
   - A run whose restore fails, or whose package is missing, is refused (`placeUnsendable`, `internal/gatecli/farmchoice.go`).
   - Fix: say that a tier the farm cannot take runs here, and that with no farm available the call fails.

**Tool calls (2 of 6)**
- A search for `numerics`, both study names, `dotnet-hub.md#` anchors and the lens prose across md, go and yaml files. The inherited search listed file names only, without the lines.
- A search of `docs/languages.md` for lenses, and of `docs/` and `pattern/` for `gate_host` and the cache bound. The inherited search was cut off at 120 lines, before the docs.

I created no throwaway repositories.

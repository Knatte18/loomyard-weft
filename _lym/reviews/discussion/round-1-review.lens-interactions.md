```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Pairs checked:**
- D3 × D6/D7 (the pytest tier's results file vs farm runs): **broken**.
- D3 × D4 (exit-code rules vs red-first's verdict on a collection error): **broken**.
- D4 × D5 (the base checkout's `pyproject.toml` `pythonpath` vs the project importing through `pythonpath`): **broken** when the run changes `pythonpath`.
- D5 × D7 (`.venv` without the project vs an install from the lock's export): **broken** unless the export leaves out the project.
- D5 × D6 (a kept build's `.venv` vs a toolchain provisioned again): held. The kept-build key is per call, so no kept build outlives a toolchain change.
- D1 × D6 (`gate.farm.toolchains` naming python for a non-python hub vs D6/D7's keep-local rules): **underspecified**.
- D1 × D9 (card-as-diff fallback vs D9's card seeds): held.
- D1 × D3 (exit 5 as a pass vs the gate's verdict readers): held.
- D3 × D4 (exit 5 as a pass vs exit 5 unjudged under red-first): held, if red-first reads the raw exit, which D4 implies.
- D2 × D4 (D2's import reading choosing kept files; target and node-id paths relative to `dir`): held.
- D2 × D8 (dropped tool-output paths vs `.gitignore` advice): held.
- D3 × D4 (refusing a call's own `--junit-xml` vs red-first adding its own): held.
- D6 × D7 (`UV_PYTHON` and the cpXY tag filter vs one toolchain): held.
- D10 × the rest: no shared state.

**Criteria and constraints:**
- The red-first tier1 criterion ("a file failing to import counts red") contradicts D4's exit-2 rule.
- The farm tier1 criterion ("the tier passes" on the farm) contradicts the D3 × farm gap.
- The farm criterion's "second call … on the kept build" misreads the per-call build key.
- PATTERN-gate-farm against D6 carrying uv: held.
- PATTERN-lym-files against D4's link: held.

**Findings:**

1. **BLOCKING, design.** Location: decision-record.md D3 and D6/D7, and the farm acceptance criterion.
   - D3 makes every pytest tier set `results: junit`, but a farm run never gives the XML file back.
   - The gate puts the results directory in a local `lymtemp` directory on this machine and reads it there (`internal/gatecli/tierrun.go:807-812`).
   - `farmBar` keeps a vstest tier with a results file local "which the farm would keep" (`internal/gatecli/farmroute.go:180-181`), and no farm row covers a pytest tier.
   - So a pytest tier either stays local always, which makes D6 and D7 moot, or runs on the farm and fails as "no XML file" under D3.
   - No decision states how the JUnit file comes back from the farm or what bars the tier.

2. **BLOCKING, design.** Location: decision-record.md D4's first and third bullets against D3 and the red-first tier1 criterion.
   - A real pytest ends a run with a collection or import error at exit 2 ("Interrupted: N errors during collection") unless `--continue-on-collection-errors` is passed.
   - D4 counts an import error of a named test's file as red, yet treats exit 2 as "neither red nor green".
   - The most common Python bug test, one that imports a symbol the fix adds, therefore never counts red.
   - Nor does the record pin which exit code a collection error gives; Constraints cite only the meaning of each code (decision-record.md:213).

3. **MEDIUM, design.** Location: decision-record.md D4 checkout × D5.
   - The checkout holds the base's `pyproject.toml`, and D4 keeps only `.py` files.
   - When the run adds or changes `pythonpath` or pytest markers, which a run setting up a Python hub does, the base's modules fail to import.
   - That is a collection error, which D4 counts red: a false red that passes red-first.
   - D4's Bound names only the dependency difference (decision-record.md:108).

4. **MEDIUM, design.** Location: decision-record.md D5 × D7, the documented `gate.build`.
   - D5 keeps the project out of `.venv`; D7 installs "from the lock's export with `uv pip`".
   - From my knowledge, which is not pinned, `uv export` writes the project itself as `-e .` unless given `--no-emit-project`.
   - Installing that line needs the build backend offline, which D5's rationale says the farm cannot install.
   - The record names no export flag and pins no observed export output.

5. **LOW, design.** Location: decision-record.md D6, its second sentence.
   - `gate.farm.toolchains` naming python for a Go hub runs `CallerToolchain` in the anchor (`internal/gatecli/farm.go:189-205`).
   - D7's keep-local rule speaks only of "a call's Python tier runs", which such a hub has none of.
   - The record does not say what the extra toolchain's dependencies are, or what happens with no `uv.lock`.
   - `Language.Program()` returns one program (`internal/farmwire/dependency.go:30-40`), while D6 names two (`python3`, `uv`), with no seam change stated.

6. **LOW, consistency.** Location: decision-record.md, the farm acceptance criterion's "a second call after a source change passes on the kept build".
   - The kept-build key is the call's id (`internal/gatecli/farmroute.go:414`), so a second call builds again and never runs on the first call's kept build.

**Tool calls:**
1. Grepped farmserve/farmwire for the kept-build key and read `tierrun.go:800-815`: the manifest lacked where the results directory is made and how kept builds are keyed.
2. Grepped gatecli/farmwire for `buildKey`: to find the build key's origin.
3. Grepped for the key's derivation with context: no output.
4. Grepped `farmattempt.go`/`farm*.go` for the `key` field: found `farmroute.go:414` (`key: e.callID`).

I created no throwaway repository.

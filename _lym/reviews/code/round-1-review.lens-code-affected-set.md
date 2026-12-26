```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set. I looked for everything outside the changed lines that calls, reads, asserts or describes what the diff changes.

**List: per change, the set found, covered or not**

1. **Red-first kinds return `redFirstReport` and `print` writes the envelope.**
   - Callers: `runGoOverlayRedFirst`, dotnet, python, typescript, and four `run(...).print(&out)` test sites. Covered.
   - Removed helpers `noteScoper`, `redFirstVerdictExit`: no references left. `hubTiersAmong` still has callers. Covered.
2. **The registry value is now a function, not a struct.** Readers: `scopekind_test.go` (two places) and `runsRedFirst`. Covered.
3. **Refusal reasons no longer carry the verb prefix.** `print` adds it once. The helper refusals in `ensurePackages` and `buildInWorktree` were all converted. Covered.
4. **The Go module is read after the diff base.** The integration row now passes a real base SHA. Covered.
5. **Exit codes 0, 1, 3, 4, 5 cover several languages.**
   - `gateslot/redfirst.go`, `loomshed/doc.go`, `loomshed/redfirstgate.go`, `shedrecipe/doc.go`, the darn recipe and the darn fragment. Covered.
   - `gateslot/doc.go` "Red-first call" and `loom-discussion-spec.md`: still true.
   - `redFirstFailure`, default branch: **not covered** (finding 3).
6. **New envelope keys `unjudged`, `beside`, `tiers`.** No programmatic reader showed up in what I read. They are described in the docs or help.
7. **`Config.ViewOf` now also serves red-first runs.**
   - `PATTERN-language-table`: covered.
   - `ViewOf`'s own docstring: **not covered** (finding 1).
   - `BuildsOf` through the view: a tier with no own build reads the hub's build. **Not covered in one message** (finding 2).
   - `worktreeBuild` reads only `cfg.Limits()`, so the view is safe there.
   - The checkout's shared-build choice uses `LanguageOf(tier)`, so it is safe too.
8. **`config preset` adds a language beside others.**
   - Verb `Long` text, `configcli/doc.go`, `languages.md`, three hub docs, `overview.md:721-726`: covered.
   - `overview.md:292` and the verb's `Short`: **not covered** (finding 5).
   - `shuttle.deny_python`, which acts on the whole hub: **not covered** in the envelope, help or guide (finding 4).
9. **Research study.** Preamble and index entry are both updated, and the status words fit. Covered.
10. **Declared PATTERN changes, `Pattern-Departure:` trailers.** None declared, none present.
11. **Stencil wording.** The fragment and the recipe keep every earlier rule. Covered.

**Findings**

1. **LOW, consistency, `internal/gateslot/language.go:59`.** The docstring of `ViewOf` still says "The view serves scoping alone".
   - Red-first now runs a language's tests through the view, builds included.
   - Evidence: `redfirstlanguage.go:128` hands the view to the run. `redfirstcheckout.go` reads `c.cfg.BuildsOf(tiers)` from it. `PATTERN-language-table.md:18-20` now names this use.
   - Fix: drop "serves scoping alone" and keep the fact about a tier with no build step.

2. **MEDIUM, design, `internal/gatecli/redfirstcheckout.go`, `ensurePackages`, the "passed in the worktree but made no" refusal.** In a hub of several languages, this way forward tells the user to change the first language's build.
   - Case: a Go hub with `gate.build` set, and a Python tier with `scoper: python` and no own `build`.
   - `BuildsOf` returns the hub's Go build (`buildstep.go`, `BuildOf`). It runs, passes and makes no `.venv`.
   - The refusal then says to make `gate.build` create the virtual environment.
   - The diff corrected only the sibling refusal, where no build is declared. Its new docstring gives the reason: "so that the hub's build stays the other languages'".
   - Fix: name the tier's own build key here too when the hub has several languages and the build that ran is the hub's.

3. **LOW, consistency, `internal/loomshed/redfirstgate.go`, `redFirstFailure`, default branch.** On exit 1 the text says the check "judged none of the diff's tests".
   - With several languages, exit 1 also comes when one language is refused while another's tests were judged green (`joinRedFirstReports`; test row `ARefusalDecidesOverUnjudgedTests` has a green language in it).
   - The run stops terminally either way, so only the wording is wrong. The docstring of `NewRedFirstGate` ("Any other failed run ... judged none of the diff's tests") has the same fault.
   - Fix: say that the check did not judge every test.

4. **MEDIUM, consistency, `internal/configcli/preset.go`, the envelope message and the `Long` text.** Both say the other languages' settings stay as they are, but the Python preset also writes `shuttle.deny_python: false`.
   - That key switches the python guard for every session of the hub (`internal/shuttleengine/template.yaml:14`; the preset sets it at `languages.yaml:247-248`).
   - Only `configcli/doc.go:130` mentions it. Step 2 of the setup in `docs/languages.md:81-85` lists what a further preset changes and leaves it out.
   - Fix: name the hub-wide scalar in the guide and stop the message from claiming that nothing else changed.

5. **NIT, consistency, `docs/overview.md:292` and `Short` in `internal/configcli/preset.go`.** Both still describe the verb only as writing the config "a new hub of a language starts from". `overview.md:724` and `Long` now add the second use.
   - Fix: add "or adds the language to a hub that has others" to both.

**Tool calls**

1. Searched docs, stencils, patterns and code for red-first and preset wording. My context held only the matches on exit codes and `gate red-first`.
2. Read the "Red-first call" section of `gateslot/doc.go`, the red-first sections of the hub docs, and the callers of `ViewOf`. None of these were in the manifest.
3. Read `overview.md` around lines 286 and 1772, `worktreebuild.go`'s uses of `cfg`, the shared-build check in `tiers.go`, `build.go`, and the bug section of `loom-discussion-spec.md`. All are one hop beyond the manifest.

I created no throwaway repository.

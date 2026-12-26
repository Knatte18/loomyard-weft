```yaml
lens: code-affected-set
outcome: reported
```

Task: the `code-affected-set` lens on `0d534225..HEAD`: what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. `shellguard.Rows(..., hub ...)`, `LaunchGuards.Languages`, `shuttleengine.Config.Languages`: the callers in `claudeengine` and `codexengine` and their tests are covered.
2. The `foreign-script` rule (every hub row must list source extensions; the interpreters of every hub row are allowed):
   - Covered: `foreignscript.go`, the `Rows` doc, `shellguard/doc.go:111-112`, `docs/overview.md:984-985`, `docs/languages.md:54`, the engine comments and tests.
   - **Not covered:** the places in F1 to F4.
3. Session settings of all hub rows: `hubgeom` and `envconfig/doc.go:12` are covered. **Not covered:** `reedengine/geometry.go:68` (F5).
4. `buildcache.Trim` returning `[]Report`: `beamcli/dobbyprime.go`, `cleanupcli/segments.go`, their docs and tests, `docs/languages.md:68`, `docs/overview.md:336,1186,1325` are covered.
5. `machinesetup.HubNeeds.Languages`: `machinecli/setup.go`, help, tests, `docs/languages.md:170`, `docs/overview.md:421` are covered.
6. `lens_set` as a list: the template, tests, `docs/languages.md:273`, `docs/rust-hub.md:184` and `docs/typescript-hub.md:261` are covered. `docs/python-hub.md:21` only lists the key and stays true. **Not covered:** `docs/overview.md:403` (F8).
7. `internal/lenses` importing `internal/langtable`: the leaf test and `doc.go` are covered. `PATTERN-leaf-packages.md` leaves the set to the test, so it is not violated; see F9.
8. Removed `Plan.ResignsMembers`, `Plan.ParseMintedID`, `planKind.goToolchain`: no caller or mention left.
9. Plan refs read per language: the checks spec, `PATTERN-language-table.md`, `docs/languages.md` and the tests are covered. **Not covered:** the comments in F7.
10. `Plan.IsTestFile` judging a source file by its own row: `docs/languages.md` is covered. **Not covered:** `fixerTestFileMatcher`'s doc (F6).
11. `plan-language-mismatch` message and `glyph-malformed` hint: tests and specs are covered. **Not covered:** the `checkGlyphMalformed` doc (F7).

**Findings**

- **F1. MEDIUM, consistency. `internal/shellguard/rows.go:100`, `internal/shuttleengine/template.yaml:14`, `internal/configcli/configcli.go:651`**
  - Summary: the Python refusal shown to agents, the `deny_python` comment and the config help still state the old scoper-only rule.
  - Evidence: `rows.go:100` says "in a hub whose gate.scoper names a row, other than python, that lists source extensions, a run session stays refused Python". `template.yaml:14` says the same, and `configcli.go:651` says "bar non-python source scopers".
  - This is false for scoper `go` with a `python` tier, and for scoper `go` with a `none` tier. The diff corrected the same statement at `docs/overview.md:984-985`.
- **F2. MEDIUM, consistency (stencil wording). `contracts/stencils/loom/loom-fragment-run-limits.md:45-47`**
  - Summary: the stencil still gives agents a one-language rule that contradicts the new guard.
  - Evidence: it allows a helper "in its repository's own language" and says "on a hub whose language lists source file extensions, the shell guard refuses a run session the interpreters of every other language". A Go and Python hub now allows Python helpers, and a hub with a `none` tier gets no such refusal. The guard's own steer (`foreignscript.go:15-16`) already says "a language this repository is written in".
- **F3. LOW, consistency. `docs/overview.md:1072-1073`**
  - Summary: the Codex paragraph has the old install condition and contradicts lines 984-985 of the same file.
  - Evidence: "when the hub's gate config names a language row that lists source extensions"; the rule is now that every hub row lists them.
- **F4. LOW, consistency. `internal/languageconfig/doc.go:43-45`, `internal/shellguard/rows.go:37`**
  - Summary: two code comments still describe the scoper-only, one-language rule.
  - Evidence: `doc.go:44` says "a run session of a hub whose gate.scoper names certain rows"; `rows.go:37` says "analyses in its repository's own language".
- **F5. LOW, consistency. `internal/reedengine/geometry.go:68`**
  - Summary: the `PaneEnv` doc names one row.
  - Evidence: "the session settings of the hub's language row", while its supplier at `internal/hubgeom/hubgeom.go:184` merges those of all the hub's rows.
- **F6. LOW, consistency. `internal/loomcli/landingdeps.go`, about lines 676-686, doc of `fixerTestFileMatcher`**
  - Summary: it says the matcher takes "a test file of the language row of the live plan", but `Plan.IsTestFile` now judges a source file by its own file's row.
- **F7. NIT, consistency. Comments that still say one plan language decides whether a glyph parses**
  - Summary: the rule is now that no language of the plan can parse it.
  - Evidence: `internal/batcher/doc.go:78`, `internal/batcher/dag.go:49,257`, `internal/planparser/shape.go:84`, `internal/planparser/targetdirs.go:334,375`, `internal/planglyph/scope.go:194`, `internal/planglyph/donecheck.go:179,212`.
  - The `checkGlyphMalformed` doc in `internal/planparser/validate.go` also says the hint names each row's `language:` value, while the hint now leads with naming the source file (`glyphref.go:95`).
- **F8. NIT, consistency. `docs/overview.md:403`**
  - Summary: the `internal/lenses` entry says "the language layer a hub picks laid over it"; a hub may now pick several.
- **F9. NIT, consistency. `pattern/PATTERN-leaf-packages.md`, the `lenses` row**
  - Summary: the table's column is "Rule, or why an import is admitted", and the row does not say why `langtable` is now admitted, though the `shellguard` row does for the same import. The rule itself is kept.

Outside my lens: `selfGlyphsHold` (`internal/planglyph/scope.go`) may read a touched Python id no card holds in a C# plan's own alphabet; I did not verify it.

Not checked: the commit messages. My last call printed them, but its output was cut to a 2 KB preview and I had no call left. For the same reason, F6's line numbers and the quotes in F6 and the `checkGlyphMalformed` part of F7 rest on the inherited context.

**Tool calls (6 of 6)**

1. Read the saved stale-wording grep: my context held only its first 2 KB.
2. Grepped docs, contracts, `pattern/` and code for foreign-script, language-row and lens-layer wording: that search had not been run.
3. Read `PATTERN-leaf-packages.md` and spans of `docs/languages.md` and `docs/overview.md`: the pattern file was not in the manifest.
4. Read spans of the run-limits stencil, `geometry.go`, `shellguard`, the overview's Codex paragraph, `languageconfig/doc.go` and the checks spec: call 2 showed single lines only.
5. Grepped the contracts and docs for `lens_set`, `language: none` and language-row mentions: other docs of the list form were unchecked.
6. Confirmed F1's three texts and `foreignscript.go:15`; the rest of the output (F6 and F7 spans, commit messages) was truncated and not seen.

I created no throwaway repository and changed no file in the repository.

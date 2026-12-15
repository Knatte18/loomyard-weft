```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I checked what calls, reads or asserts it, and whether the diff leaves any of it wrong.

**Per change, the set and whether it is covered**

1. **`Result.DeathCause` gains the value `login-replaced`.**
   - Readers are `shedadapters.diedError`, `shuttlecli/run.go:196` (copies it out as a field), and the brokered chain: `loomcli/brokerrun.go:555`, `strandbroker/rundir.go:77`, `strandbroker/client.go:140` and `shuttleengine/brokered.go:452`.
   - The brokered chain passes the string through untouched and the JSON is tolerant, so it needs no edit.
   - The field doc (`run.go:291-292`) and the package doc (`shuttleengine/doc.go:227-231`) are updated.
   - No markdown doc, spec or stencil names death causes; the search under `docs/` and `internal/*.md` found none.
   - Covered.
2. **The new error `ErrAgentDiedOnLoginReplaced`.**
   - Wrapped only in `diedError`, so both the chair path (`multillm.go:224`) and the writer path (`multillm.go:317`) reach it.
   - The docs of `mapOutcome`, `diedError` and `writerExit`, and the seat-table bullet in `shedadapters/doc.go`, are updated.
   - `shedtransient.Class` has no case for it, so the step is not re-stepped (`shedtransient.go:56-58`). That matches the record's no-retry rule.
   - The other producers that map a died run never read `DeathCause`: `bouncer.judgeDiedError` (`bouncer.go:1064`), the died retry paths in `burlerreview.go:482` and `burlerfix.go:336`, `websterengine/runlevel.go:865` and `weaverengine/strand.go:268`. That is a reach-of-the-change question, so I leave it to the scope lens and the handler.
3. **The new `LoginFileReader` capability and its `claudeengine.LoginFile` implementation.**
   - `shuttleengine` stays engine-neutral and `.credentials.json` stays inside `claudeengine` (`accountpick.go:15`), which fits `PATTERN-shuttle-provider-seam`.
   - The compile-time assertion is added in `loginrenew.go`.
   - Covered.
4. **`finalize` now calls `deathCause()`.**
   - The `finalize` comment is updated.
   - The file-length ratchet for `wait.go` is lowered from 2155 to 2153, matching the net −2 lines. That tightens the check rather than loosening it.
   - Covered.
5. **`tenting.EndedOnReplacedPath` and `replacedline.go`.**
   - The `tenting` package doc is updated (`tenting.go:16`).
   - `PATTERN-sole-parsers` (`pattern/PATTERN-sole-parsers.md:33`) makes `internal/tenting` the parser of tenter pane lines, and the new reader lives there, so that holds.
   - The wording matches tenter v0.7.0's error text (`cli/watch_linux.go:220-222`).
   - `PATTERN-code-conventions` is not covered; see finding 1.
6. **Commit messages and departures.** There is one commit. Its `Root-Cause:` trailer names the classification defect the diff changes. There is no `Pattern-Departure:` and no `Loosened-Check:` trailer, and none is needed.
7. **Declared PATTERN changes.** The directive declares none, and the diff touches no `PATTERN.md` or `pattern/` file. Covered.

**Findings**

1. **BLOCKING · consistency · `internal/tenting/replacedline.go:12`**
   - `replacedPathLine` writes the program name `tenter` as a literal (`"tenter: a process outside the start …"`). The package already declares it as the named constant `Program` (`tenting.go:60`, used at `paneline.go:36` and `tenting.go:629`).
   - That breaks `PATTERN-code-conventions` (`pattern/PATTERN-code-conventions.md:11`): a name that can go stale is one named constant, never a repeated literal.
   - The comment "the line tenter prints" is also inexact. Inside lym, tenter's line opens with the mount name, `lym tenter: ` (`tenter cli/command.go:475,488`; `cmd/lym/main.go:107-108`). The match only works because the check is a substring match with white space removed.
   - Fix: build the opening from `Program`, for example `Program + ": a process outside …"`, and say in the comment that the line can open with the host command too.
   - Judgement call for the handler: the literal mirrors tenter's own fixed error text, which is an argument that it is that wording and not a stale-able name.
2. **LOW · consistency · `internal/shuttleengine/wait_test.go:329,336`**
   - Both new rows' pane captures open with `tenter: …`.
   - A real pane opens with `lym tenter: …`, because `runTenter` mounts tenter under the `lym` parent (`cmd/lym/main.go:107`) and `printLine` puts `root.CommandPath()` first (`tenter cli/command.go:475,488`).
   - The fixture therefore does not show the real line. A matcher anchored at a line start would pass these rows and still miss every real pane.
   - Fix: make the captures open with `lym tenter: `.

**Tool calls**

- Searched `docs/`, `internal/*.md`, the stencil and spec dirs for death-cause docs, the shuttle `doc.go` for capability lists, and the provider-seam background for its rules: the manifest held none of these.
- Read `PATTERN-shuttle-provider-seam.md`, plus a search for credentials-file literals in shuttleengine and for `ErrAgentDied` readers in loomcli, shedengine and sheddriver: needed for the seam rule and the transient and halt readers.
- Searched the sole-parsers and code-conventions background files and the uses of `tenting.Program`: needed for the constant and parser rules.

I created no throwaway repository.

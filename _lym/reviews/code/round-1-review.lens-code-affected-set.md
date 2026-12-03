```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what reads, calls or describes it outside the changed lines, and whether the diff leaves that set right.

**Per change: the affected set, covered or not**
- **New kind const block in `internal/hubevents/event.go`.**
  - Byte-for-byte match with `loomyard/.scratch/hub-event-kinds.md`, placed after the `KindReplayRefused` block and before `ActorOperator`: covered.
  - `hubevents/doc.go:7` describes kinds generically and needs no change: covered.
  - `docs/overview.md:309` (hubevents line) needs no change: covered.
  - `pattern/PATTERN-hub-events.md` needs no change: covered.
- **New verb `lym report digest`.**
  - `reportcli/cli.go` Command doc and Long text: covered.
  - `reportcli/doc.go` verb list and envelope list: covered.
  - `reportengine/doc.go` verb list and `# Digest` section: covered.
  - `docs/overview.md:331-332` tree lines: covered.
  - `docs/overview.md:936` module line listing the report verbs: **not covered** (F2).
  - `cli_test.go` refusal table and file header: covered.
- **reportcli reads `hubevents.ReadSpan` itself.**
  - `reportcli/doc.go` "Each verb … hands it to internal/reportengine": **left inexact** (F3).
  - `PATTERN-sole-parsers` (the record is read only through `ReadSpan`): covered.
- **Digest's JSON envelope and source.**
  - `reportengine/doc.go` `# Outputs` says "The JSON envelope is the Report itself". The package doc says "Every figure comes from records lym already writes, read from git objects". **Both are left wrong for digest** (F3).
- **Digest classifies operator posts by literal marker and phrases.**
  - Existing declarations: `slackengine.SevereHaltPrefix`, `dobbyengine.severeHaltPrefix` and `slackcli.operatorMarker`. The sibling writer branch adds `creelengine.slackKindPhrases`.
  - `PATTERN-code-conventions` "Named constants": **violated** (F1).
- **`seam_enforcement_test.go` allowlist gains `internal/hubevents`.** Used by production `digest.go`, so it is not stale: covered.
- **Commit messages and departures.** There are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed: covered.
- **Declared PATTERN changes.** None declared: nothing to land.

**Findings**

- **F1. BLOCKING · design.** Location: `internal/reportengine/digest.go:22-28` (`operatorPostMarker`, `operatorWaits`).
  - The diff declares the operator post marker `"[operator] "` and the wait phrases as new literals. The repository already declares them:
    - `internal/slackengine/severemention.go:15` (exported `SevereHaltPrefix = "[operator] severe halt "`);
    - `internal/dobbyengine/severe.go:31`;
    - `internal/slackcli/hook.go:39` (`operatorMarker = "[operator]"`);
    - the writer task's `creelengine/slackpost.go` (`operatorMarker`, `slackKindPhrases`).
  - `pattern/PATTERN-code-conventions.md` ("Named constants") says a name that can go stale is "declared once and referenced everywhere, never a repeated literal". It also says an existing literal is debt that a change "never adds another" of.
  - Risk: a reworded post form on the writer side silently empties the digest's waiting part.
  - Fix: reference one shared exported declaration of the marker and the wait phrases. If needed, export it from the package the writers use, and extend `allowedImports` to match.
- **F2. LOW · consistency.** Location: `docs/overview.md:936`.
  - The report module line still lists only "convergence, timing, cost, raddle, replies and fixers reports" with their usage forms. It omits `lym report digest [--since &lt;time|duration&gt;] [--format json|markdown]`.
  - The diff updated the tree lines at 331-332 but not this line.
- **F3. LOW · consistency.** Location: `internal/reportengine/doc.go` (package opening and `# Outputs`), and `internal/reportcli/doc.go:28`.
  - Three statements are now wrong for the digest:
    - The package doc's "Every figure comes from records lym already writes, read from git objects": the digest reads the event file from the Bolt working tree through `hubevents.ReadSpan`.
    - "The JSON envelope is the Report itself": the digest's envelope is `since`, `record_start`, `predates_record`, `entries` and `no_entry`.
    - reportcli's "Each verb validates its flags, resolves the prime's geometry and hands it to internal/reportengine": the digest verb reads the event record itself.
  - Evidence: `reportcli/digest.go:194` (`hubevents.ReadSpan(geometry.BoardRepo, opens)`).

No throwaway repositories created.

Tool calls:
1. Grep for docs naming the report verbs, the hubevents kind doc and PATTERN mentions of hubevents, to find doc members of the affected set the manifest lacked.
2. `reportengine/doc.go` `# Outputs` and the seam test's shape, to check the envelope wording and the allowlist test the manifest lacked.
3. Grep of the CLI tree, help tests and the `docs` listing, to look for further verb listings.
4. Grep of reference docs and reportconfig for the retention key, to check readers of the retention bound.
5. `pattern/PATTERN-code-conventions.md`, to read the named-constants rule the manifest did not include.

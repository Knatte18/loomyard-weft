```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering everything outside the touched lines that the diff's changes force.

**Per change: the affected set I found, and whether the diff covers it**

- **`lymtemp.SessionDir(rootPath, owner)`, which now takes an owner path and writes `<dir>.owner`:**
  - Callers: `tenting.forAgent`, at `internal/tenting/tenting.go:482`. Covered.
  - Tests: `TestSessionDir`. Covered.
  - Docs: `internal/lymtemp/doc.go`, `pattern/PATTERN-lym-files.md`, `docs/overview.md:416`. Covered.
- **`Root.Sweep`, which now also reads owner files and removes session directories with their owner files:**
  - Callers: `internal/lymtemp/run.go:46` (`newRun`) and `internal/cleanupcli/segments.go:161` (temp segment). Neither needs a code change.
  - Docs:
    - `internal/lymtemp/doc.go` Sweep paragraph: partly updated; line 36 left stale (F1).
    - `pattern/PATTERN-lym-files.md` Sweep bullet: partly updated; line 141 left stale (F1).
    - `internal/lymtemp/run.go:19`, the `runPrefix` comment: stale (F2).
    - `internal/cleanupcli/doc.go:55`: stale (F3).
    - `docs/overview.md:980`: stale (F3).
  - Tests: `TestSessionDir` sweep assertions. Covered.
- **`tenting.ForAgent` / `forAgent` / `ForAgentUnder`, which gain `sessionOwner`:**
  - Callers: `shuttleengine.AgentConfinement`, `export_test.go`, `TestForAgent`. Covered.
  - Doc comment: updated.
- **`shuttleengine.AgentConfinement`, which gains `sessionOwner`:**
  - Callers: `tentConfinement` and `claudecli.operatorLaunchInTenter`. Covered.
- **`tentConfinement`, `codeRunConfinement`, `reviveLine`:**
  - Every caller is updated: `checkTenterStart`, `CodeRunConfinement`, `reviveRecordingTented`, and the tests in `tenter_test.go`, `tenterreach_test.go` and `tentcredentials_test.go`. Covered.
- **`CodeRunConfinement`, whose signature is unchanged but which now takes the process run directory:**
  - Callers: `internal/hubgeom/coderun.go:20` and `internal/gatecli/tenting.go:46`. Neither needs a change.
- **The `tmpdir` placeholder's meaning, which moves from per worktree to per session:**
  - `internal/shuttleengine/doc.go`, `docs/overview.md:774` and the `tenting.ForAgent` doc are updated.
  - No stencil or policy yaml names it.
- **PATTERN rules:**
  - My directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed".
  - The `PATTERN-lym-files` background was edited, but left internally inconsistent (F1).
- **Commit messages:** there are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed.
- **Stencils:** none touched, none affected.

**Findings**

- **F1 — MEDIUM, consistency**
  - Location: `pattern/PATTERN-lym-files.md:141`, and `internal/lymtemp/doc.go:36`.
  - Summary: the repository's rule document and the package doc still say the sweep never touches a file. The changed sweep now reads `<dir>.owner` files and removes them (`internal/lymtemp/session.go` `sessionOwnerGone`/`removeSessionDirectory`). The added bullet two lines up contradicts the rule.
  - Evidence: grep of `pattern/PATTERN-lym-files.md:141` and `internal/lymtemp/doc.go:36`, both reading "never touches an unprefixed entry, a file or a link".
  - Fix: reword both, for example "never touches an unprefixed entry, a link, or a file other than a session directory's owner file".
- **F2 — LOW, consistency**
  - Location: `internal/lymtemp/run.go:19`.
  - Summary: the `runPrefix` comment says "the sweep considers no other entry", but the sweep now also considers `s`-prefixed entries (`internal/lymtemp/sweep.go` switch on `sessionPrefix`).
  - Evidence: `internal/lymtemp/run.go:19` as read in the manifest.
- **F3 — LOW, consistency**
  - Location: `internal/cleanupcli/doc.go:55`, and `docs/overview.md:980`.
  - Summary: both describe `lym cleanup`'s temp segment as the sweep of dead owners' run directories only. After the diff, the same segment (`internal/cleanupcli/segments.go:161`, `root.Sweep(apply)`) also removes session directories whose owner path is gone, and lists them under `removed`.
  - Evidence: grep hits at `internal/cleanupcli/doc.go:55` and `docs/overview.md:980`.

**Tool calls**

1. grep across the repository for session-directory and sweep wording, plus `sed` of `internal/cleanupcli/segments.go:150-175`. My context lacked the docs, rule lines and the cleanup segment that describe the sweep.
2. grep for the cleanup temp-segment docs and for `TMPDIR`/`tmpdir` placeholder mentions in pattern files, docs and policy files. My context lacked the doc sites that describe the segment and the placeholder.

I created no throwaway repositories.

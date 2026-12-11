```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. Find everything outside the touched lines that the diff's changes force, and report what the diff leaves wrong.

**Affected set, per change**

- **`launchScriptDir` becomes an `Engine` method and the old segment constants are removed.**
  - Covered: callers in `spawn.go`, `lifecycle.go`, `strand.go` and `replace.go`, and the tests `spawn_test.go`, `panebin_test.go`, `launchscript_cleanup_test.go` and `launchscript_integration_test.go`. No production reference to the old segments remains.
  - Not covered: the row `internal/websterengine/auditseverity_test.go:116` (finding 4).
- **The scripts move from `<anchor>/.lym/reed/launch` to `<user state>/lym/reed-launch/<hash>`.**
  - Covered: `reedengine/doc.go`, and the `lymdirs` doc.go and dirs.go.
  - No change needed:
    - `docs/sandbox-howto.md:30` names no location.
    - `docs/research/...` are measurement reports, which the rule exempts.
    - `claudeengine/testdata/pane-first-run-theme.txt` is a recorded pane capture.
  - Not covered: the machine-wide rules in `pattern/PATTERN-lym-files.md` (finding 1).
- **New exported `standalonestate.Hash8`.**
  - Covered: its own doc comment, and its one caller in `panebin.go`.
  - Partly covered: the package doc and the file header (finding 3).
- **`PATTERN-lym-files.md` bullet.**
  - Landed. No declared PATTERN changes are rendered in the directive, so "Declared PATTERN changes landed" raises nothing.
- **Commit messages.**
  - `5c7b0e51` matches the diff.
  - `5e5bf3c0` has a subject line only. It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the write-failure tests block a path at the same level and no check is loosened.
- **Change description.**
  - Contradicted by the code on one claim (finding 2).

**Findings**

1. **LOW · consistency · `pattern/PATTERN-lym-files.md:76-83`**
   - Summary: the new bullet puts launch scripts under the machine-wide section, but the section's own rules no longer hold for them.
   - Those rules say each record there is Go-written JSON read and rewritten through `internal/state`, with its lock beside it. The scripts are plain-text shell files with no lock.
   - The cached status line gets an explicit exception bullet (line 82). The launch scripts get none.
   - Evidence: `pattern/PATTERN-lym-files.md:79-83`; `internal/reedengine/panebin.go:397-427` (`writeLaunchScript` writes raw text and takes no lock).
2. **LOW · consistency · `_lym/landing/summary.md:8`**
   - Summary: the change description says the anchor's hash comes "from `standalonestate.Derive`", but after commit `5e5bf3c0` the code takes it from `standalonestate.Hash8`.
   - Evidence: `internal/reedengine/panebin.go:123` in the diff (`standalonestate.Hash8(e.geom.AnchorPath)`); the subject of commit `5e5bf3c0`.
3. **NIT · consistency · `internal/standalonestate/doc.go:3-30` and `standalonestate.go:1-2`**
   - Summary: the package doc and the file header still describe only `Derive` and the standalone session. The newly exported `Hash8`, which reed now uses for hub anchors with no state directory, is not mentioned.
   - Line 29 says that "Derive normalizes the target before hashing", where the rule now lives in `Hash8`/`hash8For`.
   - Evidence: `internal/standalonestate/doc.go:3,29`; `standalonestate.go:1,92-114`.
4. **LOW · consistency · `internal/websterengine/auditseverity_test.go:116`**
   - Summary: the row named "reed launch script" still uses `<root>/.lym/reed/launch/guid.sh`, a path reed no longer writes, so the row no longer pins a launch-script write.
   - A parent write to the real launch directory now falls under the "outside worktree" row (line 113), which is `AuditSeverityPolicy` rather than `AuditSeverityCorrectness`.
   - Evidence: `internal/websterengine/auditseverity_test.go:113,116`.

**Tool calls**

1. Grepped docs, stencils, yaml and testdata for the old launch location, listed `standalonestate`, and read its doc.go head. The manifest held only grep hits for Go and md, not stencils or the package doc.
2. Read the context of `docs/sandbox-howto.md`, the tail of `standalonestate/doc.go`, and the users of the theme fixture, to judge whether those hits are stale.
3. Read the rows of `websterengine/auditseverity_test.go` around line 116. The manifest had only the grep line.
4. Combined into call 3; no separate call.

I created no throwaway repositories.

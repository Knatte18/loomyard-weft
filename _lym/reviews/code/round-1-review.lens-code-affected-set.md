```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find everything outside the touched lines that calls, reads, asserts or describes it, and flag any of it the diff leaves wrong.

**Per change, the affected set and whether the diff covers it:**

- **`probeScript` moved from `tenting.go` to `writeprobe.go`.**
  - The only reader is `internal/tenting/tenting.go:756` in `Check`. Both files are in the same package, so the reference still resolves. Covered.
  - The `readLinePrefix` doc (`readprobe.go:12`) says "the probe script". It names no file, so it is still right. Covered.
  - The `checkTimeout` doc (`tenting.go:155`) says "the probe script", also with no file. Covered.
  - `docs/research/implementer-time-breakdown.md:187` says "probe script" about something unrelated (a session-bus probe). Not affected.
  - No doc, stencil or fixture names `tenting.go` as the script's home. The other `tenting.go` mentions in the repo are other packages' files. Covered.
- **The script's per-entry walk replaced by batched `chmod`; doc comments rewritten.**
  - The restore and cost wording appears only in the `probeScript` doc (`writeprobe.go`) and the `Check` doc (`tenting.go:719-724`). The diff updates both. The old "every other entry costs one open in the shell and no new process" sentence is gone from both.
  - Searches of `docs/`, `pattern/` and stencils for "owner bit added", "mode change could open" and "mode change" find no other description. Covered.
- **Effect on file length.**
  - `tenting.go` goes from 998 to 881 lines, and the new `writeprobe.go` is 134.
  - `cmd/lym/filelength_test.go` and nearby files hold no ratchet line for `internal/tenting`. Nothing forced. Covered.
- **`makeDeepDir` pulled out as a helper; `probe_test.go` header rewritten.**
  - Only `TestConfinement_CheckProbesWrites` and the new test call it, and both are updated. It lives in `_test.go`, as PATTERN-test-only-code requires.
  - The header describes the new test. No other test or `export_test.go` uses the probe internals. Covered.
- **New test `TestConfinement_CheckStartsNoProcessPerReadOnlyEntry`.**
  - It calls `tiergate.Require(t, 1)`, as PATTERN-test-speed requires.
  - It is not parallel because it uses `t.Setenv`, and a comment says so, as golang-testing requires.
  - Its temp files go through `t.TempDir` and `permkit.Chmod`, as PATTERN-test-isolation requires. Covered.
- **Repository rules and declared PATTERN changes.**
  - No PATTERN changes are declared, and the diff does not edit `PATTERN.md`. Nothing to land.
  - PATTERN-file-length, PATTERN-test-only-code, PATTERN-test-speed and PATTERN-test-isolation are all respected.
- **Commit messages and trailers.**
  - No commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer.
  - Commit 477aeb83's `Root-Cause:` trailer names the defect the diff removes: the walk called `opens` per entry, and `opens` ran `ls -ldL` and two `chmod`s each time. It names a defect, not a symptom.
  - The commit says "over ten thousand processes" and the summary says "over fifteen thousand". Three processes for each of 5196 files is 15,588, so both statements hold.

**Findings:** none. My lens found nothing in the affected set that the diff leaves wrong.

**Tool calls:**
1. Searched for `tenting.go`, `probeScript`, "probe script" and `writeprobe` across `.md`, `.go`, `.yaml` and `.txt` files. My context had no repo-wide list of what names the moved script or its old home.
2. Read `tenting.go`'s first lines and searched the file-length pattern and ratchet. I needed to know whether the move forced a file header or ratchet update.
3. Searched `cmd/lym/filelength_test.go` and the tenting test files for "tenting" and "probe". I needed to rule out a ratchet line and other tests that read the probe.
4. Searched docs for the probe's mode-change and restore wording. My context had no list of docs describing the restore guarantee.

I created no throwaway repositories.

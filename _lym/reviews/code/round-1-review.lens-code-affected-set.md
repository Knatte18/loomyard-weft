```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens on the tmuxrec diff, run from the handler's manifest.

**Per change, the set found and whether the diff covers it**

1. **`recordCommand` constant** (`internal/testkit/tmuxrec/recordings_realtmux_test.go:29`).
   - Reader: `recorder.Recording(recordCommand, …)` at `recordings_realtmux_test.go:80`, which stamps the value into `Source.Command` (`record.go:174` area). Covered.
   - The four `testdata/*.json` `source.command` lines carry the record command. All four are updated to the new constant's text. Covered.
   - Nothing else asserts the old command: no Go test reads `Source.Command` in tmuxrec, and no doc, stencil or `pattern/` file names `-tmuxrec.write` or `TestRecordings_RealTmux`. A grep of `docs`, `pattern`, `PATTERN.md` and `internal` `*.md` shows `docs/overview.md:2264` describes tmuxrec without naming a command. Covered.
   - `internal/testkit/ghrec/recordings_realgithub_test.go:30` is a separate record command for a different package. The summary's Design decisions section leaves it out on purpose, so it is outside the set this diff changes. Not a finding under this lens.
2. **testdata `source.command` edits** (`testdata/*.json`).
   - `pattern/PATTERN-test-stand-ins.md:56-60`: a recording names its source, and a test writes no new content into a recording. The edit is to the source line, which is metadata, not recorded answers.
   - The board entry says the fixer's successful re-record ran with `--host local` added, and the dates are unchanged at `2026-12-03`. The new line therefore names the command that produced the content. Covered, no finding.
3. **`Save` error text** (`tmuxrec.go:210-216`).
   - Callers: `recordings_realtmux_test.go:85`, which prints it through `t.Fatalf`, and the new `save_test.go:24`. Nothing else matches the old `tmuxrec: write recording:` text. `ghrec.go:222` is a separate package's own message.
   - Docs: the `Save` doc comment is updated. Covered.
4. **New `machinename` import in tmuxrec** (`tmuxrec.go:40`).
   - Rules: `pattern/PATTERN-owner-machine.md:48,79`, where the sole hostname source is `internal/machinename` and its scan targets `os.Hostname(`. The diff calls `machinename.Hostname`, which `machinename.go:163-164` documents as the raw-hostname reader for display text.
   - `PATTERN-leaf-packages`' `machinename` section limits what machinename imports, not who imports it. `session.go:99` already imports it in the same package. Covered.
5. **Package doc line** (`tmuxrec.go:23`). It describes the command's `--host local`, and no other doc restates it. Covered.

**Rubric checks within this lens**
- Declared PATTERN changes: the directive declares none, and the diff touches no `PATTERN.md` or `pattern/` file. Nothing to land.
- Commit messages and departures: no `Pattern-Departure:` trailer in `5e1e79c54`, `ea1a1049f` or `c1f7713e4`. Nothing to judge.
- Stencil wording: no stencil changed.

**Findings:** none.

**Tool calls**
1. One grep for readers of the old error text, `Source.Command` and `recordCommand`; docs, `pattern/` and `PATTERN.md` mentions of tmuxrec and `--host local`; and other importers of `machinename`. The manifest's earlier greps did not cover the old error-text string, `Source.Command` readers or the md mentions of `--host local`.

I created no throwaway repository.

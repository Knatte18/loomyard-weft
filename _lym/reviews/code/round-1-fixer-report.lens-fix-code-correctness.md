```yaml
lens: fix-code-correctness
outcome: reported
```

**Lens: fix-code-correctness.** Findings: one MEDIUM, one LOW.

**MEDIUM — `TheShortcutFromAHostShellIsNotRefusedAsAHostVerb` (`internal/areacli/area_test.go`, new subtest).** The test is not shown to run.
- Tier 2 skipped it: the kernel answers Landlock ABI 3 and `area_test.go:558` skips. The fixer ran `go vet` and no run of this subtest.
- The test would fail with the defect in place, if it runs. A shortcut refused over the hub would print the `is an area hub` text, the same text `AHostVerbOverTheRunningAreaRefuses` asserts, and `rig.run` returns that output.
- Unverified: whether `lym s` ends without a terminal. After `beam start` it runs `reed attach`, and the existing attach tests use `terminals.run` and `skipOnTerminalInput`, which suggests attach needs a terminal.
- If attach blocks, `rig.run` (`cli_test.go:87-93`) calls `t.Fatalf` once `lymTimeout` passes, and that would fail the test with no defect present.
- The fixer's own comment ("The attach step ends without a terminal") is an assumption, not something it read.

**LOW — the same subtest runs a bare `beam start` inside the running area.**
- It sits before `APaneRunsLymUnderTheAreaRoot` and the later subtests. Its side effects on them are unread: any dobby it brings up in the area, and the fresh `beam-start-<prime>-*.json` output file.
- The only output-file glob is at `area_test.go:1442`, in the earlier beam-start subtest, so the new subtest cannot break that count.

**Checked and fine:**
- `env_test.go`: `slices` and `strings` are used nowhere else in the file after the merge.
- The `SSH_AUTH_SOCK` entry last in `want` matches `env.go:120`.
- The fixer's red-check (break at `env.go:120`) made the merged subtest fail.
- The comment edits in `measure.go` and `doc.go` change no code.
- No signature changed, so no caller is affected.

Throwaway repositories created: none.

Tool calls (2 of 6):
1. `grep` over `area_test.go` for `rig.run` and `beam-start-` uses: my context lacked later uses of the output-file glob.
2. `grep -A12` for the `run` definition in the test files: my context lacked `rig.run`'s timeout and failure behaviour.

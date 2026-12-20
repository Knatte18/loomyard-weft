```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set lens: I checked every caller, test, doc and rule that the diff's changes force outside the lines it touches. One finding.

**Set per change**

1. **`orchStrandFullName` removed** (`internal/orchcli/start.go`).
   - The only remaining mention is in `_lym/landing/summary.md`, which correctly describes it as gone.
   - No code, stencil, spec or doc names it.
   - Covered.
2. **`orchReceiver` now takes the unlisted name from the `fixedOrchStrandName` seam.**
   - Production callers: `relaunchStrand` (start.go:820). It is reached from `startOrch` (start.go:673), `renewOrchAccount` (start.go:746, always with a listed strand) and `relaunchOrch` (start.go:802), which `restartForWatcher` (watch.go:256) calls.
   - Every construction of `orchCLI` goes through `wireCLI`, so the seam is never nil on a production path. That covers `BeamUp` (start.go:107), `BeamDown` and `CallerInOrchPane` (stop.go:51 and 62, through `wireHostCLI`), the other-hub CLI (remotecontrol.go:398), `commandOf` (cli.go:194) and every integration test that builds `&orchCLI{}`.
   - The untagged harness sets the seam (harness_test.go:114).
   - The sibling paths now agree on one name per worktree: `launchRemoteControlName` (remotecontrol.go:88) and `orchroute.StrandOf` (walk.go:41) already used `FixedStrandName`, and `orchAgentName` (watch.go:42) builds the same slugged name.
   - Covered.
3. **The missing-shortname refusal's text changed.** It now comes from `FixedStrandName` (walk.go:79) and drops "then run `lym beam start` again".
   - Nothing else asserts it: the grep for "shortname record" and "lym fabric shortname" across `internal`, `cmd` and `contracts` found no other site.
   - `PATTERN-refusal-way-forward` binds only webster, shed and loom, so `orchcli`'s shorter way forward breaks no listed rule.
   - The only test of the refusal no longer reaches the real text. That is the finding below.
4. **New `orchCLI` field `fixedOrchStrandName`** (cli.go:155–157). The doc comment is standalone and states what and why. Covered.
5. **File-length ratchet** (`cmd/lym/filelength_test.go`). `wc -l internal/orchcli/start.go` gives 1017, which matches the new entry (`PATTERN-file-length`). Covered.
6. **Beam assertion in `TestOrchInBeam`** (beam_integration_test.go:93–96). The `withdraw:`/`release:` strings match the fake's `"<method>:<receiver>"` format (fakecreel_test.go:15–16 and 60). Covered.
7. **Commit messages and departures.** The `Root-Cause:` trailer on 3477a3b names the defect the diff removes. No `Pattern-Departure:` trailer is present, and none is needed: the board Idea names `orchroute.StrandOf` while the diff uses `orchroute.FixedStrandName`, but no PATTERN entry is involved. Whether that difference is acceptable is for the scope lens, so I raise nothing here.
8. **Declared PATTERN changes.** The directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`. Nothing to raise.

**Findings**

- **Severity:** MEDIUM
- **Class:** design
- **Location:** `internal/orchcli/start_test.go:749-755`
- **Summary:** A loosened check with no `Loosened-Check:` trailer. The row of `TestStart_Refusals` that once removed the hub's shortname record and asserted `"shortname record"` and `"lym fabric shortname"` now stubs `fixedOrchStrandName` and asserts only `"no usable shortname record"`. That string is the stub's own text (line 752), so the row passes by construction. No test anywhere still checks the real missing-shortname refusal and its `lym fabric shortname` way forward:
  - no test in `internal/orchroute` mentions shortname;
  - the only test that names `FixedStrandName` is `remotecontrol_integration_test.go`, and it covers the prime's happy path only.
- **Evidence:** the diff at `002-internal-orchcli.diff:103-114`, walk.go:77–80, and the grep results described under change 3.
- **Fix:** move the dropped check into a test that reaches the real wiring. For example, a tier1 row over a `hubforge` hub with its shortname record removed, calling `orchroute.FixedStrandName`, or calling `orchReceiver` after `wireCLI`, and asserting both `"no usable shortname record"` and `"lym fabric shortname"`. The alternative is to revert the loosening.

**Tool calls**

1. Grep for old-name references, every `orchCLI{` construction site, asserts of the shortname message, and the line counts of start.go and cli.go. My context held none of these searches across the tree.
2. Read each `orchCLI` construction site to confirm it wires the new seam, and grep the test files for `FixedStrandName`. Only cli.go's hunk was in my context.
3. Read `wireHostCLI`, and grep the `orchroute` and `orchcli` tests for coverage of the no-shortname refusal. Neither was in my context.

I created no throwaway repositories.

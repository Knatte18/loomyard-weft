---
verdict: APPROVED
findings:
  - id: F1
    carries: F9
    severity: MEDIUM
    class: consistency
    location: internal/reedengine/spawn.go#launchStrandLocked
    summary: "The arbiter's ruling arbiter-r2-f23a98 accepts the launch-script window for this task and keeps the code, but orders a statement of the gap into _lym/landing/summary.md under ## Design decisions; the summary holds no such statement, so the description still reads as if every revived line is fully confined. Fix site is _lym/landing/summary.md, not spawn.go."
    fix: "Change no code: spawn.go and panebin.go stay as they are, per ruling arbiter-r2-f23a98. In _lym/landing/summary.md, under `## Design decisions`, add a bullet after the bullet that opens `The wrap applies to every revived strand`, reading: `A revived or launched line runs from a launch script at <anchor>/.lym/reed/launch/<guid>.sh, which the pane's shell sources outside every tent once its login shell boots. A tented process of the worktree may still rewrite that script between reed writing it and the pane's shell sourcing it. Closing this window is left to a later change.` Grounding: stageLaunchScript (internal/reedengine/panebin.go) writes the composed line to launchScriptPath under launchScriptDir(e.stateDir()), and launchStrandLocked (internal/reedengine/spawn.go) types sh.Source(path) into the pane. Unverified, as in the prior round: whether the hub's _tenter policy grants sessions writes to that directory; the statement says may, so it holds either way."
prior:
  - id: F8
    status: resolved
    answer: "_lym/landing/summary.md now says the status and runs strands stay tented until the lym build changes, keeps the opened-session end steps inside tenter, names RevivalWrap(dirs, worktreeRoot, paneDir, filter) and SetRevival(rewrite), adds the control-character refusal bullet, and lists the test claims the finding asked for; each matches the code read this round."
  - id: F9
    status: open
    answer: "Ruling arbiter-r2-f23a98 settles the code half: the gap is accepted and no code changes, and the diff has not changed spawn.go or panebin.go since. Its summary half is not done, so the finding is carried as F1, as consistency at MEDIUM."
---

### [MEDIUM] The change description omits the launch-script gap the round-2 ruling ordered stated

**Location:** `internal/reedengine/spawn.go#launchStrandLocked`; the fix site is `_lym/landing/summary.md`, `## Design decisions`.

**Issue:** `launchStrandLocked` stages the composed line through `stageLaunchScript`, which writes it to `<anchor>/.lym/reed/launch/<guid>.sh`, and types the source statement for that file into the pane.
The pane's shell runs outside every tent and sources the file only after its login shell boots, so a tented process of the worktree can still replace the script in that window.
Ruling `arbiter-r2-f23a98` accepts that gap for this task and keeps the code, on the condition that `_lym/landing/summary.md` states it under `## Design decisions` and says closing it is left to a later change.
The summary's `## Design decisions` bullets cover the rebuilt wrap, the whole line running inside tenter, the status and runs strands, the one-`sh -c` join and the file-length caps; none names the launch script or the window.
The round-2 fixer left F9 with no disposition, and the changes file for this round is empty, so nothing since has added it.

## Focus verdicts

- Focus 1, the launch-script window: the code was not changed to close it, and the record's ruling `arbiter-r2-f23a98` accepts the gap.
  The summary does not state it, which is F1.
- Focus 2, the summary against the code: every claim checked holds.
  `StrandCurrent` keeps a status or runs strand only while it is live and its sidecar names its guid and the current build, and both `loomcli/bootstrap.go` and `orchcli/runs.go` decide through it, so "until the lym build changes", plus the replacement of a strand that dies, is accurate.
  `RevivalWrap(dirs, worktreeRoot, paneDir, filter)` and `SetRevival(rewrite)` match the signatures.
  `revivalLine` unwraps first, filters the unwrapped line, then wraps through `lineInTenter`, as the summary says.
  A rewrite error returns from `launchRevivedLocked` before `launchStrandLocked` runs, and `Resume` and `AddStrandUnless` return it.
  The control-character refusal fires on the payload `stageLaunchScript` returns, so only when the script write failed, as the summary says.
  The listed tests assert what the summary says they assert.
- Focus 3, control characters in other engines' lines: none found.
  `codexengine.codexCommand` quotes its first turn, which is the single-line `launchPointer` or `skillLoadLine` text, and passes developer instructions, effort and hooks through `tomlString`, which escapes newline, tab and every other control character.
  Its resume line is the pane shell's exit.
  The POSIX and PowerShell `AppendLine` write an escaped `\n` or use `Add-Content`, never a raw newline.
  So the refusal in `launchStrandLocked` refuses no legitimate line.

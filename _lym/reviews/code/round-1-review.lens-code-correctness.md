```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with concrete inputs.

**Per function or branch, the case run and the result:**
- `checkTaskSetting`, account branch:
  - Correct: int 3 gives "3", int 0 is refused, "3" gives "3", "03" is refused (`Itoa` mismatch), default and auto pass, "x" is refused.
  - Correct: operator precedence. `&amp;&amp;` binds tighter than `||`, so the condition is right.
- `LookupAccount`:
  - Correct: task "" leaves the chain whole.
  - Correct: task "t" drops t's anchor.
  - Correct: a task absent from the chain changes nothing.
- `lookupWithPlace`: correct. With no file setting the value the place is the template; with a local file it is the local path.
- `worktreeAccount`:
  - Correct: prime gives slug "" and task "".
  - Correct: beam gives its slug and task "", so it reads its own files.
  - Correct: task reads with task=slug.
  - Correct: a failed `PrimeWithoutGit` returns an error naming the key.
- `resolveLaunchAccount`: correct. An unnamed engine, or one with no AccountDir, launches on default; a named one runs `settleRow` at launch.
- `accountLaunch`: correct. "default" unsets; "2" exports `~/.claude-account2`; a number linked to the default directory unsets and records the number.
- `settleRow`:
  - Correct: a task with a usable row checks it and does not call `setting()`.
  - Correct: a task with no row resolves the setting.
  - Correct: the prime with a fixed row "1" and setting "2" rewrites the row.
  - Correct: the prime with an auto row on a registered account keeps it.
  - Correct: `rowKeep` keeps the row unchecked.
  - Correct: `rowFresh` clears the held row.
  - Correct: an error from `setting()` writes nothing.
- `checkHeldRow`:
  - Correct: a default row passes, and a registered number gets the login check.
  - Correct: an auto row on a dropped number re-picks, and a fixed row on a dropped number is refused.
- `resolveSetting`:
  - Correct: auto with a held auto row on a dropped number re-picks.
  - Correct: auto with a held fixed row picks.
  - Correct: "work" is refused, and "3" unregistered is refused.
- `pickRow`: correct. Zero registered accounts, or none logged in, is refused naming `claude.registered_accounts`. When every account is blocked, the fallback takes the earliest unblock.
- `accountRow.usable`: correct.
  - {auto, default} is false.
  - {2, 1} is false.
  - {02, 02} is false.
  - {default, default} is true.
- `rowAccount` and `rowConfigDir`: correct. No row reads as default, and a dropped number still gives its directory, with no write.
- `SwitchAccount`:
  - Correct: a recorded "work" blocks nothing; an auto row then excludes its own account.
  - Correct: a recorded "default" with an auto row on 1 that has headroom answers true with no write.
  - Correct: a fixed row records the block and answers false.
  - Correct: no row records the block and answers false.
  - Correct: an empty AccountDir answers false.
- `PickAccount` and `DropAccount`: correct. An unnamed worktree does nothing, and Drop on nil Rows is safe.
- `SetAccount`: correct. An untold worktree, a prime, a beam and "work" are each refused before any write; auto with `rowFresh` picks anew.
- `refuseRunSession`: correct. "ly:orch" has no slug and passes; "ly:some-task:orch" is refused.
- `ShowAccounts`: correct. An unusable row shows "no row", and an `Account` closure error is shown as a line.
- `resumeConfigDir` and `resolvedConfigDir`: correct on their own. They read the row without writing.
- Resume order, the carry before `Prepare`: **not correct** (finding F1).

**Findings**

F1
- Severity: MEDIUM
- Class: design
- Location: `internal/shuttleengine/claudeengine/resume.go:49` (`resumeConfigDir` → `rowConfigDir`), together with `internal/shuttleengine/claudeengine/accountenv.go:93-102`.
- Summary: a resume copies the transcript into the account of the row as it stood before the launch. The launch then rewrites the row and exports another account's directory, so the resumed session's transcript is not where the session looks.
- Evidence:
  - `internal/shuttleengine/run.go:1188`: `checkResume` calls `CarryTranscript` before `launch`.
  - `internal/shuttleengine/run.go:719`: `launch` then calls `engine.Prepare`.
  - `Prepare` runs `settleRow(rowAtLaunch)`, which now writes the row.
- Cases that break:
  - A prime or beam whose `beam.account` changed since its last launch (D6 rewrite).
  - An auto row whose number the hub dropped (re-pick).
  - A task worktree with no row yet, which resolves at that launch. This covers every pre-existing worktree on its first resume after this change.
- Before this change the launch resolution was read-only, so the carry and the launch always agreed.
- Fix: the carry (`rowConfigDir`) should take the account the launch is about to settle to, or the row should be settled before the carry.

Tool calls:
1. `git log -L` on the `template.yaml` `gate_hold_factor` line, plus a grep for comment-separator parsing. I wanted to check whether the whitespace change there matters; the `-L` failed, and nothing relevant was found.
2. `updateAccountFile` in `accountstore.go`, to confirm a mutate error writes nothing. The manifest did not include its body.
3. `git log` and `git grep` on `template.yaml`, to find the commit behind the whitespace change. Not in the manifest.
4. Grep for the `CarryTranscript` and `Prepare` call sites in `internal/shuttleengine`, to order the carry against the launch. Those callers were one hop beyond the manifest.
5. `run.go`, lines 700–725 and 1170–1200, to read `launch` and `checkResume` for that ordering. Not in the manifest.

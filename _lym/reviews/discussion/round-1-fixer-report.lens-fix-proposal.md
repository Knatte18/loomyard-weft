```yaml
lens: fix-proposal
outcome: reported
```

Task: the fix-proposal lens. For each finding fixed as proposed, I looked for a case where the reviewer's proposal itself is wrong or breaks something elsewhere in the artifact.

Proposals with a case: F1, F2, F6, F14. The rest held up: F3, F4, F5, F7, F8, F9, F10, F11, F12, F13, F15, F17.

1. **MEDIUM — F1, D1: the board write checks the wrong machine.**
   - Changed text: D1 says `upsert` and `promote --account` "refuse a number the hub's `claude.accounts` does not list on the writing machine."
   - Case: the hub's machine file on the writing machine lists only `1`, and the entry's owner machine lists `1` and `2`. An entry naming `2` is refused, although its run would be allowed. In the reverse case, a number registered on the writing machine but not on the owner is accepted, and is caught only at Worktree-Create.
   - Worse, the refusal's way forward is to register `2` with `lym config claude --layer machine` on the writing machine. That gives this hub on that machine a path to account 2, which the added entry's rationale rules out ("must have no way to reach account 2").
   - Evidence: machine files are per hub and per machine (`configengine.MachineFile` = `ScratchDir(board)/&lt;module&gt;.machine.yaml`). The Constraints bullet `PATTERN-owner-machine` says "the numbers a run resolves are that machine's", meaning the owner machine's.
   - The check should read the owner machine's list, or run only when the writing machine is the owner. Otherwise D5 should stay the only gate.

2. **MEDIUM — F2, D4: "retired keys" leaves out `accounts`.**
   - Changed text: D4 says the message names `--unset` "with only the retired keys the refused file holds."
   - Under D4, `accounts` is not retired; it keeps its name with a new shape. Only `account_pins`, names, `config_dir` and weights are retired.
   - Case: a file holding only the old `accounts` list. Read literally, the message names no key at all.
   - This contradicts the revised D4 criterion, which expects the message to name `--unset accounts` alone.
   - Fix the wording to "the retired keys and an old-shape `accounts` the refused file holds."

3. **MEDIUM — F6, D2: the new refusal has unstated effects on every reader of the chain.**
   - Changed text: D2's new sub-bullet says that, for `beam.account`, a beam not on this machine "stops the resolution with an error naming the beam."
   - D7 has `hubgeom.EngineWorktree` fill the resolved `beam.account` into every `shuttleengine.Worktree` it builds. That includes the builds behind a resume probe and a transcript read, which D7 says "degrade as today."
   - D11's `lym board list --text` also shows D2's resolved value for every entry.
   - Case: a task owned by machine B under a beam whose worktree lives on machine A. With this fix, D7's fill (and any read-only engine build) and `--text` hit an error. The record does not say whether that error fails the whole listing or the read-only paths.
   - Neither D7 nor D11 was updated. One clause would cover it: the stop applies only where a value is applied (worktree creation and a launch), and readers show it as unresolved.

4. **LOW — F14, D7: "the run waits" is true only for a fixed row.**
   - Changed text: D7 says an unreadable old name "reads as no recorded account, so D9 records no block and the run waits."
   - Case: an `auto` row whose `account.json` holds an old name. D9's switch excludes "the launched account", which is now unknown, so it excludes nothing. With no block recorded, D8 may pick the very account that just hit its limit, relaunch, and hit the limit again.
   - D9 says only a fixed, missing, or no-candidate `auto` row waits, so the clause contradicts D9 for `auto` rows.
   - Either state that the `auto` switch falls back to the row's account as the launched account, or limit the clause to fixed rows.

5. **LOW — F1, D4: the transcript search covers listed numbers only, and drops a worktree whose number was unregistered.**
   - Changed text: "The Claude config directories lym searches for a transcript are `~/.claude` and the listed numbers' directories."
   - Case: a worktree whose row runs under `2`, after the operator removes `2` from the hub's `claude.accounts`. The transcript in `~/.claude-account2` is no longer searched. D7 says a resume probe or transcript read "degrade as today," and now degrades silently rather than finding the transcript.
   - A launch is refused anyway under D5's new check, but read-only consumers lose the transcript, and the record does not say so.
   - The search could also cover the directory the row's account names, as the F13 clause does for `account.json`.

Further tool calls: none.

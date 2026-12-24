# Add board actions: entries that run a configured script

The board gets a fourth entry kind, `action`, beside task, note and project.
An action names one script, such as a deploy, to run in the prime once the entries it waits on have landed.
Nothing starts a script yet, so a released action waits and cannot become done.
What depends on it is held until the action is removed, which meets the wait without the script having run.

## What changes

- A new hub-wide config module, `action`, holds `action.scripts`, which maps a name to `command`, `timeout_min` (default 60)
  and `operator_release` (default false).
  Every agent session, the hub's orch included, is refused a write of it through `--set`, `--unset` and the editor.
  The new autonomy row `set-action-script` leaves it to the operator at every level.
- An action has handle letter `A`, so a type label beginning with `a` is now refused.
  It carries only slug, title, brief, body, `script`, `depends_on`, park and status, and stands outside every project.
- Only the operator and an orch create, change or remove one.
  The exception is a done action, which any session may remove, so that a prune passes.
- Two autonomy rows are widened, and both give the orch the step at full autonomy:
  `release-draft` now covers a draft action whose script does not leave the release to the operator,
  and `note-remove-merge` covers removing an action.
- A new action is a draft.
  A write by hand releases a draft or failed action, or makes a released one a draft again;
  `running`, `failed` and `done` are left to the run of the script.
- A running action cannot be removed or renamed, and neither a running nor a done one takes a change of `script` or `depends_on`.
- An action is refused a new wait on an entry inside an open beam.
  The cycle check counts every action that is not done as waiting for every open front task of the prime.
- The README, the hub view and the static board page get an Actions section.
  `lym board list` gets an Action layer, and the hub view can release, draft, park and remove an action.

## Decisions to know

- An entry names a script, never a command line, so a board write cannot set the command itself.
  The script may still call tracked code that agents change.
- With `operator_release`, only a session with no strand name releases the action.
  That release is stamped on the entry with the script's name, but nothing checks the stamp against the script yet.
  An action released before the setting was turned on, or whose release a replay joins with another machine's change of `script`,
  stays released.
  Another session's change of `script` or `depends_on` on a stamped action makes it a draft again.
- The writer checks read the strand name, so they stop a mistaken write and not a determined agent.
  A script run by an action would have no strand name and pass as the operator,
  so set `operator_release` on every script whose tracked code agents change and you do not trust with your rights.
- `lym config` can now set one key inside an entry of a per-name map whose template holds no entry,
  through a declared shape in `internal/yamlengine`.

## To check by hand

- Not run: `TestConfigStrictness_PinnedCallSiteSets` and `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`.
  Run them with `go test ./cmd/lym -run '^(TestConfigStrictness_PinnedCallSiteSets|TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`.
- That a run's agent cannot withdraw a release by writing an empty status, which differs from null on an action:
  `actionWrite.judge` in `internal/boardengine/actionguard.go`.
- That a run's agent cannot rename an action: `Board.settleActions`, same file.
- That a replay lets the board's own strip of a removed wait through the lock on a running or done action:
  `replayedOwnWaits` and `checkActionLocks`, same file.
  It has two limits: a replayed raddle filing cannot move a running action's wait,
  and a removal refused for another reason can leave the strip in place.
- A raddle filing's move of a running action's wait on a direct write has no test.

## Merge danger

**Door:** one-way
**Blast radius:** board

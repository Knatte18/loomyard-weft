```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines they touch.

**Affected set per change**

| Change | Set found | Covered? |
|---|---|---|
| New role `RoleActionRunner` under `HubOwner` | `EndSubject` (root handover) | Covered: spared |
| | `EndRole`, `SuspendRole` and `EndRecord` users | Covered: they select by role or pid |
| | tender reap | Covered: the hub owner is never an orphan |
| | anchor change: `anchor.go:484` to `EndSparing` | **Not covered, F1** |
| Land lock now also held by the runner | `hibernateengine`, `hibernatecli`, `shedrun` and `battencli` texts, and the wait reason | **Not covered, F3** |
| | overview, new pattern file | Covered |
| Land waits moved to `primewaits.go` | `unboundedWaitFiles` | Covered |
| | `landfriction.go` and its test, Land outcome tests, `requireSeam` | Covered |
| | `PATTERN-daemon-wakeups` background | **Not covered, F2** |
| Effects moved to `primeeffects.go`, `CommandEnv` exported | `wire.go:922`, `land_test.go`, `RunDeploy`, `runRowCommand` | Covered: no stale names left |
| Log line `battencli: land pull` changed to `prime pull` | No reader found | Covered |
| `Store.Prune(now)` and the 7-day keep | `board.go`, tests, `boardengine/doc.go` | Covered |
| | `lym board prune` help | **Not covered, F4** |
| Five new `action_*` entry keys | replay table, events, runlock comment, upsert key comment, `Task` docs | Covered |
| `ViewEntry.Settled` and the row text | `board.html`, README row, hub view cell and test, `docs/hub-view.md` | Covered |
| New directory `.lym/action` | `lymdirs`, `fabriclayout` and its test, overview | Covered |
| | `PATTERN-lym-files` cache list | **Not covered, F5** |
| New module `action` | root command, module list, sandbox exclusion, overview tree | Covered |
| Dobby action step | tick doc, `doc.go`, `Deps`, wiring | Covered |
| Declared PATTERN changes | Both entries land with the declared text in `PATTERN.md` and in their background files | Covered |
| Stencils | The diff changes none; `board-entry-types-spec.md:25-30` still holds | Covered |
| Commit messages | No departure trailer and no measured claim. "Stop reasons unchanged" holds against the old `land.go` | Covered |

**Findings**

**F1: MEDIUM, design, `internal/fabriccli/anchor.go:484`**
- **Summary:** An anchor change of the prime kills a waiting action runner, and the action settles as failed.
- **Cause:** The call is `deps.EndDobbies(dobbies, runproc.RolePush, runproc.RoleSync, runproc.RoleOrch)`. For the prime it reaches `runproc.EndSparing` under `HubOwner` (`internal/fabriccli/anchordeps.go:275-278`), and `RoleActionRunner` is not in the spare list.
- **When it happens:** The verb takes the prime's parent lock first (`anchor.go:477`), so a runner that already holds that lock is safe. One still waiting for the land lock, or queued for the parent lock, gets SIGTERM.
- **Effect:** It leaves no outcome, so the dobby settles it as "the runner ended without an outcome". The script never started, so the action should have stayed released.
- **Rule broken:** The Goal's Takes line says an end of every process of the hub's owner "must spare or knowingly end the runner". The wait loop at `anchor.go:449-475` waits for passes and hub view actions but not for a runner.
- **Fix:** Wait the runner out in that loop, or spare the role.

**F2: MEDIUM, consistency, `pattern/PATTERN-daemon-wakeups.md` (list of unbounded waits)**
- **Summary:** The entry "batten's Land row land-lock wait in `internal/battenshed/land.go`" names a file that no longer holds the wait.
- **Evidence:** The wait is now `PrimeWaits.Lock` in `internal/battenshed/primewaits.go:51-89`, shared with the action runner. The diff added `primewaits.go`, `actionengine/runner.go` and `actioncli/hub.go` to `unboundedWaitFiles` (`cmd/lym/daemonwakeups_test.go:38-40`) but left the background file unchanged.
- **Fix:** Name `primewaits.go` and both users of the wait.

**F3: LOW, consistency, `internal/hibernatecli/deps.go:180`**
- **Summary:** Several texts still say only a landing holds the land lock, and hibernate's wait reason does not name an action.
- **Evidence:**
  - `hibernatecli/deps.go:180` and `hibernateengine/request.go:110` say "whether a Land row holds the land lock".
  - `shedrun/paths.go:628` and `battencli/paths.go:46` say the lock is one that "one landing holds for its whole body".
  - `hibernateengine/watch.go:609` gives the reason "the land lock is held". The record's Constraints say the wait reason "names the action when an action holds the lock".
- **Scope note:** The entry's package list has no hibernate package, so the reason itself may belong to a later part. The comments are stale because of this diff.

**F4: LOW, consistency, `internal/boardcli/cli.go:346-350`**
- **Summary:** The `lym board prune` help is now wrong for actions.
- **Evidence:** It says `--apply` "removes every task whose status is done". `Store.Prune` now keeps a done action for a week after it settled (`internal/boardengine/prune.go:20`), and the help does not say so.

**F5: LOW, consistency, `pattern/PATTERN-lym-files.md` (list "Everything else run-related under `.lym` is a cache")**
- **Summary:** The list omits the new run records and logs under `.lym/action`.
- **Evidence:** The diff adds that directory in `internal/lymdirs/dirs.go` (`ActionRunsDirName`) and `internal/fabriclayout/hubpaths.go:132-136`. The list names its siblings, such as the run process registry and the hibernate request.

**Tool calls (6)**
1. Grep of the `EndDobbies` callers and role lists: my context had the wiring but not the roles spared.
2. Grep of land lock and parent lock texts in pattern, docs, contracts and code: my context lacked the describing documents.
3. Grep of prune descriptions and leftover moved names: my context lacked the CLI help and the remaining callers.
4. Grep of the battenshed package doc, `.lym` directory users, child-process rules and action texts: my context lacked them.
5. Read of the `anchor.go` wait loop, `boardcli` help, the landing, lym-files and daemon-wakeups backgrounds, and the lock path comments: found by calls 1 to 4.
6. Grep of `operator_release` readers, scratch cleanup and the hibernate doc: my context lacked them.

I created no throwaway repository.

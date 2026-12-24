---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: "pattern/PATTERN-leaf-packages.md:46"
    summary: "internal/actionconfig imports internal/yamlengine, which the closed import set this diff declares for it does not allow"
    fix: "In pattern/PATTERN-leaf-packages.md, section `internal/actionconfig`, change the import line to: Imports only the standard library, `configengine`, `yamlengine` and `gopkg.in/yaml.v3`. Keep the import in internal/actionconfig/config.go, since ConfigSpec needs yamlengine.Shape for the keys inside a script. internal/yamlengine itself imports only the standard library and yaml.v3, and configengine already imports it, so the package stays a leaf."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: "internal/boardengine/actionguard.go#settleActions"
    summary: "A run's agent can rename an action, though D1 lets only the operator and an orch change one"
    fix: "Give settleActions a further parameter renamedTo string, and pass board.go's renamedTo in its call, which is already set there before the call and is empty for every other write. In settleActions, when renamedTo is not empty, the entry of write.after under it has kind KindAction and isOperatorOrOrchSession(b.strandName) is false, return actionWriterRefusal(b.strandName, renamedTo). Judge only the renamed entry itself, so a run agent's rename of an entry an action waits on still passes. Name the parameter in the doc comment. Add a row beside \"a run's agent removes none\" in actionPayloadRows of internal/boardengine/action_test.go: strand actionRunAgent, a draft action a, write b.Rename(\"a\", \"b\"), refusal \"only the operator and an orch\"."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: "internal/boardengine/actionguard.go#judge"
    summary: "A run's agent can turn a released action back into a draft by writing the empty string as its status, since the writer check reads null and the empty string as equal"
    fix: "In actionWrite.judge, widen the writer condition so an existing action also counts as changed when (before.Status == nil) != (now.Status == nil), beside len(changedFields(before, now)) > 0. checkActionStatus in the same file already makes that distinction. Leave replayFields and changedFields as they are, since the replay and the intake guard use them too. Add a row in actionPayloadRows of internal/boardengine/action_test.go: strand actionRunAgent, seed actionEntry(\"null\", \"\"), write setActionStatus(strPtr(\"\")), refusal \"only the operator and an orch\"."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: "internal/boardengine/actionguard.go#checkActionLocks"
    summary: "In a replay, the lock on a running or done action refuses the board's own strip of a removed wait, and the removal is then refused as a dangling dependency"
    fix: "Give checkActionLocks, and checkRunLocks which calls it, a parameter ownWait func(slug string) bool, and leave every slug it accepts out of both depends_on lists before they are compared; nil accepts none. The direct write in board.go passes nil (F5 changes that for a filing). In replay.go, add one field to replayRun that holds the slugs the commit takes off the board: those of parentTasks that commitTasks lacks. Also put in it each slug commitTasks adds whose id equals the id a removed entry had in parentTasks, which is how a rename shows, since Rename keeps the id. Fill it in Apply before the first changeEntry, and pass its lookup in both checkRunLocks calls, changeEntry's and removeEntry's, because each call judges the whole board against origin again. Put the helper that computes the set in actionguard.go, since replay.go holds 977 lines and its cap is 1000. Add a replay case in internal/boardengine/replay_test.go: origin holds a done action a waiting on the done task t, the commit removes t and strips it from a, and both changes land. Unverified: whether a replayed rename lands when the action stands ahead of the renamed entry on the board, because changeEntry then runs validateWrite before addEntry has added the new slug; leave that order as it is, since it is the same for a task."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: "internal/boardengine/board.go#boardCriticalSectionRollingBack"
    summary: "A raddle filing that moves a running action's wait to the filed parts is refused whole, though the goal lets a slug the board rewrites by itself through"
    fix: "With the ownWait parameter F4 adds, have board.go pass a function that accepts every slug when isFiling is true, and nil otherwise. That matches settleActions, which already receives isFiling as ownRewrite. A change of script stays refused. In the action section of internal/boardengine/doc.go, name the move a filing makes beside the strip and the rename that pass both locks."
  - id: F6
    severity: LOW
    class: design
    origin: handler
    location: "internal/boardengine/actionguard.go#checkRelease"
    summary: "The operator_release guard fails open on a board built without ActionScripts, so a session's release under the hidden --board-path flag passes"
    fix: "In actionWrite.checkRelease, before readScripts, return an error when w.scripts is nil: the release of the action cannot be checked, since this board reads no action config; way forward: run the verb from a worktree of the hub, without --board-path. The check runs only for a session with a strand name that releases an action, so the operator's release and every other write stay as they are. Leave readScripts' empty config for checkScript, which already refuses every name then."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: "internal/boardengine/actionentry.go#checkActionFields"
    summary: "Merging a note that records issues into an action is refused with the advice to drop an issues field the payload never carried"
    fix: "In checkActionFields, give the issues case its own way forward: drop the issues field, or, in a merge, fold the entry that records the issues into a task or a note instead. Keep the refusal and leave MergeTasks alone: the merge fills the field from the removed entries, and store.go may not grow."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: "internal/boardcli/cli.go:1208"
    summary: "The set-deps help says the verb serves a task or a note, though it also sets what an action waits on, under rules the help leaves out"
    fix: "Reword the Short to: replace an entry's depends_on list. Reword the first line of the Long to: Replace the full depends_on list of an entry wholesale; an action takes no wait on an entry inside an open beam, and no change while it runs or once it is done. Edit the two existing lines and add none, since cli.go may not grow. Unverified: whether the longer line keeps the help within its length cap; when it does not, shorten the line."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: "README.md:218"
    summary: "The README's names table still defines the board as the hub's list of tasks, notes and projects, while this diff adds actions to the same definition elsewhere"
    fix: "In the board row of the table, write: the hub's list of tasks, notes, projects and actions."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: "internal/boardengine/owners.go:59"
    summary: "The comment on OwnerEntry.IsTask lists the other kinds and leaves out the action"
    fix: "Change the comment to: IsTask reports whether the entry is a task."
---

The change builds what the goal asks for, and it leaves `holds`, `replaces_lym` and `holds_landings` out as the goal says.
One listed rule is broken, which makes the verdict BLOCKING; its fix is one line.
The other findings are gaps at the edges of the new guards and three stale texts.

I judged everything by reading the code; no build, test or gate was run in this review.

### [BLOCKING] The declared import set of `internal/actionconfig` is wrong

**Location:** `pattern/PATTERN-leaf-packages.md:46`

**Issue:** The section this diff adds says the package "Imports only the standard library, `configengine` and `gopkg.in/yaml.v3`."
`internal/actionconfig/config.go:15` also imports `internal/yamlengine`, for the shape in `ConfigSpec`.
Commit `92866ac27` added that import after `8e1952112` had written the rule.

### [MEDIUM] A run's agent can rename an action

**Location:** `internal/boardengine/actionguard.go`, `settleActions`

**Issue:** `boardCriticalSectionRollingBack` renames the slug in the loaded entries before it calls `settleActions`.
The removal loop therefore finds the action kept, and `judge` compares only `replayFields`, whose key is the slug and never a compared field.
`Store.Rename` checks no writer, so `Rename("a", "b")` from `ly:some-task:weaver` on a draft action is saved.

### [MEDIUM] A run's agent can withdraw a release with an empty status

**Location:** `internal/boardengine/actionguard.go`, `judge`

**Issue:** `replayFields` compares the status through `statusText`, which gives the same text for null and for `""`.
A run's agent that sets `""` on a released action passes the writer check.
`checkActionStatus` then allows it as a return to draft, and `applyDraftRule` stores `draft`.
The write goes through `lym board set-status`, which passes the empty string on as it stands.

### [MEDIUM] The replay refuses the board's own strip of a wait

**Location:** `internal/boardengine/actionguard.go`, `checkActionLocks`

**Issue:** `FabricReplay.Apply` runs the changed entries first and the removals afterwards.
When it applies the stripped `depends_on` of a done or running action, the removed entry is still on origin's board, so `keptDependencies` strips nothing and the change is refused.
`removeEntry` then refuses the removal, since the action still names the slug.
A prune or removal whose push was rejected is lost this way, and a rename leaves the entry on origin under both slugs.
The goal lets such slugs through, and `doc.go` says both that they pass and that the locks hold in the replay.
A task a run holds has a similar limit already, but for a done entry it is new.

### [LOW] A raddle filing cannot move a running action's wait

**Location:** `internal/boardengine/board.go`, `boardCriticalSectionRollingBack`

**Issue:** `settleActions` is told that a filing moves waits by itself, but `checkRunLocks` is not.
`repointDependents` lets a running action through, because `RunHolds` does not match the plain status `running`, and the lock then refuses the whole filing.
The case is rare: the running action must still wait on an open run entry, such as one reopened after the action started.
A done action is not affected, since `repointDependents` skips done entries.

### [LOW] The release guard passes when no config is read

**Location:** `internal/boardengine/actionguard.go`, `checkRelease`

**Issue:** `readScripts` returns an empty config when the board has no reader, and an empty config marks no script as `operator_release`.
`internal/boardcli/cli.go:164` builds such a board under `--board-path`, and the strand name is still set on it.
An orch's release of an operator script therefore passes there, while D6 refuses it from every session with a strand name.
The flag is hidden and internal, so the reach is small.

### [LOW] A merge into an action gives advice the caller cannot follow

**Location:** `internal/boardengine/actionentry.go`, `checkActionFields`

**Issue:** `MergeTasks` carries the issues of the removed entries into the payload.
The refusal then tells the caller to drop an `issues` field they did not write.
The refusal is right and nothing is saved; only the way forward is wrong.

### [LOW] The `set-deps` help leaves out actions

**Location:** `internal/boardcli/cli.go:1208`

**Issue:** The short and long help name "a task or a note".
The verb also sets what an action waits on, and an action has three refusals of its own there.

### [LOW] The README's definition of the board leaves out actions

**Location:** `README.md:218`

**Issue:** The row reads "the hub's list of tasks, notes and projects".
The diff adds actions to the same definition in the overview and the glossaries.

### [NIT] The comment on `IsTask` lists the kinds incompletely

**Location:** `internal/boardengine/owners.go:59`

**Issue:** It says "a task and not a note or a project", which no longer covers every other kind.

## Rejected

- `script` and `operator_release` in `eventValuedKeys` as unrequested scope (code-scope, NIT): both are new entry fields, and the event record needs their values to show who changed what a release covers.
- A done action's removal by a run's agent: the exemption lets a landing's prune pass, and D1 names creating and changing an action, not clearing a finished one.
- `EndBeam` turning a beam's front task into one of the prime with no cycle check: the goal puts the check on a write of `depends_on`, and this write changes none.
- Missing refusal rows for `short_name`, `review_pull_request` and `beam`: the rows run one list in `checkActionFields`, and none of these is a costly or previously broken case.
- The `--print` line dropped from the config help: the flag's own description still says it.
- The upsert help's `"status" string — its status`: the former "lifecycle status" named no value either.
- The hub view's `Edit…` form on an action: it offers only title, brief and body, which an action carries.
- An upsert with `--record-file` marking an action as discussed: it refuses an entry with no stored record, and `checkDiscussedPayload` refuses the flag by hand.

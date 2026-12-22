---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    location: internal/shuttleengine/accountrelaunch.go:242
    summary: "Runner.RelaunchUnderAccount lost its only caller with internal/loomcli/brokerrun.go and stays as code no main package reaches, against PATTERN-test-only-code and the goal's removal of what shuttleengine holds only for the broker."
    fix: "Delete the exported method Runner.RelaunchUnderAccount with its doc comment (accountrelaunch.go, from line 235 to the method's closing brace); keep the unexported relaunchUnderAccount, which other relaunches call. Delete the two-line paragraph on Runner.RelaunchUnderAccount in internal/shuttleengine/doc.go:186-187 with one of the blank comment lines around it. In internal/shuttleengine/completionsignal_enforcement_test.go delete the comment bullet at lines 134-135 and the map row \"RelaunchUnderAccount [Errorf]\" at line 171. Every helper the method calls (FindRun, ErrNoRunRecord, normalizeAttachSpec, reconstruct, reseedAfterRelaunch) has another production user, so none goes with it. Add no allowlist entry."
    origin: lens:code-scope
  - id: F2
    severity: BLOCKING
    class: scope
    location: internal/tenting/tenting.go:777
    summary: "Confinement.StartLimit lost its only caller with internal/fabricengine/hostgit.go and stays as code no main package reaches, against PATTERN-test-only-code and the rule to delete from internal/tenting what this cut leaves unused."
    fix: "Delete the method StartLimit and its doc comment at internal/tenting/tenting.go:776-779. Keep timeLimit, which the check starts use. Add no allowlist entry."
    origin: lens:code-affected-set
  - id: F3
    severity: MEDIUM
    class: scope
    location: internal/fabricengine/hubpull.go:98
    summary: "runBoardPull still compares the board's HEAD before and after the pull, with a comment about a pull the host runs for a tent; that route is removed, so the comment is false and the comparison is leftover."
    fix: "In runBoardPull delete the two comment lines at 98-99, the headBefore line, the headAfter line and the headMoved line, and set Grew to `env.rec.Len() > before`. That is the form the function had before commit 3110d4d13 added the comparison for host pulls. Keep headOrEmpty, which coalesce.go and pushanchored.go use."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: scope
    location: docs/design/gui/spec.md:85
    summary: "The GUI spec still gives the tenting switch four states and an `shim` click, though the goal is done only when no current doc names the shim."
    fix: "At docs/design/gui/spec.md:85-86 change \"four states\" to \"three states\" and \"`on`, `shim` and `off` each set the hub's tenting\" to \"`on` and `off` each set the hub's tenting\". Leave the `n/a` sentence as it is."
    origin: lens:code-affected-set
  - id: F5
    severity: MEDIUM
    class: consistency
    location: pattern/PATTERN-lym-files.md:3
    summary: "The entry's opening line still exempts host stage dirs in `lym-host` from lymtemp, while its Temp root section now names the stand-in login file as the one exception."
    fix: "In pattern/PATTERN-lym-files.md:3 change \"temp via `lymtemp` bar host stage dirs in `lym-host` and a tented start's stand-in login file\" to \"temp via `lymtemp` bar a tented start's stand-in login file\"."
    origin: lens:code-affected-set
  - id: F6
    severity: MEDIUM
    class: consistency
    location: docs/overview.md:380
    summary: "The edit of the internal/loomcli/ tree entry removed its line break, so the internal/loomcore/ entry is fused onto the same line."
    fix: "In docs/overview.md:380 insert a line break between \"for `lym loom drive`\" and \"├── internal/loomcore/\", so each package has a line of its own in the tree."
    origin: lens:code-affected-set
  - id: F7
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:37
    summary: "The description says the reed, batten and other verbs fail inside a tent where the terminal server's socket is blocked, but `lym reed down` and a pair's session end ignore the failed kill, delete the reed state of a session that may still run, and can report success."
    fix: "Correct the bullet at _lym/landing/summary.md:37; build no new refusal, since the decision record says to build nothing in place. Keep that most of these verbs fail at the socket, and add that `lym reed down`, `lym batten cancel` and a pair's teardown are no longer refused before they end anything, that Engine.Down ignores a failed kill-session and still deletes the worktree's `reed.json`, launch scripts and strand identity records, so the session can keep running with its state gone, and that these verbs belong in a host shell. Add that a missing socket reads as no live session in `lym batten cancel`'s check. Unverified: no tent was started, so how the blocked socket fails there, and whether the reed and server locks can be taken there, is read from the code and the policy alone."
    origin: lens:code-correctness
  - id: F8
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:30
    summary: "The description limits the broken `git` to a session that started with `shim` and is resumed, but a session already running at `shim` breaks too once the lym binary is replaced, because its shim script runs the removed `gitshim` verb."
    fix: "Reword the bullet at _lym/landing/summary.md:30 to cover both cases: a session started with `shim`, whether it is still running when the new lym binary is installed or is resumed or revived later, has the old shim directory first on its PATH, and `git` fails there because the script runs the removed `lym gitshim`. Keep the way forward, which is to start such a session anew, and say to do it when the binary is installed."
    origin: handler
  - id: F9
    severity: LOW
    class: consistency
    location: internal/gitrepo/refscan.go:273
    summary: "The doc comment of ConfigEntries still says git answers for a handle that runs git through a wrapper, a kind of handle the diff removed."
    fix: "In internal/gitrepo/refscan.go replace the lines \"`git config --get-regexp` answers instead for a handle that runs git through a wrapper.\" and \"It also answers a pattern that is no Go regular expression, or that has a leading `!` or an upper-case letter.\" with one line: \"`git config --get-regexp` answers instead for a pattern that is no Go regular expression, or that has a leading `!` or an upper-case letter.\" Keep the line after them."
    origin: lens:code-affected-set
  - id: F10
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:55
    summary: "The Not run section leaves out two changed tier0 tests in cmd/lym that the latest verify call did not run: TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet and TestShuttleStop_RemoveStrandOnlyInAllowedPackages."
    fix: "Add to `## Not run` in _lym/landing/summary.md that the verify call did not run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet and TestShuttleStop_RemoveStrandOnlyInAllowedPackages in cmd/lym, with the call that runs them: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet|TestShuttleStop_RemoveStrandOnlyInAllowedPackages)$'"
    origin: handler
---

The removal does what the goal asks.
The commands keep their plain branch, a stored `shim` value reads as off, and the two relocated functions match their source.
What remains is code the cut left without a caller, text that still describes the removed parts, and gaps in the change description.
This review is from reading alone: I ran no build, test or gate.

### [BLOCKING] `Runner.RelaunchUnderAccount` has no caller left

**Location:** `internal/shuttleengine/accountrelaunch.go:242`
**Issue:** At the base its only caller was `internal/loomcli/brokerrun.go:452`, which the diff deletes.
At HEAD the name stands only in its definition, in the package doc and in the audit table of `completionsignal_enforcement_test.go`.
`PATTERN-test-only-code` asks that every production function is reachable from a `main` package.
The goal asks for the removal of what `shuttleengine` holds only for the broker.

### [BLOCKING] `Confinement.StartLimit` has no caller left

**Location:** `internal/tenting/tenting.go:777`
**Issue:** At the base its only caller was `internal/fabricengine/hostgit.go:202`, which the diff deletes.
HEAD holds the definition alone, so it breaks the same PATTERN entry.
The decision record asks that `internal/tenting` loses what this cut leaves unused.

### [MEDIUM] `runBoardPull` keeps the comparison made for host pulls

**Location:** `internal/fabricengine/hubpull.go:98`
**Issue:** The comment says "A pull the host runs for a tent records nothing in env.rec, so the board's HEAD is compared too."
Commit `3110d4d13` added the comparison, and its message gives that as the reason.
`Bolt.Pull` now always runs in process and records in the run's record what moved.
The two HEAD reads on each board pull therefore serve nothing.

### [MEDIUM] The GUI spec still offers the `shim` state

**Location:** `docs/design/gui/spec.md:85`
**Issue:** The spec says the switch has "four states" and that "`on`, `shim` and `off` each set the hub's tenting with one click".
The switch takes only on and off now, and the file lies outside the two directories the goal exempts.

### [MEDIUM] The opening line of `PATTERN-lym-files` names a removed exception

**Location:** `pattern/PATTERN-lym-files.md:3`
**Issue:** The line exempts "host stage dirs in `lym-host`", which no code makes any more.
The Temp root section of the same file now says "The one exception is the empty file that stands in for an account's login file".

### [MEDIUM] Two package entries share one line in the overview tree

**Location:** `docs/overview.md:380`
**Issue:** The line reads "for `lym loom drive`├── internal/loomcore/".
The two entries stood on separate lines at the base.

### [MEDIUM] The description misstates what session-ending verbs do inside a tent

**Location:** `_lym/landing/summary.md:37`
**Issue:** The bullet says the verbs "take the plain path and fail where the tent blocks the terminal server's socket".
`Engine.Down` logs a failed `kill-session` at Debug, goes on, and deletes `reed.json`, the launch scripts and the identity records.
With the socket absent, `noReedSessionLeftLocked` reads the error as no server, so `Down` can return success.
`endReedSession` calls `Down` while the task worktree is present, so a pair's teardown and `lym batten cancel` take the same path.
The base refused `lym reed down`, `EndForCancel` and `EndSession` inside a tent before they ended anything.
`pairSessionLive` in `internal/battencli/cancelcmd.go` likewise reads a missing socket as no live session.

### [MEDIUM] The description leaves out `shim` sessions that are already running

**Location:** `_lym/landing/summary.md:30`
**Issue:** The bullet covers only a session that "is resumed after this change".
The shim script runs the `gitshim` verb of the installed lym binary, and that verb is gone.
A session running at `shim` therefore loses `git` as soon as the binary is replaced.
A revived strand has the same fault, because `tenting.Unwrap` no longer reads the stored shim line and returns it unchanged.

### [LOW] `ConfigEntries` still describes a handle that runs git through a wrapper

**Location:** `internal/gitrepo/refscan.go:273`
**Issue:** The diff removed the wrapped handle and corrected the comments of `readsInProcess` and `configListingInProcess`, but missed this one.

### [LOW] Two changed tests are missing from the description's account of what was not run

**Location:** `_lym/landing/summary.md:55`
**Issue:** The review directive lists both tests as changed and not run by the latest passing verify call.
`## Not run` names only "No live LLM session was started inside a tent on this change."
The call that runs them is
`lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet|TestShuttleStop_RemoveStrandOnlyInAllowedPackages)$'`.

## Rejected

- `TestSandboxVerbs` in `internal/hardencli` moved onto one worktree without a decision asking for it (lens code-scope):
  the description discloses it with process counts and says every assertion is kept, and the goal needs its gates to pass.
- A policy that still declares `git_shim_dir` gets no refusal of lym's own (lens code-correctness):
  the description says such a hub is refused until the operator approves the shipped policy, and a new case would build something in place.
- `tenting.Unwrap` should still read the stored shim line (lens code-correctness, finding 3):
  the description already tells the reader to start such a session anew, so only its scope is wrong, which F8 covers.
- The empty answer of `HubStrands` in `internal/creelcli/goclient.go` inside a tent (lens code-correctness, finding 2):
  the lens did not trace what its callers do with it, and I found no wrong result to name.
- Commit `0dea72258` is titled `fix:` and carries no `Root-Cause:` trailer:
  the goal asks for no bug fix, and the commit completes this change's own removal.
- The deleted `internal/shuttleengines/access_test.go` leaves `Access` without a test of its own:
  its rows checked the choice between broker and engine, and that choice is gone.
- `machinecli/setup.go` compares the switch with off, which a stored `shim` might miss:
  `UnmarshalYAML` turns `shim` into off when the config is read.

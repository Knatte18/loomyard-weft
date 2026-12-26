---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    location: pattern/PATTERN-daemon-wakeups.md:19
    summary: "The Backoff bullet now exempts shuttle's `Wait` and `lym orch watch` from the backoff rule, an exception the old text did not state, though the code is not plainly right."
    fix: "In the Backoff bullet's list that starts `These waits keep a fixed interval while they spawn:`, drop shuttle's `Wait` and `lym orch watch`, and keep the other three: shuttle's load-turn hold, the peer service's discovery loop and the Windows host's status feed, whose fixed intervals the old text stated. In `_lym/landing/summary.md`, take shuttle's `Wait` and `lym orch watch` out of the `PATTERN-daemon-wakeups` item under `The text now follows the code`, and add an item under `It is not plain which side is right here, so the text is as it was` saying that both poll at a fixed interval, while the backoff rule asks a wake that spawns to double its wait. Change no code. Unverified: that every wake of shuttle's `Wait` spawns a process; I read that it calls reed's `Status` at `internal/shuttleengine/wait.go:1291`, not what `Status` runs."
    origin: lens:code-scope
  - id: F2
    severity: MEDIUM
    class: design
    location: pattern/PATTERN-peer-join.md:78
    summary: "The relay and SSH sections lost their admission rules, and line 11 still says that Linking through a relay below holds the rule for an introduced peer, which that section no longer does."
    fix: "In the section `Linking through a relay`, put back as bullets above the `Bound:` line the old text's rules: `An introduction holds a name, a key and a role, and passes over a proven link alone.`, `An introduced key counts as recorded only once a connection has proved it.`, `An introduction never replaces a recorded key or name, and a block holds whichever relay introduces the machine.` and `A block or a forget of a relay drops the peers known through it alone.` In the section `Linking over SSH`, after the bullet on the key line at line 66, put back `The peer service serves the SSH link's socket only for a proven key of an entry admitted over SSH.` The file is 6,859 bytes, so it stays under the cap."
    origin: handler
  - id: F3
    severity: LOW
    class: scope
    location: pattern/PATTERN-daemon-wakeups.md:50
    summary: "The last bound lists the current files that `unboundedWaitFiles` leaves out, a list of current files that goes stale unnoticed."
    fix: "Keep the sentence `unboundedWaitFiles` does not hold every unbounded wait, end the bullet there with a clause saying that review holds the others, and delete the sentence that starts `Outside it are those in`. In `_lym/landing/summary.md`, delete `The text now names those files as a bound.` and say instead that the text states the gap as a bound."
    origin: lens:code-scope
  - id: F4
    severity: LOW
    class: consistency
    location: PATTERN.md:18
    summary: "Eleven entries carry no `(test)` marker although their backgrounds name a test that enforces a member rule, against the marker rule in `internal/pattern/doc.go`."
    fix: "In `PATTERN.md`, add `(test)` after the rule text's final period and before the ` — [background]` link, as the marked entries have it, on the entries `PATTERN-leaf-packages`, `PATTERN-config-layers`, `PATTERN-fabric-core`, `PATTERN-single-repo-hub`, `PATTERN-owner-machine`, `PATTERN-loom-core`, `PATTERN-run-fsm`, `PATTERN-autonomy-module`, `PATTERN-child-processes`, `PATTERN-lym-release` and `PATTERN-test-stand-ins`. The marker is not counted in the entry's text length, and the overview stays far below `HeadroomBytes`. Leave the other unmarked entries as they are."
    origin: lens:code-affected-set
  - id: F5
    severity: LOW
    class: scope
    location: pattern/PATTERN-fabric-boundary.md:86
    summary: "The bound that the destructive guard does not see the `os.Root` removal in `hubworkspace_write.go` is gone, and so is the pointer to the allowlist that names the excepted files."
    fix: "After the list of three exceptions under `Destruction chokepoint`, before the paragraph that starts `Every executor that deletes`, add: `destructiveGuardAllowlist` in `cmd/lym/destructiveguard_test.go` names each file of the third kind with its reason. Then add: Bound: the `os.Root` removal in `hubworkspace_write.go` matches no banned token, so review holds it. The file is 9,682 bytes and the cap is 10,240, so keep the addition under 500 bytes."
    origin: handler
  - id: F6
    severity: LOW
    class: scope
    location: pattern/PATTERN-leaf-packages.md:43
    summary: "The reasons for the import caps of `agentconfig`, `reviewbudget` and `consoletitle` were cut and stand in none of those packages' docs."
    fix: "Add three rows to the table under `What the tests do not show`: `agentconfig`: shuttle, its engines and every spawning package read its `agents.yaml`, so it imports none of them; `reviewbudget`: the tapestry and darn configs build on its key family, so it imports neither engine; `consoletitle`: `fabricengine`, which learns nothing of the board, forms a workspace title with the function the board's titles use, so it imports no lym package. The wording is the base text's, shortened."
    origin: handler
  - id: F7
    severity: LOW
    class: consistency
    location: pattern/PATTERN-fabric-boundary.md:45
    summary: "The merged push bullet says every refused tip stays under its local tag, which the old text said only of archive tags."
    fix: "In the bullet that starts `A push of a code branch, a rescue branch`, replace `such a tip stays under its local tag` with `an archive tag so refused stays local`."
    origin: handler
  - id: F8
    severity: LOW
    class: consistency
    location: pattern/PATTERN-test-speed.md:100
    summary: "Two sentences were shortened until they no longer read alone: `a deeper file does not run it in a narrowed gate` and `on no other `all` key`."
    fix: "At line 100, write: Bounds: a file nested deeper than the patterns reach does not run the guard in a narrowed gate, though a whole gate does, and the skip matches by name across packages. At line 26, replace `on no other `all` key` with `on no other key of scope `all``. The file is 9,868 bytes and the cap is 10,240, so both fit."
    origin: handler
  - id: F9
    severity: NIT
    class: design
    location: internal/pattern/check_test.go:132
    summary: "`checkBackgrounds` reports a background file it cannot read under the kind `oversize-background`, which says something false about the file."
    fix: "In `internal/pattern/check_test.go`, declare `KindUnreadableBackground = \"unreadable-background\"` beside `KindOversizeBackground`, and use it for the finding in the `fs.ReadFile` error branch of `checkBackgrounds`. Add no test."
    origin: lens:code-correctness
---

# Code review, round 1

The rewrite keeps the rules in nearly every file, the cap is built as the entry asks, and no file needs an exception.
Two backgrounds need work: one gained an exception to its rule, and one lost admission rules that another line of it points at.
Neither blocks.

### [MEDIUM] The backoff rule gained two exceptions
**Location:** `pattern/PATTERN-daemon-wakeups.md:19`
**Issue:** The base text said that a wake which spawns a process or captures a pane doubles its wait.
It listed `lym orch watch` and shuttle's `Wait` as waits under that rule, with no fixed interval noted for either.
The new text exempts both.
The code does poll at a fixed interval: `internal/orchengine/watchloop.go:19` says "most ticks spawn tmux", and `Run` calls `Tick` every poll interval.
That is code departing from the rule, not code that is plainly right.
The entry says to leave the text in such a case and name it in the change description.
The other three waits in the list had their fixed intervals in the base text, so they are no change.

### [MEDIUM] The peer-join background lost its relay and SSH admission rules
**Location:** `pattern/PATTERN-peer-join.md:78`
**Issue:** The base text held four rules on introductions: what one holds and that it passes over a proven link alone,
that an introduced key counts only once proved, that it never replaces a recorded key or name and that a block holds,
and that a block or forget of a relay drops the peers known through it alone.
It also held that the SSH link's socket is served only for a proven key of an entry admitted over SSH.
All five are gone from the file.
They stand in the `doc.go` of `lymnet/peerservice` and `lymnet/peerengine`, so no text is lost,
but they decide who a machine admits, and the entry keeps rules in the background.
Line 11 still sends the reader to the relay section for "the rule for an introduced peer", and the section no longer has it.

### [LOW] A list of current files was added
**Location:** `pattern/PATTERN-daemon-wakeups.md:50`
**Issue:** The bound that `unboundedWaitFiles` does not hold every unbounded wait is worth keeping.
The file names after it are a list of current files, which the entry says goes.
Nothing fails when one of them joins `unboundedWaitFiles`.

### [LOW] `(test)` markers do not match the backgrounds
**Location:** `PATTERN.md:18`
**Issue:** `internal/pattern/doc.go` says the marker is left out for a rule held by review alone,
and on a cluster entry means that at least one member rule is test-enforced.
The backgrounds of eleven unmarked entries name an enforcing test.
The missing markers are older than this diff, but the diff adds test names to several of these backgrounds,
and the entry asks for the lines of `PATTERN.md` to be reviewed.

### [LOW] The destructive guard's blind spot is no longer named
**Location:** `pattern/PATTERN-fabric-boundary.md:86`
**Issue:** The base text said that `destructiveGuardAllowlist` names each excepted file,
"bar `hubworkspace_write.go`, whose `os.Root` removal matches no banned token".
`internal/fabricengine/hubworkspace_write.go:86` still calls `root.Remove`, and the guard bans `os.Remove(` and `RemoveAll(`.
My search of `cmd/lym` and `internal/fabricengine` found the bound stated nowhere else.

### [LOW] Three leaf packages lost the reason for their import cap
**Location:** `pattern/PATTERN-leaf-packages.md:43`
**Issue:** The base text said why `agentconfig`, `reviewbudget` and `consoletitle` import so little.
The new file only lists them under their class, and their package docs do not give the reason.
The change summary says that what was cut already stood in the code's documentation, which does not hold for these three.

### [LOW] The local-tag clause now covers every push
**Location:** `pattern/PATTERN-fabric-boundary.md:45`
**Issue:** The base text said of the archive tags of a discard or an earlier teardown that a refused tip "stays under its local tag".
The merged sentence says it of a code branch and a rescue branch too, which have no such tag.

### [LOW] Two test-speed sentences are too short to read alone
**Location:** `pattern/PATTERN-test-speed.md:100`
**Issue:** "a deeper file does not run it in a narrowed gate" does not say deeper than what, or what "it" is.
The base text said "a file nested deeper than a guard's patterns reach".
At line 26, "on no other `all` key" drops the word scope, which is what `all` names there.

### [NIT] A read failure is reported as an oversize file
**Location:** `internal/pattern/check_test.go:132`
**Issue:** A dangling symlink under `pattern/` gives the finding kind `oversize-background` with the message "cannot read …".
The message is right and the test still fails, so only the kind is wrong.

## Rejected

- `internal/gitexec/confine_unix_test.go:20` cites a "Repository programs" rule said to be gone (lens code-affected-set): the heading `## Repository programs` and its rule stand in `pattern/PATTERN-gitrepo-client-boundary.md`, as in the base.
- `internal/loomcli/finalize_queue_bisect_test.go:35` claims an exception that `PATTERN-test-stand-ins` does not state (lens code-affected-set): the base text did not state it either, and the change summary already names the case.
- The bounds of the testkit kits left `PATTERN-test-isolation`: the package docs of `lymbin`, `testmain`, `tmuxkit`, `llmkit` and `execkit` each state theirs.
- The orphan-pair rules left `PATTERN-pair-remote`: `internal/dobbyengine/doc.go` states the grace and who reads the pairs, and the rule that every teardown goes through `internal/pairteardown` stands.
- `PATTERN-hub-events` and `PATTERN-child-processes` lost statements on unknown keys, hand edits and who removes a record: the package docs of `internal/hubevents` and `internal/runproc` state them.

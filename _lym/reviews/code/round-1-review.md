---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go:564
    summary: "Inside a tent the nested start's TMPDIR lies where the outer tent grants no execute, so go test cannot run the test binaries it links there and the gate tier still does not run."
    fix: "In forAgent's PlaceholderTmpdir branch, when Inside() is true, take the calling session's own TMPDIR in place of lymtemp.SessionDir(root, sessionOwner): use os.TempDir() when filepath.Dir of it equals root and lymtemp.MkdirPrivate accepts it, and set both values[PlaceholderTmpdir] and confinement.TempDir to it; otherwise keep today's SessionDir path. The outer policy grants that directory read, write and exec, and every sibling under the temp root read and write alone. Do not make a deeper directory such as $TMPDIR/n the nested TMPDIR: lymtemp.resolveRootPath would then open a second root beneath it, and tmuxkit's checkSocketPath would refuse the longer path. Update the comments that say the temp directory lasts as long as the process's run directory, on ForAgent and on CodeRunConfinement (internal/shuttleengine/tenter.go:65), with the in-tent case: it is the session's and lasts as long as the session's. Then extend TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount: set TMPDIR to session.Values[tenting.PlaceholderTmpdir] before ForAgentUnder, and have the nested line write a #!/bin/sh script into $TMPDIR, chmod it 700 and run it, asserting that it ran. Unverified: that the extended test fails on the present code, and whether a later step of a real gate call in a live session meets another refusal."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/claudecli/machine.go:345
    summary: "lym claude run inside a tent is no longer refused: it goes on to a session whose CLAUDE_CONFIG_DIR names a directory its own policy does not grant."
    fix: "In operatorLaunchInTenter, right after the TentingState() check returns for a switch that is not on, return an error when tenting.Inside() is true: say that a session does not start from inside a tent, since the account's login and config directory are out of reach there, and name running the command from a host shell, outside the tent, as the way forward. Add the refusal to the function's doc comment. The comment on emptyAccountDir (internal/tenting/tenting.go:596), that only code a session started resolves a confinement inside a tent, then holds for this caller. Unverified: the present behaviour was read from the code and not run."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: docs/overview.md:864
    summary: "The docs, comments and change description say the nested code reaches nothing of the agent's account, but it still reaches the outer proxy's anthropic route, which adds the account's real token to each request."
    fix: "Narrow the claim to what the diff does: the nested code reads and writes nothing of the account's config directory and gets none of its variables, while it still reaches the provider through the outer start's proxy, whose trusted route spends the account. Change it at docs/overview.md:864, docs/research/README.md:371, docs/research/area-trial-lyt.md:9, internal/shuttleengine/doc.go:202, internal/tenting/tenting.go:6, 430 and 596, and _lym/landing/summary.md:8. Keep the outcome in the research report and in its index entry in the same words. Change no code for this: the session itself reaches the same route."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: internal/tenting/agentpolicy/grants.yaml:332
    summary: "The shipped policy's comment describes _tenter as approved with a standing approval, and tenter refuses every nested start under such an approval, so a hub that follows it runs no gate tier from a tent."
    fix: "Change comments alone, so the policy still parses equal to tenter's copy. At line 332 drop the statement that _tenter is approved as a standing approval, and say that no session may write it because it holds the policy the next start reads. In the header, after the sentence at line 3 that names lym tenter approve, add that the approval is an ordinary one, never --standing: a nested start mounts no read-only path, so tenter refuses it while the bolt grant covers a directory approved as standing. Add the same condition to the To do after the merge section of _lym/landing/summary.md."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go:599
    summary: "emptyAccountDir reuses one path per session owner and never checks that it is empty, so the code of one start can leave files there, or a link that makes the next start of the same process refuse."
    fix: "Make a fresh directory at each call: keep the MkdirPrivate checks on the parent, then return os.MkdirTemp(parent, emptyAccountDirName+\"-*\"), which creates it with mode 0700. With F1's fix in place use the same directory F1 picks for the nested TMPDIR as the parent, so the session's end removes it; without it keep sessionDir. Change the doc comment's \"creates, when absent\" to say that each call makes a new one. No new test is needed."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/doc.go:142
    summary: "The package doc says the confined directory is made ready before each start and lists what it gets, without the in-tent exception or the rm-guard directory the diff adds."
    fix: "Change line 142 to say that the directory is made ready before each start made outside a tent, and that a start resolved inside one leaves it as the outer start made it. After the sentences on the links and .claude.json, add that it also gets the directory Claude Code writes its rm wrapper into, with any link or file there replaced."
---

### [BLOCKING] A tented gate tier still cannot run its test binaries

**Location:** `internal/tenting/tenting.go:564`

**Issue:** The board entry asks that the tier "still runs".
The diff gets the nested start accepted, but the code inside it gets a `TMPDIR` it cannot run anything from.

- A code run's session owner is the lym process's own run directory (`internal/shuttleengine/tenter.go:73`), so its session directory is `/tmp/lym-<uid>/s<hash of that run directory>`.
  The session's own `TMPDIR` is `/tmp/lym-<uid>/s<hash of the session's record directory>`, a sibling.
- The outer policy grants execute on the session's `${tmpdir}` alone.
  The rest of the temp root has `lym-temp: [read, write]`.
- tenter's `docs/nested-starts.md` says a nested program "gets an access only where both starts allow it", so the nested `tmpdir` grant's execute has no effect.
- The hub's tiers run `go test`, which runs the binaries it links under `TMPDIR`, as the policy's own comment says.
  No tier sets `GOTMPDIR`.

This was derived from the grants and tenter's documentation; no live tented gate call was run.
The diff's rm wrapper test shows the same effect: a script under a grant of read and write alone is denied.

The nested-start test only writes a file in the worktree with `echo`, so it passes without showing this.
It also starts from a ready-made account, and no test drives the account resolution and a real nested start together.
The tier0 tests of the four changed packages and the tier1 `TestAgentPolicy` tests pass on this tree.

### [MEDIUM] `lym claude run` inside a tent starts a session with no reachable config directory

**Location:** `internal/claudecli/machine.go:345`

**Issue:** `operatorLaunchInTenter` also resolves a confinement through `AgentConfinement`, and it has no check for running inside a tent.
Before the diff, the start was refused when `readyTentConfigDir` could not read the real login.
`confinedLaunch` now skips that step inside a tent, and `forAgent` fills `account_dir` with the empty directory.
The launch still copies `account.Env`, so `CLAUDE_CONFIG_DIR` names the real confined directory, which the nested policy does not grant.
Only `codeRunConfinement` removes those variables.

### [MEDIUM] "Reaches nothing of the agent's account" claims too much

**Location:** `docs/overview.md:864`

**Issue:** A nested start uses the outer start's proxy, and the policy's `env.set` points `ANTHROPIC_BASE_URL` at that proxy's `anthropic` route.
The route sets `Authorization` from the account's real login on each request.
The worktree's code can therefore still send messages on the account.
What the diff removes is access to the account's config directory and its variables.
The same claim stands in several comments, both research entries and the change description.

### [MEDIUM] The policy's comment points at an approval that refuses every nested start

**Location:** `internal/tenting/agentpolicy/grants.yaml:332`

**Issue:** The comment on `bolt-tenter` calls `_tenter` "approved as a standing approval".
tenter's `CheckStandingDirectories` refuses a write grant that covers a standing directory unless a read-only mount covers it.
A nested start mounts none, and the policy's `bolt` grant writes all of `${bolt}`.
tenter's own lym-agent test works around this with a separate approval store for its nested start.
The sandbox hub's present approval is an ordinary one, so the refusal does not show there.

### [LOW] The stand-in account directory is not ensured to be empty

**Location:** `internal/tenting/tenting.go:599`

**Issue:** `MkdirPrivate` checks the type, mode and owner of `no-account`, never its content, and the code of a start can write there.
A `gate test` call resolves its confinement once.
`hubgeom.CodeRunConfiner` resolves one at each call, so a later start in the same process can meet what an earlier one left.
A link at `no-account/rm-guard` makes tenter refuse that later start.
Nothing of the account leaks: a link in place of `no-account` itself is refused.

### [LOW] The Claude engine's package doc describes the old preparation

**Location:** `internal/shuttleengine/claudeengine/doc.go:142`

**Issue:** "Before each start the directory is made ready" is false for a start resolved inside a tent.
The list of what the directory gets also leaves out the `rm-guard` directory that `readyTentConfigDir` now creates.

## Focus verdicts

- **Stand-in directory:** F5. It is a real directory at every start, but not always an empty one.
- **Paths that resolve an account inside a tent:** code runs behave as described, `lym claude run` does not (F2), and the wording claims too much (F3). Shuttle launches inside a tent go through the broker.
- **The gate call end to end:** F1, and F4 under a standing approval. The unreadable login file stops nothing, since a nested start reads no route credential.
- **`claude-rm-guard`:** not a defect. A session already runs files it writes in its worktree and `TMPDIR`, a link left at the path is replaced at the next outer start, and a missing directory only gives the grant no rule.
- **tenter v0.10.0:** not a defect. Besides the grant, it changes one test and the version constant.
- **`git revert`:** not a defect. A throwaway repository gave the earlier tree back for added, deleted, renamed and modified files. The refusal stands because a tent may not write the code store's objects. Merge commits were not tried.
- **Scope:** the rm wrapper half of the second Idea bullet and its `git revert` question are met. The first Idea bullet is not met until F1 is fixed.

## Rejected

- code-scope finding 1, that no test shows a gate call getting through a real tent: merged into F1, whose fix extends the nested-start test to run a program.
- code-scope finding 2, that the in-tent behaviour also reaches a session launch: the same defect as F2.

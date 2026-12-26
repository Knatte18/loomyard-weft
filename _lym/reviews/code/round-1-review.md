---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: docs/security.md:18
    summary: "The page says agent sessions are refused the config writes that widen trust or name commands, but the hub's orch, an agent session, may write creel.trusted_hubs, landing.deploy and the gate's commands."
    fix: "In docs/security.md, replace the bullet that opens \"Agent sessions are refused the config writes\" with one that states the real reach: every agent session is refused a --set or --unset of `board.intake_trusted_logins` and any write of the `action` module, and a task session is refused every hub-wide config write bar those to a sandbox hub, while the hub's orch may make the other hub-wide writes from the prime worktree. Keep the source `internal/configcli/doc.go`, Guards. Then add to Open risks that the hub's orch can widen which hubs are trusted and change the commands lym runs, since only those two writes are closed to it, and add the same item to the board note `accept-open-security-risks`, correcting the count in its brief."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: docs/security.md:43
    summary: "A hostile dependency and a compromised provider are named as undefended but stand neither under Accepted risks nor under Open risks, so the operator is never asked about them."
    fix: "In docs/security.md, add two short items to Open risks: a dependency that turns hostile runs with the user's rights in a build or test on the user's own machine, and a compromised provider, such as GitHub, Slack, Tailscale or the model's own, is trusted. Shorten the two bullets under What it does not defend against so that each fact stands once. Add both items to the board note `accept-open-security-risks` and correct the count in its brief."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: docs/security.md:52
    summary: "Open risks was not built from the bounds its own sources record: it omits the orch's unchecked git push, what a dev-mode hub view leaks, and creel's sender identity off Linux."
    fix: "In docs/security.md, under Open risks: (1) extend Secrets by name only with the fact that a raw `git push` passes no secret check and that the orch's session is exempt from the guard that refuses it (`pattern/PATTERN-fabric-boundary.md`, Weft commits); (2) add that a script an agent writes into the directory of a dev-mode hub view can read every panel and carry it off (docs/hub-view.md, Dev mode); (3) extend Acting as the operator with the fact that off Linux creel takes a sender's identity from the environment alone (`internal/creelengine/doc.go`, Sender identity). Then read the remaining Bound texts of the documents the page cites and add any other security bound that is missing. Update the board note `accept-open-security-risks` to match, count included."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: docs/security.md:62
    summary: "Edits after vetting cites 8b1a16716 for the binding to the number of comments, but that commit says the binding is not in its diff; 16a933a1f built it and records the gap."
    fix: "In docs/security.md, in the item Edits after vetting, replace `8b1a16716` with `16a933a1f`, whose message holds the binding and, under Known gap, the unseen edit."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: docs/security.md:67
    summary: "The page says agents' reviews and the tests are all that stand before the main branch, but Finalize also halts a change to a file an editor or direnv runs by itself until the operator approves it."
    fix: "In docs/security.md, in the item Landing with no human reader, add the exception: a change to a file that an editor or direnv runs on its own halts until the operator approves it (`internal/landingshed/doc.go`). Reword \"are all that stand\" to fit, and make the same correction in item 4 of the board note `accept-open-security-risks`."
---

The page is short, its links and anchors resolve, and it names no machine, address or account.
The one accepted risk rests on a design the board heads as decided by the operator.
The `PATTERN.md` link, the study's preamble and its index line are as the entry asks.
The defects are in what the page says and leaves out.

### [MEDIUM] The config-write defence is stated too strongly

**Location:** docs/security.md:18

**Issue:** `internal/configcli/hubwide.go` refuses every agent session two things only:
a write of `board.intake_trusted_logins` (`refuseAgentTrustedLoginsWrite`) and one of the `action` module (`refuseAgentActionWrite`).
For any other hub-wide write, `hubWriteRefusal` refuses a task session and a write from outside the prime worktree.
Its own way forward says "the operator or the hub orch runs the write from the prime worktree".
`creel.trusted_hubs`, which gives another hub's orch authority, and `landing.deploy`, which names a command, are such writes.
A reader of the page would believe that no agent can make them.

### [MEDIUM] Two undefended risks are neither accepted nor open

**Location:** docs/security.md:43

**Issue:** The board entry says that every risk with no recorded acceptance stands under Open risks.
A hostile dependency and a compromised provider stand only under "What it does not defend against".
The accepted risk covers the rights that agents and what they build run with, and records nothing about providers or dependencies.
The board note `accept-open-security-risks` asks about neither.

### [MEDIUM] Open risks leaves out bounds that its own sources record

**Location:** docs/security.md:52

**Issue:** This is one gap in how the list was gathered, filed once.

- `pattern/PATTERN-fabric-boundary.md` says that a raw `git push` passes no secret check, and that the orch's session is exempt from the guard that refuses it.
  The page names only the gap in what the check reads.
- `docs/hub-view.md` records that script served by a dev-mode server "can still read every panel and carry it off".
- `internal/creelengine/doc.go` says "Off Linux identity is the environment alone", so a session there can post under another's name.

### [LOW] The vetting item cites the wrong commit

**Location:** docs/security.md:62

**Issue:** The message of `8b1a16716` says of the comment-count binding: "This binding is required but not in this diff".
`16a933a1f` built the binding, and its "Known gap" section states that an edit goes unseen.

### [LOW] The landing item leaves out a check by the operator

**Location:** docs/security.md:67

**Issue:** `internal/landingshed/doc.go` says that Finalize halts a change that adds or changes a file an editor or direnv runs on its own, until the operator approves it from a host shell.
So the reviews and the tests are not all that stands before the main branch.

## Rejected

- From lens code-scope, within its second finding: a farm on a build from before the release rule installs a pushed `lym` unverified. The page describes lym as it is now, and `pattern/PATTERN-lym-release.md` places those older builds outside the rule.

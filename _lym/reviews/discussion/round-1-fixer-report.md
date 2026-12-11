---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "D3 resolves an end's target pane from the identity record's binding, checks its live pid, and hands reed that pane in place of reed.json's paneId. It does not refuse when reed.json's paneId differs or is shared. A refusal there would let a task that edits its own reed.json block its orch's end and relaunch, with no way forward from a tent (self-check, fix-proposal and fix-way-forward). Reed's loader also repairs a shared binding at the state load (internal/reedengine/reconcile.go:167-176), so the shared-pane clause would never fire. The broker table row now asserts the end acts on the record's pane, and the tmux-tier criterion carries the proposed paneId rewrite."
  - id: F2
    disposition: fixed-differently
    reason: "D5 now holds a closed list of Spec fields with the refusals and broker-set Parent as proposed. Two changes depart from the proposal. Display is limited to the target worktree's session, not the caller's, since D4 lets an orch start a loom driver in a run it parents. PermissionMode is carried, not refused, since lym shuttle open forwards it (internal/shuttlecli/open.go:89). AllowRawTmux, AwaitedShellPrefixes and Requires are refused for ungated specs, and ModelChoice is carried."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The record is keyed by the strand and lives with it. Its pane binding (pane id and pid) is set at add, resume, replay and relaunch, and cleared at hold, reconcile, conflict repair and rebirth. Removing the whole record at those points, as proposed, would leave a held strand with no starter or worktree, so every relaunch, which reed allows only on a held strand (internal/reedengine/hold.go:108-110), would be refused. Unhold is not a bind point: ReleaseStrandHold leaves the pane as it is (internal/reedengine/hold.go:67-68)."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The fix asked to name as unverified whether tenting's writable probe catches a socket-only grant. I read it instead. probeScript tests a directory by making a regular file (internal/tenting/tenting.go:85-101). tenter's socket access grants only AccessMakeSocket and AccessRemoveFile (tenter internal/grants/grants.go, grantAccess). So the probe misses such a grant, and D7's hidden lym probe also binds a socket in creel's hub socket directory and the other guarded socket directories."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Fixer report — discussion round 1

Each finding's premise held against the code.
F10's line cite for `probeScript` is off (it is at `internal/tenting/tenting.go:85-101`), but the claim holds.
Every change is in `_lym/discussion/decision-record.md`, and the support log gained a round entry and ledger question Q9.

## Changes

- F1 (fixed differently): D3 ends only the pane the target's identity-record binding names, after checking its live pid, and hands reed that pane. A mismatching `reed.json` `paneId` is logged and refuses nothing. The Bound names `paneId` and `cmd` as tent-writable inputs no act trusts. The tmux-tier criterion has the child's `paneId` rewritten to another strand's pane, and that pane survives the brokered end.
- F2 (fixed differently): D5 lists the ungated spec's fields, each with its bound. The broker sets `Parent`. `NameOverride`, the resume fields, the lym-only hook fields, `AllowRawTmux`, `AwaitedShellPrefixes` and `Requires` are refused. `Display` is limited to the target's session. The broker table has rows for `NameOverride`, `Parent` and `ResumeRunDir`.
- F3: Scope and D7 add the identity directory to `guardedPaths`. D2's Rationale cites that check, and leaves T10's possible redundancy unverified. The D7 criterion refuses a write grant over the identity directory.
- F4 (fixed differently): D2 keys the record by strand, with the server socket and a pane binding (pane id, pid). It names the points where the binding is set and cleared, and refuses on a binding mismatch.
- F5: D3 refuses `start` and `relaunch` when the runner finds no tenter, and names the way forward. The Bound names the runner's PATH as inherited from the daemon's starter. The broker table has a row for this.
- F6: D7 runs the canary only outside a tent, and skips it for a confinement resolved inside a tent. The Bound says the inner tent reaches no more than the outer one. The criterion covers both cases.
- F7: D7 guards both tmux socket directories, reed's socket directory and creel's hub socket directory. It connects to reed's own socket, places a canary in reed's socket directory, and binds a socket in each guarded directory. The Rationale, the Bound and the Goal are rewritten, and the `-S` server is a stated bound.
- F8: D5 adds a closed set of named gated steps, `webster` and `loom-step`, which the host runner runs from their own start code. Other gated starts refuse through D6. Scope lists webster, loom's agent steps and burler, with burler's start path unverified. Q9 records the pick.
- F9: D3's run-wide `end` is the orch's alone, and a task's `end` takes one strand it started.
- F10: D7 runs its probe as a hidden `lym` verb under the same confinement. Constraints pin the shell probe's file test and tenter's grant of nothing to a missing path (tenter `internal/grants/resolve.go`).
- F11: D6 turns each attach entry point into the join by run id, and no tented verb drives a run loop.
- F12 (fixed differently): D1's Bound names the launch check over creel's hub socket directory. D7 binds a socket there, since a socket-only grant evades the file probe.
- F13: the tmux-tier criterion covers the replay of an edited `cmd`, the capped wait and the join, and creel's client making no reed read. The broker table covers each relaunch kind. A Review bullet covers D6's refusal.
- F14: D5 passes the prompt to the runner as a file the broker writes outside every tent's grants. The Bound names the runner's writes under the target's `.lym`, and the largest prompt is unverified.
- F15: D4's Bound says a task can redirect only which orch acts on its own run.
- F16: D1 treats an unknown-verb answer like no answer.
- F17: D8 states the tent-marked session after switch-off, and the way forward.

## Self-check

- fix-consistency, BLOCKING: removing the record at hold breaks relaunch scope — fixed (record lives with the strand; only its binding is cleared; merged with the fix-proposal and fix-way-forward BLOCKINGs).
- fix-consistency, MEDIUM: D7's bind list does not clearly cover creel's directory — fixed (D7 names every guarded directory, creel's and the identity directory included).
- fix-consistency, LOW: PATTERN line stale against the widened D7 — fixed; the gate then found the widened rule text over the 280-character cap, so it was shortened to 275 characters, naming the guard directories as a group.
- fix-proposal, BLOCKING: relaunch never served — fixed (merged above).
- fix-proposal, MEDIUM: `Display` limited to the caller's session contradicts an orch's loom driver start — fixed (target's session).
- fix-proposal, MEDIUM: `paneId` mismatch refusal lets a task block its orch — fixed (mismatch logged, act on the record's pane).
- fix-proposal, LOW: shared-pane clause never fires through reed's loader — fixed (clause dropped).
- fix-proposal, LOW: guarded socket directories' way forward of read_only leads to a second refusal — fixed (D7's refusal names narrowing the grant).
- fix-claims, BLOCKING: the `webster` gate kind clashes with refused `Requires` and `AwaitedShellPrefixes`, and the gate is not composed from records — fixed (a gated start names a step and target only; the runner runs that step's own start code; whether it runs from on-disk state alone is unverified).
- fix-claims, MEDIUM: `ModelChoice` missing, `ConfigRole` misnamed — fixed.
- fix-claims, LOW: what the gate kinds read is unpinned — fixed (claims removed, stated as unverified).
- fix-claims, LOW: Q9's claim that loom's LLM driver runs tented is unpinned — fixed (stated as unverified).
- fix-way-forward, BLOCKING: relaunch refused — fixed (merged above).
- fix-way-forward, MEDIUM: no-tenter refusal names no way forward — fixed.
- fix-way-forward, MEDIUM: `paneId` mismatch dead end for the orch — fixed (merged with fix-proposal's).
- fix-way-forward, MEDIUM: refusing `PermissionMode` breaks `lym shuttle open` — fixed (carried).
- fix-way-forward, LOW: the open risk on creel's socket gives no way forward — fixed (`connect` over the directory).

## Disputed

None.

## Deferred

None.

## Rulings

None.

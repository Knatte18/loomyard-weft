---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sentence said every process the child detaches gets no LYM_STRAND_NAME, but only spawnDetachedDrive changes, and board's detached sync child (internal/boardcli/cli.go:162) is another such process; the self-check also showed an unconditional strip changes every hub's resumed driver (hubevents stamps, CodeRunConfinement's account at internal/shuttleengine/tenter.go:79). D7 now strips the name only when its hub shortname is not the run's hub, and names the driver alone."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed narrowing admitted shuttle/, whose run directories hold login-held.json, account.json and settings.json (ls of .lym/shuttle/<run>/), so it would still print the files the finding names. D6's Bound admits only logs/, loom/ and shed/ under .lym/ and refuses reed.json, shuttle/ and every other entry."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer-report: discussion decision record

## Changes

All changes are in `_lym/discussion/decision-record.md`.

- F1: D3 adds the `drift defer` sandbox permit, in `tendercli.refuseCaller`'s order (reach first, then the permit; a failed permit read refuses naming its cause), names `callerBy`, `checkParentCaller` and `doc.go`'s Amend and defer section, keeps `drift amend` unchanged, and says the deferral record names such a caller as the run's parent.
  Scope gains a bullet for the `internal/driftcli/` change; the tier 2 smoke criterion gains a `drift defer` row against a run with Drift rows.
- F2: D2's Bound lists the slug as caller text.
  D3's slug rule admits only the plain name of a task worktree the sandbox hub's fabric lists, judged before `lymcwd.NamedWorktree`; the refusal says only a started task's slug is admitted and names `lym sandbox <shortname> board list`.
  The tier 0 criterion gains a slug-with-a-path-step row.
- F3 (fixed differently, see frontmatter): D3's `loom resume` sentence now says it wakes a parked driver or starts a detached `lym loom drive`, whose sessions start under the sandbox's own tent policy.
  Verified the unverified fact: `AgentConfinement` reads the policy from the hub's Bolt checkout and `CodeRunConfinement` reads the switch through the config layers under the worktree (`internal/shuttleengine/tenter.go`).
  D7 strips `LYM_STRAND_NAME` from the detached driver only when the name's hub shortname is not the run's hub, and says the driver outlives the child and the daemon's stop by design.
- F4: D2's Bound places `--` after the fixed verb path and declared flags, before the slug and payload; the tier 0 criterion gains a payload-opening-with-`-` row.
  The unverified fact (which rows' arity lets such a payload run today) does not bear on the change, which holds for every row.
- F5: D4 refuses Guard keys and paths under them; its Rationale gains the Guard clause; the tier 0 criterion gains a Guard key row.
- F6: D6 restates the `os.Root` fact as the proposal words it; the smoke criterion gains a symbolic-link-out-of-root row.
- F7 (fixed differently, see frontmatter): D6 names the `.lym` link to `<task>-weft/.lym` that `os.OpenRoot` resolves, narrows `.lym/` to `logs/`, `loom/` and `shed/`, and the tier 0 criterion gains a row refusing a `records` path outside them.
  D6's Rationale now says findings, logs and halts, since gate state under `.lym/gate/` is outside the admitted set.
- F8: D7 says the child's environment names the caller hub through its strand name and through every non-`LYM_` daemon variable, the caller hub's `env` exports included.
- F9: D1's untented sentence now takes the caller from the environment's strand name, which is no boundary there.

No test was added or changed, so nothing was red-checked; the round's target is a decision record.

## Self-check

- fix-claims, LOW, D7 "names the caller only through its strand name" contradicts the env passthrough: fixed, D7 reworded.
- fix-consistency, LOW, D6 Rationale claims gate output that the narrowed `.lym/` set refuses: fixed, Rationale says findings, logs and halts.
- fix-consistency, LOW, D3 does not say what `callerBy` records for a sandbox-permitted caller: fixed, D3 says the run's parent.
- fix-way-forward, LOW, the slug refusal names plain `board list`, which reads the caller's own board: fixed, it names `lym sandbox <shortname> board list` and says only a started task's slug is admitted.
- fix-way-forward, LOW, the smoke `drift defer` row names no run state or assertion: fixed, the row names a run with Drift rows and asserts no refusal by the caller check.
- fix-proposal, MEDIUM, the unconditional strip in `spawnDetachedDrive` changes every hub's resumed driver: fixed differently, the strip applies only to another hub's strand name.

## Disputed

None.

## Deferred

None.

## Rulings

None.

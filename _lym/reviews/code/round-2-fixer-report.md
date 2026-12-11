---
dispositions:
  - id: F12
    disposition: deferred
    reason: "The premise holds, and the fix offers two choices: accept the gap, or build a request path. Building it widens the tent's write surface. A new hub-level directory must be granted to tented sessions in the tenter policy, since the per-user state directory is guarded (internal/shuttleengine/tenter.go:316-325). Whether to open a write path out of the tent for this is a security tradeoff, so the parent records the choice. To close F12, the parent either records that the gap is accepted (the keep covers every failed login on an expired file token), or rules that the request path is built, which a later round then implements as the fix describes."
  - id: F13
    disposition: fixed
---

## Changes

- F13, fixed as proposed: in `_lym/landing/summary.md` under `## Merge danger`, `**Blast radius:** hub` is now `**Blast radius:** machine`, and `**Door:** one-way` is kept.
  The premise holds: the renewal lock and back-off records sit under `machineDir()` joined with `lymdirs.ClaudeLoginRenewalDirName` (`internal/shuttleengine/claudeengine/loginrenew.go:369-374`), and that is the machine-wide account directory (`internal/shuttleengine/claudeengine/accountregistry.go:53-56`).
  `lym loom validate-description` returns `ok: true`.
  The file lives under `_lym`, which this round never commits, so the change has no commit.
  No test changed, so no red-check applies.

F11 is a `decision`-class finding held by the parent, and no ruling on it reached this round.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

- F12: a tented waiter whose unexpired file token is refused gets no outside renewal.
  The premise holds, since no tented session can write the per-user state directory (`internal/shuttleengine/tenter.go:316-325`).
  The only change that closes the gap gives tented sessions write access to a new hub-level directory, so they can leave renewal requests for the dobby.
  That widens the tent's write surface, a security tradeoff the parent decides.
  To close it, the parent either accepts the gap, or rules that the request path is built.

## Rulings

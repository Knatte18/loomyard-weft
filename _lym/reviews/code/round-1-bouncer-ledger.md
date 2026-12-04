---
round: 1
ledger:
  - key: supervisor-serve-ends-on-transient-accept-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: attach-socket-path-follows-shell-tmpdir
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 raised two LOW design findings and nothing gating.

- `supervisor-serve-ends-on-transient-accept-error` (F1): `Serve` in `internal/areaengine/protocol.go` returns on any accept error, which ends the supervisor while the area's tree lives.
  The finding fixes the result: retry transient errors with a bounded backoff, and return only other failures.
- `attach-socket-path-follows-shell-tmpdir` (F2): `internal/areacli/attach.go` derives the tmux socket from the shell's `os.TempDir`, while the grant comes from the supervisor's area root.
  The finding fixes the result: dial the socket in the directory the supervisor's answer grants.

The review's coverage note leaves parts of the diff unread in full.

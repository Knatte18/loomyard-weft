# Card 6 — dobby-lock-wait

**Create:**
- `plan:internal/dobbyengine#lockWait` -> `func lockWait(reexec bool, fresh, reexecWait time.Duration) time.Duration`
- `plan:internal/dobbyengine#TestLockWait` -> `func TestLockWait(t *testing.T)`

**Edit:**
- `internal/dobbyengine#Deps`
- `internal/dobbyengine#daemon.run`
- `internal/dobbyengine#Run`

**Uses:**
- `internal/dobbyengine#reexecLockWait`
- `internal/dobbyengine/doc.go`

**Intent:**
Make the loop's wait for its lock on a fresh start a field of `Deps` (D9), and move the choice of wait into a pure function (D1).

- `Deps` gains the field `FreshLockWait time.Duration` beside `ReexecLockWait`, documented as how long a fresh start waits for the dobby lock, where zero means `lock.ProbeGrace`.
  It takes no re-sign arrow, being a struct field.
- `lockWait` returns `reexecWait`, or `reexecLockWait` when it is zero, for a re-exec, and `fresh`, or `lock.ProbeGrace` when it is zero, for a fresh start.
  It lives in a new production file `internal/dobbyengine/lockwait.go`, since `loop.go` stands at 998 lines:
  the field adds its two lines and `daemon.run` loses the six lines of its inline choice, so `loop.go` shrinks.
- `daemon.run` calls `lockWait(reexec, d.deps.FreshLockWait, d.deps.ReexecLockWait)`.
- `Run`'s doc comment says a fresh start waits `Deps.FreshLockWait`, zero meaning `lock.ProbeGrace`.

The one production builder, `internal/beamcli/dobbydeps.go`, is out of scope and sets neither field, so a fresh start still waits `lock.ProbeGrace` and a re-exec ten seconds.
Only tests set the field; it lets no lock through, since a wait that runs out still refuses with `ErrDobbyRunning`.

`TestLockWait`, `tier0`, is a table of four rows: a fresh start with zero and with a set wait, a re-exec with zero and with a set wait.
The zero rows' expected values are the literals `lock.ProbeGrace` and ten seconds.
It adds under 0.1 s to one `tier0` run.

**ImpactSummary:** one new field with a zero value that keeps today's wait; `daemon.run` changes only how it picks the wait; the production builder in `internal/beamcli` needs no change.

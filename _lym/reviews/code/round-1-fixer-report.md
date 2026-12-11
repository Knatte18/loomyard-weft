---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1, F3, F4 share `internal/dobbyengine/reflect.go` and `reflect_test.go`, so they form one group (commits 9fcff2b53 and 4819f0962).
  - F1: `dobbyFrictionReflectDeps` in `internal/beamcli/dobbyagents.go` resolves `loom.friction.timeout_min` 0 to the shuttle `RunTimeoutMin`.
    `prepareReflection` starts nothing when `TimeoutMin` is below 1.
    `failReflection` floors its wait at one minute.
    The `FrictionReflectConfig.TimeoutMin` doc and the package doc in `internal/dobbyengine/doc.go` state the 0 case.
  - F3: `failReflection` counts the failure first, then stops the strand, then clears the record.
    A config that does not load logs a Warn and makes the wait `reflectionBackoffCap`.
    An undecodable retry state is replaced by a fresh count.
  - F4: `readReflection` and the retry read in `prepareReflection` read an undecodable file as absent with one Warn.
  - Tests added to `TestFrictionReflectStep`: `AZeroTimeoutStartsNothing`, `ADeadlineSettlesWhenTheSettingsDoNotLoad_AndTheNextStartWaitsADay`,
    `ADeadlineSettlesOverAnUndecodableRetryState` and `AnUndecodableRecordOrRetryStateReadsAsAbsent`.
- F2 (9e503bc9f): `TestReflectionPromptAndSpec` asserts no skills, no requires and no "Your parent is" in the no-parent prompt again.
- F5 (3ed1ca243): `AgentShuttle` doc names the group.
- F6 (ef56b2adf): `NearestOrch` doc names the group.
- F7 (c29ce09d1, d26e89cce): the `lymdirs` doc names `HubFrictionRecordName` and `HubFrictionRetryName`, split to pass the comment lint.

Red-checks, each by breaking the code in the working tree, running the test through `lym gate test`, and restoring (`git diff` empty after each restore):
- `AZeroTimeoutStartsNothing`: removed `cfg.TimeoutMin < 1`; the test failed with one agent started.
- `ADeadlineSettlesWhenTheSettingsDoNotLoad_AndTheNextStartWaitsADay`: made a failing `Config()` return its error; the step returned "no config".
- `AnUndecodableRecordOrRetryStateReadsAsAbsent`: disabled the `ErrDecode` branch of `readReflection`; the step returned the decode error.
- `ADeadlineSettlesOverAnUndecodableRetryState`: disabled the `ErrDecode` branch in `failReflection`; the step returned the decode error.
- `TestReflectionPromptAndSpec` skills and requires assertion: set `Skills` in `ReflectionSpec`; all three rows failed.
- Not red-checked: the no-parent "Your parent is" assertion of `TestReflectionPromptAndSpec`, since breaking it needs a change to the seeded stencil.

## Self-check

- fix-code-correctness, LOW, retry-state fallback of `failReflection` untested: fixed with `ADeadlineSettlesOverAnUndecodableRetryState`.
- fix-code-correctness, LOW, a failed record clear counts one failure twice: disputed, every fix worse (see Disputed).
- fix-code-consistency, LOW, `internal/dobbyengine/doc.go` stale on the wait, the floor and the decode reads: fixed.
- fix-code-consistency, unchecked sets: the review's own unverified fact for F1 is named below; no other set left unchecked.
- fix-proposal, MEDIUM, F3 order over-counts when the clear fails: disputed, every fix worse (same entry).
- fix-proposal, LOW, repeated Warn for an undecodable file on idle ticks: disputed, every fix worse (see Disputed).
- fix-proposal, LOW, zero shuttle run timeout starts nothing silently, and a shuttle config load error reaches every tick: fixed differently, by the `TimeoutMin` doc stating that a value below 1 starts no reflection; no log line is added, since it would repeat every tick.

## Disputed

- F3 over-count (fork findings, correctness 2 and proposal 1), ground `every fix worse`:
  counting before the clear is the order F3 asks for.
  The old order lost the count when the retry write failed, and so restarted at once with no backoff, the harm F3 names.
  Any order that counts and clears as two writes loses one or over-counts one on a failure between them;
  the over-count only lengthens a backoff, and loses no note.
  Evidence: `internal/dobbyengine/reflect.go` `failReflection`.
- Repeated Warn on an undecodable file (fork finding, proposal 2), ground `every fix worse`:
  `readKeptAgents` logs on every read the same way, and F4 asks for that pattern;
  a once-per-episode logger would need new state beside it.
  Evidence: `internal/dobbyengine/loop.go:725`.

## Deferred

None.
One fact the review marked unverified is unread: that a dobby worktree's `dirs` reach the shuttle layer the way the prime's do in `dobbyprime.go`.
The seam passes the same `configengine.Dirs` type the loom config and the model registry already read through, and `go vet` compiles it, but no test runs it.

## Rulings

None.

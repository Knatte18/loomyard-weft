## Goal

````markdown
# A hub config reconcile by a newer build fails an older build's running gate test and halts Finalize (`old-build-reads-new-config`)

Imported from [issue #362](https://github.com/Knatte18/loomyard/issues/362).

### What happened

A newer lym build was installed while a Finalize `lym gate test --wait --gate finalize` call from the older build was running.
The newer build reconciled the hub-wide `gate.yaml`, writing the new gate scope `own`.
The older, still-running `gate test` then re-read the file when it asked for a gate slot, rejected the value and exited 1:

```
{"error":"gate test: cannot acquire a gate slot: read gate limits: load <hub>/_bolt/_lym/config/gate.yaml: config key \"gate.gates.code-burler-fix\": scope \"own\"; want card, diff, all or marked; fix it with \"lym config gate\" from the prime; ...
```

Timeline (local time, 2026-12-01):

- 19:10:14 the Finalize gate call starts.
- 19:10:36 the lym binary is replaced.
- 19:10:39 the hub config commit `lym: reconcile hub-wide config for build (d18cbab21907 ...)` lands.
- 19:10:41 the gate call exits 1 with the error above.

Finalize counted this as a failed landing gate. The fixer had no turn left, so the run halted `blocked` with anomaly `escalation-to-human`.

### Why it is abnormal

- No test failed in that call. A binary update on the same machine halted the run; the same gate command passed later, on a head that had also merged the parent branch.
- A newer stencil read by an older build is classed `build-skew`. A newer config value read by an older build gets no such class and counts as a gate failure.
- The way forward in the error says to fix the config with `lym config gate`. The config is valid for the newer build; the stale process is what needs replacing.

### What to do

- Make a config that a newer build reconciled either readable by older running processes (tolerate or ignore unknown values) or detectably newer, and class the refusal as `build-skew`.
- Alternatively, have `gate test` read the gate config once at its start, so a reconcile during the call cannot change its outcome.
- Do not charge a fixer attempt, or halt for a human, on a config load error.

Provenance: task `area-creel-identity`, note `loom-halt-2.md`.


### From issue #364

Imported from [issue #364](https://github.com/Knatte18/loomyard/issues/364).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `.lym/logs/trace-20261201T180101Z-3bde80c27565be31-2344438.log`.

The loom run halted `failed` at Code-Burler-Fix (anomaly `producer-hard-failure`) because the hub's gate config held an unknown scope value.
The step's gate read refused with:

```
config key "gate.gates.code-burler-fix": scope "own"; want card, diff, all or marked; fix it with "lym config gate" from the prime
```

The refusal arrived while the Code-Burler-Fix agent had been running about 26 minutes.
Earlier gate reads in the same run passed, and the fix agent's own `lym gate test` call failed once with the same message.
Its immediate re-run loaded the config without complaint.
So the same `gate.gates.code-burler-fix` entry read as invalid at one moment and valid at the next.

This is abnormal for two reasons.
A config value that is rejected once and accepted on the next read points to a transient or racy config state, such as a concurrent rewrite of the gate config, or a read of a half-written file.
A single failed gate read also halted the whole run as a hard failure, not a retry.

What to do:
- find out why `gate.gates.code-burler-fix` can hold or read as scope `own`, and which writer produces that value;
- make the config read tolerant of a concurrent rewrite, or have the loom step retry the gate read once before it halts the run.

Trace lines (from `.lym/logs/trace-20261201T180101Z-3bde80c27565be31-2344438.log`):

```
level=WARN msg="hubgeom: gate.slots did not read, the board files show it as not read" error="config key \"gate.gates.code-burler-fix\": scope \"own\"; want card, diff, all or marked; ..."
level=WARN msg="shed: step refused" kind=producer transient="" error="shedadapters: Code-Burler-Fix (burler-fix): round 1 attempt 1: fix: burler: shuttle run: seatengine: chair wait: shuttle: gate: loomshed: verify gate: read the verify command: config key \"gate.gates.code-burler-fix\": scope \"own\"; ..."
```

The same trace also logged a `creel: no daemon answers` warning shortly before, when the reply probe failed.

Provenance: task `fabric-rules-into-core`; notes `loom-halt.md` and `burler-code-r1.md`.


### From issue #365

Imported from [issue #365](https://github.com/Knatte18/loomyard/issues/365).

A `gate.gates.code-burler-fix` scope in `_bolt/_lym/config/gate.yaml` held a value the gate loader rejects, and it broke two runs of the gate.

What happened:

- A loom run halted `failed` at Darn-Write (anomaly `producer-hard-failure`) with this error:
  `verify gate: read the verify command: config key "gate.gates.code-burler-fix": scope "own"; want card, diff, all or marked; fix it with "lym config gate" from the prime; a session that is not the prime takes none of these steps; it reports status: FAILED and the orch runs them`.
- Separately, `lym gate test --gate darn-write` ran `tier1` with no failures, then exited 1 with `cannot acquire a gate slot`.
  The cause was the same rejected scope.
  A second identical run passed, at the cost of a second `tier1` run.

Why it is abnormal:

- The scope `own` is not among the loader's accepted values (`card`, `diff`, `all`, `marked`), yet the config held it.
  Either lym wrote a stale or renamed scope value, or an earlier build did, and no migration or validation caught it before a run depended on it.
- The gate ran the whole tier before it failed on config, so the check came too late and wasted a full tier run.
- The fix path in the error needs the prime, so a non-prime session or a run halts with no way to self-repair.

What to do:

- Find where the `own` scope came from (a default, a stencil, a prior build) and stop it being written, or map it to a valid value.
- Validate gate scopes at gate start, before running any tier, so the failure is immediate and cheap.
- Consider letting `lym doctor` or the run's Preflight flag an invalid gate scope before Darn-Write.

Provenance: task `circling-decision-routes`; notes `loom-halt-2.md`, `gate-fixer-darn-write.md`.


### From issue #366

Imported from [issue #366](https://github.com/Knatte18/loomyard/issues/366).

A run halted failed at Darn-Write (anomaly producer-hard-failure). The seat's gate could not read the verify command: config key "gate.gates.code-burler-fix" holds scope "own", and the reader accepts only card, diff, all or marked. The halt text:

shedadapters: Darn-Write (seats): seat resume: seatengine: chair wait: shuttle: gate: loomshed: verify gate: read the verify command: config key "gate.gates.code-burler-fix": scope "own"; want card, diff, all or marked; fix it with "lym config gate" from the prime.

Abnormal: a scope value the config holds, and that a run reads only at Darn-Write, is rejected there as a hard failure; the run died after Preflight and Record-Write. Either an earlier scope name ("own") was renamed without migrating stored config, or the config verb accepted a value the gate reader refuses.

To do: find where "own" came from (a shipped default, a stale stored value or an accepted set), make `lym config gate` reject or migrate it when set, and consider checking gate scopes at Preflight so a run does not halt late.

Provenance: task project-chain-settings; note loom-halt.md.
# Let a config reinterpretation move a whole-entry pin forward to a new default (`reinterpret-forward-to-default`)

### Seen (2026-12-01)

`gate-diff-own-packages` added the reinterpretation `gate-writer-keys-scope-own` (`MoveWriterKeysToOwnScope` in `internal/gateslot/reinterpret.go`).
It rewrites a hub's explicit `scope: diff` on the `darn-write` and `code-burler-fix` gates to `scope: own`, as that task's entry asked.
The rule "Config reinterpretation" in `pattern/PATTERN-config-layers.md`, the `configreg.Reinterpretation` type doc in `internal/configreg/configreg.go`
and the Reinterpretations section of `internal/configreg/doc.go` allow only a rewrite that keeps the hub's old meaning, or a flag with a way forward.
The run's scope had closed, so it could not change them (its Code-Review round 1, finding F1).

### Idea

Widen the rule and both docs with the case the code now holds:
a reinterpretation may move a value a hub pinned only by holding a whole per-name entry forward to a new template default,
reporting each rewrite.

````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - build-skew-class-lags-config (class design, severity MEDIUM, open in rounds 1)
  - gatecli-wirings-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

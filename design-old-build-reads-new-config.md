# A hub config reconcile by a newer build fails an older build's running gate test and halts Finalize

`old-build-reads-new-config` · Note · bug, config, gate, reconcile

Imported from [issue #362](https://github.com/Knatte18/loomyard/issues/362).

## What happened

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

## Why it is abnormal

- No test failed in that call. A binary update on the same machine halted the run; the same gate command passed later, on a head that had also merged the parent branch.
- A newer stencil read by an older build is classed `build-skew`. A newer config value read by an older build gets no such class and counts as a gate failure.
- The way forward in the error says to fix the config with `lym config gate`. The config is valid for the newer build; the stale process is what needs replacing.

## What to do

- Make a config that a newer build reconciled either readable by older running processes (tolerate or ignore unknown values) or detectably newer, and class the refusal as `build-skew`.
- Alternatively, have `gate test` read the gate config once at its start, so a reconcile during the call cannot change its outcome.
- Do not charge a fixer attempt, or halt for a human, on a config load error.

Provenance: task `area-creel-identity`, note `loom-halt-2.md`.

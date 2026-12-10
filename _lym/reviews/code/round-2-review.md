---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Confinement.Argv now takes env and renders [run, --, env, -u NAME..., NAME=VALUE..., program, args...]; operatorLaunchInTenter passes launch.Env and resolves claude on the operator's PATH first; TestConfinement_Argv pins the exact list in its SetsTheEnvironmentInsideTenter row. tenter's README (step 4 of a start) looks the program up on PATH before it confines, on tenter's own environment, so the bare env and sh resolve on the caller's PATH; the claudecli doc names that the policy must let the session run env."
  - id: F2
    status: resolved
    answer: "The record's ruling parent-7bb209 chose option (a): keep tenting CategoryNone, open both ways per layer, with the change description naming the openness. The code keeps CategoryNone and summary.md's Design decisions says the same openness lets a worktree turn it off. The record also holds the earlier arbiter ruling arbiter-r1-7a481b for option (b) on the same finding; this review reads the parent's ruling, which follows it in the record, as the one in force."
  - id: F3
    status: open
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/gatecli/doc.go:381
    summary: "The rulings on F3 ask three texts to state that _tenter-gate/grants.yaml must allow no network access, so a gate's test run has no network; none of internal/gatecli/doc.go's Confinement section, the template.yaml tenting comment or the docs/overview.md gate paragraph says it."
    fix: "Make three edits. (1) internal/gatecli/doc.go, Confinement section: after the line ending \"so the policy that confines an agent's code lies outside every worktree.\" add the line \"// Its `grants.yaml` must allow no network access, `network.access: none`, so a gate's test run has no network; lym does not check the policy.\" (2) internal/shuttleengine/template.yaml, the tenting comment: after \"with the policy in _tenter-gate in the hub's Bolt checkout\" insert \", whose grants.yaml must allow no network access (network access none), which lym does not check\". (3) docs/overview.md, the gate bullet: after \"reading the gate's policy from `_tenter-gate/` in the Bolt checkout\" insert \", whose `grants.yaml` must allow no network access, `network.access: none`, which lym does not check\". The key form network.access with value none is taken from the tenter v0.2.0 README's network section."
---

Round 2 drove the three focus entries.
The first entry holds:
tenter resolves the program, here `env` in the operator's argument list and `sh` in a shell line, on its own PATH before it confines (the tenter v0.2.0 README, step 4 of a start),
so the bare names reach their binaries whatever PATH the policy keeps.
Running them still needs the policy to grant execute on them, which the claudecli doc line names.
`env -u NAME` before `NAME=VALUE` carries an empty value's removal inside the confinement,
and `TestConfinement_Argv` pins the exact list.
`lym gate test ./internal/tenting` passed, 8 of 8.

The second entry: the record's last ruling on F2, the parent's, keeps the switch open both ways per layer.
The code, the doc comments and the change description match it.

The third entry is unmet and is carried below.

Nothing still calls the removed `lym tenter` command: the remaining tenter references under `internal/areaengine` and `internal/areacli` use the library's `Restrict`.

### [MEDIUM] The gate policy's no-network duty is stated nowhere

**Location:** internal/gatecli/doc.go:381

**Issue:** The record's added entry says a gate's test run runs in a confinement with no network.
Both rulings on F3 settle that the operator's `_tenter-gate/grants.yaml` carries this, and that three texts must state it:
`internal/gatecli/doc.go`'s Confinement section, the `shuttle.tenting` comment in `internal/shuttleengine/template.yaml` and the gate paragraph of `docs/overview.md`.
Grepping the three files for `network` finds nothing about the gate policy.
The change description only says the policy is "where its network setting lives".
An operator following the docs could write a gate policy that grants the network, and a test an agent wrote could then send data out.

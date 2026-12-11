---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#farmPrograms
    summary: Whether the farm request carried a language's dependencies does not decide whether that language's programs are on the farm run's PATH, since the listener puts its provisioned extra toolchains on every run's PATH whatever dependencies the request carries; so a hub with a package-lock.json whose listener provisioned no node still fails a pass on a node skip, and a language whose lock is missing loses the check although its toolchain is on PATH.
    fix: "Defer to the run's parent, since the Goal's Idea prescribes the dependency read as the signal. Two choices: (a) accept the Goal's signal as it stands and keep the code; or (b) judge carried programs from the extra toolchains the run actually got, which internal/farmlisten/socket.go:243 sets from the listener's Provision.Extras (built in internal/gatecli/farm.go#farmExtraToolchains), so farmPrograms would take the languages of those toolchains instead of the toolchains farmDependencies returns. Unverified: whether the lease grant or run result the caller receives carries that list back to internal/gatecli; I did not read farmwire's grant and result messages, and (b) may need a field added there."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmdoc.go:226
    summary: The package doc still says an upkeep pass fails on a skip for the program of a language gate.farm.toolchains names, but after the diff a named language whose dependencies the farm request left out adds no program, so such a skip stands.
    fix: "In internal/gatecli/farmdoc.go, replace the comment line that reads (between the angle brackets) <// the program of the hub's language, or of a language `gate.farm.toolchains` names.> with <// the program of the hub's language, or of a language `gate.farm.toolchains` names whose dependencies the farm request carried.>"
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:310
    summary: The user doc still says a farm skip fails the run for the toolchain program of any language gate.farm.toolchains names, and does not say that a language whose dependencies the run could not read is not counted as carried.
    fix: "In docs/gate-farm.md, replace the line that reads (between the angle brackets) <the toolchain program of the hub's language, or of a language `gate.farm.toolchains` names.> with <the toolchain program of the hub's language, or of a language `gate.farm.toolchains` names whose dependencies the run sent, such as `typescript` with a readable `package-lock.json`.>"
---

### [MEDIUM] The dependency read is not what puts a toolchain on the farm run's PATH

**Location:** `internal/gatecli/farmroute.go#farmPrograms`, fed from `internal/gatecli/farmchoice.go#farmDependencies`

**Issue:** The farm runner builds a run's PATH from `RunRequest.ExtraToolchains` (`internal/farmserve/runner.go:117-157`).
The listener sets that list on every run from its `Provision.Extras` (`internal/farmlisten/socket.go:243`), whatever dependencies the request carries.
`Provision.Extras` drops a language whose toolchain the hub machine cannot read, with only a warning (`internal/gatecli/farm.go:217-229`).
In the reported incident the missing `package-lock.json` therefore cannot be why node was off PATH.
The listener had no node to provision, and the diff suppresses the failure only because the lock was missing too.
The commit's `Root-Cause:` trailer names that correlation.
Two cases remain wrong:
- A hub with a readable lock whose listener provisioned no node still fails on a node skip, which is the false failure the Goal's Seen describes.
- A hub with no lock no longer catches a provisioned toolchain gone missing on the farm.

The Goal's Idea prescribes the dependency read as the signal, and the diff follows it as written.
Replacing the signal is the parent's call, so this finding is class `decision`.
I merged the lens's LOW reverse-case finding into this one.

### [MEDIUM] farmdoc.go still counts every configured toolchain as carried

**Location:** `internal/gatecli/farmdoc.go:226`

**Issue:** The package doc says an upkeep pass fails on a skip for the program of a language `gate.farm.toolchains` names.
After the diff, `farmPrograms` adds only the languages whose dependencies the request carried (`internal/gatecli/farmroute.go:545-548`).

### [MEDIUM] docs/gate-farm.md still counts every configured toolchain as carried

**Location:** `docs/gate-farm.md:310`

**Issue:** The user doc describes the upkeep failure rule with the pre-change set of carried programs.
`docs/overview.md` and `docs/typescript-hub.md` describe only provisioning, which the diff leaves unchanged, so neither is stale.

## Rejected

- code-correctness LOW reverse case: merged into F1, not dropped.
- Zero-dependency reads (focus entry 1): a python extra (unversioned toolchain), a .NET extra with no project, and an empty npm lock each read with no error and count as carried. This is consistent with the stated contract and is no defect apart from F1.
- Placement and judgement paths (focus entry 4): both grant returns in `placeTier` go through `place`. `failOnCarriedToolSkips` runs once, on the first farm result. Reruns and moved waits judge no carried programs. No defect.

```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff (`docs/area-contract.md`, `pattern/PATTERN-config-layers.md`, commit `ec56a9cf`).

**Functions and branches checked**

- **Go functions, branches and error paths the diff adds or changes:** there are none. The range changes only two markdown files, so I had no code to step through.
- **Doc claim: "A process inside the area writes the whole hub, the Bolt checkout included"** (`docs/area-contract.md:67`). Correct.
  - `Ruleset` grants `writeExecAccess` on `geom.HubRoot` (`internal/areaengine/ruleset.go:63-64`).
  - `HubRoot` is the hub's root directory (`internal/areaengine/startchecks.go:18-19`).
  - The Bolt checkout `_bolt` sits under the hub root (`/home/knatte/Code/loomyard-LYMHUB/_bolt`).
- **Doc claim: a changed agents' policy is held back by an approval step, and a pull's change stops the next start until approved** (`docs/area-contract.md:70`). Correct.
  - `internal/tenting/tenting.go:757-759` says this.
  - So does `internal/shuttleengine/doc.go:65-67`.
- **Doc claim: the area has no such approval step.** Correct.
  - Grants are read through `LoadGrants` (`internal/areaengine/doc.go:48`).
  - `LoadGrants` and `ParseGrants` refuse only unreadable or invalid files (`internal/areaengine/grantsfile.go:54-67`). Neither checks for approval.
- **Doc claim: `lym config area` sets grants per machine** (`docs/area-contract.md:71`). Correct.
  - `internal/areacli/configarea.go:112-116,215` writes `area-<hub key>.grants.yaml` through `WriteGrantsFile`.
  - That file sits in the per-user config folder (`docs/area-contract.md:56-57`), so it is per machine.
  - The write refuses inside an area (`configarea.go:44,116`), which matches the host-shell wording.
- **PATTERN claim: "No part of it is read from the hub's `_tenter/` in the Bolt checkout, which processes inside the area write"** (`pattern/PATTERN-config-layers.md:84`). Correct.
  - `grantsfile.go` reads only `GrantsFilePath(lymConfigDir, hubKey)` (`:47`).
  - Under `internal/` and `cmd/`, `_tenter` appears in `shuttleengine`, `claudecli`, `tenting`, `gatecli` and `lymdirs`. No `areaengine` file names it.
  - The "processes inside the area write" part matches the `HubRoot` write grant above.

**Findings**

None. The diff changes no code, and every factual claim it adds matches the code I read.

**Tool calls**

I made none: the inherited context already held every definition I needed.

**Throwaway repositories**

I created none.

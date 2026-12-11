---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/configreg/configreg_test.go:255
    summary: TestModules_EveryTemplateKeyClassified still pins shuttle's LocalDenied without tenting, so the tier-0 test fails now that shuttle.tenting is CategoryConfinement
    fix: "In internal/configreg/configreg_test.go, change the wantLocalDenied entry `\"shuttle\": {\"deny_python\", \"run_dir\"},` to `\"shuttle\": {\"deny_python\", \"run_dir\", \"tenting\"},`, then run `lym gate test ./internal/configreg` and confirm TestModules_EveryTemplateKeyClassified/shuttle passes."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/gatecli/tenting.go:29
    summary: "A refused shuttle.yaml in a hub worktree still runs that worktree's gate calls, and lym claude, outside tenter: gateConfinement and operatorLaunchInTenter fall back to unconfined on any load error, so `tenting: false` in the worktree file still turns tenting off for the gate, while the study preamble says change 11 is made"
    fix: "Choose one. (a) Fail closed: in internal/gatecli/tenting.go gateConfinement and internal/claudecli/machine.go operatorLaunchInTenter, when the shuttle load error matches configengine.ErrInvalid, refuse the gate call or the operator launch with the load error and its way forward instead of returning the zero Confinement or the unchanged launch; keep the warn-and-run fallback only for the absent-tenter and absent-policy cases. Add one row to the gatecli test that covers gateConfinement, with a hub worktree shuttle.yaml holding `tenting: false` over a default layer holding `tenting: true`, asserting the call is refused. Unverified: which gatecli test reaches gateConfinement with a hub fixture; the fixer must find it. (b) Accept the gap: leave the code, and narrow the claim in docs/research/llm-code-run-unconfined.md's preamble outcome and its docs/research/README.md index entry to say that change 11 closes the session launches, and that a gate call or lym claude start still runs unconfined, with a warning, when the worktree's shuttle config fails to load."
---

### [BLOCKING] The configreg classification test still pins shuttle's old LocalDenied

**Location:** `internal/configreg/configreg_test.go:255`

**Issue:** `shuttleengine.ConfigSpec` now classifies `tenting` as `CategoryConfinement` (`internal/shuttleengine/config.go:153`).
`configengine.LocalDenied` derives the denied set as every path whose category is not `CategoryNone` (`internal/configengine/layers.go:230`), so shuttle's `LocalDenied` becomes `[deny_python run_dir tenting]`.
`TestModules_EveryTemplateKeyClassified` compares it with `slices.Equal` against `wantLocalDenied["shuttle"]`, which is still `{"deny_python", "run_dir"}`.
I ran `lym gate test ./internal/configreg` on this tree, and tier0 failed: `internal/configreg/configreg_test.go:285: shuttle LocalDenied = [deny_python run_dir tenting]; want [deny_python run_dir]; if the classification is meant, add ["tenting"] to wantLocalDenied["shuttle"] in this test` (log `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261211T064340Z-tier0-2578805.log`).
The rubric leaves a failing test to the verify gate, but the verify gate that ran on this tree did not report this one, so it is kept here.

### [MEDIUM] A refused worktree shuttle.yaml still leaves gate calls and lym claude unconfined

**Location:** `internal/gatecli/tenting.go:29`

**Issue:** The goal's reason for closing `shuttle.tenting` is that an agent can turn tenting off for its own worktree.
The study's path 11 names what that switch reaches: every session launch, every gate call and every `lym claude` start in the worktree.
After this diff, a `tenting: false` in a hub worktree's `_lym/config/shuttle.yaml` makes `shuttleengine.LoadConfig` fail with `ErrInvalid`.
A session launch then fails or keeps the value it loaded, since `launchWithTenter` keeps `r.cfg.Tenting` when `tentingNow` fails.
`gateConfinement` instead warns and returns the zero `Confinement` on any load error (`internal/gatecli/tenting.go:29-32`), and `operatorLaunchInTenter` does the same (`internal/claudecli/machine.go:327-330`).
So the agent's gate calls in that worktree still run their tier commands and build step outside tenter while the hub's default layer has tenting on, now with a warning line.
The same holds for any other closed key the agent writes into that file, such as a `reed` key in `reed.yaml`, which fails only the reed load.
For `shuttle.yaml`, though, any refused content turns the gate unconfined.
The change description names this gap and says it is filed separately.
The record holds no ruling that accepts it.
The study's preamble and index entry the diff edits still say proposed change 11 is made.
The goal's own wording, that such a layer "is refused", is met, so whether to close the fallback here or narrow the study's claim is the parent's choice.

## Rejected

- The code-correctness and code-scope lenses raised no findings. Their checks of `ValidateWorktree`, `readLayers`, `validateOverride`'s `base` argument at both call sites, the `Edit` control flow, the way-forward commands and the rewritten `TestRunner_TentingChanged` rows agree with my own reading, so nothing from them is rejected or added.

## Focus departures

- "Evasion of `ValidateWorktree`: can a YAML shape (aliases, merge keys, empty or null maps, a scalar or flow mapping at a parent of a classified key, open-map or whole-entry units, duplicate keys, extra documents) give a leaf path that `coveringCategory` does not match while the merged config still takes the value?" I settled this by reading the code, without a test run. A null or empty map at a classified key is still a unit at that path, and a unit under it, such as `buttons.task`, is covered by its prefix entry. yaml.v3 refuses duplicate keys, and both `LeafPaths` and the loader read only the first document. A merge key such as `<<: {tmux: evil}` yields the uncovered path `<<.tmux`. In a merged config the template fill writes `tmux` explicitly, and in yaml.v3 an explicit key wins over a merged one. That holds only if the fill writes every missing template key as an explicit node before the decode, which I did not confirm by a run, so it stays unverified.

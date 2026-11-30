---
round: 1
focus:
  - "internal/dobbyengine/hubdefaults.go, MoveHubDefaultsToPrime and layerValues: does every value the hub default can hold reach the prime with the meaning it had under the old lookup? Settle this for booleans, strings, null, non-scalar and invalid or retired values, and envsource markers, which the old lookup expanded against the board directory. Can any such value make every later walk fail?"
  - "internal/hubgeom and dobbyengine's ownTaskSetting against HubDefaultSettings: do both agree on what it means for the prime to set a key (null or empty value, absent or unparseable file, local file only), so no value is dropped that was still deciding a task?"
  - "internal/hubreconcile/beamdefaults.go and walk.go: trace each failure point (the prime commit, DropHubDefaults, a later step of the hub-wide write, the board commit or push). Is a value ever left in neither file or a tree left dirty, is the board's beam.yaml restored with the other board files, and does the notice match what landed?"
  - "internal/hubreconcile/beamdefaults.go: what happens to the prime's worktree when it already holds uncommitted or staged edits to beam.yaml, is behind its remote, or is not otherwise clean? Is the commit pushed, and in what order relative to the board commit?"
  - "Two machines on one hub: can the board drop reach a machine before the prime commit does, or two walks move the same value into diverging prime commits? Check the Merge danger claim that an older build resolves the same value, and the door and blast radius lines, against that."
  - "internal/configcli/hubwide.go, refuseDefaultDenied, and internal/configsync, withoutDefaultDenied: does every write path to the hub default (set, editor, seed from prime or template, any other verb or module path) honour the amended entry's refusal, including a set to the value the file already holds? Does each refusal's way forward work as written?"
  - "Leftovers outside the diff's files: do any docs, specs, stencils, help texts, template comments or notices still say the hub default decides a per-task beam key, call a beam value hub-wide, or direct the operator to --layer default for one? Check the rendered Settings table and README output too."
  - "beam.max_runs: the entry asks to weigh it the same way. Check the reason the change gives for keeping the hub default against how max_runs is resolved in the code, and that beam.hub_max_runs resolution is untouched."
  - "Tests changed under internal/dobbyengine, internal/hubgeom, internal/configcli, internal/configsync and internal/hubreconcile: does any removed or edited assertion loosen a check without a Loosened-Check trailer, and does each new behaviour and failure path have coverage without duplicating another test?"
  - "The Pattern-Departure trailer on the reconcile commit and the edit to pattern/PATTERN-config-layers.md: does the named entry exist and forbid the registered-reinterpretation alternative, and does the pattern text match what the code does?"
---

Seed pass for round 1.
The decision record holds only the board entry under `## Goal`, so it is the answer key in its decision-record-alone form.
The `focus` entries are questions to settle, not findings.

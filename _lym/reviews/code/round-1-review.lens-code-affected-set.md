```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what the diff's changes force outside the lines it touches.

**List, per change**

1. **`ValidateMachine` refuses moved keys; new `machineMoveWayForward`**
   - Callers: `readLayers` (`layers.go:685`), `validateOverride` (`set.go:181`, reached by `setSparse`, `setEntries` and `Edit`). Covered: signature and `ErrInvalid` marking are unchanged.
   - Config verb: `setMachine` and `editMachine` pass the message through. Covered.
   - `config.go:299` comment on `refuseMovedKeys` ("The machine and local layers are checked as they are read"): now true.
   - `internal/configengine/doc.go`, "every layer refuses an old name": true. It says nothing of the way forward.
   - `Set`'s own moved-key refusal (`set.go:57`): separate path, unchanged.
   - Tests asserting the text: `layers_test.go:296`, `:303`, `:711`, `:712`, `:730`, and `gateslot/config_test.go:694`, which asserts a cross-pair refusal, not a moved one. Covered.
   - `pattern/PATTERN-config-layers.md`: "No reconcile … reads, rewrites or removes the file" (Machine layer) agrees with the new text. Its reconcile way-forward sentence, under "Keys the template lacks", is about hub base and worktree files. Covered.
   - `docs/shared-libs/configengine.md:104-108`: **not covered**, finding 1.
2. **`stricterVerdict` and `planCellFold`**
   - Callers: the two sites in `planCellFold`, reached from `ReinterpretAutonomyTwoLevels` and `foldWorktreeCells` (called at `reinterpret.go:647`). Covered.
   - `planCellFold`'s doc comment already says the strictest wins, and `doc.go:489` describes the fold without stating an order. Covered.
3. **`intakeStep` owes the line when the level read fails**
   - Caller: `loop.go:978`, which only logs the error through `stepFailed`. Covered.
   - `LineOwed` readers and writers in `triage.go`, `module.go` and `triageagent.go`: no contract changed. The field comment at `triage.go:159` still holds.
   - `doc.go:844`, "A conclusion owes the triage a line at every level": now also true on a failed level read. Covered.
4. **`arbiterRecipeDescription` space**
   - Caller `arbiter.go:206`; test `recipekeyed_test.go:49` asserts a fragment the change leaves intact. No stencil or doc repeats the sentence. Covered.
5. **Rule documents and commits**
   - No PATTERN change is declared and none is needed. The `Root-Cause:` trailers name the defects fixed, and there are no `Pattern-Departure:` trailers. No stencil changed.

**Findings**

1. **LOW, class `consistency`**: `docs/shared-libs/configengine.md:104-107`
   - Summary: the "Moved keys" section says a layer holding an old name is refused "with the way forward naming that layer's reconcile command", and that every reconcile moves such a key in the file. For the machine layer the diff makes the refusal name `--layer machine --unset <old>` followed by a `--set`, since no reconcile touches a machine file.
   - Evidence: `docs/shared-libs/configengine.md:104-107`, `internal/configengine/layers.go:475-486` and `:504-510`, and the Machine layer section of `pattern/PATTERN-config-layers.md`.
   - Fix: state the machine layer's exception there, namely the unset, then a set in the machine layer for a machine key or the hub's default layer otherwise, and that no reconcile moves a key in a machine file.

**Tool calls (3)**
- `PATTERN-config-layers.md` lines 68-125 and a search of the docs for moved-key text: my context held only grep excerpts of that background.
- Search of the docs and `dobbyengine` comments for owed-line and fold descriptions: the manifest did not cover `doc.go` there.
- Search for other places that assert or repeat the refusal texts and the raddle sentence: the manifest lacked a repository-wide search on the strings.

No throwaway repository was created.

---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/gateslot/reinterpret.go#MoveWriterKeysToOwnScope
    summary: The new reinterpretation moves a hub's explicit scope diff forward to own, but configreg's Reinterpretation contract and PATTERN-config-layers describe a reinterpretation as keeping the hub's old meaning or flagging it.
    fix: "Choose one. (a) Keep the rewrite and widen the contract to admit it: in internal/configreg/configreg.go, the Reinterpretation type doc (\"It carries the rewrite that keeps the meaning each hub gave the value\"), and the Reinterpretations section of internal/configreg/doc.go, add that a reinterpretation may also carry a value a hub pinned only by holding a whole per-name entry forward to a new template default, reporting each rewrite; add the same case to the Config reinterpretation rule in pattern/PATTERN-config-layers.md, which is a change to that entry's background text the parent must allow. (b) Keep the contract: make MoveWriterKeysToOwnScope flag each scope diff entry instead of rewriting it, with the way forward `lym config gate --set 'gates.<key>.scope=own'` from the prime, and update reinterpret_test.go's rows to expect flagged lines and an unchanged file. Option (b) leaves the hub's gate.yaml unchanged until the operator acts, which the Goal's 'the hub's gate.yaml changes with it' then relies on."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/scope.go:317
    summary: The scope-own stderr line claiming the call runs the changed packages alone prints before derivation, so it also prints when every tier runs whole (no parent branch) or the derivation falls back to whole.
    fix: "In computeScope, keep the derive selection at scope.go:316-318 but move the printLine of the own line into the loop's narrowed branch (the else after `if targets.Whole`, scope.go:347), printed once per call through a local bool, so a call that narrows nothing does not claim it. The scopes_integration_test own case still holds the line, since it narrows."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gateslot/reinterpret_test.go#TestMoveWriterKeysToOwnScope
    summary: Row DiffEntriesMoveKeepingTheirOtherValues feeds reports, but decodes into GateKey, which has no reports field, so a rewrite that dropped the hub's other values would still pass.
    fix: "In the DiffEntriesMoveKeepingTheirOtherValues row, also assert that the rewritten bytes hold the darn-write entry's `reports: []`: for example decode the gates into map[string]map[string]any and check that gates[\"darn-write\"] has the key \"reports\". Unverified: that the test fails once the rewrite drops the field; check it by deleting the key in a scratch run."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/scopes_integration_test.go:1126
    summary: Nothing pins the new ScopeOwn case in withGateScope that drops --card ids, so a --gate darn-write --card 1 call taking the card form would fail no test.
    fix: "In the subtest \"--gate with scope own runs the changed package alone, ...\", add a second call `f.gate(t, f.pair, nil, \"--gate\", \"darn-write\", \"--card\", \"1\")` and assert through f.wantArgs the same invocations as the call without --card ([./lib] then the guard step), and that its tier0 run record's ScopeForm is computed."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/configreg/configreg_test.go
    summary: No test pins the gate module's registration of the gate-writer-keys-scope-own reinterpretation, while the registry test pins the beam and batcher modules' reinterpretations.
    fix: "In the configreg registry test that pins the beam and batcher modules' Reinterpretations IDs in order (configreg_test.go, around lines 28-60), add the gate module with the IDs [gateslot.RetiredCopiesReinterpretationID, gateslot.OwnScopeReinterpretationID] in that order. Unverified: the exact table shape there, which this review did not read."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/run.go:501
    summary: The --copies refusal's way forward says to name a key of scope diff or all, leaving out own, which takes --copies too.
    fix: "In gateKeyRefusal's --copies message for a key of scope marked, change `name a key of scope diff or all` to `name a key of scope diff, own or all`."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/dotnet-hub.md:131
    summary: The recommended .NET gate keys still give darn-write and code-burler-fix scope diff while the template now gives them own, against the Goal's 'its documented defaults change with it'.
    fix: "In the gate keys block of docs/dotnet-hub.md, change `darn-write: {tiers: [0], scope: diff}` and `code-burler-fix: {tiers: [0], scope: diff}` to `scope: own`, and add one sentence after the block saying that under the dotnet scoper scope own runs as scope diff."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/scope.go:340
    summary: Under a key of scope own the derive error still says it cannot derive the impacted set, though the call derives the changed packages alone.
    fix: "Change the message at scope.go:340 from `cannot derive the impacted set of the diff from %s` to `cannot derive the scope of the diff from %s`, which holds for both derivations."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/impactset/targets.go:17
    summary: The Targets type doc says it is the impacted set of a diff, which no longer describes what DeriveChangedTargets returns in it.
    fix: "Change the Targets doc line to `// Targets is the target set of a diff from a base to the working tree: its impacted set, or its changed packages alone.`"
---

The diff makes the change the Goal asks for.
The new scope `own` runs the changed packages alone through `impactset.DeriveChangedTargets`.
The guard step still runs every guard test outside the set, the dependents' included.
The template gives `own` to `darn-write` and `code-burler-fix`, and `finalize` stays at scope `all`.
The hub's `gate.yaml` is moved by a reinterpretation, and the docs, help and PATTERN table name the new scope.
Every hunk traces to a goal point or is forced by one.
The help sentence about the detached runner was shortened because adding `own` pushed the help over its size cap.
No loosened assertion was found:
the `darn-write` refusal rows moved to `pr-review`, which keeps scope `diff`, and still pin the same refusals.
The change description's claims hold against the diff, and its `one-way` door fits a hub config rewrite.

### [MEDIUM] Reinterpretation used outside its documented contract

**Location:** `internal/gateslot/reinterpret.go#MoveWriterKeysToOwnScope`, registered at `internal/configreg/configreg.go:162`

**Issue:** `configreg.Reinterpretation` is documented as "the rewrite that keeps the meaning each hub gave the value" (`configreg.go:105-106`).
PATTERN-config-layers says a reinterpretation "rewrites the value to its old meaning, or flags it with a way forward".
The meaning of `diff` does not change here.
Instead the rewrite overrides a hub's explicit `scope: diff`, which the per-name map pins whenever a hub tunes the key's tiers, as the `_bolt` hub does.
The Goal asks that the hub's `gate.yaml` change, which this does, but the mechanism's contract and the rule text now disagree with its use.
Whether to widen the contract, which touches a PATTERN background, or to flag instead is the parent's call.

### [LOW] Scope-own stderr line claims a narrowing on a whole run

**Location:** `internal/gatecli/scope.go:317`

**Issue:** The line prints before `diffBaseGroups`'s groups are derived.
A call with no parent branch, whose tiers all run whole, or a derivation that falls back to whole, still prints "runs the changed packages alone".

### [LOW] Rewrite test does not check the kept extra values

**Location:** `internal/gateslot/reinterpret_test.go#TestMoveWriterKeysToOwnScope`

**Issue:** The input holds `reports: []`, but the assertion decodes into `GateKey`, which lacks that field.
The function's contract, "keeping every other value", goes unchecked for it.

### [LOW] withGateScope's own case is untested with --card

**Location:** `internal/gatecli/scopes_integration_test.go:1126`

**Issue:** The new `gateslot.ScopeOwn` case drops the `--card` ids.
No call in the new subtest passes `--card`, so removing the case fails no test.

### [LOW] Gate module's reinterpretation registration is unpinned

**Location:** `internal/configreg/configreg_test.go`

**Issue:** The registry test pins the order of other modules' reinterpretation IDs but not the gate module's.
Dropping the new registration fails no test.

### [LOW] --copies refusal's way forward omits own

**Location:** `internal/gatecli/run.go:501`

**Issue:** The message names "a key of scope diff or all" as the way forward, but a key of scope `own` takes `--copies` as well.

### [LOW] .NET hub guide still recommends scope diff for the writer keys

**Location:** `docs/dotnet-hub.md:131`

**Issue:** The guide's recommended keys disagree with the template's new defaults.
Its behaviour is unchanged under the dotnet scoper, where `own` runs as `diff`.

### [NIT] Derive error misnames the set under own

**Location:** `internal/gatecli/scope.go:340`

**Issue:** The message says "impacted set" when the derivation is `DeriveChangedTargets`.

### [NIT] Targets doc names only the impacted set

**Location:** `internal/impactset/targets.go:17`

**Issue:** The type now also carries the changed-only set.

## Rejected

- code-tests finding 4, no row feeding an entry already at scope own: the hub walk applies a reinterpretation once behind its board marker, and the code returns the file unchanged for a non-`diff` scope, which row `AnEntryOfAnotherScopeStays` already pins.
- code-correctness finding 2 is the same defect as code-affected-set finding 4, kept once as F8.

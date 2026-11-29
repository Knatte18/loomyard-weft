---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/green.go#subtract
    summary: A --gate finalize call is still carried by the whole entry recordInertCarried writes for its tree during an earlier call of another key, so Finalize can land a tree no run passed on.
    fix: "In internal/gatecli/green.go, mark the entries an inert carry writes and keep them from a Finalize call. Add to greenEntry a field `CarriedFrom string` with tag `json:\"carried_from,omitempty\"`, documented as the commit of the ancestor entry the carry stands on, empty for a pass run on this tree. In recordInertCarried, set CarriedFrom to the ancestor's commit: add a `commit string` field to inertCarry and fill it from base.Commit in subtract where plan.inertCarried is appended. In subtract, when g.exactTreeOnly is set and covered returns a whole entry with CarriedFrom != \"\", treat the invocation as not covered (fall through to the package and run paths instead of continue); covered returns the first whole match, so either skip such entries inside the loop or pass an `exactTree bool` to covered that skips entries with CarriedFrom set. A real pass recorded later by recordPass replaces the carried entry through with()'s same-key replacement, so a repeated Finalize gate on that tree still carries. Update the doc comments of greenEntry, covered or subtract, and recordInertCarried to state this. Add a row to TestGateTest_Scopes in internal/gatecli/scopes_integration_test.go beside the new finalize row: writeInert, a code commit, a whole --all pass, an inert-only commit, `--gate parent-align` asserted carried with wantCarried, then `--gate finalize` asserted to run [\"./...\"] with wantArgs, then a second `--gate finalize` asserted carried. The record is a Go-written JSON record read through internal/state, so the new key is tolerated by older readers."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/scope.go#diffBaseGroups
    summary: A --gate finalize call whose key has scope diff takes its diff base from the newest green ancestor, another tree's pass, so an inert-only diff from it gives the empty share and no tier runs, which the doc's exact-tree claim rules out.
    fix: "In internal/gatecli/scope.go diffBaseGroups, look up the green-ancestor base only when `green != nil && !green.exactTreeOnly`, so a Finalize call's computed tiers take the merge base with the parent branch. This one change covers the go scoper (scope.go:287), noneScope (scope.go:453) and dotnetScope (dotnetscope.go:48), which all call diffBaseGroups. Extend the doc comments of diffBaseGroups and computeScope by one sentence: a call of Finalize's gate key takes no green-ancestor base. Add a TestGateTest_Scopes row in internal/gatecli/scopes_integration_test.go that sets the hub's finalize key to scope diff, makes a whole pass, an inert-only commit, and asserts `--gate finalize` runs its tier. Unverified: whether newScopesHub has a helper to write a gate key's scope; if not, write the hub's gate.yaml through the helper the existing scope-diff rows of that test use."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/dotnet-hub.md:116
    summary: The hub doc's Inert paths section still says a whole gate carries a tier over inert-only history, with no word that Finalize's gate no longer does.
    fix: "In docs/dotnet-hub.md, after the line ending `and a whole gate carries a tier over history that changed only inert files.`, add the line: `Finalize's gate takes no such carry: it reuses a pass only of the exact tree it lands.`"
---

### [BLOCKING] A Finalize call reuses an inert-carried entry for its own tree

**Location:** `internal/gatecli/green.go:420-423` (`subtract`), with `recordInertCarried` at `green.go:492-500`.

**Issue:** The new check sits in `carriesOverInert` alone.
A call of any other key on tree T, such as Parent-Align's gate or a key-less `--all`, takes the inert carry, and `recordInertCarried` writes a whole entry with `Tree: T` whose `Runs` are the ancestor's.
The fingerprint does not hash the gate key, so a later `--gate finalize` call on T finds that entry through `covered` and skips the tier.
In jacquard, Parent-Align runs before Finalize, and Finalize's merge-in is a no-op when the parent has not moved, so Finalize's tree is the one Parent-Align carried on.
Finalize then stands on a pass of another tree, which the entry's `## Seen` rules out ("reuse a pass only on the exact tree"), and the claims in `doc.go` ("never stands on a pass of another tree"), `carriesOverInert`'s comment and the change description do not hold.
The new test row runs `--all` before the inert commit, so no carried entry exists for the tree it gates; it does not exercise this order (the code-tests lens raised the same gap, merged here).

### [MEDIUM] A scope-diff Finalize key takes a green ancestor as its diff base

**Location:** `internal/gatecli/scope.go:564-569` (`diffBaseGroups`).

**Issue:** For a computed-form call, a tier's base is `green.record.newestWholeAncestor`, a whole pass of another tree.
When the diff from it is inert-only, the group gets the empty share (`scope.go:294`, `scope.go:459`) and no tier runs.
That is the inert-history carry reached through the scope rather than `carriesOverInert`.
The default template gives `finalize` scope `all`, but `decodeGates` restricts only the `card` scope by key, so a hub may give `finalize` scope `diff`.
The doc's unbounded claim then fails, and no bound in the `# Inert paths` section names this case.

### [LOW] Hub doc still describes the inert carry for every gate

**Location:** `docs/dotnet-hub.md:116`.

**Issue:** The hub-facing description of `gate.inert_paths` says a whole gate carries a tier over inert-only history; after this diff a Finalize gate does not.
The package doc was updated, but this hub doc, which describes the same behaviour to hub owners, was not.

## Rejected

- `allScope`'s empty scope for a scope-`all` Finalize call whose diff from the parent merge base is inert-only: it reuses no pass, the package doc already states it, and the entry asks only about reusing a pass of another tree.
- The code-tests lens's MEDIUM on the new test row not covering the carried-entry order: the same defect as F1, merged into F1's fix.
- Focus item 3, which key Finalize's gate and the landing queue's batch gate pass to `openGreen`: verified, no defect. No recipe's Finalize row sets `gate_key`; `landingRowDeps` lower-cases the row name to `finalize`; `newBatchGate(fz.deps)` uses the leader's `GateKey`; `gateCallSource` renders it through `cfg.GateCall` as a `--gate` call that reaches `openGreen` via `run.go:102`. The description's run-kind list (darn, jacquard, sampler, hardener, pawl) matches the recipes that hold a Finalize row, and its stated bound matches the doc.
- Merge danger `two-way` with blast radius `gate`: the diff changes no record format, config meaning or outward push; the call holds.

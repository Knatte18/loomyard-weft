---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/viewcli/hubs_test.go:170
    summary: TestListHubs still asserts the old no-prime error text, so the diff breaks it; a tier1 run of internal/viewcli fails on this tree
    fix: "In internal/viewcli/hubs_test.go, change the `cause` literal in TestListHubs to the text the hub panel now carries: `\"no worktree of the hub \" + noPrime + \" with a records sibling resolves, so its prime is unknown; way forward: \" + ...`, keeping the rest of the literal as it is. If F3 changes the way-forward text, the literal takes that text instead. Run `lym gate test --tier 1 ./internal/viewcli` to confirm."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/hubgeom/primeofhub.go:36
    summary: The first Wanted bullet admits a child of the hub's own repository as the hub registry records it, or one with a weft sibling; only the weft-sibling route is built, so a prime whose records sibling is missing now resolves to no prime where it resolved before
    fix: "Two choices, for the run's parent. (a) Build the registry route: in PrimeOfHub, also admit a child whose origin repository matches the `Repository` field of the hub's `hubregistry.Entry` even when it has no records sibling. Unverified: that hubgeom may import internal/hubregistry under PATTERN-leaf-packages and PATTERN-lym-files, and which fabricengine helper reads a child worktree's own origin, since HubOriginURL reads the hub's. (b) Accept the sibling-only test as meeting the bullet, the reason the change description gives, through a ruling on the record."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/viewcli/hubs.go:118
    summary: refuseWithoutPrime's way forward still blames an extra clone, which no longer causes the no-prime error, and in the two-prime case it appends a second way-forward clause after the one the error already carries
    fix: "Give the zero-prime error in internal/hubgeom/primeofhub.go:48 its own way forward, such as `way forward: check that the hub's prime worktree and its records sibling exist; a deleted records worktree comes back with lym fabric reconcile run from the prime`. Then make refuseWithoutPrime in internal/viewcli/hubs.go add no way forward of its own, or remove it and return the PrimeOfHub error at both call sites, readHub and resolveHandedHub. Update the TestListHubs literal of F1 to match. Unverified: that `lym fabric reconcile` restores the prime's own records worktree, as lymcwd's refusal text says it does for a task worktree."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/primeofhub.go:39
    summary: PrimeOfHub collects the base names PrimeName returns, never the claiming children, so a child that is a linked worktree of an outside repository yields a name that is no child of the hub; alone it resolves to a nonexistent worktree, and beside the prime the error names a directory the operator cannot find in the hub
    fix: "In the loop of PrimeOfHub, skip a primeName for which `filepath.Join(hub, primeName)` is not a directory, so a claimant must name a main worktree that lies in the hub. In the more-than-one error, name each claiming child, its `location.WorktreeName`, with the prime it names, so the way forward points at directories in the hub."
---

### [BLOCKING] TestListHubs asserts the old no-prime error text

**Location:** `internal/viewcli/hubs_test.go:170`

**Issue:** The diff rewords the zero-prime error of `PrimeOfHub` (`internal/hubgeom/primeofhub.go:48`) to add "with a records sibling".
`TestListHubs` builds a hub with no prime and asserts the hub panel holds the old text.
I ran `lym gate test --tier 1 ./internal/viewcli` on this tree: `TestListHubs` fails at `hubs_test.go:173`, and the panel shows the new text.
The verify gate touched only `internal/hubgeom`, so nothing else caught this.

### [MEDIUM] The hub-registry route of the first Wanted bullet is not built

**Location:** `internal/hubgeom/primeofhub.go:36`

**Issue:** The bullet admits a child "of the hub's own repository, as the hub registry records it, or one that has a weft sibling".
The code admits only a child with its records sibling on disk.
A prime with no sibling resolved before: `madeWorktreeAnchorRel` gives the prime "." with no sibling check (`internal/lymcwd/lymcwd.go:283-285`).
Once its sibling is gone and no task pair names it, every hub-wide verb now gets the zero-prime error.
The change description argues a registry check would not skip the Seen case, but in the bullet the registry route admits a child; it does not skip one.
Whether sibling-only meets the bullet is a call the parent makes; the fix depends on facts I could not establish, so the class is `decision`.

### [LOW] viewcli's way forward is stale and doubled

**Location:** `internal/viewcli/hubs.go:118`

**Issue:** `refuseWithoutPrime` appends "check that the hub's prime worktree exists and resolves, or remove the extra clone if it is not used".
A lone foreign clone no longer causes the zero-prime error, so the clone advice points at the wrong cause.
The two-prime error already ends in its own `way forward:` clause, so the panel and `resolveHandedHub` show two.
The zero-prime error in `primeofhub.go:48` carries no way forward of its own, and machinecli, peercli and hubfacts pass it on bare.

### [LOW] Claimants are prime names, not the children that claim

**Location:** `internal/hubgeom/primeofhub.go:39`

**Issue:** `PrimeName` returns the base name of the main worktree wherever it lies (`internal/fabricengine/worktreelist.go:111-124`).
A child with a records sibling that is a linked worktree of an outside repository yields the outside main worktree's name.
Alone, `NamedWorktree` builds a Location for a directory that does not exist, since it needs none on disk (`internal/lymcwd/lymcwd.go:110-125`).
Beside the real prime, the error names that outside directory, and its way forward, which says to move a checkout out of the hub, points at nothing in the hub.
For two main worktrees inside the hub, base names are distinct directory names, so no collapse happens there.

## Focus verdicts

- First Wanted bullet: the weft-sibling route is met. The Seen case is skipped, and so is a foreign checkout with no `-weft` directory. A foreign checkout that has one is counted, as the bullet's second route asks. The registry route is F2.
- Second Wanted bullet: two main worktrees in the hub cannot collapse into one name. A linked worktree of an outside repository with a records sibling can be reported or resolved by a name outside the hub; that is F4.
- Callers: none relied on a prime with no records sibling in its tests. viewcli's wrapping is F3, and its test is F1.
- Test step: `geometryHub` is anchored at the prime's root, so on the old code `0-foreign-clone` resolves first and the first assertion fails, for the Seen reason. The second half builds two distinct main worktrees, each with a records sibling, which is the second bullet's case. Both cleanups run when the subtest ends, before the shortname step, and the early return matches the other steps.

## Rejected

- correctness NIT on the wording "more than one prime worktree with a records sibling": folded into F4, whose fix changes what the error names.
- scope LOW on W2 naming prime names: same defect as F4, deduplicated.

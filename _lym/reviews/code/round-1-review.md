---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/boardengine/ownerplan.go#planHoldWrite
    summary: The diff makes neither change the board entry asks for (remove planHoldWrite, or give it its first caller) and instead allowlists it, which leaves the unreachable production function in place.
    fix: "Remove planHoldWrite. In internal/boardengine/holdwrite.go, WriteHold's write closure, replace the call `appended, standing := planHoldWrite(store, hold)` with the function's body: loop over store.holds, return the other machine's hold as result.Standing (no write) when store.machines.sameMachine(held.Machine, hold.Machine) is false, skip the write when a held hold has the same Kind and slices.Equal Subjects, else append hold to store.holds and go on to saveAndRenderOwnerWrite. Add the `slices` import to holdwrite.go. Delete planHoldWrite and its doc comment from internal/boardengine/ownerplan.go; its `slices` import stays, since the file uses slices elsewhere. Delete the t.Run(\"WriteHold\", ...) subtest in internal/boardengine/ownerplan_test.go (the table that calls planHoldWrite), since it tests only the removed function; holdwrite_integration_test.go keeps WriteHold's append and repeat flow. Remove the `internal/boardengine.planHoldWrite` entry from testOnlyCodeAllowed in cmd/lym/testonlycode_linux_test.go. Keep WriteHold and its allowlist entry: five other packages' tests call it."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/testonlycode_linux_test.go:69
    summary: The testOnlyCodeAllowed doc comment names two kinds of entry, a helper other packages' tests share and a temporary farm-part entry, and an unexported callee of an allowlisted function is neither.
    fix: "Applies only if the planHoldWrite entry stays (F1 removes it). Add one line to the testOnlyCodeAllowed doc comment, after the line `The reason names the tests that use it.`, admitting a third kind: an unexported function that only an allowlisted function calls, whose reason names that function. The existing internal/proc.memoryCapCoversTreePlatform entry is of this kind too."
---

### [BLOCKING] The allowlist entry builds neither remedy the board entry asks for

**Location:** `internal/boardengine/ownerplan.go#planHoldWrite`, with the allowlist entry at `cmd/lym/testonlycode_linux_test.go:84`

**Issue:** The board entry (`_lym/discussion/decision-record.md`, `## Goal`) asks to "Remove `planHoldWrite` (and `WriteHold` with it, if it stays uncalled) together with the tests that test only them, or give it its first caller."
The diff's one hunk adds `{Key: "internal/boardengine.planHoldWrite", ...}` to `testOnlyCodeAllowed`, so `planHoldWrite` stays in a production file that no main reaches.
That is a third route the entry does not license.
The record holds no `Added after Discussion` entry for it, and the commit carries no `Pattern-Departure:` trailer.
`_lym/landing/summary.md` gives the writer's reasons under "Design decisions", but those are the writer's own claim, not an amendment.

The removal route is open without touching `WriteHold`.
`WriteHold` keeps its own allowlist entry for the tests of `adoptcli`, `beamcli`, `orchcli`, `pairteardown` and `tendercli`.
`planHoldWrite` has a single production call site (`holdwrite.go`, inside `WriteHold`'s write closure) and a short body (`ownerplan.go:261-276`).
The board entry anticipates the cost the summary names, losing the tier0 table in `ownerplan_test.go` that tests only `planHoldWrite`, in the words "together with the tests that test only them".

If the parent prefers the allowlist route, which has a precedent in `internal/proc.memoryCapCoversTreePlatform`, this finding needs the parent's ruling instead of the fix.

### [LOW] The allowlist's doc comment does not describe the new entry's kind

**Location:** `cmd/lym/testonlycode_linux_test.go:69`

**Issue:** The comment over `testOnlyCodeAllowed` (lines 69-78) allows two kinds of entry: a reference or helper that other packages' tests share, whose reason names those tests, and a temporary farm-part entry.
Other packages' tests never call `planHoldWrite`; it is the unexported callee of the allowlisted `WriteHold`.
The `memoryCapCoversTreePlatform` entry at line 94 already had this gap, and the diff adds a second entry of the same undescribed kind.

## Focus answers

- Focus 1, the allowlist entry against the board entry's remedy: it only widens the allowlist and satisfies neither remedy (F1).
  Its `Why` is accurate for what the guard sees: the guard's roots are the mains and the test-support packages (`unreachableProductionFunctions`, lines 158-170), and the only production path to `planHoldWrite` runs through `WriteHold`.
  The direct call in `internal/boardengine/ownerplan_test.go:656` is a `_test.go` call the analysis never counts, so it does not make the `Why` wrong.
- Focus 2, the file's pattern: the guard does not treat an allowlisted function as a root, so an unexported helper of one needs its own entry.
  `internal/proc.memoryCapCoversTreePlatform` is the sibling precedent, and the new entry's wording follows it.
  The other allowlisted functions' production callees were not swept one by one; the guard's stale and miss checks at upkeep decide that mechanically.
- Focus 3, commit 50659ff3e's claim that `planHoldWrite` is reached only through `WriteHold`: it holds for production reach.
  The grep of callers shows `holdwrite.go` as the one production caller and `ownerplan_test.go:656` as the one test caller.

## Rejected

- No fork finding was rejected. The code-correctness and code-tests lenses reported no findings.
- Merge danger: the summary's `two-way` door and `tests` blast radius match a diff that changes one row of a test file's table.
- Change description claims: the guard's rooting, the `memoryCapCoversTreePlatform` precedent and the five calling packages all match the code read; no finding.

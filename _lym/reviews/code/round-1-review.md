---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: docs/overview.md:83
    origin: lens:code-affected-set
    summary: "The overview's Cwd Resolution section still makes the lymcwd statements this diff corrected in docs/shared-libs/lymcwd.md and pattern/PATTERN-cwd-resolution.md."
    fix: "In docs/overview.md, section Cwd Resolution Invariant, make four edits. (1) Replace the `Getwd()` bullet's text after the dash with: a thin wrapper over `os.Getwd`, for code the ban below covers. (2) Replace the sentence \"See [PATTERN-cwd-resolution](../pattern/PATTERN-cwd-resolution.md) for the full per-token ownership map.\" with: `internal/lymcwd/enforcement_test.go` holds the per-token ownership map. (3) Replace \"`lymcwd.Resolve` proves that cwd is the root of a git worktree and nothing more.\" with: `lymcwd.Resolve` proves that cwd is the anchored directory of a git worktree, its root when no subdirectory anchor is recorded, and nothing more. (4) In the ban paragraph, replace \"outside `internal/lymcwd` and `cmd/lym/main.go`\" with: outside the paths in `enforcementAllowlist`, chiefly `internal/lymcwd` and `cmd/lym/main.go`; and replace \"outside those two places\" with: outside those paths. Leave the tier-map pointer as it is."
  - id: F2
    severity: LOW
    class: consistency
    location: pattern/PATTERN-config-layers.md#Strictness
    origin: lens:code-affected-set
    summary: "The strict and degrading caller lists were cut with no pointer to the test that pins them, so the rule no longer says which policy a caller belongs under."
    fix: "In pattern/PATTERN-config-layers.md, section Strictness, add this bullet before the `configcli` bullet: \"`cmd/lym/configstrictness_test.go` pins which packages call which: a module degrades when it has, or is slated to have, a standalone entry point, and is strict when it only ever runs inside a hub.\" Break the line after \"which:\". The membership wording is that of the comments on `configStrictnessDegradingSet` and `configStrictnessStrictSet` in that test, which send the reader to this section for it."
  - id: F3
    severity: LOW
    class: scope
    location: docs/design/gui/spec.md:197
    origin: lens:code-scope
    summary: "The spec's list \"Where the built view differs from the sketch:\" says how the code is today, yet it omits the Board differences the claims report."
    fix: "In docs/design/gui/spec.md, section Board, add three bullets to the list under \"Where the built view differs from the sketch:\". (1) A click on the handle, not the title, expands and folds an entry, and the title is not bold. (2) The `⋯` menu also holds `Queue before…`, and its `Type…`, `Project…` and `Priority…` each open a form of their own, so priority is no field of the edit form. (3) A queue move redraws the whole panel. Leave the B1 to B5 text and the rest of the spec as they are, since they describe the design."
  - id: F4
    severity: LOW
    class: consistency
    location: pattern/PATTERN-test-speed.md:113
    origin: lens:code-affected-set
    summary: "The sentence still says internal/gateslot's doc lists the non-tier holders, the statement this diff corrected in PATTERN-gate-slot.md."
    fix: "In pattern/PATTERN-test-speed.md, section Every gate run takes a slot, replace \"and the non-tier holders `internal/gateslot`'s doc lists each hold one.\" with \"and a non-tier holder, as `internal/gateslot`'s doc describes it, holds one.\""
  - id: F5
    severity: LOW
    class: consistency
    location: docs/overview.md:427
    origin: lens:code-affected-set
    summary: "The internal/gopanic entry says a panic in a dobby's pass ends that pass alone, while the corrected PATTERN-dobby-runs.md and the code say it halts the run and the dobby re-execs."
    fix: "In the `internal/gopanic/` line of the package tree in docs/overview.md, replace \"so a panic in a pass a dobby runs in process ends that pass alone\" with \"so a panic in a pass a dobby runs in process halts that run and does not crash the dobby\". Keep the rest of the line."
  - id: F6
    severity: NIT
    class: consistency
    location: docs/typescript-hub.md:311
    origin: lens:code-affected-set
    summary: "The new sentence ends in \"override both\" right before the old \"Both are set from the prime\", so the second \"Both\" reads as the two overriding calls."
    fix: "In docs/typescript-hub.md, replace \"Both are set from the prime, and `--host local` keeps one call's runs here.\" with \"The two settings are set from the prime, and `--host local` keeps one call's runs here.\""
  - id: F7
    severity: NIT
    class: consistency
    location: docs/shared-libs/configengine.md:228
    origin: handler
    summary: "The edit put \"in a message that starts\" after a line that still ends in a colon, which breaks the sentence."
    fix: "In docs/shared-libs/configengine.md, in the note on error rewrapping, drop the colon at the end of \"and an absent-file check, and names the hub's `board.yaml`:\" so the sentence runs on into \"in a message that starts\"."
---

The corrections I compared with the code hold, the inventory deletion is complete, and the only non-doc change is its row in `vocabScanAllowlist`.
What remains is text the same corrections should have reached, one list cut without a pointer, and two wording slips.
None of it is blocking.
I ran no gate or test; the correctness lens reports that `go vet ./internal/lymcwd` passes.

### [MEDIUM] The overview repeats the `lymcwd` statements the diff corrected

**Location:** `docs/overview.md:83`, and the ownership-map pointer, the `Resolve` paragraph and the ban paragraph below it

**Issue:** The diff corrected these four statements in `docs/shared-libs/lymcwd.md` or `pattern/PATTERN-cwd-resolution.md`, and the overview still makes them.
`enforcementAllowlist` in `internal/lymcwd/enforcement_test.go` admits `scankit.go` and several research probes besides the two places the overview names.
The per-token ownership map is in that test and not in the background.
`checkCwdAnchorGate` in `internal/lymcwd/anchor.go` compares cwd with the anchored directory, so on a subdirectory-anchored hub `Resolve` refuses the worktree root.

### [LOW] The strictness caller sets lost their pointer

**Location:** `pattern/PATTERN-config-layers.md`, section Strictness

**Issue:** Cutting the two lists fits the goal, since both had gone stale.
But the section still says a caller adopts exactly one policy and no longer says which, and no file under `pattern/` names the test that pins the sets.
That test's comments send the reader back to this entry for the membership rule, which the entry does not state.
The code-scope lens reported the same gap.

### [LOW] The gui spec's list of built differences is incomplete

**Location:** `docs/design/gui/spec.md:197`

**Issue:** The change description leaves all 18 spec claims because the spec states a design.
That holds for the spec's other text, but this list says how the code is today, which the goal puts in scope.
Five Board claims are differences of its kind, and the code bears them out:
`handleCell` in `internal/hubview/boardpanel.go` puts the toggle on the handle, and the cell template and `view.css` give the title no bold;
`internal/hubview/boardforms.go` builds the menu with `Type…`, `Project…`, `Priority…` and `Queue before…`, and its edit form holds title, brief and body;
the write form in `internal/hubview/templates/board.html` targets the closest `.panel`.
The lens also offered cutting the list and pointing to `docs/hub-view.md`.
I kept the list, since a search of that guide found neither of the two differences it holds now.

### [LOW] `PATTERN-test-speed` keeps the holder list that does not exist

**Location:** `pattern/PATTERN-test-speed.md:113`

**Issue:** `internal/gateslot/doc.go` describes the non-tier holders and lists none.
The diff corrected this in `PATTERN-gate-slot.md` and left the twin sentence here.
The code-correctness lens noted it too.

### [LOW] The `gopanic` entry contradicts the corrected dobby rule

**Location:** `docs/overview.md:427`

**Issue:** `panickedPassHalted` in `internal/dobbyengine/passpanic.go` halts the run, and the dobby re-execs once no other pass is in flight.
`PATTERN-dobby-runs.md` now says so, and says that a pass's error, not its panic, ends that pass alone.

### [NIT] Two adjacent uses of "both" with different meanings

**Location:** `docs/typescript-hub.md:311`

**Issue:** The first "both" means the two settings, and so did the second before the new sentence came between them.
The new sentence itself is right: `internal/gatecli/farmroute.go` lets `--host farm` and an `upkeep` call with no `--host` override both settings.

### [NIT] A leftover colon breaks a sentence

**Location:** `docs/shared-libs/configengine.md:228`

**Issue:** The line introduced the quoted message directly before the edit.
With "in a message that starts" added, the colon splits the clause.

## Rejected

- `docs/hub-view.md` against `PATTERN-hub-view` on the autonomy switch: the background already names that switch as the one write outside the action table, through the hub's own function, and that function runs the child the guide names.
- `docs/dotnet-hub.md` whole-run list lacks the missing-base and failed-read cases: its lead sentence covers changes the derivation cannot reason about, and neither case is such a change.
- `docs/reference/claude-accounts.md` names only some of the calls that migrate the retired list: the sentence does not claim to be exhaustive, and naming every caller would add a list that goes stale.
- `PATTERN-refusal-way-forward.md`, the `refuse-raw` sentence between the `raw-go` sentence and the one on specs: the bullet still reads correctly, and no rule changed.

## Focus departures

"Rules the change description names as broken by the code: does the text there stand unchanged, is each named break real, and is every such case among the claims either named or accounted for? Compare the claim list with the diff and the description."

I confirmed most of the named breaks in the code, but not all.
I did not establish these from what I read: which teardowns skip the weft tag, that the orch's start prompt is typed without creel, and the lock order after an action run that never started.
Their rule text is not in question here.

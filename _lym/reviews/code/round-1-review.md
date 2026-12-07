---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/fabriccli/roleguard.go:165
    summary: Commit f944a2b4b widens the sandboxed-role guard so a driver run's darn writer adds, removes and pushes bench pairs on the real hub, which the amended board entry does not ask for; the change description calls it a judgment call for parity
    fix: "Leave the code in place and defer this finding to the run's parent, who rules on one of two choices. Keep: the widening is ruled in scope, and F4 and F5 then apply. Revert: drop the fabriccli hunks of f944a2b4b, that is benchPairProfiles and its uses in internal/fabriccli/roleguard.go (restoring the run.Profile != runprofile.ResearchProfile check and the runprofile.ResearchProfile argument of benchPairWayForward), the comment edits in roleguard.go and internal/fabriccli/doc.go, and the AddFromDriverRun row and driver fixture in internal/fabriccli/roleguard_test.go, and drop the role-guard bullet and design decision from _lym/landing/summary.md."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: docs/overview.md:600
    summary: The overview's list of starting profiles names only the darn-only docs and research profiles, so this profile doc does not name driver and what it is for, as the entry's second work item asks
    fix: "In docs/overview.md:600, extend the sentence to name driver, for example: \"...plus the darn-only `docs` for documentation changes, `research` for studies, whose writer commits a report under `docs/research`, and `driver` for trials, walks and test drives against a real hub, whose Sonnet writer commits a report of what it ran and recorded under `docs/research`.\""
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/heddleengine/board-policy.md:61
    summary: The board policy's run-cap rule still says an approved bench, spike or other exploration is a research task and governs who runs each trial program, while the diff's profile bullet now sends trials, walks and test drives to driver, so a driver task falls outside the cap, runner and full-autonomy release rule
    fix: "In internal/heddleengine/board-policy.md:61, widen the bullet to cover driver tasks, for example: \"An approved bench, spike, trial or other exploration is a `research` or `driver` task in its own worktree, its report landing as a commit.\" Keep the rest of the bullet (the cap, who runs each trial program, the lifted rules and the full-autonomy release) unchanged so it applies to both."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/roleguard.go:4
    summary: Two comments in roleguard.go still describe the bench-pair admission as a research run's alone, the file header at line 4 and the sandboxedRoleRefusal doc at lines 343-344, while benchPairProfiles admits driver too
    fix: "Only if F1 keeps the widening: in internal/fabriccli/roleguard.go line 4, write \"A research or driver run's darn writer may add and remove its own bench pairs.\"; at lines 343-344, write \"A darn writer on a research or driver run passes on adding and removing its own bench pairs from its task worktree.\" and \"It also passes on a push of such a pair, so a bench or trial makes its pairs without the orch.\" If F1 reverts, no change."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The Blast radius line says profiles, but the diff also widens the fabric role guard on the real hub, so a wrong change can break more than the profiles
    fix: "Only if F1 keeps the widening: in _lym/landing/summary.md's ## Merge danger section, set the line to **Blast radius:** hub. If F1 reverts, leave profiles."
---

### [MEDIUM] The bench-pair guard widening is outside the entry's scope

**Location:** internal/fabriccli/roleguard.go:165, with internal/fabriccli/doc.go:180-181 and internal/fabriccli/roleguard_test.go:428-466.

**Issue:** The entry's `## Work` asks to ship the profile and name it in `lym board profiles`, the profile docs and the board policy's profile list.
It describes driver's sameness to research as `report_dir`, drift off, the review bounds and the writer.
Commit f944a2b4b also lets a driver run's darn writer make, remove and push bench pairs on the real hub, a permission on mutating fabric verbs.
The change description names this as "a judgment call made for parity", and no commit carries a `Pattern-Departure:` trailer.
A counter-reading exists: "It is the `research` profile with a Sonnet writer" and "work that runs things ... against a real hub" both suggest parity.
Because the reading is open, the parent decides, not the fixer.
The guard change itself is correct: every path goes through `benchPairAdmitted`, and the `AddFromDriverRun` row pins it.

### [MEDIUM] docs/overview.md still lists only docs and research as darn-only profiles

**Location:** docs/overview.md:600

**Issue:** The overview's run-profile section lists the starting profiles and the darn-only ones, and links to `internal/runprofile/doc.go`.
The diff leaves it without `driver`, so one of "the profile docs" does not name driver or what it is for, as the entry asks.

### [MEDIUM] The board policy's bench and trial rule still routes to research alone

**Location:** internal/heddleengine/board-policy.md:61

**Issue:** The changed profile bullet at lines 47-49 sends trials, walks and test drives to `driver`.
The bullet at lines 61-66 still says "An approved bench, spike or other exploration is a `research` task".
That bullet carries the exact cap on runs, who runs each trial program and from where, and release under full autonomy.
A driver task, the one that most needs those rules, now falls outside them, and the policy disagrees with itself on where a trial goes.

### [LOW] Two roleguard.go comments still name the research run alone

**Location:** internal/fabriccli/roleguard.go:4 and 343-344

**Issue:** The diff updated the `benchPairAdmitted` and `injectedPathsAreOwn` docs and the package doc, but not the file header or the `sandboxedRoleRefusal` doc.
Both still describe the bench-pair admission as a research run's.
This holds only while F1 keeps the widening.

### [LOW] The blast radius understates the role-guard change

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** The `two-way` door holds.
The template gains a top-level key that hub reconcile adds as gained, and drops again on a revert, since the file still holds the base value.
An older binary loads an extra profile name without trouble.
The blast radius `profiles` leaves out the fabric role guard.
That guard now lets a further class of sandboxed session run mutating verbs on the real hub.
This holds only while F1 keeps the widening.

## Rejected

- Shipped-profile delivery to a hub with an operator-owned `profiles.yaml`: the `runprofile` doc's reconcile rule holds. A key absent from both `profiles.template-base` and the file is gained from the template, so the summary's claim is true.
- Other behaviour tied to the research profile: `darnengine` reads `report_dir` by value, not by profile name, and `retroengine` keeps `research` for retro analysis, as the entry routes analysis there. No driver gap.
- The correctness and tests lenses found nothing. `benchPairAdmitted`, `benchPairWayForward` and the template block are correct. Each new test is a row in an existing broad table.

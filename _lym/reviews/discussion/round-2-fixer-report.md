---
dispositions:
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed-differently
    reason: "The proposed row \"set an entry's profile, or move an entry into a project, whose run_settings set beam.autonomy or a triage key\" missed two paths the self-check found: an ancestor project's run_settings reach the entry through its chain (pattern/PATTERN-config-layers.md:133, :152), and the orch at full makes tasks, so it can name such a profile or project when making the entry rather than later. The row reads \"give an entry, when making it or later, a profile or a project whose block or project chain sets beam.autonomy or a triage key\", and a sentence under the table makes such a make that row's action, so the write takes one verdict. The Bound and criterion edits are as proposed."
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
---

# Round 2 fixer report — discussion

Every finding's premise held against the code: `internal/loomcli/circling.go` `fullAutonomyAcceptHold` names an open BLOCKING finding, a red live gate and an unreadable input;
`internal/dobbyengine/reinterpret.go` matches worktree and run_settings values by string assertion and `CarryAutonomyFull` compares to a string, while `internal/dobbyengine/config.go` accepts the old levels as booleans;
`configengine.KeyName` exists at `internal/configengine/config.go:106`.

## Changes

- F20 (fixed): D3 drops the row "accept a review round past its spent budget"; the held row now reads "over an open BLOCKING finding, a red gate or an input that could not be read". The unread-level sentence and the D3 criterion name the one accept row whose `full` cell is `held`. The arbiter's budget row is unchanged.
- F21 (fixed differently, see frontmatter): D3 gains the row "give an entry, when making it or later, a profile or a project whose block or project chain sets beam.autonomy or a triage key" (operator, operator, operator), a sentence under the table saying a make with such a profile or project is that row's action, the Bound clause as proposed, and "profile-and-project" in the D3 criterion.
- F22 (fixed): D5 says the renderer takes key display names from its caller, built by `configengine.KeyName`; the PATTERN-leaf-packages constraint says the same.
- F23 (fixed): D2 says every rename step matches `true` and `false` as booleans as well as text, naming the three text-only precedents.
- F24 (fixed): the halts-design Open risks bullet is gone; Q13 reads as settled by the parent.
- F25 (fixed): D3's motif row is split into "make and release a motif task from a note that needs a Discussion" (operator, operator, orch) and "make a project, or set profile `wide`" (operator throughout); the Open risks bullet is gone, leaving `None.`, which `contracts/specs/loom-discussion-spec.md` does not forbid; the D3 criterion lists "motif-task, project"; the support log's Rejected alternatives line and Q14 are replaced as proposed.
- From the self-check: D3's rationale names the motif-task change at `full` and the profile-and-project path among what a level allows; the D4 criterion covers the unreadable-input refusal.

No test was added or changed, so no red-check applies.

## Self-check

- fix-consistency, MEDIUM, D3 rationale omits the motif-task change at `full`: fixed.
- fix-consistency, LOW, D4 criterion omits the unreadable-input case: fixed.
- fix-claims, MEDIUM, the profile-and-project row misses an ancestor project's chain: fixed differently from the lens's wording; the row reads "whose block or project chain sets", merged with the fix-proposal finding.
- fix-proposal, MEDIUM, the row misses a profile or project named when the orch makes an entry, and would give such a make two verdicts: fixed; the row covers making, and a sentence under the table gives the write that row's single verdict.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

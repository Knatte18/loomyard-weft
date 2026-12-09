# Load the board policy in every role that picks a recipe or profile

The placement rules in `internal/heddleengine/placement-rules.md` put each rule for picking an entry's recipe, profile or bundle in the `board-policy` skill, which every such role loads.
Until now only the orch loaded it, through its skill list in `internal/agentconfig/template.yaml`, and the session the prime's board shortcut opens.

## Changes

- `internal/agentconfig/template.yaml`: the `triage`, `board-tidy` and `raddle` roles add `board-policy` to their skill lists.
  The triage agent bundles notes into tasks and picks their recipe and profile, board-tidy keeps notes, and raddle picks each part's recipe and profile.
  A hub whose `agents.yaml` sets its own list for one of these roles keeps that list; one that leaves the role out takes the new default.
- `contracts/orchrole/role-triage.md`: the two references to the policy use its current name, `board-policy`, instead of the retired `ly:board-policy`.
- `contracts/stencils/darn/darn-template-write.md` and `contracts/stencils/loom/loom-template-plan.md`:
  the lines on filing a follow-up note add that a note waiting on another entry, its own task included, names that wait in `depends_on`, set with `lym board set-deps`, never in its body.

## Design decisions

- `raddle` gets `board-policy` alone, not `ly:board` as well: it needs the policy for its recipe and profile picks, and its prompt spells out each board command it runs.
- `intake` keeps its list: it files notes from issues and picks no recipe, profile or bundle.

## To check by hand

- Open a triage, board-tidy or raddle session and confirm its first turn loads `board-policy`.

## Merge danger

**Door:** two-way
**Blast radius:** stencils

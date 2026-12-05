# Research entries state who runs trial programs and which rules they lift

A research entry could ask its writer for trial programs run outside every hub, under `strace`, from `/tmp`.
The writer's standing instructions say the opposite on three points:
scratch files stay under `.scratch/`, a tool's behaviour is never learned from shell-started processes, and no operator is present to run a host script.
Nothing said which side wins, so the writer spent time deciding, then ran each program from its own pane with `TMUX` removed from the environment.

Closes #396

## What changes

- `contracts/stencils/darn/darn-fragment-report.md` tells the report writer to follow the entry body on who runs each trial program and from which directory.
  A body lifts a standing rule only by naming it, such as scratch location, the shell-process ban, or running with `TMUX` removed.
  Every rule it does not name still holds, and no body lifts a shell guard.
- The fragment also covers the three cases where the body falls short:
  - A requested run breaks a rule the body does not lift: the writer asks its parent which wins, naming the rule.
    With no parent the standing rule wins, and the report and change description name each run changed or left out.
  - The body names no runner for a program: the writer asks its parent who runs it and from where.
    With no parent it runs the program itself from its own pane under every standing rule, and says so in the report and description.
  - The body names the operator as runner: the writer commits the program with the command that runs it, and asks its parent for the operator's run and output.
    With no parent the report names those runs as not yet made.
- `internal/heddleengine/board-policy.md` adds the matching requirement to the policy for research entries:
  the body states who runs each program and from where, names each standing rule it lifts, and says so when a program runs with `TMUX` removed.
- `internal/darnengine/doc.go` records the new passage in the package overview.

## Design decisions

- Lifting is opt-in by name, so an omission never relaxes a rule.
- Shell guards are never liftable: the fragment states that no body lifts one, so a body's naming of a guard changes nothing.
- Without a parent to ask, the standing rules win, which keeps an unattended run inside its normal limits.

## To check

The diff is prose in a stencil, a policy file and a package comment; no Go code or test changed, and nothing was run by hand.
Read the new fragment passage once for the order of the three fallback cases.

## Merge danger

**Door:** two-way
**Blast radius:** research

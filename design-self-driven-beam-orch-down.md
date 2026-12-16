# Say when adopt leaves a self-driven beam without its orch

`self-driven-beam-orch-down` · Note · enhancement, orch

## What was seen

From an orch session on osl46, a project with its own beam and orch took three steps:

1. `lym beam create <beam> --anchor <dir>` made a root-driven beam, the only kind create makes.
2. `lym adopt <beam>` made it self-driven but started only the dobby, since an orch session passes `--no-orch` by default (`beam_steps: {dobby: started}`).
3. `lym beam start <beam>` started the orch.

No verb said the orch was left down; the operator found it by seeing no orch for the project.

## Idea

Either a one-step self-driven choice on `lym beam create`, or `adopt` and `create` naming the next step, `lym beam start <beam>`, whenever they leave the beam without its orch.
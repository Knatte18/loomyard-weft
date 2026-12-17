# Decisions from the study of instructions stated more than once

`one-instruction-178ec6-decisions` · Note · feature, stencil, orch, heddle, pattern

The report `docs/research/one-instruction-per-job.md` lists the jobs lym's agent texts state more than once, one shared text for each, and six tasks.

## Findings that ask for a decision

- May the rule on a whole tmux-tier run stand in two places, one for the stencils and one for the orch?
  Recommended: yes.
- Does Weaver report `OK` over a batch gate failure its cards did not cause, as Webster does?
  Recommended: yes, with each such failure listed.
- Where does the orch file a lym bug in LoomYard's own hub?
  Its main file says `lym selfreport create`, its findings file says the board.
  Recommended: the board.
- Does the 72-character title cap hold for every change description?
  Recommended: yes, stated in the spec and checked by `lym loom validate-description`.
- Does the scan against new copies start with a list of today's repeats that may only shrink?
  Recommended: yes.

## Findings that ask for tasks

The report's section "The tasks" gives six, in order.
Job 4 (test economy), part of the third, landed in a53d6ba5f as the shipped fragment `loom-fragment-test-economy`;
the third's other jobs are not built.
The fifth rewrites the same rules as the tasks filed from the Sketch `autonomy-full-module`, which recorded a design and built nothing; whoever files it sets those waits in `depends_on`.
The sixth fits in `skills-only-load-sources`.

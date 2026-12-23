# Fixing the Code-Review round 2 gate failure of dobby-pass-wave-followup

The round was spawned to fix a failed verify, but the verify never ran a test: no farm was connected to the farm listener.
A fixer has nothing to change for that, and the same gate fails again until the farm connects.
A gate refusal of this kind would be better routed to the orch than to a fix round.

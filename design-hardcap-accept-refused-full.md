# Hard-cap budget escalation asks the orch to accept, but accept is refused under full autonomy

`hardcap-accept-refused-full` · Note · bug, loom

## Seen

On 2026-11-30 `fabric-core-pull-replay` stopped at Code-Bouncer round 2, past the perch's hard cap, with cause `budget` and BLOCKING `fabric-test-code-net-growth` open.
The run watch line and the halt notice route it to the orch (`settle: orch`) and say the round "can only be accepted".
`lym loom circling accept` then refuses, because `beam.autonomy` is `full`, and `continue` is refused past the hard cap.
The orch has no verb that settles the halt, so it can only hold the run for the operator, and the chase would later post it as severe.

## Idea

The settlement table classes a hard-cap round with an open BLOCKING finding under `full` as `settle: operator`, so it reaches the operator at once as a severe halt.
The notice names the operator's ways forward (lower the worktree autonomy once and accept, or raise the hard cap and continue), never an accept the orch cannot run.

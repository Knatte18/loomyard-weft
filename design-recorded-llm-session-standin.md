# A recorded LLM-session stand-in below shuttleengine, so tests drive real resolvers and seats

`recorded-llm-session-standin` · Task · sketch, testkit

Decision record: [Sketch](decision-recorded-llm-session-standin.md)

Depends on: [`fabric-core-merge-landing`](design-fabric-core-merge-landing.md), [`ghrec-first-recording`](design-ghrec-first-recording.md)

## Seen

In the run of `landing-queue-batch`, Plan-Burler-Fix round 3 finding F22:
the rows that need an agent session turn have no stand-in `PATTERN-test-stand-ins` admits.
`docs/research/no-fake-other-modules.md` says a recorded LLM-session stand-in does not exist yet,
so the run uses `shedfake.MergeShuttle` and a `FixerSeats` fake as a stated exception.

## Idea

Build a recorded LLM-session stand-in below `shuttleengine`, with its contract test,
and move the landing queue's session-turn rows onto it, driving the real resolver and `seatengine`.

# Card 37 — shedadapters-flows

**Create:**
- `plan:internal/shedadapters#TestBouncer_Flow` -> `func TestBouncer_Flow(t *testing.T)`
- `plan:internal/shedadapters#TestProducers_Flow` -> `func TestProducers_Flow(t *testing.T)`

**Uses:**
- `internal/shedadapters#newBouncerFixture`
- `internal/shedadapters#bouncerFixture.Build`
- `internal/shedadapters#writeRoundPair`
- `internal/shedadapters#newReviewProducer`
- `internal/shedadapters#newFixProducer`
- `internal/shedadapters#fakeWebsterRunner`
- `internal/shedadapters#weaverRunner`
- `internal/testkit/shedfake#Shuttle`
- `internal/testkit/shedfake#BurlerHalfRunner`
- `internal/testkit/shedfake#SeatRunner`
- `internal/testkit/shedfake#RequireOutcome`

**After:**
- `34-shedadapters-decision-rules`
- `35-shedadapters-entry-rules`
- `36-shedadapters-producer-rules`

**Intent:** Add the package's broad flows (D4), both `tier0`, through the producer interface each adapter implements.

`TestBouncer_Flow`, in `internal/shedadapters/bouncer_clear_test.go`, about 1 second in one `tier0` run, drives one Bouncer of the rig call by call:
one round from seed through review, a CONVERGED judgment, approve and commit, to the clear on re-entry;
one round through a CONTINUE with a design-wrong key open at a round the config's hard cap reaches, which escalates with cause hard-cap to Awaiting, then the parent's recorded accept and the settle to Done;
and, with `EscalateDecisions` on, one round whose review holds a decision-class finding, which escalates with cause decision to Awaiting, then the parent's recorded accept and the settle to Done.
Each call asserts the outcome and pointer, the records written (focus, verdict, escalation record, decision file settled, settle record) and the `Approve` and `Commit` seam calls.

`TestProducers_Flow`, in `internal/shedadapters/multillm_test.go`, about 2 seconds in one `tier0` run: one table with a row per adapter kind, each driven through `Call` over the standing fakes:
the Burler review half to its accepted Stuck with the acceptance record; the Burler fix half to its fixed exit with the round archived;
Webster to Done and to Stuck; Weaver to Done; MultiLLM to Done; and the command producer running its command once.
It holds as a row the MultiLLM ordering guard that the header of `internal/loomshed/planwrite_test.go` points at: the attach probe runs before the stale plan directory is archived,
taken with its assertions from `TestMultiLLMProducer_ProbesBeforeArchiving`, so the header's pointer to `internal/shedadapters/multillm_test.go` stays true.
No row reads an unexported field.

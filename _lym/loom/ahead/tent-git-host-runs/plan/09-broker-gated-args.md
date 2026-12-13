# Card 9 — broker-gated-args

**Create:**
- `plan:internal/shuttleengine#GatedArgs` -> `type GatedArgs struct`
- `plan:internal/shuttleengine#Runner.RunKindWith` -> `func (r *Runner) RunKindWith(kind, target string, args GatedArgs) (BrokeredResult, error)`
- `plan:internal/strandbroker#Client.StartKindWith` -> `func (c *Client) StartKindWith(kind, target string, args shuttleengine.GatedArgs) (shuttleengine.BrokerTicket, error)`
- `plan:internal/shuttleengine#fakeBroker.StartKindWith` -> `func (b *fakeBroker) StartKindWith(kind, target string, args GatedArgs) (BrokerTicket, error)`

**Edit:**
- `internal/shuttleengine#Broker`
- `internal/shuttleengine#fakeBroker`
- `internal/shuttleengine#TestRunner_Brokered`
- `internal/strandbroker#Request`
- `internal/strandbroker_test#TestClient_SpeaksTheBrokerVerbs`

**Uses:**
- `internal/shuttleengine#Runner.RunKind`
- `internal/strandbroker#Client.StartKind`
- `internal/shuttleengine/doc.go`

**Intent:**
A gated start that carries arguments beyond an attempt, for D10's two kinds: `fabric-merge` carries its step and, for `merge-stage`, the paths; `webster-reset` carries the batch number alone.
`GatedArgs` holds `Step string`, `Paths []string` and `Batch int`.
The `Broker` interface gains `StartKindWith(kind, target string, args GatedArgs) (BrokerTicket, error)`; its implementers are `strandbroker.Client` and the test's `fakeBroker`.
`RunKindWith` is `RunKind` over `StartKindWith`: it requires the broker, starts the kind and joins it until its result is recorded.
`strandbroker.Request` gains `Step string` (`json:"step,omitempty"`), `Paths []string` (`json:"paths,omitempty"`) and `Batch int` (`json:"batch,omitempty"`), and `Client.StartKindWith` sends them with the kind and the target.
The broker refuses both kinds until card 10 admits them, so this card lets nothing new through.

`TestRunner_Brokered` gains a row: `RunKindWith` hands the fake broker the kind, the target and the args, and returns the joined result.
`TestClient_SpeaksTheBrokerVerbs` gains a row asserting the request body carries `step`, `paths` and `batch`.
They add about 0.1 seconds to a tier0 run.

**ImpactSummary:** One interface method with two implementers, both listed; three request fields every current request leaves empty, so no answer changes.

**Commit:** 9: Carry a gated start's step, paths and batch through the broker client

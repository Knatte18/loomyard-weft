## Batch 01-creel-broker-call, attempt 1

Client.Broker lives in internal/creelengine/brokercall.go, with unknownVerbText and ErrBrokerUnreachable.
The cap bounds the retries only; the exchange itself has no timer, so a long broker-start is never cut off by the cap.
A wait under one second left before the cap ends the retries, so no sleep is shorter than a second.
The test file has a second helper, serveEachRequest, that unknownVerbListener wraps; the drop-after-write row uses it directly.

signature change: plan:internal/creelengine_test#unknownVerbListener: func unknownVerbListener(t *testing.T, socketPath, refusal string) *atomic.Int64 -> func unknownVerbListener(t *testing.T, socketPath, hubPath, refusal string) *atomic.Int64 (the client refuses any answer whose hub path differs from its own, so the listener must echo the hub path)
signature change: plan:internal/creelengine#Client.Broker: func (c *Client) Broker(verb string, request json.RawMessage, cap time.Duration) (json.RawMessage, error) -> func (c *Client) Broker(verb string, request json.RawMessage, retryCap time.Duration) (json.RawMessage, error) (the parameter name cap shadows the builtin; types are unchanged)

Reads:
- `internal/creelengine/client.go` lines 95-143: Client.connect, whose nil-spawn failure is a connLostError, and the connect ceiling constants
- `internal/creelengine/client.go` lines 250-333: Client.exchange: HubPath check before the refusal check, connLostError on write and read drops
- `internal/creelengine/server_test.go` lines 1149-1160: TestDaemon_Lifecycle table head, where the broker rows were added
- `internal/testkit/creelfake/creelfake.go` lines 370-495: the fake Clock with After, Advance, AutoAdvance and Waits

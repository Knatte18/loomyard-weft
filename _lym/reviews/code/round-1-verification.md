---
round: 1
entries:
  - key: keep-off-refusal-sticks-to-connection
    status: closed
    finding: F1
    reason: "16734f25d: internal/farmserve/connection.go sets keptOffRefused under c.mu in beginProvision, and reportQueue's closeOnceKeptOffEnds closes c.conn once a policy reread no longer gives AdmitRowKeptOff or AdmitRowUnnamed, with a removal test added."
  - key: kept-off-row-runs-local-after-grant
    status: closed
    finding: F2
    reason: "16734f25d and e4f6e149c: in internal/gatecli/farmroute.go a kept-off row's fallback that is not localOnly is re-placed on another peer, the no-verdict rerun goes through rerunOnPeer, rerunOnFarm returns farmUnconfirmedCause, and farmdoc.go names the two local exceptions."
---

---
round: 1
entries:
  - key: renewal-runs-inside-tent
    status: closed
    finding: F1
    reason: "8abb5a8b2 (kept by a2fdccee4): RenewLogin in loginrenew.go returns the wayForward error when insideTent() (tenting.Inside) holds, before the command can run; only an already unexpired token returns nil there, and the texts the finding names now say so"
---

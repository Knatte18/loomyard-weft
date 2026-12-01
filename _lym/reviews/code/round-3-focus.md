---
round: 3
focus:
  - "In internal/farmlisten/state.go, State.DownReason, check whether the `len(s.Farms) == 0` reason's way forward covers a farm whose server started and refused a start probe, and whether every test asserting that string still matches."
  - "In internal/farmserve/probe.go and cmd/lymfarm/main.go, check whether a test can make `lymfarm --probe` take its binary-failure exit 5, and whether the self-check's production caller still passes the fixed token."
---

Both entries target the two start-probe gaps the goal's last point and the exported exit codes depend on.

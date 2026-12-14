---
round: 3
focus:
  - "The doc comment above `func holdThrottleSlot` in internal/gatecli/farmthrottle.go and the section `## Throttling a farm machine for a while` in docs/gate-farm.md: the rulings chose to keep the one-slot lock as it is (option a) and to state in both places that, under a throttle, this machine's runs reach the farm machine in the order they take its slot rather than by the farm queue's priority, and that the machine choice of other runs does not count runs waiting for that slot. Do both texts now state this, and does each sentence match what holdThrottleSlot, the placement wait and the farm weighing do?"
---

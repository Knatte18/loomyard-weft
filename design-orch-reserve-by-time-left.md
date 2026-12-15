# Scale the orch reserve by the time left to the seven-day reset

`orch-reserve-by-time-left` · Task · enhancement, shuttle, claude · running · Code-Burler-Review

**Seen (2026-12-15):** account A stood at 87 % of its seven-day window with about 21 h to its reset. Past `claude.pacing.orch_reserve` (85), every task session went to account B, which reached 94 %, while A sat with only the orch on it. The operator called 85 % conservative that close to the reset.

**Idea:** size the reserve as the room the hub's orchs are forecast to need until the reset, from their measured rates, in place of a fixed percentage: the reserve shrinks as the reset nears, and a task session may take an orch account up to its limit less that room. The key stays as a floor or a cap, not the sole rule.
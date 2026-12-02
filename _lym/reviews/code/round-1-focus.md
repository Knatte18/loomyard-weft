---
round: 1
focus:
  - "internal/farmserve/update.go `begin` and `swap`: with the gap and `Swapped` gone, does an update asked for right after a swap, or while another is pending or the scheduler drains, still take exactly one update at a time, and does the refused-for-good path behave as before?"
  - "internal/farmserve/update_test.go: the refusal table and the closed-at-retry-span test now cover `begin` directly; settle whether any removed case guarded behavior the diff keeps (refused-for-good, pending update, retry span), and whether the new rows duplicate an existing test."
  - "internal/farmserve/update_integration_linux_test.go: the two-hub test now redeploys the first hub's listener with the second hub's build, and `addressBelowEphemeralPorts` gained a process-wide port registry; check the test still states what its name says, the restarted listener really reuses the address, and no assertion was loosened without a `Loosened-Check:` trailer."
  - "Leftovers of the gap across the repo (docs, specs, stencils, `Options.Now`, `closeAt` on connections, board or CLI text): does anything still name `DefaultUpdateEvery`, `UpdateEvery`, the swap time or the one-per-interval rule, and is any helper left unused or any doc comment left stale by the removal?"
  - "`_lym/landing/summary.md` claims: the old `swapped` key in an existing update record is ignored on read; the `two-way` door and `farm` blast radius against what the diff changes (an on-disk record format, a setting's meaning, behavior of the farm under callers of different builds)."
---

Seed focus only; the decision record holds the board entry alone, with no amendments.

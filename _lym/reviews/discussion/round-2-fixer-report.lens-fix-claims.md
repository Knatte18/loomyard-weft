```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked every bound, behaviour and code fact the fix added or rewrote against the code at HEAD.

no findings

What I checked, all holding at HEAD:
- **D4, the Bouncer escalates with cause `budget` at the hard cap:** holds. In `settleUndecided`, the window counts as open at the hard cap (`internal/shedadapters/bouncer.go:1478`). A finding the ledger leaves open at BLOCKING then escalates with cause `budget` (:1481-1483). At `full`, `blockingEscalates` is true (:1626-1627), so this path fires.
- **D4, the Bouncer's `atHardCap` is read by its soft-cap window, its awaits-operator mark and its way-forward text:** holds at :1478, :1673, :1779, :1910 and :1955.
- **D3, `accept` over an open BLOCKING finding or a red gate is `accept-held`, which is `held` at `full`:** holds (`internal/stopclass/actions.go:148-151`).
- **D3, the three archived hand-ons were the `accept-clean` case:** holds. `_lym/discussion/support-log.md:17-18` records each as cause `decision`, with no BLOCKING finding and a green gate.
- **D3, no code-review reviewer reads a `Decision for` note:** consistent with the parent's grep, which found the phrase only in the discussion stencils (loom) and the darn stencils.
- **Scope Out, "task `full-triage-agent` builds them":** the board holds task T7 `full-triage-agent`, the cold triage agent, which depends on this task.

Calls made:
- I read `blockingEscalationDetail` and `blockingEscalates` (`internal/shedadapters/bouncer.go:1602-1628`). The parent's read stopped at :1580 and only showed their call site.
- I grepped `_lym/discussion/support-log.md` for the hand-ons' gate and BLOCKING state, to confirm the `accept-clean` claim. My context did not hold the support log.
- I ran `lym board get full-triage-agent` to confirm the named task exists. One earlier call, `lym board show`, failed because that subcommand does not exist.
- I ran `lym board --help` to find the right verb after that failure.

I created no throwaway repository.

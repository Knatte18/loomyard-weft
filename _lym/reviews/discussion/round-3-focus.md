---
round: 3
focus:
  - "Dev mode's end (D1, D2, D15 in _lym/discussion/decision-record.md): after `lym view open --dev <dir>` is followed by `lym view open` without it, can anything from the dev session still act on the new server? Trace the bound port, the `127.0.0.1` cookie jar that spans ports, the Origin and Host checks, and a script still running in an old tab."
  - "State kept across a fresh serve (D1, D3, D15): which values a dev-mode server can write, the hub paths taken through `/hubs` among them, does a later server without --dev read and act on? Weigh what a D9 child verb run in such a hub can do against PATTERN-tent-exits."
  - "Hub path to prime (D3): does the resolve the record names accept what `hubregistry.Entry.HubPath` and `lym view open` hand over, which is a hub container and not a worktree root? Check it against `lymcwd.ResolveWorktree` in internal/lymcwd/lymcwd.go and `primeOfHub` in internal/machinecli/forget.go, including what `primeOfHub` does after its `fabricengine.PrimeName` call."
  - "Account windows (D3, D10's H4): does the named reader of the five-hour and seven-day windows exist or is it declared as new, and may `internal/hubview` import it under PATTERN-shuttle-provider-seam, which lets only `internal/shuttleengines` import a concrete engine? The account store is internal/shuttleengine/claudeengine/accountstore.go."
  - "Actions in flight (D1, D9, D10, D12): do the re-exec hold and the idle exit cover every action, the in-process autonomy setter and board writes included? Is the check serialized with an action's start? Does D9's child bound have a value and an expiry action that agree with D1's claim on children and waiters? What does `lym fabric anchor`'s `EndSparing` (internal/fabriccli/anchor.go) do to a view child?"
---

The entries follow the areas where round 2 found the design open.

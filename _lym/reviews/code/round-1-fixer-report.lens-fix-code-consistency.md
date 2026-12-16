```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency lens over the F1–F6 change set.

No findings in the code. One doc left stale:

- **LOW** — `internal/farmserve/doc.go:207-208`, the "Dial loop" section. It says "A host name that resolves to the loopback is caught by its connection's remote address, and that connection is closed before a byte is sent." F6 changed that: the default dial now refuses an unpinned loopback address at connect time through the `Control` hook (`dialGuarded`), so no connection is made. Only an injected `Dial` still takes the remote-address check in `barsRemote`.
  - Evidence: `dial.go` `dialGuarded` and `pass` (`dial = d.dialGuarded` when `Dial` is nil).
  - Fix: reword the doc.go lines to say the default dial refuses the resolved loopback address before it connects, and `barsRemote` backs only an injected dial.

Sets checked:
- **F2:** the only other `writeSetupScript` caller is `storeSetupDestination` (`setup.go:74`), which writes no policy, so no twin was left in the old order. All three verbs in `record.go` (`Approve`, `Revoke`, `SetServing`) now write the script before the policy.
- **F3:** `setForward` has two callers (`forward.go:99` and `:161`). Both pass the ask's port, and 0 only from a failed ask, so both are covered.
- **F4:** the two `%w` nil-format sites named in the review are fixed. A grep of `farmserve` and `peercli` showed no other `%w` over `decoded` or an unchecked `cmd.Wait()` error.
- **F5:** `hubToLink` and the `hubs` branch now agree on short-name uniqueness, counted over all live hubs. No other consumer of `linkedHub` lists names.
- **F6:** `opts.Dial` is read only in `dial.go`. Every other `.Dial` hit was an unrelated package or a test setting `opts.Dial`, and the `Options.Dial` doc was updated.

Findings whose set I left unchecked: none. I did not search the docs under `docs/` for a duplicate-short-name `hubs` description.

Tool calls (3):
1. Grep of `writePolicy` and `writeSetupScript` callers, `setForward` callers and `opts.Dial` readers, plus `farmserve/doc.go` and `docs` for the loopback text: to check the F2, F3 and F6 sets, which my context lacked.
2. Grep of nil-`%w` sites and `LinkHubs` and `Shortname` consumers: to check the F4 and F5 sets.
3. Read of `setup.go:55-95` and `doc.go:193-215`: to confirm the `storeSetupDestination` order and the doc.go wording that F6 made stale.

No throwaway repositories created.

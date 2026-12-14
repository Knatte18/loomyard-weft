```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix added or rewrote against the code at HEAD, for the fix-claims lens.

no findings

Every claim I checked holds:
- `frame-ancestors 'none'` is in the board server's policy at `internal/boardserve/server.go:371`.
- `frame-ancestors` does not fall back to `default-src` (CSP Level 3).
- In D9, `EndDobbies` (`internal/fabriccli/anchordeps.go:259-274`) runs `runproc.EndSparing`, which ends every role except the spared ones, for `dobbyOwner(worktree)` over each worktree:
  - `dobbyOwner` (`anchordeps.go:96-101`) gives `HubOwner` for the prime and the slug for a beam.
  - `dobbyWorktrees` (`anchor.go:370-383`) gives the prime plus local beams for a prime move, and the beam alone for a beam move. So "the hub owner and each local beam's slug … and the beam's slug for a move of a beam" is accurate.
  - The spared roles are push, sync and orch (`anchor.go:469`).
- "Waits, as it waits for a dobby pass in flight": `passesInFlight` at `anchor.go:450` runs over the same `dobbies` list.
- D1: the autonomy setter's child runs through `exec.Command(...).CombinedOutput()` (`internal/beamcli/autonomytoggle.go:129-133`), with no `runproc` registration and no end action. D10's new statement that the moved setter hands its caller the child's pid describes a planned change, not a claim about current code.

Tool calls:
- grep for `dobbyOwner` and `runproc.EndSparing`: needed the owner mapping and what `EndSparing` ends, which my context did not show.
- Read of `internal/fabriccli/anchordeps.go:94-103`: needed the body of `dobbyOwner`.

No throwaway repositories created.

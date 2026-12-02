```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the F1 proposal, which makes `Board.View` read the beam modes (commit 9f1b591c0).

**MEDIUM — `internal/boardengine/board.go` (`View`, new `readBeamModes` call): the cost lands on callers that never show an account.**
- `View` now runs `hubgeom.BeamModes` on every call. `BeamModes` lists the records worktrees through `fabricengine.List`, which may spawn git. It then reads the machine name, root mode, hub settings, `readAccounts` and `readEntryAccounts`, and loops over each open beam with `readBeamMode`.
- Besides the poll handler (`boardserve/server.go:223`) and the `/board` handler (`server.go:264`, not read), three write-path callers in `boardserve/write.go` (143, 157, 172) also call `View`. They only need an entry's `Kind`, `Status` or `Slug`. Each therefore does a full settings and accounts read per request.
- `readBeamModes` logs a Warn when the read fails and returns nil, so the write paths degrade quietly. The review marked this cost "Unverified", and no code bounds it.
- A cheaper proposal would split a modes-aware method for the page reads from the plain `View`. The fixer applied the proposal as written.

**LOW — the doc lines were removed, not reworded: `internal/boardengine/doc.go` ~l.172–177.**
- The "entry the modes lack shows its own account field" fallback is still there.
- Nothing now says that the live page also reads the modes, or that `board.html` follows them. A reader may assume `View` is settings-free. This is a small gap.

I found no case where the output is wrong:
- A nil reader (the test binaries, and any process that installs none) returns nil modes, which gives the old behaviour.
- A failed read also returns nil modes, so `accountText` falls back to the entry's own account.
- The gate passed (`boardengine` and `boardserve`).

Tool calls:
1. grep for `InstallBeamModeReader`, `BeamModes:` and `accountText`: to find the reader's wiring (`cmd/lym/main.go:182` installs `hubgeom.BeamModes`) and the account use. My context lacked the installed reader.
2. Read `hubgeom/beammodes.go` `BeamModes`: to see what a call does, which the review had left unverified.
3. grep for `modes` in `view.go` and a read of `boardserve/server.go` and `write.go` around the `View` calls: to see what the new modes read feeds beyond the account cell, and which callers pay for it. My context lacked those sites.

No throwaway repositories created.

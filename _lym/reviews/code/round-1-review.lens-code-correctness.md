```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff, tracing one concrete input through each changed function and branch.

**List, per function or branch: the case I ran and the verdict**

- `parseServerPanes`, title with spaces (`t one\tclaude\t/bin/bash`): `SplitN(...,8)` keeps the tail whole and `splitPaneTail` splits it. Correct.
- `parseServerPanes`, empty title and empty commands (`... 4328 \t\t`): `TrimSpace` strips the tail, leaving 7 fields with an empty tail. Correct.
- `parseServerPanes`, empty title with a current command (`... 4328 \tbash\t`): title `""`, current `bash`. Correct.
- `parseServerPanes`, a line with no tab or with fewer than 7 fields: skipped. Correct.
- `parseServerPanes`, empty output: `Split` gives `[""]`, `Cut` finds nothing, so it returns no panes. Correct.
- `parseServerPanes`, a session name with leading whitespace: `TrimSpace` would strip it and break the session match. Hub session names are worktree basenames, so this cannot happen in practice. Not a finding.
- `ListServerPanes`, "no server running" or an absent socket: `IsNoServer` gives an empty listing and nil. Correct.
- `ListServerPanes`, "no current target": substring match gives an empty listing; the recordings confirm tmux 3.6 answers `list-panes -a` this way on a server with no session. Correct.
- `ListServerPanes`, any other error: returned. Correct.
- `SessionStrands`, nil st: returns nil. Correct.
- `SessionStrands`, a session absent from the listing: every strand reads `{GUID}`, not live, pid 0. This matches the old path, where ErrNoSession read as dormant. Correct.
- `SessionStrands`, a dead own-window pane: `presentPanes` adds it, `engineAliveIDs` skips the dead pane, and the dead pane gets no pid entry. Matches Status. Correct.
- `SessionStrands`, a shell-only pane past `launchGrace`: same `engineAliveIDs` predicate through `p.engineAlive` (`e.engineAliveIDSet`). Matches Status, including the Windows skip. Correct.
- `SessionStrands`, a strand pane whose id belongs to another session (a stale or copied binding): the session filter drops it, so it reads not live. Correct.
- `SessionStrands`, a strand pane id reused in the same session after a tmux server or session rebirth: **wrong**, see F1.
- `strandsWindowOf`, recorded Selvage pane listed (alive or a dead corpse): its window. Same as `shellWindow`. Correct.
- `strandsWindowOf`, Selvage pane not listed: first marked window in listing order, same as `markedStrandsWindow` over `list-windows`. Correct.
- `strandsWindowOf`, neither: the `window_active` window, same as the `=session:` current-window target. Correct.
- `strandsWindowOf`, a session with no panes: `""`, so no pane matches. Correct.
- `hubDelivery.listServer` (prod closure), `wireReed` fails because reed config or `.git` is unreadable: error returned, then wrapped by `worktreeStepError`; a gone directory gives errWorktreeGone, a skip, and the next worktree retries the listing. Correct.
- `listServerOnce`, first call fails with a skip: `listing` stays nil and the next worktree lists again. Correct.
- `listServerOnce`, first call succeeds: cached, and later worktrees reuse it. Correct, but see F2 for staleness.
- `worktreeStrands`, state holds strands and the listing lacks the session: all dormant. Correct.
- `worktreeStrands`, a fatal listing error with the directory present: the error names the worktree and the call fails. This matches the old status-error path. Correct.
- Old foreign-session refusal path (state recorded against another live session name): the old `Status` failed the whole `Strands` call; the new path reads the worktree's strands dormant. This is a behaviour change and arguably better. Not a finding.
- `wireShuttle` refactor: same order of loads, minus one duplicated `LoadConfig`. Correct.
- tmuxrec `reading`, listing fails: `Err` is set and `Status` is not read, so the step loses its status error text. Acceptable for a recording.
- tmuxrec `checkListingAgrees`, `Listed` missing while `Strands` is present: the maps differ and the test fails. Correct.
- tmuxrec `checkListingAgrees`, `Status` errs while the listing succeeds: the reading is skipped, so the listing is unchecked there. Those steps carry no persisted strands. LOW at most, not raised.
- `Recording` placehold: copies `Listed`. Correct.

**Findings**

F1
- Severity: MEDIUM
- Class: design
- Location: `internal/reedengine/serverpanes.go:126` (`SessionStrands`), and `internal/creelcli/delivery.go` `worktreeStrands`, which passes in the state as loaded by `reedengine.LoadState`.
- Summary: the listing judges pane ids without the pane-generation check that Status runs.
- Evidence:
  - `Status` loads state through `loadOrInitStateLocked` (`internal/reedengine/spawn.go:373-389`).
  - That runs `adoptPaneGenerationLocked` (`internal/reedengine/generation.go:121-157`), which clears every pane binding when the recorded session incarnation (session id, server pid, created) differs from the live one.
  - Tmux pane ids restart at `%0` on every server rebirth (`internal/reedengine/state.go:78-86`).
  - That clear is made in memory and never saved (`generation.go:146`), so reed.json keeps stale bindings after a rebirth.
  - `serverPaneFormat` carries no `session_id`, server pid or `session_created`, and `SessionStrands` matches recorded `PaneID`s directly.
- Consequence:
  - A stale strand whose old id now names another live pane in the reborn same-named session (for example, another strand's engine) reads `Live` with that pane's pid.
  - Delivery then targets it, and `paneOfPeer` (`internal/creelengine/identity.go:159-166`) maps that pid to the stale strand, which can misattribute a sender.
  - The old Status path read it as not live.
- Fix: add `#{session_id} #{pid} #{session_created}` to the format and compare them with `st.PaneGeneration` when it is `Recorded()`. A mismatch reads every strand not live.

F2
- Severity: LOW
- Class: design
- Location: `internal/creelcli/delivery.go:138-149` (`listServerOnce`).
- Summary: the listing is taken at the first worktree with strands and reused for worktrees whose `reed.json` is read later. A strand spawned or revived in between reads not live.
- Consequence: the delivery worker's `locate` (`internal/creelengine/deliver.go:383`) retries on its next poll, so the effect is transient. `receiverLiveness` (`internal/creelengine/verbs.go:330`) can tell a sender that a just-started strand is not live. The old per-worktree status read narrowed this window but did not close it.
- Fix: none needed beyond stating the bound in `Strands`' doc comment.

No other wrong result, swallowed error or inconsistent failure state found on the paths above.

Tool calls:
1. `apply.go` `engineAliveIDs` and `overlay.go` `listPanes`/`paneListFormat`: needed to check that the shell-only predicate and the fields Status reads match what the listing supplies; the manifest held only `engineAliveIDSet`'s wrapper.

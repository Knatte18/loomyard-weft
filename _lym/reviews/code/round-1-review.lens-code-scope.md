```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions behind it (code-scope lens, read-only).

**Decisions** (record alone; the record has no `Added after Discussion` entries and no rulings)
- G1: one join records the approved role at once. The role takes effect and the peer service starts once the setup scripts have run, and no second join is asked for.
- G2: the farm window names the missing step.
- G3: the setup script keeps an operator-set memory value and says what the farm would like.

**Per change**

| # | Change | Traces to |
|---|---|---|
| 1 | `join.go`: `awaitsWindowsScript`, the `awaiting` path through `runJoin`, `recordJoin` and `finishJoin`, and `awaitingText` | G1 |
| 2 | `join.go`: the SSH path (`sshJoin.awaiting`, `planSSHJoin`, `recordSSHJoin`) | G1 |
| 3 | `join.go`: `runJoinNamingUnread` and the awaiting refusal in `planSSHJoin` | Limits G1 (finding 1) |
| 4 | `start.go`: `errUnnamedDistro` extracted | Forced by 1, its second user |
| 5 | `windowssetup.go`: the feed script ends with `peer start`, and the "Run lym peer join again" text goes | G1 |
| 6 | `windowssetup.go`: the memory line, its `rem` text and the comment at line 303 | G3 |
| 7 | `farmwindow.go` `MissingFarmStep`, `peerruns.go` `WatchLines`, `farmwatch.go` | G2, but also reaches the view outside the window (finding 3) |
| 8 | `ramroot.go` and `peercli/doc.go`: "may raise WSL's memory" | Forced by 6 |
| 9 | `cli.go` help, `peercli/doc.go`, `peerengine/doc.go`, `docs/gate-farm.md` | Forced by 1, 3, 5, 6 and 7 |
| 10 | `PATTERN-peer-join.md`, two lines | The first is forced by 1; the second writes 3's limit down as a rule (finding 1) |
| 11 | Tests in `join_test.go`, `peerruns_test.go`, `peerengine_test.go` | Forced by 1, 3, 5, 6 and 7 |

**Per decision**
- G1: built by 1, 2 and 5, and only in part because of 3.
- G2: built by 7.
- G3: built by 6.

No change is without a decision or a forcing change.

**Findings**

1. **MEDIUM, scope, `internal/peercli/join.go:105-109` (also `planSSHJoin`, about 456-462).** An awaiting join that names an unlinked machine in `--farm-for` or `--trust-orch` still records nothing and asks for the same join again.
   - G1 says one join records the approved role at once and no second join is asked for, with no exception for named machines.
   - The parts that need no name are lost too. `--send --trust-orch septim` drops `--send` and the slots, and the operator is never asked for a yes.
   - The reason given is a key-binding rule, found only in the change description and in a PATTERN line this same diff adds (`pattern/PATTERN-peer-join.md:95-96`). The commit has no `Pattern-Departure:` trailer.
   - The older rule that no exchange widens a role (`PATTERN-peer-join.md:92`) supports not recording the bare name. It does not support dropping the rest of the role.
   - Evidence: `join.go:373-384` (`runJoinNamingUnread`, "this join is not recorded … after that step, run `lym peer join` again"), and the test at `join_test.go:601-605`, which pins it.

2. **LOW, scope, `internal/peercli/join.go:135-139` and `docs/gate-farm.md:201-202`.** On an awaiting machine that trusts no release key, a further operator step remains: `lym machine release trust` or a later join.
   - G1's lead-in says the operator approves once and "everything after that happens by itself". The old flow's second join did ask the tailnet and could pin the key.
   - The release-key rule (`PATTERN-peer-join.md:111-114`) forbids pinning through an exchange, so the step itself may be unavoidable.
   - The join's final `next` text (`join.go:624-625`) does not mention it. Only the question does, through `releaseKeyText`: "a later join pins one".

3. **NIT, scope, `lymnet/farmserve/peerruns.go:182-189` and `cmd/lym/farmwatch.go:37-46`.** The missing-step line now also shows in plain `lym farm watch`, while G2 asks for it in the farm window.
   - The old line was limited to `window && readErr == nil`.
   - On a send-only machine, the plain view now tells the operator to run `lym peer join --farm-for all`, a role they did not choose.

**Outside my lens:** `docs/gate-farm.md`, "Settings the Windows script leaves alone", still says the script changes a `memory` below its target. That contradicts G3 and belongs to the affected-set lens.

**Tool calls:** none. No throwaway repository was created.

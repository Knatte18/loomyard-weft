```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points and report scope gaps and unrequested scope (lens code-scope, read-only).

**Decisions.** The record has only `## Goal`, with no `Added after Discussion` entries.
- G1: keep revive's guard as it is.
- G2: when revive skips such a session (a draft in the pane, or a session not stalled on an API error), its output names why and the way out.
- G3: it tells the run's parent through creel, so a stop no one can see does not stand.
- G4: revive types nothing new into the pane.

**Changes to decisions**

| change | traces to |
| --- | --- |
| C1: `tenderengine/stopped.go`, the `Stopped` field and appends in `resume.go` | G2 |
| C2: `tendercli/stopped.go` (`reviveAndTell`, `tellParents`, `tellParent`) and the `cli.go` call site | G3 |
| C3: `ReviveStalled` uses `reviveAndTell` | G3; the dobby's automatic revive is also a revive that skips |
| C4: `parent_told` and `not_told` | G3; they report a mail that failed |
| C5: `orch-role.md`, the new prefix and the notice entry | forced by C2; the list says "Only these reach you" |
| C6: `orch-role.md`, "is the operator's: relay it" | forced by C1 and C5; the role already says "Never type into a pane" |
| C7: verb help, both `doc.go` files, `docs/overview.md` | forced by C1 and C2 |
| C8: study preamble and `docs/research/README.md` | forced by PATTERN-research-preamble |
| C9: new `TestRevive` case and assertions | forced by C1 |
| C10: `stopped_integration_test.go` | forced by C2 |

**Decisions to changes**
- G1: no change needed, and it holds. The stall check, the coverage read and `SendConditioned` are untouched.
- G2: C1, C7 and C9 build it, in part (finding 2).
- G3: C2 to C6 and C10 build it, in part (finding 1).
- G4: it holds. The diff adds no send to a stopped session's pane; the new output is mail to an orch.

No change is unrequested scope.

**Findings**

1. **MEDIUM, design. `internal/tendercli/stopped.go:57` (`tellParent`): the notice can bypass the run's own parent orch.**
   - `tellParent` passes the stopped session's own pair to `NotifyRunFromHalt`, so the walk starts at the pair, not at its parent.
   - `Destination` lets only its start worktree take mail while its orch is held but not live. Every worktree further up must read live.
   - Case: a task under a beam whose orch strand is held but reads down. The walk skips that beam's orch, and the mail goes to a live orch above it or to the prime's. G3 asks for the run's parent.
   - Batten uses `NotifyParentHalt` for a present pair, which starts at the recorded parent. It keeps `NotifyRunFromHalt` for an absent pair.
   - `NotifyParentHalt` takes no topic, so a fix must keep the per-strand topic. It must also keep a beam's own sessions going to that beam's orch, as `orchroute.Asker` does.
   - Evidence: `internal/orchroute/walk.go` (`Destination`, `FromPair`, `Asker`), `internal/hubgeom/nearestlive.go:20-55`, `internal/battencli/notices.go` (`notifyRunParent`), and the doc comment of `NotifyRunFromHalt` in `internal/orchcli/notify.go`.

2. **LOW, scope. `internal/tenderengine/stopped.go:48-57` (`stateWayOut`): a skipped session that reads `dead` gets no way out and no mail.**
   - The default branch returns empty for `dead`, `unknown` and `idle-fresh`, together with busy and finished.
   - `dead` means the session's process is gone. `Sessions()` still lists such a session while its pane is live, so revive skips it with a bare `dead (process-gone)`.
   - G2 covers any session not stalled on an API error, and G3's purpose is that no unseen stop stands.
   - The change description lists busy, finished, orch, covered and unreadable sessions as left out, but says nothing of `dead`, `unknown` or `idle-fresh`. `unknown` is arguably no established stop; `dead` is one.
   - Evidence: `internal/shuttleengine/sessionstate.go` (`SessionDead`, `settle`), `internal/tendercli/deps.go` (`shuttlePair.Sessions`), `_lym/landing/summary.md` under "Design decisions".

**Tool calls**
- One call, reading `hubgeom.NearestLiveOrch` and `noReedSessionNote`. My context held `orchroute.Destination` but not the walk it delegates to, which finding 1 depends on.

No throwaway repository was created.

```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to a goal point of the decision record (a decision record with no plan and no `Added after Discussion` entries).

**Decisions (goal points of the board entry):**
- **G1**: one round per hub per interval, with one `git push` per remote repository carrying every owed branch, in place of one push per branch.
- **G2**: the interval stays short, about 1–2 minutes, and `fabric.push_interval_s` is not raised.
- **G3**: one hub-level push round replaces the per-target timers.
- **G4**: a ref refused in the batch is retried alone or in the next round, without holding back the other refs.
- **G5**: an immediate push for a landing or teardown joins or starts the round instead of opening its own connection.
- **G6**: a test shows several owed branches of one repository going out in one push per round.

**Changes → decisions:**
- **C1** — new push round (`internal/gitrepo/pushround.go`), plain pushes sent through it (`push.go` `pushPlainWithRetry`): traces to G1, G4 and G5.
- **C2** — attempts aligned to wall-clock rounds (`internal/runpusher/run.go`: `awaitInterval`, `roundAt`, `later`): traces to G1 and G3 (pushers wake together, not on per-target timers); it keeps the base interval as the round period, so G2 is respected as written.
- **C3** — round window: `RoundWindow` const, `SetPushRoundWindow`, the `--round-window` flag (`fabriclayout/refnames.go`, `loomcli/pusher.go`), and the three detached starts (`runpusher/start.go`, `boardengine/spawn.go`, `fabricengine/spawn.go`): traces to G1, since due pushers have to queue into one push.
- **C4** — `pushround_integration_test.go`: traces to G6.
- **C5** — test updates in `run_test.go` (renamed 40 s→60 s row, new first-attempt row), `start_test.go` and `spawn_linux_test.go`: forced by C2 and C3.
- **C6** — `export_test.go` and the `gitrepoboundary_test.go` pin swap (`pushPlainWithRetry`→`pushRefspecs`): forced by C1 and C4.
- **C7** — docs: `gitrepo/doc.go`, `runpusher/doc.go`, the `push.go` header, `PATTERN.md` and `pattern/PATTERN-pair-remote.md`: forced by C1–C3.
- No change traces to nothing, and no commit in the range carries a `Pattern-Departure:` trailer.

**Decisions → changes:**
- **G1**: C1, C2, C3.
- **G2**: C2 (the interval is kept, not raised).
- **G3**: C2, partly; per-target pusher processes and ledger timers remain, aligned to shared rounds rather than replaced. That is a choice the goal's `## Idea` wording allows and the decided text ("one round per hub per interval") is met.
- **G4**: C1 (`pushBatch` retries a `[remote rejected]` ref alone, and a duplicate ref waits for the next round).
- **G5**: C1, partly; see the finding below.
- **G6**: C4.

**Findings:**

1. **MEDIUM**, class `scope`. Location: `internal/gitrepo/push.go` (`PushTag`, `DeleteRemoteBranch`, `DeleteRemoteBranchLeased`, `UpdateRemoteBranchLeased` left outside the round).
   - **Summary**: G5 asks that an immediate push a teardown needs joins or starts the round. The diff routes only plain pushes through the round, so each of a teardown's tag pushes and remote-branch deletes or leased updates still opens its own connection.
   - **Evidence**:
     - The `push.go` `PushTag` body runs `runChecked("push", remote, ...)` directly (line 351 in the read file).
     - `internal/fabricengine/archive.go:85` calls `repo.PushTag`, the teardown's archive tag.
     - `internal/fabricengine/destroy.go:1885`, `1892`, `1916`, `2017`, `2036`, `2123`, `2136` and `2138` call `DeleteRemoteBranchLeased`, `DeleteRemoteBranch` and `UpdateRemoteBranchLeased` on the teardown and destroy paths.
     - `_lym/landing/summary.md` "Design decisions" admits these "still push alone", but the decision record has no `Added after Discussion` entry and no ruling that narrows G5.
   - **Fix**: either send these pushes through the round too (a leased or delete refspec batched per URL, with each ref's outcome read from its own line), or have the parent record a ruling that narrows G5 to plain pushes.

Tool calls:
1. Grepped `internal/` for callers of `PushTag`, `DeleteRemoteBranch`, `DeleteRemoteBranchLeased` and `UpdateRemoteBranchLeased`: the manifest held only their definitions in `push.go`, not the teardown sites that make G5 apply to them.

I created no throwaway repositories.

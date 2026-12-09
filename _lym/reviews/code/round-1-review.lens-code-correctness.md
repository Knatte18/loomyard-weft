```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes.

**Functions and the cases I ran**

- `awaitInterval` (`internal/runpusher/run.go`). First attempt at 12:00:13: it waits 47 s. After the production wait it re-reads `time.Now()`, which is slightly past 12:01:00, so `roundAt` moves to 12:02:00, and the same happens every round after. **Incorrect** (F1).
  - Same loop for a later attempt with `LastAttempt` set: `due = later(now, last+interval)` is again just past the round, so it loops the same way. **Incorrect** (F1).
  - Push-now mark set: it clears the mark and returns. Correct.
- `roundAt`: due exactly on a minute returns due; due at +13 s returns the next minute. `Truncate` counts from Go's zero time, so rounds land on the same boundaries in every process. Correct.
- `later`: equal times return a; b after a returns b. Correct.
- `recordAttempt` is unchanged, but it stamps `LastAttempt` after the pre-push check, the 5 s window and the push. The next due time then falls past the next round, so each pusher skips a round (F2).
- `pushInRound`:
  - Normal path (queue, gate, lock, own outcome) is correct.
  - Lock error: it removes its request and returns the error. Correct.
  - `runPushRound` error: it returns the error, the deferred calls remove its request, and the other refs stay queued. Correct.
  - Its own request deferred as a duplicate: it runs another round. Correct.
  - Request queued before the pause gate: a paused process's ref can go out in another process's round. Holistic, owned by the handler, not this lens.
- `absoluteLocalURL`:
  - `"../bare"` that exists becomes an absolute path; `git@host:x.git` and `https://…` stay as they are. Correct.
  - A remote *name* such as `origin` (used when the remote isn't configured) becomes `&lt;path&gt;/origin` if a file of that name exists in the worktree. Edge case; LOW (F4).
- `runPushRound`:
  - Empty directory: no push. Correct.
  - Unreadable request: dropped and logged. Correct, except when the dropped request belongs to the holder itself: no outcome is ever written and the holder keeps running rounds for good, each one a `git push`. LOW (F5).
  - Two requests to the same ref: the second waits for a later round. Correct.
  - Outcome write fails: it returns, and refs already pushed are pushed again later as up to date. Correct.
- `pushBatch`:
  - Push succeeds: all nil. Correct.
  - One refspec: git's error returned unchanged. Correct.
  - Not a `GitError` (git didn't start): every ref fails. Correct.
  - `[remote rejected]` on every ref (hook declined): each ref pushed alone. Correct.
  - Client-side `! [rejected] (non-fast-forward)`: the built error contains "rejected", so the existing mapping and the rebase-retry triggers still match. Correct.
  - Ref already up to date: git prints no line for it (checked in a scratch repo), so nil. Correct.
  - A missing source ref among several: git aborts the whole push with no per-ref lines (checked), so every ref fails. **Incorrect** (F3).
- `pushRefspecs`: a plain `git push &lt;url&gt; &lt;refspecs…&gt;` through `runChecked`. Correct.
- `pushedRefLines`:
  - `hint:` and `remote:` lines are skipped.
  - A ref under `refs/lym/...` is keyed by its full name, matching what git prints (checked).
  - `* [new branch] two -&gt; two` is keyed `two`.
  - Correct.
- `refspecDestination`, `shownRef`: `src:refs/heads/x` gives `x`; `refs/lym/x/heads/one` stays whole. Correct.
- `roundOutcomeOf` / `takeRoundOutcome`:
  - nil, `GitError` and other errors survive the round trip, keeping `Timeout` and `Stalled`.
  - Missing outcome file reads as not answered; a corrupt one returns an error.
  - A non-git failure comes back as a plain message, so `errors.Is` matches on sentinels such as `ErrPushLockBusy` are lost. Low risk, because the only failures here come from git. Correct.
- `writeRoundFile` / `readRoundFile`: written to a temp file and renamed into place; the temp file is removed if the rename fails. Correct.
- `dropStaleRoundFile`: only non-`.push` files over an hour old are removed. Correct.
- `PusherCommand` with `RoundWindow`: appends `--round-window` last, as the tests expect. Correct.
- Pusher verb (`loomcli/pusher.go`): sets the window only when `--round-window` is given. Correct.

**Findings**

- **F1 — BLOCKING, design.** `internal/runpusher/run.go`, `awaitInterval` (`due := deps.Now()` / `later(...)` / `roundAt`). After each wait the loop recomputes `due` from the current time. A real timer always fires a little after its deadline (`waitForPushNow`, `timer.C`; production `Now: time.Now`). So `roundAt(due)` always moves on to the next round and `remaining` never reaches 0. A pusher in production never makes a timed attempt; only a push-now mark gets it through.
  - Why the tests miss it: `run_test.go:142` fakes the wait with `f.now = f.now.Add(d)`, which lands exactly on the round.
  - Fix: compute the target round once, or keep it from the previous pass, and return once `Now()` is at or past it. Recompute only when the ledger entry changes. Add a test row whose fake wait overshoots by a nanosecond.
- **F2 — MEDIUM, design.** `internal/runpusher/run.go`, `recordAttempt` with `awaitInterval`. `LastAttempt = deps.Now()` is stamped after the pre-push check, the 5 s window and the push, so `last + interval` lands past the next round. Even with F1 fixed, a target that keeps being owed pushes every second round: 2 minutes at the 60 s default, and backoff stretches the same way. That contradicts the template's "seconds between two pushes of one branch" (`internal/fabricengine/template.yaml:5`).
  - Fix: measure the due time from the round the attempt was scheduled for, or round `last + interval` with a tolerance of one window.
- **F3 — MEDIUM, design.** `internal/gitrepo/pushround.go`, `pushBatch` (`case len(lines) == 0: outcomes[i] = err`). A local abort caused by one refspec fails every ref of the round. Checked in a scratch repo: `error: src refspec refs/heads/nope does not match any` prints no per-ref lines and pushes nothing. Such an abort comes from a branch deleted, or a source gone, between queueing and the round. Innocent pushers then get a non-owed git error, so a neighbour's bad ref holds back theirs, against "without holding back the other refs".
  - Fix: when a push of several fails with a `GitError` and no per-ref lines, but the remote was reached (not a transport, timeout or stall failure), push each refspec alone. Or check each source with `rev-parse` before batching.
- **F4 — LOW, design.** `internal/gitrepo/pushround.go`, `absoluteLocalURL`. When `resolvePushDestination` falls back to `dest.url = dest.remote` (`pushdestination.go:70`), a remote name is stat'ed as a path under the worktree. If a file named like the remote exists there, the push goes to that path.
  - Fix: rewrite only URLs that git would itself read as local paths, such as ones starting with `.` or `/`, or skip the rewrite when the URL names a remote.
- **F5 — LOW, design.** `internal/gitrepo/pushround.go`, `runPushRound` drop branch combined with the `pushInRound` loop. If the holder's own request fails to decode, it is removed and never answered, so `pushInRound` runs rounds forever. Each round is a `git push` while the lock is held, blocking every other push of the repository.
  - Fix: stop with an error once its own request file is gone and no outcome has been written.

**Tool calls**

1. Bash in the throwaway repository `.scratch/gitcheck-code-correctness`: probed git's multi-ref push output for an up-to-date ref, a missing source, a non-fast-forward ref and a namespaced destination. My context held no git output for these cases.
2. Read `internal/runpusher/run.go` lines 160–240, plus `isOwed` and the `run_test.go` fake: the production `Now`/`Wait` and the fake's wait. My context lacked both.
3. Grep for `IsPushOwed` in `internal/fabricengine`, to see whether a batch-wide git failure counts as owed. My context lacked it.
4. Bash `rm -r` of `.scratch/gitcheck-code-correctness`: cleanup.

Throwaway repository created and removed: `.scratch/gitcheck-code-correctness`.

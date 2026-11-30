# Case brief: run p0-is-the-hub-beam-value, stop at Land (blocked)

## 1. The question the next judge must answer

Why does the Land producer's pull fail with git exit 128 (weft `pull --ff-only`, then warp fetch), and what reconciles the diverged loomyard-weft branch so Land can pull and proceed? Is the cause the weft divergence, or a transient transit failure, and who decides the reconciliation (a rebase or merge of the local weft commits onto origin)?

## 2. The facts, each with a pointer

- The stop is `blocked` at Land, step 7 of 8, reason "pull failed: fabricengine: weft pull did not complete, warp fetch also failed ... git exited 128 ... the fetch failed in transit". Envelope: `/home/knatte/Code/loomyard-LYMHUB/loomyard/_lym/shed/p0-is-the-hub-beam-value/drive-reports/drive-envelope-20261130-162642-5b17.json` (line 1, `loop.current_producer` Land, `stop` halted).
- The first weft pull failure is at 2026-11-30T13:58:29.907 (`/home/knatte/Code/loomyard-LYMHUB/loomyard/.lym/shed/p0-is-the-hub-beam-value/steps/e4bcd0ecf8fa3349.stderr.log` line 1; trace `e4bcd0ecf8fa3349`). The git stderr is wrapped and hides git's own message; the stop names `git -C .../loomyard-weft pull --ff-only` as the command to diagnose.
- The Land producer's stuck event is at 16:26:41.680 (`.lym/logs/trace-20261130T125817Z-e4bcd0ecf8fa3349-782902.log` and the step trace copy, line 5).
- At 16:26:41.721 Land created a weft commit `78dcdcf88b0867c1d2d07127dd58cbcfd7a57c7f` ("batten: Land -> blocked") on top of `65fb53d6a0` ("batten: Worktree-Create -> running") and `3ad8a916c5`, in the local weft repo (`/home/knatte/Code/loomyard-LYMHUB/loomyard-weft`).
- `git ls-remote origin HEAD` answers for both repos now (warp `0ea9c2bf6506ee912304b0d5b64ef88d2f2a7425`, weft `7836e3bdc266760d7d1a8e53e962aafa14326ffe`). So the remotes are reachable at the time of this verdict.
- The weft remote tip `7836e3bdc2` ("board sync") is known locally, but `merge-base --is-ancestor 7836e3bdc2 78dcdcf88b` exits 1 (remote tip is not an ancestor of local), and `merge-base --is-ancestor 78dcdcf88b 7836e3bdc2` exits 1 (local is not an ancestor of remote). The remote's recent history is `7836e3bdc2`, `544f4fadfe` ("board: status of p0-is-the-hub-beam-value"), `ca29316f51`. The branches have diverged.
- The local-side `git merge-base` printed no common-ancestor line, which I did not resolve further.

## 3. What you ruled out, and how

- Origin unreachable now: ruled out. Both `git ls-remote origin HEAD` calls returned a tip with exit 0.
- Warp fetch failing for the same reason: not reproduced by ls-remote. The warp fetch itself was not run.
- A plain transient error that clears on re-launch: not established. The weft history is diverged, so `pull --ff-only` would be refused again with the same exit class whether or not the network is up. Re-running is likely to reproduce the stop.
- I did not run `git fetch` or `git pull` in weft, since they change refs and are outside what I may do. So the exact git message for the 128 is not confirmed.

## 4. Hypothesis (unverified)

Hypothesis: the stop is caused by the loomyard-weft branch diverging from origin, and the "transit" wording comes from the wrapper's generic message. The `pull --ff-only` in weft refuses a non-fast-forward and exits 128. The divergence probably predates the 16:26 Land commit, since the weft pull already failed at 13:58, before that commit was written. To confirm: read `git -C /home/knatte/Code/loomyard-LYMHUB/loomyard-weft status -sb` and the ancestry of `3ad8a916c5` against `7836e3bdc2`, or run a fetch and read git's own message, under a judge allowed to do so. The fix (rebase or merge the local run commits onto origin, or reset the weft branch) changes git history and is a decision for the run's parent or the operator, not a re-launch.

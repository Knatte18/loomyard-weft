# Land waits for origin before deploy; spent halts name the judged log

`Land` ran the deploy right after the pull, before the landing pusher had pushed the landed tip.
The deploy refuses a `HEAD` that is not on origin's parent branch, so `Land` halted and waited for a manual push.
Separately, a spent-fixer halt in `Finalize` or `Parent-Align` could name the log of an earlier, already fixed failure.

Closes #363

## What changes

**Land (`internal/battenshed`, `internal/battencli`, `internal/fabricengine`):**

- When the deploy would run, `Land` first reads whether origin's parent branch holds the prime's `HEAD`.
  It reads local refs with a new `Fabric.HeadOnOrigin`, with no network call.
- A tip origin lacks is marked push-now in the push ledger under the landing key, and the landing pusher is started if none runs.
  `Land` then polls every 5 s for up to 10 min.
  It honours a pause request during the wait.
  A tip still missing at the bound ends the row as Stuck, with `lym loom pusher --worktree . --landing --push-now` as the way forward.
- A deploy that exits non-zero while origin still lacks the tip is not final.
  `Land` waits for the push again and runs the deploy once more, writing its output to `<row>-retry-deploy.log`.
  A second failure halts with the retry's log.
  A failed wait after the first failure adds the first deploy's exit code and log to the halt reason.
- With git or pushes switched off through the sync environment options, nothing pushes the tip, so the check reports it held and `Land` does not wait.
- `pullAndDeploy` is split into `pull` and `deploy`; the pull and its lock behave as before.

**Spent-fixer halts (`internal/landingshed`):**

- `Finalize` and `Parent-Align` now take the halt's log from the verify result just judged, through `checkResult`, not from the landing failure record on disk.
  `failedGateLog`, the haltSpent record read and the `check` wrapper are removed.
- `recordFailure` removes the earlier landing failure record when it writes none, including when reading the gate's tiers fails.
  A stale record is therefore never read as the current failure.
- When the judged log shows no tier ran, no failed build and no failure report, the halt says the gate call failed before it ran any test.
  Its way forward is to read the log, mend the cause such as an unloadable gate config, and run `lym loom resume`.
  Other spent halts keep the old text.

`docs/overview.md` and the package docs of `battenshed`, `landingshed` and `verifytree` describe the new behaviour.

## Design decisions

- The push request goes through the push ledger and `runpusher`, the same path as `lym loom pusher --landing --push-now`, not a direct `git push` from `Land`.
  The pusher stays the only writer to origin.
- The wait sits outside the prime lock, as the deploy already did.
- Retrying only when origin lacked the tip keeps a real deploy failure a halt.
  A failure to read origin's state after a failed deploy skips the retry and logs a warning.

## To check

- `ranNoTest` in `spentGateOf` reads "no tier ran, no failed build, no failure report".
  A lint failure that leaves no failure report in the verify log may therefore read as "ran no test",
  and get the config-mending way forward instead of the fix-the-failure one.
  A log that holds a failure report keeps the fix-the-failure way forward.
  It is a misleading hint only; the log path named is still the right one.
- Not run by hand: a real landing against a remote with a slow pusher, to see the wait, push and deploy in order.

## Merge danger

**Door:** one-way
**Blast radius:** landing

The door is one-way because `Land` now pushes the landed tip to origin and then runs the deploy, and a revert unpushes neither.
No record or config format changes.
The radius spans `battenshed`, `battencli` and `fabricengine` for the Land wait, and `landingshed` for the halt text and the failure record removal.

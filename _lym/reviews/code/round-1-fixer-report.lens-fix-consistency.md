```yaml
lens: fix-consistency
outcome: reported
```

Task: checked that the fix change set agrees with its siblings and cross-references (fix-consistency lens).

1. **LOW**: `internal/reedcli/doc.go:24-28` was left behind while its twins changed.
   - It still says the hidden `watch-window` "is run by `place-window` for a window it placed: it waits for the window to close".
   - It does not say that `place-window` now runs it with `--fork`, as an intermediate that starts the waiting process and exits.
   - The `watchwindowchild.go` header and `kwinplace/doc.go` both gained that.

2. **LOW**: `SpawnWatch` in `internal/kwinplace/child.go` departs from the spawn-logging rule.
   - It waits on the intermediate with `.Run()`, but logs only "starting the window watch" before it, with no pid and nothing when the intermediate ends.
   - `pattern/PATTERN-child-processes.md`, "Spawn observability", says a spawn is logged and "its teardown wherever it waits for one".
   - A failure is logged by the caller; a successful end is not logged.

3. **LOW**: `_lym/landing/summary.md`, "Design decisions", now reads wider than the code.
   - The unchanged bullet says "Only a missing window and a busy lock are retried. An unsupported KWin, a missing output or a failed apply fails as before."
   - `worthRetrying` now retries an apply (and a desktop create) that fails with `errScriptLockBusy`, so one kind of failed apply no longer fails as before.
   - The edited retry paragraph above it names the script lock but not the apply.

Everything else I checked agrees: the spared-role lists (`end.go`, its `EndSubject` doc and both places in `runproc/doc.go`; `pairteardown`'s docs list no roles), the daemon-wakeups entry for `watch.go`, the `Plan`, `Place` and `RegridAfterClose` docs, the `cli.go` header and the config template.

Tool calls (4 of 6):
- grep for "Slack relay" lists of spared roles: my context held only the `runproc` ones.
- grep for placement and watch docs outside the changed files: `reedcli/doc.go` had not been read.
- `reedcli/doc.go` lines 20-36, plus greps for hub-owner and `EndSubject` mentions: neither was in context.
- `pairteardown` docs and `endsubject.go`: not in context.

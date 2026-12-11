```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal the fixer carried out (the new Design decisions bullet in `_lym/landing/summary.md`).

**MEDIUM** — `_lym/landing/summary.md`, `## Design decisions`, "**Runs waited on from inside a tent are not renewed.** … Such a run gets the detection and the one `[tenter]` notice naming `lym claude login <account>`."

The notice is promised for every run waited on from inside a tent, but some of those runs send none.

- `noticeLoginNotRenewed` returns after logging when `run.runner.notifier == nil` (`internal/shuttleengine/loginrestart.go:105`).
- `SetNotifier` is called only in `burlercli/wiring.go:149`, `loomcli/wiring.go:718`, `battencli/drive.go:571` and `webstercli/wiring.go:208`.
- `internal/shuttlecli/cli.go:144` builds a runner with no notifier, so a run that a tented agent session waits on through `lym shuttle` gets only a Warn log. Other `NewRunner` sites, such as `weavercli/wiring.go:45`, also set none.
- The loom-driven producer example does hold, since that runner has a notifier.

A change that holds: "Such a run gets the detection, and the one `[tenter]` notice naming `lym claude login <account>` where its runner has a notifier, as a loom-driven producer run does."

I did not verify that the notifier's send succeeds from inside a tent.

Tool calls (2):
- grep for `SetNotifier` and notifier assignments: my context did not show which runners get a notifier.
- grep for `NewRunner` and `Wait` sites, plus the loom notifier block: my context did not show which runners wait without one.

No throwaway repositories created.

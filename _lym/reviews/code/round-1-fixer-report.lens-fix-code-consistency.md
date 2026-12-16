```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the change set against its siblings: one finding, LOW.

**LOW — F8's twin was left as it was.** `docs/design/gui/spec.md:132` still describes the farm panel's smallest size as keeping "the farm switch, one line per machine with its slots and throttle switch, and the queue's runs". F8 added the peer line to the `Render` comment and the `docs/hub-view.md` row, but `templates/farm.html` also renders a peer line in the compact tile. A reader of the design spec would not learn that.

Everything else holds for the sets I reran:
- **F1:** `.local/state` and `"lym"` appear nowhere else in non-test Go code. The only extra hits are the comments in `standalonestate/standalonestate.go:193` and `standalonestate/doc.go:16`.
- **F6:** no other doc claims that a farm server restarts as a new `lym` after its machine installs one.
- **F9:** `peer-runs.json` is named in `docs/gate-farm.md` and now in `PATTERN-sole-parsers.md`.

No throwaway repositories created.

Tool calls:
1. Grepped for "one line per machine", "farm server restart" and the `.local/state` / `"lym"` literals, and for `peer-runs.json` / `FarmStatusRecordName`. My context held only the files I had read, so these repo-wide sets were not in it.
2. Read `docs/design/gui/spec.md:128-136` and re-grepped `docs/gate-farm.md` for restart wording. The spec was not in my context, and I needed to confirm the F6 sentence in its changed form.

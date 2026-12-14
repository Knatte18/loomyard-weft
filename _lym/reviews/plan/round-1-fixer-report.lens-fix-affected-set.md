```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the review's set-shaped premises over this change set.

Findings left unchecked: none.

no findings

The sets I checked are covered:
- **F1:** both filter links and the tile `hx-get`.
- **F2:** `PanelRequest`'s user (`hubsPanel`), card 3's subtest and card 4's panel route.
- **F3:** all `/h/<shortname>...` routes (the redirect, `/l/`, `/s/`, `/p/`).
- **F5:** the step 2 and step 3 writers, and card 7's readers of the state file.
- **F9:** `cmd/lym/main.go:230` is the only hand-written module list the search found, and `docs/overview.md`'s Modules list is already in card 7.
- **F8, F10, F11:** each has a single site.

The panel-route and filter mentions in `docs/design/gui/spec.md:55,72` still agree with the changed cards.

Tool calls:
1. `grep` for module name lists across the repository: my context showed only `root.Long`, not whether another list exists.
2. `grep` for panel route and filter mentions in `docs`, `pattern`, `internal` and `cmd`: my context did not include the design spec or the research text.

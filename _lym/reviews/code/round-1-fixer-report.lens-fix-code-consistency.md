```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency and set-coverage check of the fix change set.

Findings whose set I left unchecked: none. I searched the F3 set (Bolt page renderers), the F4 set (writers of tracked config and stencils) and the F8 set (dev build docs). Every code writer I found is gated, writes operator-given content or is standalone.

Findings:

1. **MEDIUM** — `internal/heddleengine/doc.go:65` (not updated by the F3 fix).
   - The package doc still says "every `lym heddle` write, Bolt replay and hub config reconcile renders them all afresh".
   - After the fix, a dev build in a hub that is not its sandbox renders none of them: `saveLocked` returns early, `Replayer.KeepsPages` skips the replay render, and the walk is already skipped.
   - `heddlecli/doc.go` got its sentence and this twin did not.

2. **LOW** — `docs/overview.md`, the `creel.sandbox_hubs` paragraph (around lines 1595–1598).
   - It says a dev build in another hub refuses `lym beam start`, `lym beam start-goal`, `lym machine start` and `lym adopt`, and that "every other verb leaves the hub's config, stencils and specs as they stand and warns of it once".
   - The F4 fix makes `lym config preset` and `lym config reconcile --apply` refuse too, as `lym stencil sync` already did, so the list of refusing verbs reads as complete and is not.

Tool calls:
- grep for Bolt page renderers and heddle store writers: my context lacked a repo-wide list of them.
- grep for reconcile, preset, marker and stencil writers: my context lacked their full call sites.
- grep for "dev build" in docs and comments outside the edited packages: my context had not searched docs for twins.
- `sed` of `docs/overview.md` and `docs/getting-started.md` spans, and grep of `internal/heddleengine/doc.go`: none of these texts were in my context.

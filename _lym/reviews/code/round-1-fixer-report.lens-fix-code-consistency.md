```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings.

**Sets left unchecked:** none. I re-searched F7, F12 and F11 (the pairing half), and judged F11's "farm user / setup script" sites from the grep already in context.

**Findings**

1. **LOW**: the busy refusal in `internal/farmserve/scheduler.go` (`weigh`, about lines 373-378) was left as it was beside the `noRootRefusal` calls the fix changed for own-user mode.
   - It still says: ``when it stays busy, remove the cache directories `%s` in the RAM root``.
   - In own-user mode those directories are not in the RAM root. They lie on disk under `farm-own-user/stores/<peer>/`, and `docs/gate-farm.md:181` says "The operator's user cannot remove them by hand: revoke the peer and start the server again."
   - So an own-user server still names a step that cannot be carried out, which is F11's defect.
   - For a farm-user server the directories are now under `peers/<peer>/`, so the flat "in the RAM root" is stale there too (the F7/F12 set).
   - `s.ownUser` is already on the scheduler.

I found no other disagreement. The "RAM root" wording left in `internal/langtable/langtable.go`, `docs/languages.md` and `docs/python-hub.md` describes `{root}` as a run sees it. That is still the RAM root path, with the peer's caches bound under it, so it is not stale.

Tool calls (no throwaway repositories created):
- grep for cache-layout wording in farmserve, langtable, lymdirs, farmwire and gaterun: my context lacked `langtable` and the unread farmserve files.
- grep of `docs/` and `README.md` for layout and own-user wording: my context held only part of `gate-farm.md`.
- grep for `gate farm pair` and `OwnUser` in the listener, handoff and probe code: my context lacked those files.
- Read `docs/gate-farm.md` lines 155-186: my context lacked the own-user section.

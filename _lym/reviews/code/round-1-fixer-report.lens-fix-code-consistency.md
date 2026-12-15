```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set against its sibling docs, comments and callers.

**Unchecked sets:** none.

**Findings:**

1. **LOW — F5's twin in `docs/gate-farm.md:91-93` was left as it was.**
   - The lines still say a start under a held release runs "the installed release's `lym` or the previous one's", records an installed release whose probe fails, and that "With no previous release that passes, the farm holds no release from then on."
   - The changed script also handles an installed server that is absent or not the stored release's `lym`. It records nothing, runs the previous server if that is the stored release's `lym`, and otherwise stops through `remove_stored` with the release still held.
   - The docs name neither that path nor that stop.

2. **LOW — F5's second twin, the package doc at `internal/gatecli/farmdoc.go` (the "While it holds one, the script runs the installed or previous release…" lines).**
   - It says only "It records an installed release whose probe fails as refused before it runs the previous one."
   - The new not-the-release's-`lym` path and its stop are missing, although the comment on `startScriptRun` in `pair.go` was updated for them.

3. **LOW — the `receivePlugin` comment in `internal/farmserve/push.go` is stale after F2 and F4.**
   - It says that after the plugin and signature checks the farm "stores" or "takes… as an update", and that "A chunk or a release that fails a check drops the release and closes the connection."
   - The added `c.declinePush(release.manifest)` can now discard the release and refuse the caller runs without closing the connection (lower serial, refused build, or the same release pending from another caller).

**Outside my lens (correctness), one sentence:** in `updater.swap`, if `restoreOwn`'s rename of `previous` back to `own` fails, `restoreEarlier` then renames the set-aside earlier binary over `previous`, which destroys the server's own binary.

**Calls:**
- grep of `docs/gate-farm.md`: that doc's claims were not in context.
- grep of `docs/overview.md`, `PATTERN*` and the sibling package docs: not in context.
- grep for composed `lymdirs` names and stale identifiers: a repo-wide search for F1's set was not in context.
- Read of `docs/gate-farm.md:86-105`: the surrounding sentences were not in context.
- Read of `docs/gate-farm.md:385-414`: same reason.
- `sed -n` and grep over `farmdoc.go`, `farmwire/doc.go` and `farmserve/doc.go`: the first two were not in context, and `farmserve/doc.go` only in part.

No throwaway repositories were created.

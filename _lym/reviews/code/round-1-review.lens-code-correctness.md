```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every branch the diff adds or changes in `ConfigChangeDrafts` (`internal/hubevents/configchange.go`) with concrete inputs.

**Branches and the case run for each**

1. **`untracked` computation** (`configchange.go:19`). Callers pass `string(configengine.Layer)`: `configcli/events.go:44` and `hubreconcile/events.go:67`. The `configcli` callers pass `LayerMachine` and `LayerLocal` at `configcli.go:345,364,398,419`, and `hubreconcile` passes `LayerLocal` at `hubreconcile/events.go:53`. `"machine"` and `"local"` give true. `"worktree"`, `"default"` and `""` give false. **Correct.**
2. **Error branch, tracked layer.** Layer `worktree`, before `a: 1`, after `a: [1`. `flattenDocument("tip")` fails, so the event is "rewrote the M config in the worktree layer (keys unreadable: parse the tip config: yaml: …)". This is unchanged from the base. **Correct.**
3. **Error branch, untracked layer.** Layer `local`, after `token: [secret`. The event is "rewrote the M config in the local layer (keys unreadable)", with no error text, so no quoted value can reach it. One draft goes out with actor and why kept. **Correct.**
4. **Per-key loop, tracked layer.** Layer `worktree`, `token: a` changed to `token: b`. The event is "M.token a → b in the worktree layer", the same as the base. **Correct.**
5. **Per-key loop, untracked layer.**
   - Layer `machine`, before empty (nil), after `token: s`. `flattenDocument(nil)` returns an empty map. The key is reported as changed, and the event is "M.token changed in the machine layer; its value is not recorded". Neither `Base` nor `Tip` is formatted into it. **Correct.**
   - A key the after side drops: the event wording is the same, with no `AbsentValue` marker. **Correct.**
6. **Comment-only rewrite, any layer.** `ChangedKeys` returns no changes, so the function returns an empty `[]Draft`, the same as the base. **Correct.**
7. **Nested value under an untracked layer.** `flattenInto` (`configengine/changedkeys.go`) gives dotted leaf paths, so the key text is built only from mapping keys. Scalars and lists become leaf values, which the untracked branch never prints.
   - The one open map in an untracked layer is `claude.account_numbers` (machine, `claudeengine/config.go:87`), so a change there is recorded as `claude.account_numbers.B`. The entry name is a hub account letter, the same kind of name the committed `account_letters` holds. That matches the goal's "naming the module, key and layer".
   - `darn.tree_scope`, the other open map, is `CategoryGuard`, so it is closed to the local layer (`darnengine/config.go:82`).
   - **Correct. Not a defect.**
8. **Error from `KeyName`.** There is none: it is pure string concatenation (`configengine/config.go:106`). **Correct.**

**Findings**

None. No branch produces a wrong result, a swallowed or misreported error, or an inconsistent state.

**Tool calls**
1. A grep of `map[string]` config files and `CategoryMachine` keys, to find which modules' map keys can sit in the machine or local layer (the manifest had no category data).
2. A grep of `accountNumbersKey` and the claudeengine map types, to see whether a machine key is an open map with user-named entries.
3. A read of the `account_numbers` definition and its template line, to learn what its entry names hold.
4. A grep of `OpenMaps` / `ConfigOpenMaps`, to list every open-map key across modules.
5. A read of `darnengine/config.go:55-100` and its `template.yaml`, to check whether `darn.tree_scope` can reach the local layer.

I created no throwaway repositories.

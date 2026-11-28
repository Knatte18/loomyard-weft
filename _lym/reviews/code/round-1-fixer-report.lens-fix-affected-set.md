```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 fix change set.

**Findings left unchecked:** none of the set-premise findings. F1, F3, F5, F7, F8 and F10 were checked from context, without a fresh search. F2, F4, F6 and F9 were searched.

**no findings**

- **F2:** the only other literal `-run` in `contracts` is `gatefix-body-card.md`, under a bullet that names Go tests.
- **F4:** the refusal, `doc.go` and the test now all use the anchored `'^<its name>$'` form. The other `-- <filter>` and `<args>` spellings are generic.
- **F6:** no other searched site makes a claim about marked keys that this change leaves wrong.
- **F9:** the lines the searches showed for `docs/overview.md`, `docs/dotnet-hub.md` and the gate template do not call `timeout_min` wall-clock time.
- **F3:** the rows cover `.`, `./...`, `./x`, `./x/`, `./x/...`, a pattern over a nested package, a prefix-only name and a path without `./`.

Outside the fix's scope: a marked-key call with no targets and `-- -run X` still replaces the filter without a line. The review limited F1 to narrowed calls, and the fix did not make this worse.

Tool calls (each read something my context lacked):
1. `grep` for `-run` in `contracts/*.md`: runner-specific wording in other stencils (F2).
2. `grep` for statements about explicit targets across the repository: stale siblings of the scope sentence (F6).
3. `grep` for `timeout_min` across docs and code: other statements of what the setting means (F9).
4. `grep` for spellings of the one-test call: other forms of the way forward (F4).
5. `docs/overview.md` and the gate template, searched for marked and timeout wording: the long lines were not in context. The `overview.md` half failed on pattern complexity.
6. A narrower `grep` of the same two files: the retry of call 5. Its last part also failed on pattern complexity.

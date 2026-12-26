```yaml
lens: fix-code-correctness
outcome: reported
```

Task: a code-correctness check of the fix change set (`docs/security.md`, commit `148b42f02`, and the board note).

The change holds no code and adds no test, so I checked the behaviour the new text states against the code.

- **LOW**, `docs/security.md` lines 20-21, "A task session is also refused every other hub-wide config write, bar those to a sandbox hub":
  the exception is too wide.
  A task session is refused a write of the `creel` config even to a sandbox hub.
  Evidence: `internal/configcli/hubwide.go:96-99` returns a refusal when `module == creelconfig.Module` although `permitted` is true.
  The sandbox list and `creel.trusted_hubs` both live in that module.
  The page understates the defence here, so no reader is led to expect less risk than there is in the other direction.

No other findings.
The other behaviour the new text states agrees with what I read:

- The local layer refuses keys with a category (`internal/configengine/layers.go`, `Category`), so `--layer local` gives a task session no way round the guard for `landing.deploy`, which is `CategoryExecutable`.
- `gate`, `landing` and `creel` are hub-wide modules.
- The board note holds 15 items, matching its brief.

Tool calls (no throwaway repository created):
1. grep of the config guard call sites and hub-wide modules: the context held `hubwide.go`, not the registry.
2. grep of the guard category and the landing categories: the context lacked how the local layer treats `deploy`.
3. Read of `internal/configengine/layers.go` around `Category`: the context lacked the category rules.

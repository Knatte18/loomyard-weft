```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

no findings

- **Blank-text refusal:** the production callers of `Inject` and `InjectWait` (server, orch seam, usage-limit wake, watcher, tender revive) pass a line or go through `InjectCommand`. `InjectCommand` passes a command, so its empty text is still accepted.
- **Bare-command check and trim:**
  - `/clear`, `/ly:board` and `" /clear "` are typed unprefixed.
  - `/`, `/etc/hosts`, `/compact x` and the U+200B-joined text are typed under their sender.
- **Removed inject match:** a bare command creel types starts with `/` and holds no further `/`, so Claude's `typedInstruction` still returns an empty prompt for it. Every other text inject opens with `[creel]`.
- **Tests:** the parent's broken-code runs showed the added blank, separator, padded and smoke assertions failing.

Tool calls:
- One `grep` for the production callers of the inject methods and `TypesInject`; my context did not list them.

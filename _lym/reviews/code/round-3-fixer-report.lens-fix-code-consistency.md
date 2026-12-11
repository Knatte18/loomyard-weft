```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that the new launch-script bullet in `_lym/landing/summary.md` agrees with its surroundings (lens fix-code-consistency).

Sets left unchecked: none. F1 names one site, the summary's `## Design decisions`.

no findings

- The path `<anchor>/.lym/reed/launch/<guid>.sh` matches `stateDir`, the segment constants and the POSIX `ScriptExt`.
- The bullet carries every element of ruling `arbiter-r2-f23a98`. It qualifies the neighbouring "runs inside tenter" bullets without contradicting them.

Tool calls:
- One grep of the path segment constants and the POSIX script extension, because my context showed the functions but not these values.

Throwaway repositories created: none.

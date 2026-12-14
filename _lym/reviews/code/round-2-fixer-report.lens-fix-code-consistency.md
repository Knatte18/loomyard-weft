```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency self-check of the F1 fix (empty commit `08b36acaa`).

Sets left unchecked: none. F1 is the only open finding.

**no findings**

- **Trailers:** `d9c0253a..HEAD` holds two `Root-Cause:` trailers, cf9a7794's and the new one. The new commit body names cf9a7794's claims and says nothing measured shows them.
- **Figures:** they match the change description.
- **Memory bound:** neither the new commit nor the change description claims one. The only mentions of the two settings in the repository files searched are in `cmd/lym/csharpfixtures_integration_test.go`, and its comments claim none either.
- **Ruling wording:** the trailer says "about 3.7 GB of a 4168-4209 MB process tree that passed the 4096 MB memory limit" instead of saying the two processes together pass the limit. This agrees with the figures, since 3032–3055 plus 646–659 MB stays under 4096 MB.

Outside this fix: the decision record's earlier "No test seam" entry still says the excess "follows the farm host's processor count and memory". It is under `_lym`, which the fixer does not write.

Tool calls:
- One Bash call that ran `git log` trailers, `git diff --name-only` and a grep for the two settings. My context lacked a repository-wide search for sibling mentions.

# burlerengine: don't count pushes after refspec or upstream config keys

The git-mutation audit of a burler fork failed a run when the fork pushed to a bare repository it had itself created,
after setting a fetch refspec or a branch upstream in its own throwaway repository.
The audit treated every push after a config key under `remote.` or `branch.` as one that may be redirected.

These keys no longer count:

- `remote.<name>.fetch` and `remote.<name>.push`
- `branch.<name>.remote`, `branch.<name>.pushremote` and `branch.<name>.merge`

A push that names its destination reaches the same repository whatever they hold:
the refspec keys only pick refs, and the upstream keys matter to a push with no destination.
A push with no destination still never passes the audit.

The exemption applies to keys set by `git config`, `-c`, `--config-env` and `git clone -c` or `--config`.
It does not apply to a `git config` section rename or removal:
those move or drop every key of a section, so a section name that happens to end in one of these words still counts.
All other keys under `remote.`, `url.`, `branch.`, `include.` and `includeif.` count as before.

The test row that expected a push to a named destination to count after `branch.main.remote` is dropped for this reason.

Closes #491

## Merge danger

**Door:** two-way
**Blast radius:** burler

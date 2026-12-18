# Fork audit: refspec and upstream keys no longer count a push

The git-mutation audit of burler's forks counted every push after a git config key that starts with `remote.` or `branch.`.
A fork that built a throwaway origin and working repository under `.scratch/` failed the run.
It had set a fetch refspec and the branch upstream, then pushed to the bare repository it had created in the same command.
The halt text itself said no target change was found.

Now a key of a remote or branch subsection whose variable only picks refs or an upstream leaves later pushes alone:
`remote.<name>.fetch`, `remote.<name>.push`, `branch.<name>.remote`, `branch.<name>.pushremote` and `branch.<name>.merge`.
The rule applies to keys set with `git config`, `-c`, `--config-env` and `git clone -c`/`--config`.
Section and variable compare case-insensitively, as git compares them.

Closes #491

## Design decisions

- A push with a named destination reaches that destination whatever these keys hold.
  A refspec only picks refs within the remote's own repository.
  The branch keys matter only to a push with no destination, and the audit already counts every such push.
- A `git config --rename-section` or `--remove-section` call keeps counting for any `remote.` or `branch.` name, whatever it ends in.
  The key there names a section, so a name such as `remote.t.push` can move another remote's URLs onto a remote the audit trusts.
- Every other `remote.`, `url.`, `branch.`, `include.` and `includeif.` key still counts, as do keys the audit cannot expand.
  A value or option word of a `git config` call is still checked against those prefixes as before.
- The existing test row that expected a push to count after `config branch.main.remote x` now expects no count.
  Its place goes to the halt's command shape and to a section-rename row that still counts.

## Merge danger

**Door:** two-way
**Blast radius:** burler

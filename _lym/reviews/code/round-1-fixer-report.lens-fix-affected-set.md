```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each set-premise finding's search and check the fix covers every member.

Unchecked findings: none. F4 is a single site, not a set.

no findings

- F1/F2 (docs claiming the README shows account rows): the searches over md, yaml and tmpl files, plus the package docs, showed no remaining current claim of README account usage, a fresh-session row or warning rows outside the changed text. `internal/boardengine/doc.go` and `internal/hubgeom/doc.go` already say the table holds no account usage and the farm reads on or off. `docs/research/bolt-readme-settings-study.md` matched only on a `hubgeom.BeamModes` reference. It is a research study, and I did not read it further.
- F3 (docs saying board files render `HubAccount`): the search found no other doc on the account usage types that says the board files render them. The "board files show…account" log messages in `internal/hubgeom/beammodes.go` concern the task account cells, which still render.
- Out of lens: nothing.

Tool calls (none created a repository):
1. Grep of md, yaml and tmpl files for README near usage, forecast or account, and for "hub settings": my context held no repo-wide result for that pattern.
2. Wider grep of go and md files for board account claims: it failed on regex complexity and returned nothing.
3. Grep for account type docs naming board files: my context had only `beammodes.go` in full, not its sibling packages.
4. Grep for `BeamModes`, `account_letters`, `listening at`, `HubAccounts` and `readAccounts`: this checked for leftover references outside the files in context.
5. Grep of the `hubgeom` and `boardengine` package docs and `render.go` for board account and farm claims: my context held only a slice of `boardengine/doc.go`.

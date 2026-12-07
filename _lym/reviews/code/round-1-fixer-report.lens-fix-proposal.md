```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were carried out as proposed (F1–F5, F9–F12).

One finding.

**MEDIUM** — F3, `internal/areacli/geometry.go`, `resolvePathGrants` (`Path: target`)

Resolving every path grant to its target drops folders from the area's `PATH` when an exec grant's path goes through a symbolic link.

- **Case:** a hub adds `{kind: path, path: ~/tools, access: [exec]}`, `~/tools` links to `/opt/tools`, and the host `PATH` holds `~/tools/bin`.
- **Cause:** `areaPathOf` now appends `/opt/tools` to the execute rows (`execRows = append(execRows, grant.Path)`). `AreaPath` compares those rows with the unresolved `PATH` entries by path text only (`within(dir, row) || within(row, dir)`).
- **Result:** `~/tools/bin` is cut, although the kernel would allow executing from it. A lookup then fails inside the area, and if it was the only folder left, `PATH` becomes `/dev/null`. Before the change the link path matched and the folder was kept.
- **Contract:** this contradicts the changed `path_from_exec` bullet in `docs/area-contract.md`, which keeps folders that "lie within an execute grant or hold one".
- **Possible change:** in `AreaPath`'s caller or in `areaPathOf`, compare each `PATH` entry by its resolved path as well, or give `PathGrant` the unresolved match for the `PATH` cut.

No findings on the other proposals.

No further tool calls, and no throwaway repositories.

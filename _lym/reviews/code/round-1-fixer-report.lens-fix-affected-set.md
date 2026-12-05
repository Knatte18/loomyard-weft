No findings.
`IntakeListing` and `TriageListing` are each set at the same two sites, `internal/retrocli/cli.go` and `internal/boardcli/cli.go`.
Every create write reaches `judgeTriageCreate`, so the `depends_on` check covers a merge and an upsert.
Further tool calls: one `grep`/`Bash` listing the listing setters and the `DependsOn` uses in `merge.go` and `triageguard.go`.
No throwaway repositories created.

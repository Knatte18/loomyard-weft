no findings

- "reads it with no symbolic link followed" matches `Enabled` at `internal/areaengine/config.go:70`, which reads through `OpenRegularBeneath`.
- "on only while the area file exists and the switch is on" matches `AreaOn` at `config.go:82-94`.
- Not findings: `Enabled` fails off Linux once the hub holds a board config directory, and `IsAreaHub` treats an unreadable switch as on; the bullet's first sentence scopes its claim to reads by `internal/areaengine`.

Tool calls (2 of 6), no throwaway repository created:
1. grep of `AreaOn` in `internal/areaengine/config.go`; the context lacked that file.
2. grep of `Enabled` in `internal/areaengine/*.go`; the context lacked those files.

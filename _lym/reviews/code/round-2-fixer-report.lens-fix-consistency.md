no findings

- The new bullet agrees with `internal/areaengine/doc.go:7` and `internal/hubgeom/doc.go:25`.
- `internal/areaengine/config.go:70` reads the board config with no symbolic link followed.
- No other statement that no hub layer holds an area setting remains; `docs/overview.md:422` and `docs/overview.md:1071` already name `area.enabled`.

Tool calls (2 of 6), no throwaway repository created:
1. grep over `.md` and `.go` files for twins of the old and new wording; the context lacked those files.
2. grep of `config.go` for the symlink claim and of `pattern/*.md` for "hub-wide"; the context lacked both.

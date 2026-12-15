# Card 2 — hub-board-config

**Create:**
- `plan:internal/hubboard#Config` -> `func Config(layout *lymcwd.Location) (boardengine.Config, error)`
- `plan:internal/hubboard#setLayoutSeams` -> `func setLayoutSeams(cfg *boardengine.Config, layout *lymcwd.Location)`
- `plan:internal/hubboard#setForeignHubSeams` -> `func setForeignHubSeams(cfg *boardengine.Config)`
- `plan:internal/hubboard#listedHub` -> `func listedHub(shortname string) error`
- `plan:internal/hubboard#hubEntries` -> `func hubEntries(shortname string) ([]boardengine.Task, error)`
- `plan:internal/hubboard#hubPathOf` -> `func hubPathOf(shortname string) (string, error)`
- `internal/hubboard/doc.go`

**Delete:**
- `internal/boardcli/layoutseams.go`
- `internal/boardcli/foreignhub.go`

**Edit:**
- `internal/boardcli#Command`
- `internal/boardcli/doc.go`
- `cmd/lym#fileLengthRatchet`

**Extends:**
- `docs/overview.md`

**Intent:** Move the wiring of a hub's board config out of `boardcli` into a package of its own, `internal/hubboard`.
`viewcli` needs the same wiring for the Board panel, and `boardcli` comes to import `viewcli` for `lym board open`,
so neither can hold it for the other.

`Config` loads the `board` module through `boardengine.LoadConfig(fabricengine.ConfigDirs(layout), "board")`,
sets the layout seams and the foreign-hub seams, applies `boardengine.ApplySkipEnv` and returns the result.
It sets no strand name: a caller that writes for a session sets it, and an empty one is the operator.
The five moved functions keep their bodies, comments and unexported names.
`git mv` carries the two files to `internal/hubboard/layoutseams.go` and `internal/hubboard/foreignhub.go`, so their history stays.

`Command`'s `PersistentPreRunE` calls `hubboard.Config(layout)` in place of its load and its two seam calls,
and reports the error as it does today.
Its later `ApplySkipEnv` stays for the `--board-path` config, and repeating it changes nothing.
`cli.go` is over the length cap, so it only shrinks, and its `fileLengthRatchet` entry drops to its new line count.

`internal/hubboard` imports `boardengine`, `fabricengine`, `fabriclayout`, `gatecli`, `hubgeom`, `hubregistry`, `lymcwd` and `standalonestate`.
None of them imports `boardcli` or `viewcli`.
`docs/overview.md`'s package tree gets its line.

This is a move with no new behavior: `boardcli`'s own tests drive every seam through the verbs.

**ImpactSummary:** One caller, `boardcli`'s pre-run; every `lym board` verb builds the same config as before.

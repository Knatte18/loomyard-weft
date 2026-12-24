# Gate fixer reply

All three listed failures are fixed, and `lym gate test --gate darn-write` passed on the committed tree.

- `TestConfigOverRealHub` (setting an action's script): `--set action.scripts.<name>.command` was unknown,
  because the shipped `scripts` map holds no entry to read an entry's keys from.
  The action spec now declares the entry's shape in `OpenMapShapes`,
  and a set reads it for a per-name map with no template entry (`internal/yamlengine/pernameshape.go`).
- `TestKeyNames_StringLiteralsNameEveryConfigKeyWithItsModule`: the unknown-key refusal in `internal/actionconfig/config.go`
  now renders the three script keys through `configengine.KeyName`.
- `TestCLIForm_EveryCommand`: removed the line "--print prints the on-disk YAML." from the `lym config` long help;
  the flag's own help says the same.

## Left, not in the report

`TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (`cmd/lym/filelength_test.go`) fails when run directly.
The darn-write gate does not run it, and my edits touch none of the three files.
Their ratchet entries need lowering: `internal/boardcli/cli.go` to 1441,
`internal/boardengine/render.go` to 1044 and `internal/boardengine/store.go` to 1135.

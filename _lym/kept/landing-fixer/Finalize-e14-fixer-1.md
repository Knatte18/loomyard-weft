verdict: fixed

## Parent changes

## Fixes

- 8f113f854 fixes `TestCLIForm_EveryCommand`: the `lane` line pushed `lym board upsert`'s Long to 2087 bytes, over the 2000-byte cap. The `--body-file` refusals and the meaning of the `front`, `on_land` and `discussed` marks now live only in the `boardcli` package doc. The beam per-task key list stays, since `TestHelpSchema_LeafCommands/upsert` pins it. `./internal/boardcli` (tier0) and `TestCLIForm_EveryCommand` (tier2) pass.

# Card 3 — area-ruleset

**Create:**
- `plan:internal/areaengine#AccessResolveUnix` -> `const AccessResolveUnix uint64 = 1 << 16`
- `plan:internal/areaengine#HandledAccess` -> `const HandledAccess uint64 = 1<<17 - 1`
- `plan:internal/areaengine#Rule` -> `type Rule struct`
- `plan:internal/areaengine#Geometry` -> `type Geometry struct`
- `plan:internal/areaengine#Ruleset` -> `func Ruleset(geom Geometry, file File) []Rule`
- `plan:internal/areaengine#CheckWrites` -> `func CheckWrites(geom Geometry, file File) error`
- `plan:internal/areaengine#MarketplaceDirs` -> `func MarketplaceDirs(knownMarketplaces []byte) ([]string, error)`
- `plan:internal/areaengine#CheckMarketplaces` -> `func CheckMarketplaces(hubRoot string, dirs []string) error`
- `plan:internal/areaengine_test#TestRuleset` -> `func TestRuleset(t *testing.T)`
- `plan:internal/areaengine_test#TestCheckWrites` -> `func TestCheckWrites(t *testing.T)`

**Extends:**
- `internal/areaengine/doc.go`

**Intent:** The pure core of D2, D5 and D6: which paths the ruleset grants with which rights, and which area files the start refuses.
No function here does I/O but `MarketplaceDirs`' decode of bytes its caller read; the caller (card 12) gathers every path and the shell reads them.

`Rule` is one Landlock path rule: `Path`, `Access` (a mask of Landlock ABI 9 filesystem rights), `Source` (`derived` or `file`, two named constants) and `Dir` (directory or single file).
`HandledAccess` is every filesystem right ABI 9 defines, bits 0 to 16, `AccessResolveUnix` included; the ruleset handles no right of a later ABI (D6), and `golang.org/x/sys` v0.45.0 defines no `LANDLOCK_ACCESS_FS_RESOLVE_UNIX`, so `AccessResolveUnix` is the kernel header's value as the probe defines it.

`Geometry` carries every derived path, each told by the caller: the hub root, the area root, the area's Go build and module caches under `HubAreaDir`, the host lym temp root, the creel root, the hub's own creel socket directory, the supervisor socket, the hub directory, the token directory, the area Slack directory `<area state dir>/slack`, `~/.gitconfig`, `~/.config/git`, `~/.config/lym/machine.json`, `$HOME`, and `HostInputs`: every host-side input D2 lists (each directory on the supervisor's `PATH`, every dot-entry of `$HOME`, every other hub root the machine record and the area registry list, every other hub's area root, and the named host paths D2's examples give: area file, token directory, hub directory, area state directory, host lym temp root, `/tmp/tmux-<uid>`, `~/.claude`, `~/.codex`, `~/.gitconfig`, `~/.config/git`, `~/.config/autostart`, `~/.config/systemd`, `~/.local/bin`, the shell-startup files, the installed lym's directory, each engine's launcher and releases, the Go toolchain, the host Go caches, each local marketplace path).

`Ruleset` answers, per D5 and D6, with no rule carrying `AccessResolveUnix` but these three socket grants:
the supervisor socket as a file, the creel root as a directory, and each `connect` entry of the file (file or directory as it is on disk, told through `Geometry`).
Read and execute rules: the file's `read` and `exec` lists (source `file`), `/proc`, `/sys`, `/dev`, `/run`, the hub directory, the token directory and the area Slack directory, read only; `~/.gitconfig`, `~/.config/git` and `machine.json`, the files as files.
A host path `Geometry` leaves empty, as the caller leaves `~/.gitconfig`, `~/.config/git` or `machine.json` when it does not exist, gets no rule, since a rule on a missing path fails the restriction.
Every right but `AccessResolveUnix` on the hub root, the area root, the area's Go caches and the file's `write` list.
Make-socket and remove-file rights alone on the hub's own creel socket directory.
`/dev/null` and `/dev/pts` with read, write and ioctl; `/dev/ptmx` with write and ioctl.
Nothing grants write on `/tmp`, `$HOME`, `~/.config` or the host Go caches.

`CheckWrites` refuses (D2) any write grant, the file's `write` list and the derived ones alike (hub root, area root, area Go caches, hub creel socket directory),
that lies on, under or above a host-side input, or on or above `$HOME`;
`/dev/null`, `/dev/pts`, `/dev/ptmx` and the hub's own creel socket directory under the creel root are the exceptions.
Each refusal names the grant, the input it meets, and the way forward: drop the `write` row, or move the hub out of the input.
Path relations compare cleaned absolute paths by whole elements, so `/a/bc` is neither under nor above `/a/b`.

`MarketplaceDirs` decodes `~/.claude/plugins/known_marketplaces.json` and answers the path of every marketplace whose source is a local directory (`"source": "directory"`, its `path`) and every marketplace's `installLocation`, the install locations D2 counts as host-side inputs, tolerating unknown keys.
`CheckMarketplaces` refuses a hub root that holds any of them, naming the marketplace and the way forward: point the marketplace at a clone outside every area hub (D2).
`lym area init` puts those paths on the file's `read` list (card 12), and they are host-side inputs for `CheckWrites`.

Tests, tier0, together under 0.3 seconds added to one `tier0` run:
`TestRuleset` takes a fixed `Geometry` and file and asserts the exact rule set: the three socket grants and no other rule with `AccessResolveUnix`, no write on `/tmp`, `$HOME` or `~/.config`, the creel socket directory's two rights, and each rule's source.
`TestCheckWrites` rows, from D2's criterion: a `write` row covering `~`, `~/.config`, the installed lym's directory, `/tmp`, the host lym temp root, `~/.gitconfig`, `~/.local/bin`, `~/.config/autostart`, and a row on and a row above another hub's root are each refused; a hub root above `~/.config` is refused; a file with no `write` row over a hub under `~/Code` passes; `/a/bc` beside `/a/b` passes.
`CheckMarketplaces` and `MarketplaceDirs` are reached by a `TestCheckWrites` row set over a recorded `known_marketplaces.json` literal: a `directory` marketplace inside the hub is refused naming it, and so is a `github` marketplace whose `installLocation` lies inside the hub; a `github` marketplace installed outside the hub passes.

**ImpactSummary:** Pure new members in areaengine with no caller yet; cards 11 and 12 consume them.

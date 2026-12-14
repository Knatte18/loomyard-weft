# Card 6 — viewcli-hub-list

**Create:**
- `internal/viewcli/doc.go`
- `internal/viewcli/testmain_test.go`
- `plan:internal/viewcli#listHubs` -> `func listHubs(stateDir string, handed []string) []hubview.Hub`
- `plan:internal/viewcli#checkHandedHub` -> `func checkHandedHub(path string) (string, error)`
- `plan:internal/viewcli#TestListHubs` -> `func TestListHubs(t *testing.T)`

**Uses:**
- `plan:internal/hubgeom#PrimeOfHub`
- `plan:internal/hubview#Hub`
- `plan:internal/hubview#NewServer`
- `internal/hubregistry#Records.Live`
- `internal/hubregistry#Records.Record`
- `internal/fabricengine#ReadShortname`
- `internal/fabricengine#WriteShortname`
- `internal/fabricengine#ConfigDirs`
- `internal/fabriclayout#BoltDir`
- `internal/hubforge#CopyHub`
- `internal/hubforge#TestShortname`

**Intent:** Add the CLI layer's reading of every hub on the machine (D3), in the new package `internal/viewcli`.

`checkHandedHub` is D3's check of a path `open` hands: it makes the path absolute and clean, resolves its prime through `hubgeom.PrimeOfHub`,
and reads its shortname with `fabricengine.ReadShortname(fabriclayout.BoltDir(path))`.
It refuses a path with no prime, giving `PrimeOfHub`'s cause with the way forward below,
or with no shortname, naming the Bolt record and the way forward to record one with `lym fabric shortname <name>` from a worktree of the hub.
It returns the absolute path.
`listHubs` reads the machine record through `hubregistry.Open(stateDir)` and `Live`, and builds one `hubview.Hub` per entry:
its shortname and path, and `ConfigDirs` from `fabricengine.ConfigDirs` of the prime `hubgeom.PrimeOfHub` resolves, or, when none resolves, `Cause` set to that resolver's error on one line,
followed by the way forward: check that the hub's prime worktree exists and resolves, or remove the extra clone if it is not used, then reload the page.
It then adds each handed path the record does not hold, by path, that `checkHandedHub` still accepts, marked `Handed`, and drops one it refuses.
A handed hub whose shortname a recorded hub at another path reads is kept beside it, so the picker and the 409 of `/h/<shortname>` apply to it.
A machine record that cannot be read gives one entry with no shortname and no path whose `Cause` names it, last in the list, so the handed hubs still render and the server's `/` and picker skip it.
The engine is handed `ConfigDirs` and never a `lymcwd.Location`, so `internal/hubview` never imports `lymcwd`.

`TestListHubs` is tier1, since it builds `hubforge` hubs, each cloned under `hubforge.TestShortname`.
It writes each one's Bolt shortname with `fabricengine.WriteShortname`, then writes a test machine record under a temporary state directory with `Records.Record`,
in this order: hub A as `one`, hub B as `two`, a recorded hub directory holding only a Bolt shortname record `bad` so no prime resolves from it,
a fourth `hubforge` hub D, whose Bolt record is written to `one`, the first hub's shortname, before D is recorded under `one`,
and last one stale entry whose path does not exist, since a later `Record` would drop it.
A third `hubforge` hub C, as `three`, is handed only.
It serves `listHubs` through `hubview.NewServer` and `httptest` and asserts:
the `hubs` panel lists the four live `hubforge` hubs' paths, and the unreadable hub's block shows `PrimeOfHub`'s cause while the others render;
the picker lists A and D with both paths, and `/h/one` answers 409 naming exactly those two;
after C's Bolt record is rewritten to `two`, it is listed beside B the same way and `/h/two` answers 409 naming exactly B and C;
and a handed path that is no hub is dropped.
`testmain_test.go` is untagged and runs the package through `tmuxkit.Main` with hermetic git, as the hubforge test packages do.
`doc.go` names the package as the `lym view` CLI and its hub resolution; its verbs come with the verbs.

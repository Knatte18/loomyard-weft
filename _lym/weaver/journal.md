## Batch 01-lymtemp-area-root, attempt 1

Card 10's `TestEnd` row passes four listed records, not three: two admitted, one refused and one the caller,
since the card's "refuses one, signals two, spares the caller" needs a fourth.
`Root.NewRun` keeps each run in a package-level slice, so the run's lock file stays open for the process's life.
A gate's cold fixer edited `internal/lymtemp/root_test.go`, `area_root.go` and `doc.go` during card 1.

Reads:
- `internal/lymtemp/root.go`: Root type, openRoot, resolveRootPath (the area-root branch lives here).
- `internal/runproc/end.go` lines 54-262: End verbs, ender seams and the `end` loop that `endListed` follows.
- `internal/runproc/end_test.go` lines 133-175, 407-471: TestEnd table struct and its run loop, over the scripted `world`.

## Batch 02-area-file, attempt 1

Card 2's `HubAreaDir` answers `<hub>/_bolt/.lym/area`, not the card's `/h/.lym/area`:
`fabriclayout.HubScratchDir` is the Bolt checkout's `.lym`, and the card names it as the mechanism.
Later cards that place engine config directories and Go caches under `HubAreaDir` get that path.
`File`'s YAML tags are string literals, since a struct tag cannot hold a constant; `file.go` holds key constants only for its validation messages.
Card 3's `Geometry` adds `Files`, the paths among the area file's rows that are single files on disk, so `Ruleset` sets `Rule.Dir` and drops directory-only rights from a file rule.
The caller (card 12) fills `Files`, `Home` and `HostInputs`, and leaves an absent `~/.gitconfig`, `~/.config/git` or `machine.json` empty.
`CheckMarketplaces` names the offending path, not the marketplace's name, since `MarketplaceDirs` answers paths only.
Gates' cold fixers edited both cards' files: a test may not spell the Bolt directory name, a comment may not say "host-side" (fabric vocabulary), and comments break at sentence boundaries.

Reads:
- `internal/areaengine/area.go`: HubKey, AreaFilePath, scope names and ParseScope, the names the area file code builds on.
- `internal/areaengine/inside.go` lines 31-114: Proc, HostProc, Area, Self and ScopeHoldsProcess, which IsAreaHub extends.
- `internal/areaengine/inside_test.go` lines 121-160: TestProcScopeHoldsProcess over recorded proc trees via prockit.
- `internal/fabriclayout/hubpaths.go` lines 94-100: HubScratchDir, the Bolt checkout's `.lym`.

## Batch 04-area-restrict, attempt 1

Card 4's `Restrict` is built for linux amd64 and arm64 in `restrict_linux.go`, with the seccomp filter and its label assembler in `restrict_filter_linux.go`; other platforms get `restrict_other.go`, which answers `errors.ErrUnsupported`.
`Restrict` fills the kernel's packed 12-byte `landlock_path_beneath_attr` by hand, since `unix.LandlockPathBeneathAttr` pads to 16 bytes.
Card 5's `TestOpenBeneath` is deliberately not parallel: its chdir subtests change the process-global working directory.
Card 6's `Env` appends five `GIT_CONFIG_*` entries (COUNT, KEY_0, VALUE_0, KEY_1, VALUE_1), not the three the card's test text says; `TestEnv` pins the five literals.
`EnvRoots` fields are `RunDirectory`, `AreaRoot`, `GoBuildCache`, `GoModCache`, `HubAreaDirectory`, `GitHost`, `LymBinary`; card 11 fills them.
`EngineConfigDir` has no tier0 test, since it needs a real inside process; the tier2 flow test (card 13) covers it.
`internal/reedengine/lifecycle.go` is 1324 lines and its ratchet entry says so.
Gates' cold fixers only reworded comments: a comment may not say "host" in fabric's sense, and comments break at sentence boundaries.

Reads:
- `internal/farmserve/sandbox_filter_linux.go`: installRunFilter and the label-resolving classic BPF assembler that areaengine's filter copies.
- `internal/areaengine/ruleset.go` lines 14-60: The ABI 9 right constants, HandledAccess, accessDirectoryOnly and the Rule type that Restrict applies.
- `internal/reedengine/lifecycle.go` lines 465-476: The tmux server spawn's environment scrub that calls StripSpawnIdentity.
- `cmd/lym/filelength_test.go` lines 57: The ratchet entry for internal/reedengine/lifecycle.go.

## Batch 07-supervisor-protocol, attempt 1

Card 7 adds types its Create list does not name: `StartAnswer` (pid, error), and `MadeScope` and `AttachClient` inside `Record`.
`Request` has a `Timeout` field (not sent) through which a verb that waits longer passes its own deadline to `Client.Call`.
`Answer.RelayStatus` is a plain string; `Request` carries `Action` and `Argument` strings for the relay.
`Serve` refuses unknown verbs itself against `servedVerbs` in `protocol.go`, so a new verb is added there; it closes `Peer.PIDFD` after writing the answer.
`Serve` answers one request per connection and then closes it; the attach that holds its connection (card 16) has to extend that.
`Serve` waits for every handler before it returns, so a handler that blocks must end with the supervisor's context.
The launcher's first socket-pair message is a bare JSON array of `Rule`.
`LockHolder` and `HostTmuxServer` answer `errors.ErrUnsupported` off Linux.
`prockit` gained `WriteLinks` (cwd and exe links) and the `locks.txt` recording.
The card gate runs tier0 only; `TestIsLymBinary` is tier1 and passed with `lym gate test --tier 1 ./internal/areaengine`.
Gates' cold fixers reworded comments (one sentence per line) and made `prockit` create links through `fslink`.

Reads:
- `internal/areaengine/protocol.go`: Verb constants, Request, Answer, Peer, Serve, StartRequest and StartAnswer
- `internal/areaengine/client.go`: Dial, DialInside, Client.Call, the call deadline and the start way forward
- `internal/areaengine/record.go`: Record, MadeScope, AttachClient, ReadRecord and WriteRecord
- `internal/areaengine/hostprocesses.go`: LymMainPackage, IsLymBinary and Proc.HostProcesses
- `internal/areaengine/hostprocesses_linux.go`: Proc.LockHolder and HostTmuxServer

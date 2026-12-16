# Card 1 — farm-entry

**Create:**
- `plan:internal/peerengine#FarmEntryMode` -> `const FarmEntryMode = "entry"`
- `plan:internal/peerengine#EntryForward` -> `const EntryForward = "forward"`
- `plan:internal/peerengine#EntryPort` -> `const EntryPort = "port"`
- `plan:internal/peerengine#EntryStart` -> `const EntryStart = "start"`
- `plan:internal/peerengine#EntryPackages` -> `const EntryPackages = "packages"`
- `plan:internal/peerengine#OriginalCommandEnv` -> `const OriginalCommandEnv = "SSH_ORIGINAL_COMMAND"`
- `plan:internal/farmwire#ForwardReadyLine` -> `const ForwardReadyLine = "lymfarm-forward-ready"`
- `plan:internal/farmserve#RunEntry` -> `func RunEntry(opts Options, peer, command string, in io.Reader, out io.Writer) error`
- `plan:internal/farmserve#startEntryServer` -> `func startEntryServer(opts Options, handoff farmwire.Handoff) (string, error)`
- `plan:internal/farmserve#missingPackages` -> `func missingPackages(dpkgStatus string, named []string) ([]string, error)`
- `plan:cmd/lym#farmEntryCommand` -> `func farmEntryCommand(args []string)`
- `plan:internal/testkit/farmkit#Handoff` -> `func Handoff(t testing.TB, token []byte, installDir string, slots int, candidates ...string) []byte`
- `internal/farmserve/entry_integration_linux_test.go`
- `plan:internal/farmserve#TestFarmEntryServesItsCommandWordsAlone` -> `func TestFarmEntryServesItsCommandWordsAlone(t *testing.T)`

**Edit:**
- `cmd/lym#runFarm`
- `cmd/lym#farmServeOptions`
- `cmd/lym#farmExitUnknown`
- `cmd/lym#TestFarmModeArgs`
- `internal/farmlisten#Forward`
- `internal/farmlisten#hub.runForward`
- `internal/farmlisten_test#TestRunKeepsItsForwardSession`
- `internal/gatecli#farmForwardCommand`
- `internal/gatecli#TestFarmForwardCommand`
- `internal/farmserve/doc.go`

**Delete:**
- `internal/farmlisten#ForwardReadyLine`

**Extends:**
- `internal/farmwire/doc.go`
- `internal/peerengine/doc.go`

**Uses:**
- `internal/gatecli/doc.go`
- `internal/farmserve#readInstalledPackages`
- `internal/farmserve#checkServable`
- `internal/farmserve#leaseThrough`
- `internal/farmserve#commandRequest`
- `internal/farmserve#noTree`
- `internal/farmwire#DecodeHandoff`
- `internal/testkit/farmkit#ProbeFlags`
- `internal/testkit/lymbin#StartFarm`
- `internal/testkit/lymbin#RunWithEnvSplit`

**Intent:** Add the farm mode `lym farm entry <peer>`, the one program a peer's SSH login as the farm user runs (D5).

The words live in `internal/peerengine/sshwords.go`, since the sender, the serving machine's setup script and the entry all spell them
and `TestFarmRunRoute` lets only the route's packages import `farmwire`.
`ForwardReadyLine` moves to `internal/farmwire`, because `farmserve` now prints it and `farmlisten` reads it.

`runFarm` sends `entry` with a peer name to `farmEntryCommand`, in `cmd/lym/farm.go`.
Its arguments are `entry <peer> [serve flags]`.
It hands `farmServeOptions` the mode word and the flags after the peer, so a test passes the serve mode's `-test-` flags.
The forced command in a setup script passes none, and nothing of `SSH_ORIGINAL_COMMAND` ever becomes a flag.
It sets `InstallDir` to the directory of its own executable, `RunnerBinary` to `selfexec.LymBinary`'s path
and `Machine` to `machinename.Name`.
It then calls `farmserve.RunEntry` with `SSH_ORIGINAL_COMMAND` from the environment, stdin and stdout.
An error is the farm modes' one line on stderr with exit 1.
`farmExitUnknown` and `runFarm`'s comment name the new mode.

`RunEntry`, in `internal/farmserve/entry.go`, works in this order:

- It reads the policy at `opts.PolicyFile` with `peerengine.ReadPolicy`.
  A peer the policy does not approve is refused whatever it asks for; a missing or unreadable policy approves none.
  The refusal names `lym peer offer <machine>` on the peer, `lym peer approve <peer> --offer <token>` on this machine
  and this machine's peer setup script, each the operator's step from a shell outside any lym session.
  The input that reaches it is a login of a revoked peer whose key the setup script has not yet dropped.
- It splits the command at blanks and takes the first field as the word.
  `forward` and `start` take no argument, `port` exactly one and `packages` one or more.
- `forward` prints `farmwire.ForwardReadyLine` and returns once stdin ends.
- `port <origin>` prints the port the policy pins for that origin under this peer, alone on a line.
  An origin the policy does not accept from the peer is refused.
  The refusal names `lym peer approve <peer> --hubs <accepted and asked origins> --slots <cap>` on this machine.
- `start` reads one `farmwire.Handoff` from stdin, bounded at 32 KiB, through `farmwire.DecodeHandoff`.
  The handoff is the hub's pairing with the slot count `gate.farm.slots` names beside it, which a `Pairing` has no field for.
  It checks the pairing with `checkServable`.
  It refuses a pairing whose `Peer` is not the peer of the forced command, naming both.
  This guard is what makes a pairing's peer name unforgeable, so it has a test row.
  Its way forward is to set the sender's name with `lym machine name <peer>`, or to exchange fresh offers and approvals under the new name.
- `packages <name>…` prints each named package the machine lacks, one per line.
  `missingPackages` counts a name as held when an installed package has it or `Provides` it, as the sender's probe does today.
  It reads the stanzas of the dpkg status file; `readInstalledPackages` and its exact test stay as they are.
- Any other command, an empty one included, is refused naming the four words.
  It also says that a sender of an earlier build, which sends a bash program, installs this build's `lym`.

`startEntryServer` starts `opts.RunnerBinary` as `farm serve` with `opts.Args` and, for a slot count above 0, `farmwire.SlotsFlag`.
The server runs detached through `proc.Detach` and `proc.Reap`, and the spawn is logged at `Info`.
Its stdin is a pipe that already holds the pairing's JSON; the bound above keeps that below a pipe's capacity, so the entry may exit at once.
Its output is appended to `<install dir>/<peer>/start-<hub>.log`, built from `lymdirs.FarmStartScriptPrefix` and `FarmStartLogSuffix`.
The peer's directory is made with mode 0700.
A server that runs already takes the pairing through the existing handoff, so the started process ends and the one server serves every peer.
`start` then prints one line naming the log.
It runs no probe of its own: `farm serve` probes the machine and names a failed probe in that log.

`internal/farmserve/doc.go` gains the entry, and its Policy section no longer calls the pairing's peer the sender's own claim.

What the mode lets through: an approved peer's login reaches these words and nothing else.
The bounds are the forced command, the policy check ahead of every word and the peer check on a pairing.

`internal/farmserve/entry_integration_linux_test.go` is tier1.
`TestFarmEntryServesItsCommandWordsAlone` starts a listener with `farmkit.StartOnFreePort`.
It runs the installed binary as `<binary> farm entry peer <flags>` with `SSH_ORIGINAL_COMMAND` in its environment.
The flags are `-test-root`, `farmkit.ProbeFlags` and `-test-dpkg-status` on the recording `testdata/dpkg/neve-status`.
`packages`, `port` and the refusals that read no stdin run through `lymbin.RunWithEnvSplit`, which returns stdout and stderr apart.
`start`, and the refusal of another peer's handoff, run through `lymbin.StartFarm`, which feeds stdin and gives the server its namespaces.
That helper drops stdout, so their command line opens with a shell that sends stdout to a file of the test's and execs the entry.
Its subtests:

- `start` with `farmkit.Handoff` exits 0, the listener then holds the farm, and a lease through it runs a command that exits 0.
  The test ends the detached server by the pid in the install directory's pid file, in a cleanup.
- `packages jq git-core tmux gcc` prints `jq` alone, since the recording's git provides `git-core`.
- `forward` prints the ready line and still runs while stdin is open, and exits 0 once the test closes stdin.
- `port <farmkit.Origin>` prints the port the kit's policy pins, read from that policy file.
- One table of refusals, each exit 1 with what stderr names:
  a bash program, an empty command, an origin not accepted, a peer the policy lacks, and a handoff whose pairing names another peer.

`farmkit.Handoff` renders `farmkit.Pairing`'s value inside a handoff.
Both helpers end stdin or give none, so the `forward` subtest starts the entry with `exec.Command` and a stdin pipe of its own:
that word needs no namespace.
`TestFarmModeArgs` gains the row that `farm entry septim` is a farm mode; it adds no measurable time to a tier0 run.

**ImpactSummary:** A new farm mode with no caller yet; the ready line's readers in farmlisten and gatecli change the package they name it by.

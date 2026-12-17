# The lymnet farm layer: the farm server, listener and runner moved in behind the job interface and language facts

`lymnet-farm-layer` · Task · enhancement, farm, gate, testkit, pattern · starting · Worktree-Create

Decision record: [Sketch](decision-lymnet-farm-layer.md)

Depends on: [`lymnet-module-base`](design-lymnet-module-base.md)

Filed from the Sketch `farm-own-boundary`.

Takes: The Sketch's decision record and lymnet-module-base's module, counterparts, test main, tier check and plain test-support package. Code facts the record does not state: internal/farmserve (12258 lines, tests 9506) imports gaterun (trim.go, namespace_linux.go, serve.go, runner.go), gateslot (runner.go), langtable (six files) and base packages; internal/farmlisten (6683, tests 4654) imports configengine, gaterun and gateslot in run.go and langtable in eight files; internal/farmwire (1775, tests 1050) imports langtable in runmessages.go and dependency.go; internal/testkit/farmkit (579) imports langtable. TestKindRegistries_CoverEveryDeclaredKind sits in farmlisten/language_test.go:12 and farmserve/language_test.go:68 (gatecli's copy stays); the route test is TestFarmRunRoute in farmwire/route_enforcement_test.go:36; cmd/lym/farm.go dispatches the farm modes ahead of cobra (farmModeArgs :77, runFarm :186).
Delivers: D2's layer split: farmwire, farmlisten, farmserve, farmkit and farmcore's farm decisions placed in the network and farm layers, the network layer never importing the farm layer (peerengine's import of farmcore resolved), the CLI packages and gateslot's hub side staying in lym; the route test's allowed list for the moved packages (the peer service's admission is peer-service-pairing's). D3's job interface built by cmd/lym on gaterun.Attempt, its stand-in in the starter package and the contract half that compares result frames; the language facts as plain data by kind, the farm layer's exported kind lists and their tier0 tests, the named language fact sets in the plain test-support package and their contract test in lym; plain start data for base dirs, settings, machine name, lym path and boot id file. The hub facts reader, its stand-in and its contract half are peer-service-pairing's, since the peer service is its one production caller. D4's slot-pool counterpart. D5's starter package and the re-executed helper roles that replace lymbin.StartFarm for module tests, with D7's testkit scan exempting the starter alone and failing on a test-support package that imports it. D6 whole: the namespace container with a real sshd, tested against the SSH entry, forced command, permitlisten and reverse forward through today's authorized_keys lines. Moves the packages with a tool and rewires cmd/lym, gatecli, gateslot, hubview, viewcli and lymbin. PATTERN-network-module, PATTERN-test-stand-ins and PATTERN-test-isolation, whose module counterparts are complete once the starter package and helper roles land here.
Exports: The job interface, implemented by cmd/lym and called by the farm runner in this part; the farm layer's kind lists and the language-facts type, built by cmd/lym from langtable.Shipped() and read by the kind registries in this part; the server, runner, listener and entry entry points, called by cmd/lym's farm modes and gatecli in this part; the starter package and the sshd container, called by module tests in this part.

The part changes these packages:

- lymnet (about 3000 changed lines)
- cmd/lym (about 450 changed lines)
- internal/gatecli (about 150 changed lines)
- internal/gateslot (about 80 changed lines)
- internal/hubview (about 40 changed lines)
- internal/viewcli (about 20 changed lines)
- internal/testkit/lymbin (about 40 changed lines)
- . (about 10 changed lines)
- pattern (about 30 changed lines)

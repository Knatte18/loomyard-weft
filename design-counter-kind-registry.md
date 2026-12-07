# The test counter becomes a declared concern, with the vitest counter, and farm dependency dirs belong to their kind

`counter-kind-registry` · Task · feature, gate, farm, cwd · running · Code-Burler-Review

Decision record: [Sketch](decision-counter-kind-registry.md)

Filed from the Sketch `typescript-support`.

Takes: The record as it stands. The vitest JUnit recordings of D11, which this part's D3 farm test and D10's later test read, need Node 20 or later and vitest on this machine, the first Open risk that npm-lock-dependency-kind carries; the parent arranges the official Node distribution before this part's Weave row. D6 runs before pyt-septim-farm-trial, which trials D6's changed Python farm path, as the third Open risk says.
Delivers: D3 whole: counter kinds go-json, vstest, pytest and vitest declared in internal/langtable with results format, test-cache and farm-placement facts; gateslot tier validation from the declarations; the gatecli counterKinds registry replacing newCounter's switch, conflictingResultsWord, the pytest --junit-xml= word for every JUnit tier, the pytestCounter assertions and counterVSTest comparisons; farmwire's JUnitResults boolean replaced by the results format by name with ProtocolVersion raised by one; farmcore.RunFacts carrying the declared facts. D11 whole: the vitest counter kind with its --reporter=default --reporter=junit --outputFile.junit= word, --passWithNoTests on narrowed invocations only, counting through junit.go, and recorded vitest JUnit files named in testdata/junit/sources.txt. D6 whole: one farm dependency root and one hub fetch root in lymdirs with per-kind subdirectories, uv-lock's settings setting UV_FIND_LINKS in place of the python row's run_settings, neutral names for the farm wheel dir, DependencySource.Cache and the held-wheels trim item, removal of the old pythonwheels and wheels dirs.
Exports: langtable counter-kind declarations, read by gateslot's tier validation and by gatecli's counterKinds in this part; gatecli counterKinds, called by tierrun.go, farmattempt.go, trx.go and invocationresults.go in this part; the farmwire run message's results format field, set by gatecli farmattempt.go and read by farmserve runner.go and runsession.go in this part; farmcore.RunFacts declared facts, set by gatecli farmroute.go and read by RunBar in this part; lymdirs' farm dependency root and hub fetch root, read by farmserve's uv-lock kind and gatecli's farm fetch in this part; uv-lock's UV_FIND_LINKS settings, called by farmserve language.go's settings builder in this part.

The part changes these packages:

- internal/langtable (about 135 changed lines)
- internal/gateslot (about 80 changed lines)
- internal/gatecli (about 730 changed lines)
- internal/farmcore (about 55 changed lines)
- internal/farmwire (about 25 changed lines)
- internal/farmserve (about 210 changed lines)
- internal/farmlisten (about 25 changed lines)
- internal/lymdirs (about 15 changed lines)

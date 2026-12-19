# driftcli integration tests repeat the engine capture and compare cases

`driftcli-repeats-engine-cases` · Note · enhancement

The integration tests of internal/driftcli repeat the capture and compare cases of the engine. TestRunCapture and TestRunCompare in internal/driftengine now hold those cases, so the driftcli tests are candidates for a cut down to their wiring.
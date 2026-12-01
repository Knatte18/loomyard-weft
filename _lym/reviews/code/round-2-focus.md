---
round: 2
focus:
  - "Farm routing in internal/gatecli/farmroute.go (farmRoute, farmRunRequest): which callers of runTest reach the farm, and can any of them, such as red-first in redfirst.go with its -overlay file, or a hand-passed flag naming a caller-side path, name a file the farm does not have?"
  - "Test doubles in internal/gatecli/farmattempt_test.go and farmroute_test.go, internal/farmlisten/relay_test.go and socket_test.go, and internal/farmserve/runsession_integration_linux_test.go: does any of them stand in for a repository module's state, records, config or output, against PATTERN-test-stand-ins?"
  - "Repository rules across the farm code: is the runner mode word shared by internal/farmserve/runsession.go and cmd/lymfarm declared once (PATTERN-code-conventions), are config keys in internal/gatecli/doc.go named in full (PATTERN-config-key-names), and what log level does each repeat of a refused second farm get in internal/farmlisten/accept.go (PATTERN-child-processes)?"
  - "Run request and relay failure paths: what happens in internal/gatecli/farmattempt.go when the run request exceeds the frame cap, and in internal/farmlisten/socket.go and relay.go when the farm is lost during the tree upload or ends a run with an empty body?"
  - "Commit messages of the review range: does a Loosened-Check trailer with a measured cause cover every assertion or limit widened in a test that exists at the review base, including checkedCallPinnedRawSites in cmd/lym/checkedcall_test.go?"
  - "Coverage of added farm behaviour: would a test fail if the caller's exclude patterns, the runner's CPU watchdog or memory guard settings, the server's cleanup after a lost connection, or the listener's drain before replacement were removed?"
---

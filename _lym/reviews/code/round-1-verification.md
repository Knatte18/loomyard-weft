---
round: 1
entries:
  - key: drift-defer-sandbox-caller-permit-missing
    status: closed
    finding: F1
    reason: "Commit 50492b928: internal/driftcli/amend.go callerBy passes sandboxhub.RunMayWrite only for defer, checkParentCaller reads it after the reach check refuses and names the cause when the permit read fails, amend keeps its path, doc.go and the defer help state the admission, summary.md now describes the permit, and the packages build and vet with no import cycle."
  - key: long-help-hardcodes-config-key-names
    status: closed
    finding: F2
    reason: "internal/sandboxcli/cli.go Long is built with fmt.Sprintf and renders the list key through creelconfig.KeyName(creelconfig.SandboxHubsKey); the literal codex.home and codex.operator_home are gone and the text says launch-prepared homes are refused; the package builds and vets."
---

---
round: 1
entries:
  - key: hub-max-runs-config-category
    status: closed
    finding: F1
    reason: "fb3820a4a classifies HubMaxRunsKey CategoryMachine in internal/dobbyengine/config.go ConfigSpec, so beam gets a machine layer and refuses the key locally, which makes the summary's hub, machine and prime claim true"
---

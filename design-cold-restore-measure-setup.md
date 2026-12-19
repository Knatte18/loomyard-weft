# Measure cold-restore sent bytes in the sandbox hubs

`cold-restore-measure-setup` · Note · user, config

On Neve: measure each sandbox hub's cold-restore sent bytes so the halted run `cold-restore-sent-bytes` can write its table.

The run is halted at Darn-Write; its stop report lists the steps per hub:
`/home/knatte/Code/loomyard-LYMHUB/cold-restore-sent-bytes/_lym/shed/cold-restore-sent-bytes/drive-reports/drive-report-20261219-173606-19f6.md`.

1. The orch writes a `mode: log` measuring policy into the `_tenter/` of `lyt`, `cs` and `sbone`, each with its own events file.
2. The operator approves each one with `lym tenter approve` from a host shell outside every tent.
3. One tented session per hub, with that hub's agent cache emptied, runs the language's restore once.
4. The orch records each hub's events file path with `lym loom decision add cold-restore-sent-bytes` and resumes the run with goto Darn-Write.

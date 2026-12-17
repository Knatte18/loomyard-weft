# lym drift defer on a sandbox hub is still refused to a tented run and to the listing hub orch

`drift-defer-parent-only` · Note · enhancement

Depends on: [`sandbox-verb-broker`](design-sandbox-verb-broker.md)

Found in docs/research/area-trial-sandboxes-round-3.md: the writer and the loomyard orch were both refused `lym drift defer`, so the step waited on a mail chain.

Since f42e5fb54, `drift defer` admits a run session of a hub that lists the run's hub in `creel.sandbox_hubs`, and `lym sandbox` carries it on the host.
Still open:

- A tented run session cannot reach `lym sandbox` until `sandbox-verb-broker` lands.
- The loomyard orch is still refused, since the permit covers run sessions only.

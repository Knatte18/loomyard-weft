# lym drift defer on a sandbox hub is still refused to the listing hub orch

`drift-defer-parent-only` · Note · enhancement

Found in docs/research/area-trial-sandboxes-round-3.md: the writer and the loomyard orch were both refused `lym drift defer`, so the step waited on a mail chain.

Since f42e5fb54, `drift defer` admits a run session of a hub that lists the run's hub in `creel.sandbox_hubs`, and `lym sandbox` carries it on the host.
Since ee6c43ed7, a tented run session reaches `lym sandbox` through the strand broker.

Still open: the loomyard orch is refused, since the permit covers run sessions only, and the broker refuses an orch and a strand of the prime.

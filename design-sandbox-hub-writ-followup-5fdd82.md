# Grant the owning hub's tented runs its sandbox hubs' paths

`sandbox-hub-writ-followup-5fdd82` · Note · enhancement, shuttle, config

With shuttle.tenting on, a run of a hub that lists sandbox hubs in creel.sandbox_hubs gets the new config and board permits only once the hub's `_tenter/` policy grants that run each listed sandbox hub's Bolt checkout and the per-user machine record of hubs that internal/sandboxhub reads. The operator then approves the policy with `lym tenter approve`. The sandbox-hub-writes-from-runs ruling on F3 left this operator-side, because no run agent can edit and approve the policy. Add the grants for the sandboxes loomyard owns, lyt, cs and sbone, or record that tented runs stay without them.

The arbiter of run sandbox-hub-writes-from-runs left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Option (a): `_tenter/` policy and tent grants stay operator-side, as docs/overview.md already says the policy is operator-edited and operator-approved and no lym program writes it; the change lifts no guard there and adds no text.

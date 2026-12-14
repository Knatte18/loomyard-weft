# Deploy by hand and trust Neve release key on each receiving machine

`release-trust-hand-steps` · Note · user, deploy, farm

Depends on: [`release-sign-install`](design-release-sign-install.md)

The operator's hand steps before Neve's first signed deploy, once release-sign-install has landed:

1. Run `lym machine release key` on Neve, so Neve holds the release key that `trust` pins.
2. Deploy lym by hand on each receiving machine, so it runs a build that can verify a signed release.
3. Run `lym machine release trust` on each receiving machine, pinning Neve's release key.
4. Deploy by hand on every machine paired with the farm, so the farm and its hubs run builds that know the signed swap.

Close this note done once a signed deploy from Neve has installed on a receiving machine.

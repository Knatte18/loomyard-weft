# Pin Neve's release key on each receiving machine

`release-trust-hand-steps` · Note · user, deploy, farm

Hand steps before Neve's first signed deploy:

1. On Neve, run `lym machine release key`; it creates Neve's release key and prints its public half.
2. Deploy lym by hand on each receiving machine, so it runs a build that can verify a signed release.
3. On each receiving machine, run `lym machine release trust neve <public-key>` with the public half from step 1.
4. Deploy by hand on every machine paired with the farm, so the farm and its hubs run builds that know the signed swap.

Close this note done once the operator says the steps are taken.

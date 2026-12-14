# Deploy each lym build from Neve to every linked machine

`farm-two-machine-builds` · Task · sketch, farm, gate · starting · Worktree-Create

Decision record: [Sketch](decision-farm-two-machine-builds.md)

## Seen

On 2026-12-14 the hub miqp on OSL46 paired with the farm on Septim, which Neve's hubs already use.
Its first `lym gate test --host farm` ran locally:
the farm connection dropped three times within seconds, and the lease was refused with
`the farm on septim takes no run of this hub: the farm runs lymfarm build 864791131161 and this hub's is build 18e26e08163b`.
Each hub's listener sends the farm its own machine's `lymfarm` when the farm's build id differs (`internal/farmlisten/update.go`),
so two machines whose `lym` builds differ take turns swapping the farm's binary,
and each machine's runs go to the farm only while its build is the one running there.

Today OSL46 takes a new `lym` only when the operator, on OSL46, fetches lym's repository and deploys it by hand, at each deploy.
Once installed, a running `lym` takes the new binary at once.

## Design (operator, 2026-12-14)

- Every machine linked to the others runs the same version of `lym`; the build is the one version, not one build per caller.
- Neve is the one machine that develops `lym`.
  A deploy there also deploys the new build to every linked machine over the SSH links the farm already holds or opens,
  `lym`, `lymfarm` and the plugins alike, as `lymfarm` reaches the farm today.
- A machine on another build takes no work from, and sends none to, a machine on the deployed build until it has updated.
- A linked machine that takes no inbound connection, such as OSL46, holds an SSH link it opened itself, and that link carries both ways:
  the build reaches it over that link.
- A machine not linked to the others goes on as today, updated by hand.

## Open for Discussion

- What an install on the receiving machine replaces, and how it keeps that machine's own config and plugins' local state.
- What a receiving machine checks before it installs, so only a build from an approved machine runs there.

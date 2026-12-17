# A killed own-user farm test leaves a sub-uid tree that breaks lym cleanup

`farm-own-user-test-leftover` · Task · bug, farm, cleanup · draft

Depends on: [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md), [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md), [`lymnet-farm-layer`](design-lymnet-farm-layer.md), [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`peer-start-root-steps`](design-peer-start-root-steps.md), [`peer-service-pairing`](design-peer-service-pairing.md), [`farm-release-swap-back`](design-farm-release-swap-back.md)

## Seen

In run lymnet-farm-layer, two cleanupcli tests failed at the landing gate.
The cleanup verb's temp segment sweeps the shared `/tmp/lym-1000` root,
and it could not remove `/tmp/lym-1000/r24hl/TestAnOwnUserRunnerTakesRunsOverThePeerLink…/010/lym/farm-own-user/stores/neve`,
owned by sub-uid 100000 with mode 0700.
A killed run of that farm test left it, since its `t.Cleanup` never ran.
Until the tree is removed with `unshare --map-auto --map-root-user rm -rf`, every `lym cleanup --apply` on the machine fails on it.

## Idea

The cleanup verb's temp sweep removes a dead run's sub-uid tree itself, through the same user namespace mapping the test used,
or the own-user farm test creates its store so that the user who owns `/tmp/lym-<uid>` can remove it.
Cleanup tests never depend on what other runs left in the shared temp root.

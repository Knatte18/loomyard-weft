---
dispositions:
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
---

# Plan review round 2: fixer report

## Changes

- **F18** (card 2): `hub.newRelay` joins the **Edit:** list and refuses a lease while `BuildDown` is set,
  in `DownReason`'s order.
  `AListenerOfAnotherBuildWithNoReleaseLeavesTheFarmOnItsBuild` also asks for a lease and checks the refusal.
  The unverified fact, that the assertion fails without the refusal, holds by reading the code:
  `provisioned` closes only in `finishProvision`, so without the refusal the lease waits until the context deadline
  and returns no refusal.
- **F19**, store signal (cards 3 and 5, overview): `releaseStore.store` signals each release it stores,
  and `dialer.serveRuns` offers again with the connection's last `ReleaseHeld`.
  The signal needs `releaseStore.watch`, which card 3 creates, since card 4 already uses the store's type
  and card 5 can therefore not edit it.
  The broad test now starts on an unlinked first listener and joins a pin-only listener,
  which pins the key before the first listener restarts holding R0.
  That settles the unverified fact: the receiver connects before the store, through a running server.
- **F19**, second holder and failed store (card 4, overview): a push of the running release closes the connection
  and refuses no run, and a failed migration store refuses runs and closes after `updateRetryAfter`.
- **F20** (card 2): the kit embeds a recording of Claude Code's installed-plugins record,
  `RecordPlugin` copies it and loses its `ref` argument, `Plugin` returns the recording's ref,
  and the tier0 listener test asserts that `PluginInstalled` reads it.
  Both unverified facts: a real record exists on this machine (`~/.claude/plugins/installed_plugins.json`,
  holding a `ly@loomyard` entry at user scope), so the recording can be cut from it.
  The contract test is planned as a tier3 test through `llmkit.Claude`.
  That `claude plugin` installs in a fresh config directory with no login stays unverified, and card 2 says so.
- **F21** (card 8): the outside-the-rule section names the farm that holds no release and the farm of an earlier build.

`lym loom validate-plan` passes after the finding fixes and the self-check fixes, with informational findings only.

## Self-check

- fix-consistency, LOW, card 4's "not above the running one" test row met the new close rule: fixed
  (the row's serial is now below the running one).
- fix-consistency, LOW, the overview's frame-order decision missed the push that stores nothing: fixed.
- fix-consistency, LOW, card 8's `docs/gate-farm.md` bullet named no exception to the swap rule: fixed.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings

---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed memory of serial and build, set on any staging error, was not made. A copy or unpack that fails on the farm machine (a full disk) would then block a good release until another release or a restart, and a share rewritten with the same release after its lym was damaged would stay skipped. Instead the server remembers the share's signature file, only for a failure that is the release's own, so a rewrite of the share is taken and a farm-machine failure is retried."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed sentence says a deploy without the key shares nothing, since its lym matches no held release. Share compares only the installed lym's hash with the held manifest, so a keyless deploy that builds an identical lym is shared. The doc says the deploy signs no release, and its lym is shared only when it matches a release the machine already holds."
---

## Changes

- F1, `lymnet/lymrelease/share.go`: `writeShare` takes the manifest's `LymSHA256` and checks the copied lym against it before it writes the manifest and signature.
  A mismatch returns an error and leaves the share with no signature.
  No test added: the defect is a rename between two steps of one call, which no test can place there.
- F2, `lymnet/farmserve/sharedrelease.go`, `update.go` (fixed differently): `takeShared` skips a share whose signature file is the one of a release that failed its check.
  A failure carrying a system call's error is retried, and so is a refused unpack directory.
  `lymnet/farmserve/doc.go` states the skip.
  `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease` gained assertions on the mismatched-lym row.
  Red-checked at tier1 with the signature no longer remembered:
  the row failed with `takeShared() = true before the share was written anew` and `takeShared() = false once the share was written anew`.
  The unpack-directory branch has no test.
- F3, `pattern/PATTERN-daemon-wakeups.md`: added the farm user's read of the release share to the unbounded waits.
- F4, `docs/gate-farm.md` (fixed differently): names a production deploy on a machine that holds the release key, and what a keyless deploy shares.

## Self-check

- fix-code-correctness, LOW: a refused unpack directory with no system call's error marked the release unfit. Fixed with `takeShared` asking for the directory before it stages.
- fix-code-consistency, LOW: the package doc of `lymnet/farmserve` omitted the skip. Fixed as proposed.
- fix-proposal, LOW: the F4 sentence on keyless deploys was stated too absolutely. Fixed as proposed by the fork.

## Disputed

## Deferred

## Handed to the parent

## Rulings

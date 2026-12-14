```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach review of the farm release-swap plan, tracing each guard, refusal and branch the cards add.

**Findings**

1. **BLOCKING — Card 4, D5's old-frames migration store: the guarded branch has no receiver for the plugin tar.**
   The branch is "a verified release whose `LymSHA256` equals the farm's build id": "the push's plugin tar is still received and checked, and `releaseStore.store` stores the release". No `updater.begin` runs there, so no `incomingUpdate` exists.
   The card's only plugin receiver is `plan:internal/farmserve#updater.receivePlugin`, declared `func (u *updater) receivePlugin(p *incomingUpdate, body []byte)`; its `FrameReleasePushChunk` routing has no `p` to pass, and the `UpdateChunk` frames that follow fall to `connection.control`'s `if c.incoming != nil` (internal/farmserve/connection.go:141).
   No step defines what triggers `store`, or when, in this branch. The migrated farm then never stores the release, and its Hello keeps naming running serial 0.
   Card 2 step 3 pushes again at every connection (the held serial is above 0), and card 4 closes each such connection, so the old-frames migration (D5's constraint) loops instead of ending with the farm holding the release.
   Card 5's broad test starts the farm on the plain build, not R1, so it never takes this branch.

2. **MEDIUM — Card 6, D4's "start script whose probe of the installed release fails … with no previous server records the failed release's build and serial as refused, drops it": the record is unreachable in the common case.**
   In the `unrecorded` path, only "the binary it is about to run (the fetched hub build once its probe passes)" runs `refuse-release`.
   Every hub that holds the release has pairing `sha256` equal to the release's `lym` — the signer's hub, and every receiver after its D6 install.
   For such a hub today's first block is skipped (`[ "$installed" != "$sha256" ]`, internal/gatecli/pair.go:752), and the tail fetch (pair.go:779) fetches the same failing build, whose probe fails too, so no binary ever runs `refuse-release`.
   The failed release is never recorded or dropped, so the card's new stop ("update record names the pairing's build as refused") is never reached for it, and each start refetches and probes the same build.
   The guarded state occurs only from a hub whose build differs from the failed release.

3. **LOW — Card 6, release branch: a previous server that exists but fails its own probe is not routed.**
   The card covers "an executable previous server whose probe passes" and "no previous server to fall back to"; an existing `lymfarm.previous` that fails its probe matches neither.
   It falls into today's logic without `unrecorded`, so the failed installed release is never recorded as refused (against D4).

4. **LOW — Card 4, `takeReleasePush` refusal "the farm holds no pin": the guarded state cannot occur from a real listener.**
   Card 2 pushes only from a linked machine (`heldRelease` reports false when unlinked), only after `ReleaseHeld` with its non-empty key, and card 3's `take` pins that key synchronously on the same frame-reading goroutine before the push frame is read.
   It occurs only when `WritePin` fails. The planned tier0 row reaches it only through a fake end that skips `ReleaseHeld`.

5. **LOW — Card 3, `repin`: "a repin with an empty or unparsable key is logged and ignored" guards a state no real entry point produces.**
   Card 2 step 1 and card 7's `hub.repin` send a `Repin` only "when the machine is linked", with `lymrelease.EncodeKey` of the trusted key.

**Per guard**

| Card | Guard | Reachable |
|---|---|---|
| 2 | `hub.update` old-farm push of the release's `lym` | yes |
| 2 | old-farm `BuildDown` with no release | yes |
| 2 | `report` steps 1–6 (repin mark, `ReleaseHeld`, push conditions, refused serial, other pin, `BuildDown` cases) | yes |
| 3 | `take` pin write | yes |
| 3 | `take` other-key refusal | yes (two listeners racing for an unpinned farm) |
| 3 | `repin` same key | yes |
| 3 | `repin` other key | yes |
| 3 | `repin` empty or unparsable key | no (finding 5) |
| 3 | `restorePrevious` refuse-before-previous | yes (card 4 stores the release before the restart) |
| 3 | `connected` keep or remove | yes |
| 3 | `RefuseStoredRelease` write failure | yes (I/O) |
| 4 | `requestUpdate` refusal | yes (hub on a build before this change) |
| 4 | push: no pin | no (finding 4) |
| 4 | push: bad signature, other platform | yes (race or test) |
| 4 | push: serial not above running and pending | yes |
| 4 | push: refused build or serial | yes |
| 4 | migration store | state reachable, store unreachable (finding 1) |
| 4 | plugin not whole at the last `lym` chunk, or tree-hash mismatch | yes (faulty sender only) |
| 4 | `swap` keep-previous rule | yes |
| 4 | probe-fail record | yes |
| 5 | offer skip on a differing key | yes |
| 5 | offer none while the farm runs no release | yes |
| 5 | fetch of another serial dropped | yes |
| 6 | release branch pass | yes |
| 6 | release branch machine stop | yes |
| 6 | release branch previous fallback | yes |
| 6 | refuse-mode write failure stop | yes |
| 6 | `unrecorded` path | only when the hub's build differs (finding 2) |
| 6 | refused-build stop | yes, but not after finding 2's case |
| 7 | CLI tent refusal under `--repin` | yes |
| 7 | socket tented-peer refusal | yes |
| 7 | `hub.repin` with or without a held farm | yes |

Tool calls: none beyond the parent's context.

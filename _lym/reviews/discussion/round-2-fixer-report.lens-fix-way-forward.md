```yaml
lens: fix-way-forward
outcome: reported
```

I checked the ways forward that the fix added to `_lym/discussion/decision-record.md`, the fix-way-forward lens.

**MEDIUM: a receiver whose static `lym` fails the new parse probe has no way forward.**
- Changed text: the D6 step 1 probe ("parses a small Go source the binary carries through quarry's tree-sitter grammars … leaves the old `lym` in place"). Also the new Open risks line ("so a receiver where it fails keeps its old `lym` (D2)").
- Problem: the fix adds this failure path but never says what the operator of that receiver can do next.
- Evidence:
  - D6 records the serial as refused only "until the pin changes or a higher serial arrives". Every later release is built the same way (D2), so each one fails the probe again.
  - D5 says a hub on another build gets no farm runs ("the farm is down for that hub … the gate call runs on its own machine"). So that machine's gate runs stay local for good.
  - D6's failed-probe sentence makes the down reason "name the cause" and names no next step.
  - The Open risks line calls "keeps its old `lym`" a safe end state. It leaves out that the machine is then shut out of the farm, and it names no remedy. A remedy would be, for example, deploying by hand and removing the pin, or a dynamic build for that machine.

**LOW: the tier 1 test's receiver must not hold a release key.**
- Changed text: the D6 install condition ("the machine holds no release key, since a key-holding machine is the signer and never installs an offered release").
- Problem: the tier 1 acceptance criterion still has "a second listener with the pin" install the release. With the new condition, that row only works if the second listener's machine holds no release key. The criterion does not say so.
- Evidence: if the test builds both listeners over one per-user credential directory, the receiver holds the test key and refuses to install. The row then fails, and the criterion does not say what setup it needs.

The other new ways forward hold:
- **D1 pair-then-deploy:** the key-holding machine's listener still records the Hello serials.
- **D3 cache directory missing (F3):** the machine then holds no verified release of that serial, so D4 offers it again and step 2 mirrors the plugin back.
- **D4 fallback that cannot write the record:** freeing the install directory and starting again can be done.
- **D4 failed installed release with no previous server:** the farm bootstraps a build; the listener pushes the release again, and the swapped start records it as refused.
- **`--repin` refused in a tent:** `hubgeom.RefuseHubDaemonInTent` names its own way forward.
- **Same-key repin doing nothing:** a refused build can still be cleared through "deploy a new lym and lymfarm".

I created no throwaway repository.

Tool calls:
- One grep of `internal/farmserve/update.go` for `refusedWayForward` and of `internal/hubgeom/hubdaemontent.go` for `RefuseHubDaemonInTent`. It checked whether a same-key repin, or a repin refused in a tent, still leaves a way forward. Neither text was in my context.

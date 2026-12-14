```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the F3 fix changed (`refuseTentedInject`, `takesTentedMail`, `postAsMailWayForward`, the new `refuseTentedReceiver` signature, the `inject` call site and the `TestStore_TentedSenderMail` rows).

no findings

- A text inject from `ly:orch-2` into an untented `ly:orch` is refused with the `lym creel post ly:orch "<text>"` way forward. That post passes `refuseTentedMail`, so the advice can be followed.
- Command injects and text injects into non-orch strands keep the relaunch wording. A tented receiver returns nil before `wayForward` is called.
- Both callers of the changed signature, `refuseTentedMail` and `refuseTentedInject`, pass the right function.
- The changed row failed with the branch disabled. The restore left only `PATTERN.md` differing, as the `git diff` before the F4 commit showed.

Tool calls: none.

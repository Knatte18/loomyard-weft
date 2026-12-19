```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every way forward the F11 fix added to D9 and its criterion can be carried out from the state it names, and leads to progress.

No findings.

- **Release steps:** each sets a one-minute `ReexecLockWait`. If the release lands, the lock wait returns within 10 ms of it. If the release never lands, the wait ends after a minute, `Run` returns `ErrDobbyRunning` and the step fails. Either way the step ends and does not hang. A start misread as fresh still returns at the fresh-start wait, which is below the 100 ms hold. The step then sees a refusal, as D9 states.
- **Rewrite step:** it holds the lock throughout through `holdLoopLock`, so `Run` waits out its wait of at most 500 ms. The rewrite at about 100 ms lands inside that wait, so the stated failure, a rewrite that lands after the wait, can occur only when a stall takes up the slack D9 names. The step's assertions stay as they were: no notice, and the rewrite landed before `Run` returned.
- **D9 criterion:** each new clause can be checked by reading the tests. One is a cap of 500 ms on a wait the step waits out; the other is a cap of a minute on a step that expects the lock taken. The fresh refusal step and the held-lock refusal steps fall under neither clause and keep their short waits.
- **Support-log line 63:** it states a rejected alternative and introduces no step.

Tool calls beyond context: none.

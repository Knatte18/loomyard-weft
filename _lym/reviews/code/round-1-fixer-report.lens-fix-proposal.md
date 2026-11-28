```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens — challenge F1's proposed test row (`GoneHomeIsForgottenWithNoLandedDesktop`).

no findings

- **Expected value:** with `homeGone` true and `landed` empty, `updatePlaces` clears `Home` and `OrderKey` before the `Landed` branch and keeps `LastDesktop`. It then settles the entry, so `{last: "d9", settled: true}` matches the code and the function's doc comment.
- **Defect detection:** if the clear moved back inside the `Landed` branch, the entry would keep `home: d9, key: 2` and the row would fail.
- **Effect elsewhere:** the row uses only existing table fields and changes no other row.

Tool calls: none.

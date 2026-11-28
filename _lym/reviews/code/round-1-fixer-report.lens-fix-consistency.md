```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 change set, a new `GoneHomeIsForgottenWithNoLandedDesktop` row in `internal/kwinplace/places_test.go`.

no findings

- The row's expectation (`home` "", key 0, `last` "d9", settled) agrees with the `updatePlaces` doc comment and the clear-before-`Landed` order in `places.go`.
- It does not contradict `EmptyLandedDesktopSettlesAndKeepsThePlace`, which has `homeGone` false.
- Its name and layout follow the sibling rows.
- The change is test-only, so no production text or twin needed changing.

Tool calls made: none.

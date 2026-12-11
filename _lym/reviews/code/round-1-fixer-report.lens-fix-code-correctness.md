```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the F1, F2 and F4 fixes.

**Findings**

- **LOW**: `releaseUnparkedRaddleParts` / `writeRaddleStore`, the `HeldForBeam` gate. A beam-shape `store.json` written before this change has no `held_for_beam`, so it decodes as false.
  - Concrete case: a run filed by the earlier binary is halted at "make the project a beam", the binary is upgraded, and a park over a part is lifted. The part has no release stamp and is listed in `Filed`, so it is released before its beam exists.
  - `finish` does not rewrite the store on resume, because `filed` is true and `stageAndFile` is skipped.
  - The window exists only for runs in flight at the upgrade.

I traced these and found no fault:

- **Released-stamp guard:** parts filed draft carry no stamp. Parts released at filing or by `ReleaseRaddleParts` carry one.
- **Beam gate:** step 4's `beam create` sets `Task.Beam` before `ReleaseParts` runs. A part parked at that point is released by the later lift.
- **Store readers:** the new field breaks none of those in context, since decoding ignores unknown or absent keys. The replay's set-aside check reads only `Filed`.
- **Tests:** both new assertions failed with their guards removed. The positive beam branch would also fail if the gate always skipped.
- **F4:** the substring the `loomshed` test asserts is still in the notice.

Tool calls: none. No throwaway repository created.

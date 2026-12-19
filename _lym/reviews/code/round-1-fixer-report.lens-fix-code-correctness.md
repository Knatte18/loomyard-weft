```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the code correctness of the fix's changes (the three `writeExecutable` swaps, the new `TestMergeUsage` row, and the behaviour the edited prose states): no findings.

- **Stub writers:** the `date`, `turnhook` and `lym` stubs keep the same paths, contents and 0o755 mode. `writeExecutable`'s `MkdirAll` does nothing on the existing directories, and a failed write still ends the test through `t.Fatalf`. Nothing forks while it holds the read lock.
- **New row:** with a stored `five_hour` reset of 150 and a `ReadAt` of 150, the window is dropped, and `seven_day` becomes the reading's 30% figure. With `>=` in `mergeUsage` the row failed in the parent's red-check, and the comparison is restored.
- **Prose claims:** the summary's account of a dropped window matches the code. `fitRefusal` and `refusalUntil` skip a lacking window, and `fallbackCapHolds` returns true for an unrated account with no `five_hour` reading.

No further tool calls and no throwaway repositories.

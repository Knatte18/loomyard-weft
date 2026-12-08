```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I traced each critical behaviour the diff adds or keeps to the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. **An offer waits out the quiet window before it is mailed.** Pinned by `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` (`internal/autonomyengine/release_test.go:119-124,173`). Without the wait, `draft`, `blocked` and `lone` would all be offered at 10:00, and `want` would differ.
2. **A write within the window starts the wait again.** Pinned by the same test (`release_test.go:121-124`). If the write did not restart it, `draft` would be due at 10:10 together with `blocked` and `lone`, and `want[0]` would not match.
3. **Every offer due at one tick goes out in one item.** Pinned by the same test: `{"blocked","lone"}` and `{"draft","slow"}` (`release_test.go:173`).
4. **The forward line names the slug for one draft and none for several.** Pinned by the same test (`release_test.go:177`).
5. **A batched offer carries the orch verdict.** Pinned by the same test (`release_test.go:180-184`).
6. **An offer that was mailed is recorded, so it is not mailed again.** Pinned by the same test. The tick at 10:15 would start `blocked` and `lone` waiting again, and they would join the 10:26 batch, so `want` would differ (`release_test.go:125-126`).
7. **Pending state survives across ticks.** Pinned by the same test, since each tick reads the relay record from disk.
8. **A project waits until its own level reads full.** Pinned by the same test (`release_test.go:130-137`). Offered early, `proj` would join the 10:26 batch.
9. **An unchanged draft that stops qualifying for a tick is not offered again when it returns.** None; see finding 1.
10. **A draft released while the plan was made is left out at mail time.** None in practice; see finding 2.
11. **A failed send keeps the pending entry and its `Since`, so the next tick retries with no new wait.** None. This is no finding: the base had no test of a failed send either, and a broken retry loses no data or record.
12. **A pending entry stays through a failed level read, and is dropped once the draft is gone.** None. This is no finding: a broken case only delays an offer or leaves an extra record entry; it is not critical.

**Findings**

1. **MEDIUM, design — `internal/autonomyengine/release_test.go:138-142`**
   - **Summary:** the level-flap step no longer checks what its comment says.
   - **Detail:** the comment says "An unchanged draft that stops qualifying for a tick is not offered again when it returns". `lone` returns at the tick at 10:29, and the test reads the orch's mail with no later tick. Suppose a regression dropped `lone`'s `Offered` entry while it was unplanned. On return it would start a fresh wait, `Since` 10:29, and only be offered 10 minutes later. So the test passes under the very failure it claims to rule out. At the base, the re-offer was immediate and the test caught it.
   - **Evidence:** `release_test.go:139-142` against `release.go:236-243`.
   - **Fix:** after the return, tick once at `now.Add(window)` and keep `want` unchanged.
   - No `Loosened-Check:` trailer covers this.
2. **MEDIUM, design — `internal/autonomyengine/module_quiet_test.go:53-56`**
   - **Summary:** the guard against offering a released draft no longer catches a broken mail-time recheck.
   - **Detail:** the assertion matches only the prefix `"[autonomy] draft-offer "`, with a trailing space. In this test `lone` and `proj` fall due at the same tick. If the recheck in `offer` (`release.go:298-303`) broke, both would go out as one batched offer. Its line reads `"[autonomy] draft-offer: <path>"`, which the prefix does not match, so the test passes.
   - **Evidence:** `module_quiet_test.go:54`, and `forwardLine` with an empty slug at `module.go:199-200`.
   - **Fix:** match on the prefix `"[autonomy] draft-offer"`, or check that the line is not prefixed by the kind.

No narrow tests were added; the diff reshapes the existing tests. The `offeredIn` helper lives in a test file, and its expected values are literals, so the test is not tautological.

I created no throwaway repositories.

Tool calls:
- grep of the autonomy and beamcli test files for draft-offer and pending-offer references, to learn whether any other test covers a failed send or the mail-time recheck; the manifest had read only the two test files the diff touches.

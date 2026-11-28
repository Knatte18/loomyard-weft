```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions** (the board entry under `## Goal`; the record has no `Added after Discussion` entries)
- G1: verify the case, a window whose home desktop no longer exists being placed elsewhere but keeping the old home. Built by C1 and C4.
- G2: when the case holds, the placement records the desktop it used as the new home, or states why the old home is kept. Built by C1, with the caveat in finding 1.

**Changes**
- C1, `internal/kwinplace/places.go:230-237`: clears `Home`/`OrderKey` on `HomeGone` before the rehome condition, and drops `|| update.HomeGone` from that condition. Traces to G2.
  - The case did hold, but only under a fallback anchor. With a parent anchor the base code already rehomed on the landed desktop, as the existing row `GoneHomeIsReplaced` at `places_test.go:118-122` shows.
- C2, `internal/kwinplace/doc.go:27-28`: two new package-doc sentences. Forced by C1, since the package doc states the home rules.
- C3, `internal/kwinplace/places.go:204-205`: two new sentences in the `updatePlaces` doc comment. Forced by C1.
- C4, `internal/kwinplace/places_test.go:123-129`: the row `GoneHomeIsForgottenUnderAFallbackAnchor`. It pins the verification for G1 and is the test C1 needs.

No change lacks a decision, and every decision is built by at least one change.

**Findings**

1. severity: LOW, class: decision, location: `internal/kwinplace/places.go:230-237`
   - Summary: under a fallback anchor the diff takes neither outcome G2 allows. It does not record the stand-in desktop as the new home, and it does not keep the old home with a stated reason. Instead it forgets the home, a third outcome.
   - The reason is stated only in `_lym/landing/summary.md:16-18`: a stand-in desktop is a guess, and the planner never makes it a home (`planner.go:195`, `Homeless`). That reasoning is consistent with how the package already treats stand-in anchors, so this is the nearest reading of G2's intent. Whether the third outcome is acceptable is the parent's call.
   - Evidence: `_lym/discussion/decision-record.md:11`; `places.go:230-237`; `places_test.go:128`.

Tool calls: none. Every file this lens needed was already in my inherited context.

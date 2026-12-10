---
round: 4
focus:
  - "In decision-record.md, D6 near line 175 says pre-Parallel setup and per-binary template builds fall outside the bounds. Check whether D6 and D1 now say which costs land on a test's --- PASS line. Go adds the time before t.Parallel to the test's duration (go1.26.8 src/testing/testing.go, func (t *T) Parallel). internal/hubforge/template.go templateFor builds a registration's template inside its first caller. Settle whether D1's 6 s per-flow bound and its split remedy hold a flow whose own registration's build lands on its line. Also check whether the record leaves the build time of any registration unmeasured where the design rests on it."
---

The round-3 review's only open question is whether D1's and D6's timing bounds count template builds and pre-Parallel setup correctly.

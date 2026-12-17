```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the decision record.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries. The entry's Seen, Cause, Workaround and Related paragraphs describe the defect. The one point that asks for something is:
- **G1, the Expected line:** the check's time does not grow with the number of loose objects in a guarded store, or the capture's start window does not count the check's time.

**Per change:**
1. **Batched walk in `probeScript`** (`internal/tenting/writeprobe.go`, `walk` and `beneath`; the diff's lines 374–397). `find` now sorts entries into the four mode groups (`w`, `wx`, `w`, `x`, plus none), and each batch does one `chmod` each way. It no longer calls `opens` once per entry. This builds G1's first alternative. Each entry still costs one open, and `find` still visits every entry. That residual cost is what any walk beneath a directory has. The Cause paragraph blames the per-entry processes, and those are gone. It traces to G1.
2. **`probeScript` moved from `tenting.go` into the new `writeprobe.go`** (the diff's lines 167–289 removed, 306–445 added). The summary says `tenting.go` sat at 998 lines and the longer script would have broken the 1000-line cap. That cap is `PATTERN-file-length`. Forced by change 1.
3. **`probeScript` doc comment** (`writeprobe.go`; the diff's lines 327–340). It rewrites the cost and restore wording for batches. Forced by change 1, because the old "every other entry costs one open … and no new process" text went stale.
4. **`Confinement.Check` doc comment** (`internal/tenting/tenting.go:721-724`). The restore wording now covers a batch, and a line states the per-entry cost. Forced by change 1, because the old restore sentence described one path.
5. **New test `TestConfinement_CheckStartsNoProcessPerReadOnlyEntry`** (`internal/tenting/probe_test.go`; the diff's lines 89–158). It pins that the process count does not grow with the entry count. Forced by change 1, as the test of the new behaviour.
6. **`makeDeepDir` pulled out as a helper, and the `probe_test.go` file header rewritten** (the diff's lines 5–12, 51–56, 64–87). The new test reuses the deep-directory builder, and the header names the new test's subject. Forced by change 5.

**Per decision:**
- **G1:** built by change 1, with changes 2–6 as its forced edits. The second alternative, not counting the check in the capture's start window, was not taken. G1 asks for either alternative, so leaving it out is no gap.

**Findings:** none. Every change traces to G1 or is forced by a change that does, and G1 is built. No commit carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none.

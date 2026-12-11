---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: LOW
    class: consistency
    location: internal/dobbyengine/tenterpolicy.go#watchTenterPolicy
    summary: "The arbiter's ruling arbiter-r1-69c39d keeps the silent first-read baseline and asks for one sentence in watchTenterPolicy's doc comment and one in the tenter policy watch section of internal/dobbyengine/doc.go, saying a change made before a machine's first read shows only at the next launch's or restart's refusal. Neither site carries it. The code does what the ruling keeps: the first read records the digest and posts nothing."
    fix: "In internal/dobbyengine/tenterpolicy.go, in watchTenterPolicy's doc comment, add a new line right after `// The first read records the digest and posts nothing, since it has nothing to differ from.` reading `// A change made before a machine's first read shows only at the next launch's or restart's refusal.` In internal/dobbyengine/doc.go, in the tenter policy watch section, add a new line right after `//     The first read records its digest and posts nothing, and a failed post records nothing, so the next read posts again.` reading `//     A change made before a machine's first read shows only at the next launch's or restart's refusal.` (same five-space continuation indent). Change no code and no test."
prior:
  - id: F1
    status: resolved
    answer: "TestSpawnDetachedPush_StartsNoPusherInsideATent now sits alone in the new internal/fabricengine/spawn_test.go (package fabricengine_test, tier0, with a file comment naming what it pins and only the imports it uses). broadsync_test.go has no net change against the base, and `lym loom lint-tiers --base 6ee09880622104bda7cfb2b2cbec266ae4425a7f` answers ok."
  - id: F2
    status: resolved
    answer: "PolicyFingerprint resolves configDir with filepath.EvalSymlinks, keeps fs.ErrNotExist as the empty digest, walks the resolved root and takes rel against it. An inner link to a directory fails with an error naming the link and a way forward instead of a bare EISDIR. The doc comment states all three link cases, and TestPolicyFingerprint's ALinkToTheConfigDirectoryIsFollowed row pins the linked root against the base digest."
  - id: F3
    status: open
    answer: "The arbiter ruled option (a), and the ruling's two sentences are still missing; carried as F1."
  - id: F4
    status: resolved
    answer: "hubTenterPolicy's ChangeLine, internal/beamcli/doc.go and the file comment of internal/dobbyengine/tenterpolicy.go now speak of a change of the policy's content and of a refusal unless this machine already approved that content. None of them claims a pull made the change or that a refusal is certain."
  - id: F5
    status: resolved
    answer: "docs/overview.md now names the watch in the internal/dobbyengine/ tree entry, in the shuttle.tenting paragraph and among the prime-only dobby duties of the beam section."
---

### [LOW] The ruled first-read sentence is missing from the watch's doc comment and the package doc

**Location:** internal/dobbyengine/tenterpolicy.go#watchTenterPolicy, and the tenter policy watch section of internal/dobbyengine/doc.go

**Issue:** The record's `## Rulings` entry `arbiter-r1-69c39d` settles prior F3 as option (a).
It keeps the silent first-read baseline and asks for one sentence at each of two sites, saying a change made before a machine's first read shows only at the next launch's or restart's refusal.
The code matches the ruling: `watchTenterPolicy` posts only when `seen != ""`, and `TestWatchTenterPolicy`'s `TheFirstReadRecordsWithoutAPost` row pins that.
Both doc sites say the first read posts nothing, but neither carries the ruled sentence.
So a reader of either site does not learn that such a change goes untold until a launch is refused.
No commit in the range addresses F3.

## Focus departures

None. Each focus entry was driven:

- Tier files in internal/fabricengine: the only test file the net diff adds there is spawn_test.go, whose one test names tier0. broadsync_test.go has no net change, its header and imports are as at the base, and `lym loom lint-tiers` answers ok.
- PolicyFingerprint: a linked root is followed and gives the same digest as the real root, because rel is taken against the resolved root. An inner link to a directory fails with a named error, not EISDIR. A missing directory, including a link to a missing target, gives the empty digest. The doc comment describes how links are handled, and the test covers the linked root.
- watchTenterPolicy first read: the code does not post on the first read, as the arbiter's ruling keeps. The doc comment, doc.go and the test row agree with that. The ruled sentence is missing, which F1 above carries.
- Change notice wording: none of the three sites claims a pull made the change or that the next launch is sure to be refused.
- docs/overview.md: all three places now mention the watch.

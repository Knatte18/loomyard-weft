---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "A post opening with an operator wait takes the slug its text names whether or not the board holds the recorded slug, not only when it does not; the rename resolution that follows needs the name from the text in both cases."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed handle fallback was not kept: a removed entry's handle is given out again (internal/boardengine/handles.go, assignHandles), so it files a removed entry's events and waits under an unrelated entry. An old slug is followed to the new one only through the span's recorded `renamed X to Y` board write, which also resolves slug-only posts made before the rename."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

## Changes

- `29a229791` (F1-F5):
  - F1: `internal/slackengine/severemention.go` declares the operator post marker and the wait phrases, and builds `SevereHaltPrefix` from them with the same value. The digest uses them, and its import allowlist names `slackengine`.
  - F2: `operatorWait` also returns the slug the post names, with a trailing colon trimmed.
  - F3: first fixed by the proposed handle fallback, then replaced in `c6a5e7ed0`.
  - F4: an off-board group with no handle takes the first later one.
  - F5: `BoardTasks` returns an error for a board that does not parse. The read of the board file moved into `boardFileAt`, which the history walk shares and which keeps its tolerance.
  - F1 and F2 unverified facts, read on branch `hub-event-writers`: `internal/creelengine/slackpost.go` keeps its own `operatorMarker` and `slackKindPhrases`, which this branch cannot reach, and its `openingSlug` returns the word with its colon.
- `28f01bd41` (F6): `joinLines` replaces each run of line breaks in every What and Why the digest markdown prints.
- `7dbe52132` (F7): the report module line in `docs/overview.md` names the digest report, its usage form and one sentence on it.
- `c6a5e7ed0` (self-check): `slugsAfterRenames` replaces the handle fallback. `boardengine.RenameInWriteText` reads the rename from a board write's event text, and the writer of that text shares its constants. The doc comments describe the new resolution.
- `82b2155c0` (self-check): `slackcli` and `dobbyengine` use the `slackengine` marker and severe-halt phrase, and the two file headers name what they now hold. Its message carries the `Loosened-Check` lines for both widened import allowlists, the `reportengine` one from `29a229791` included.

- `e4fc8c230` (gate repair): the file headers of `internal/reportengine/seam_enforcement_test.go` and `internal/slackengine/severemention.go` wrap at sentence boundaries, with every line under the limit. Comments only.

Gate: `lym gate test` over `reportengine`, `reportcli`, `slackengine`, `slackcli`, `boardengine` and `dobbyengine` passed at tier0 on the tree at `82b2155c0`. After the comment repair, the run over `reportengine` and `slackengine` passed at tier0.

Red checks, all on `TestComputeDigest` at tier 0, each reported as failed with its break and restored afterwards:

- Not taking the slug from the post's text (F2).
- Not applying the proposed handle fallback (F3, before its replacement).
- Not backfilling an off-board group's handle (F4).
- Not borrowing a handle for a slug-only event (F3, before its replacement).
- Not recording a rename (self-check).
- Linking by handle again, which the removed entry whose handle another entry holds catches (self-check).

F5 and F6 add no test: neither finding is a coverage gap.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (doc comments describe only part of the slug resolution): fixed, rewritten with the replacement in `c6a5e7ed0`.
- fix-consistency, LOW (`slackcli` and `dobbyengine` keep their own marker literals): fixed in `82b2155c0`.
- fix-consistency, LOW (two file headers no longer cover the change): fixed in `82b2155c0`.
- fix-proposal, BLOCKING (reused handles file a removed entry's events under another entry): fixed differently from the lens's second option; the rename record is followed and no handle links two slugs (`c6a5e7ed0`).
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.

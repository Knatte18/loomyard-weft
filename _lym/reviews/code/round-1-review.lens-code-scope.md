```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Per change**

- **C1** (`contracts/orchrole/role-autonomy.md:149` and `:151`, Triage of bug notes): the orch proposes no bundle and waits for no approval, and every other task, such as motif or project work, stays the operator's call. Traces to G1, G5 and G7.
- **C2** (`role-autonomy.md:168`): after each release the orch posts `[operator] released &lt;slug&gt;:`. Traces to G3.
- **C3** (`role-autonomy.md:231`, Reaching Slack): the released line joins the notices posted to Slack. Forced by C2.
- **C4** (`internal/creelengine/slackpost.go:23` and the `Released` row in `slackpost_test.go`): `released` joins the kind phrases, so the Slack post's event record reads the new line's slug. Forced by C2; without it the new line records no slug.
- **C5** (`internal/heddleengine/board-policy.md:33-37`): the exception now says "by package", "with no proposal and no approval", and that each release is reported afterwards. The go-ahead rule is limited to "Outside that exception". Traces to G2, G3 and G4.
- **C6** (`internal/dobbyengine/triage.go:222` and `:238`): the triage line now asks the orch to bundle into darn tasks, release, then report, and the doc comment is updated. Traces to G6.
- **C7** (`internal/dobbyengine/doc.go:560-561` and `docs/overview.md:929`): both describe the triage line's new ask. Forced by C6.
- **C8** (both darn make-change fragments, Step 4): `--host local`, or one `--host` value on every run whose times are compared. Traces to G8.
- **C9** (`internal/darnengine/spec_test.go`, `measureOneHost` and its two row assertions): forced by C8, as its test. Whether that test is economical belongs to the tests lens.

**Per goal point** (decision record `## Goal`; the record has no `Added after Discussion` entries)

- **G1**, under full the orch triages, promotes and releases bug notes as darn tasks itself: C1. The promote and release steps already stood in the triage rules at the base.
- **G2**, bundling by package as the board policy says: C5. The role's "the package its fix touches" grouping already stood.
- **G3**, the orch reports what it released afterwards: C2, C3, C4 and C5.
- **G4**, the board policy says so: C5.
- **G5**, the orch's full-autonomy role says so: C1 and C2.
- **G6**, the dobby's triage notice under full asks for a release, not a proposal: C6, with C7.
- **G7**, larger calls stay with the operator: C1 says it for motif and project work. Design choices and severe halts are covered by existing role text: the triage rule that a note needing more than darn `light` or `solid` stays a note, and the severe-halt section. The diff leaves both untouched and nothing in it widens them.
- **G8**, timed gate calls pin `--host local` or one host: C8.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change building it or base text that still holds. The range's commits carry no `Pattern-Departure:` trailer, and none is needed.

**Tool calls:** none. My inherited context held everything this lens needed. I created no throwaway repositories.

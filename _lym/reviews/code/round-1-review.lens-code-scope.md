```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points, and each goal point back to the changes (lens code-scope).

**Per change**

| Change | Traces to |
|---|---|
| `docs/security.md`, title and intro (lines 1-7) | The page (G1-G4): it frames the four sections |
| `docs/security.md`, "What lym defends against" | G1 |
| `docs/security.md`, "What it does not defend against" | G2. The bullets on hostile dependencies, compromised providers and other processes of the user go beyond the entry's named example but fit the section's purpose. |
| `docs/security.md`, "Accepted risks" | G3 |
| `docs/security.md`, "Open risks" | G4 |
| `PATTERN.md`, link in `PATTERN-network-module` | G7 |
| `docs/research/cherny-workflow-study.md`, `status` and `outcome` | G8 |
| `docs/research/README.md`, outcome line | Forced by the G8 change (`pattern/PATTERN-research-preamble.md`: report and index entry change together) |

No change is untraced.

**Per decision**

The record has no `Added after Discussion` entries.

| Goal point | Built by |
|---|---|
| G1: what lym defends against, each naming code or a PATTERN entry | Section 1. Every bullet names a source. |
| G2: what it does not defend against, with `60beb0e38` and `internal/shellguard/doc.go` | Section 2. Both are named. |
| G3: accepted risks only with a recorded source | Section 3. Its source is `goal-driven-projects`, whose design is headed as decided by the operator and says "Agents and what they build run with the user's own rights for now." |
| G4: every other risk found stands as open | Section 4, in part: see findings 1 and 2 |
| G5: read the code for each claim | No hunk of its own; claim accuracy is outside this lens |
| G6: no machine names, addresses or accounts; short; links and restates no rule | The page: 89 lines, and none of the three appears |
| G7: one link from the network entries, within the size cap | `PATTERN.md`: 13,828 bytes, against a cap of 16,384 and a headroom line at 95 % of it |
| G8: study `status` and `outcome` | The study preamble. All five items match the entry's wording, and the named slugs exist on the board. |
| G9: one `user` note asking about each open risk | Board note `accept-open-security-risks`, outside the diff. Its eleven items match the page's eleven. |

**Findings**

1. **MEDIUM, scope, `docs/security.md:43-44`.** Two risks the page itself names are neither accepted nor open.
   - A dependency that turns hostile, and a compromised provider, stand only under "What it does not defend against". The entry says every risk without a recorded acceptance stands under Open risks.
   - The accepted risk covers the rights agents and their builds run with. It does not record that the operator accepts trust in providers, and it does not name dependencies.
   - The `user` note therefore never asks the operator about either.
   - Fix: list both under Open risks, or state there that the undefended items are also not accepted. The note needs the same additions.
   - Evidence: `docs/security.md:43-44` and `52-55`; board entry, "Open risks" bullet; body of `accept-open-security-risks`.

2. **MEDIUM, design, `docs/security.md:52-89`.** The open list omits bounds that the sources the page draws on record. This is one enumeration gap, filed once. Examples:
   - A raw `git push` passes no secret check, and the orch's session is exempt from the guard that refuses it (`pattern/PATTERN-fabric-boundary.md`, Weft commits). The "Secrets by name only" item names only the content gap.
   - Script served by a dev-mode hub view can read every panel and carry it off (`docs/hub-view.md:115-119`).
   - A farm on a build from before the release rule installs a pushed `lym` without verifying it (`pattern/PATTERN-lym-release.md`, "Outside the rule"), while `docs/security.md:33` states the defence with no exception.
   - Off Linux, creel takes a sender's identity from the environment alone (`internal/creelengine/doc.go`, Sender identity).
   - Fix: go through the `Bound:` and "Outside the rule" texts of the sources the page links, and add each security bound that is missing, briefly or folded into an existing item. Bring the note in line.

**Tool calls:** none. **Throwaway repositories:** none.

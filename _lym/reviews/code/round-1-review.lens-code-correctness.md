```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** I traced each branch the diff adds or changes with concrete inputs.

**Branches traced**
- **`openGreen`, how `exactTreeOnly` is set.** Correct for each input I ran.
  - `gate="finalize"` gives `exactTreeOnly=true`.
  - `gate=""` (manual flags or `--all`) and `gate="parent-align"` give `false`.
  - A dirty tree or a failed HEAD read returns nil before the field is set, so no green record is used and the result does not depend on the field.
- **`carriesOverInert` with `exactTreeOnly=true`.** Correct locally: it returns `false` before any ancestor lookup or diff read, so no git call can fail. With `false` the behaviour is unchanged.
- **`subtract` on a `--gate finalize` call when `covered` finds a whole entry for the current tree.** Wrong result, see F1. The new check is bypassed.
- **`computeScope` / `diffBaseGroups` / `noneScope` on a `--gate finalize` call whose key has scope `diff`, or under the none scoper.** Wrong result, see F2. A pass of another tree still skips tiers.
- **`allScope` on a `--gate finalize` call with scope `all`.** It diffs against the parent merge base, not against a pass, and `doc.go` documents this. This is not pass reuse, so I raise no correctness finding.
- **`gateslot.FinalizeGateKey` and the `goReadGates` substitution.** Correct: the value and order are unchanged.
- **The `exactTreeOnly` field's zero value** (from `RunGate` or `run.go` with no gate). It is `false`, which keeps today's behaviour. Correct.

**Findings**

- **F1. BLOCKING, design.** `internal/gatecli/green.go:420-423`, together with `recordInertCarried` at `green.go:492-500`.
  - **Summary:** a `--gate finalize` call still reuses a pass that no run took on its tree.
  - **Path:**
    1. A call of any other key on tree T, or a call with no key (`--all`, the adopt check, parent-align, pr-review, code-burler-fix), takes the inert carry.
    2. `recordInertCarried` then writes a whole entry with `Tree: g.tree` for T. It uses the same `tierFingerprint`, which does not hash the gate key (`green.go:109-139`), and its `Runs` are the ancestor's runs.
    3. A later `--gate finalize` call on T calls `g.record.covered(fingerprint, g.tree, …)`. That match ignores `exactTreeOnly`, so it returns the carried entry and the tier is skipped.
  - **The held-tests check does not stop it.** `heldWithin(entry.Held, request.held)` passes whenever the carried entry held back no test finalize runs (`green.go:272-274`). That covers every hub without `//lym:only` markers, and every entry from a no-key call, where `Held` is nil.
  - **Concrete order:**
    1. Parent-Align runs after a merge-in that brought only inert files and carries on tree T.
    2. Finalize's merge-in is a no-op because the parent has not moved, so its tree is still T.
    3. `--gate finalize` reports carried, standing on the ancestor's pass.
  - **Why it matters:** this is the exact-tree rule the entry asks for, and the claim in `doc.go:209-210` ("reuses a pass only on the exact tree … never stands on a pass of another tree") does not hold.
  - **Possible fix:** under `exactTreeOnly`, accept only entries whose own `Commit`/`Tree` passed, for example by marking inert-carried entries and skipping them. Or stop writing those entries in a form `covered` hands to finalize.

- **F2. MEDIUM, design.** `internal/gatecli/scope.go:564-569` (`diffBaseGroups`), with `scope.go:287-295` and `scope.go:452-461`.
  - **Summary:** a `--gate finalize` call whose key has scope `diff`, or any computed-form call under the none scoper with `gate.inert_paths`, still takes its base from `green.record.newestWholeAncestor`, which is another tree's whole pass.
  - **Effect:** when the diff from that ancestor is inert-only, the group gets the empty share and no tier runs. This is the same inert-history carry, reached through the scope instead of `carriesOverInert`.
  - **Scope `diff` is allowed for this key.** `gateslot/template.yaml` names `card` as the only scope restricted to the card and batch keys, so a hub may set `finalize: {scope: diff}`.
  - **The non-empty case also leans on another tree.** When the diff is not inert-only, the narrowed run still uses the ancestor's pass for the packages it leaves out.
  - **What contradicts it:** the claim in `doc.go:209-210` and `green.go:469-470` ("The gate that lands a change stands only on a pass of its own tree").
  - **Possible fix:** pass `green` as nil to the base lookup when `exactTreeOnly` is set, so the base falls back to the parent merge base. Or state this bound in the doc.

**Tool calls**
1. Read `scope.go:188-230` (`computeScope` dispatch) and `withOnlyTests` in `only.go`. My context lacked how a scope-`diff` gate key reaches `diffBaseGroups`, and how held tests are set per key.

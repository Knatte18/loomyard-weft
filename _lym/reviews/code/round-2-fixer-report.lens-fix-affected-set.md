```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F1's search for every site that states the "set later is its own / no one sets before the pair exists" claim, and check the fix covers each.

Findings: none blocking. One LOW.

**LOW** — `internal/landingshed/finalize.go:1051-1052`: "A new beam drops the values its file forked with. A value set in the beam later is its own." This sits in the same claim set. It stays true, since "later" means after the first mark, but it does not mention that a value set before the first mark is dropped too. The fixer updated the reference doc, the summary and the `pawlwiring.go` comment but left this one. It is not wrong, so a reader would only notice the gap if they read it alone. `finalize.go` is also a notice-skip comment, where the reason holds for a landing that follows a mark.

Checked and covered: `docs/reference/claude-accounts.md:92-93`, `_lym/landing/summary.md` (the Design-decisions bullet), `internal/loomcli/pawlwiring.go:206-208`. `internal/pawlengine/deps.go:35` and `doc.go:13` state "before the first mark it drops the keys the file forked with". That matches the new behaviour and is not stale.

Unchecked: none.

Tool calls:
1. `grep` of go and md files for the "set later / own and stays / forked with / before its pair exists" phrases. It found every site that states the claim; my context held only the three files the fixer edited.

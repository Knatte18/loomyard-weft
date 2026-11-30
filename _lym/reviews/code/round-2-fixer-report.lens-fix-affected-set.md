```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F1's fix covers every site that names the autonomy level `unattended`.

Unchecked findings: none (F1 is the only one).

no findings

I reran the search over all tracked markdown, except the code-mode darn bench folder. The parent's earlier grep of all of `docs/research/` covers that folder, and its hits there are plain uses.

The other remaining hits do not name the level:
- `contracts/orchrole/role-autonomy.md:16` names the old value on purpose.
- `docs/research/README.md:12` matches only in the kept file name.
- The glossary's "unattended mode" is on its never-list.
- The rest, in `docs/research/` and `tools/sandbox/`, mean that no operator is present.

Tool calls:
- One `git grep` over tracked `*.md` files for `unattended`: my context held the search of `docs/research/` only, not of the other documents.

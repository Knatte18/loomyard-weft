```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set for F1–F4.

Sets left unchecked:
- F3: whether `lym fabric remove --remote` (guide line 24) can also report the "delete it by hand with: git push" reason. The new sentence sits only under the `cleanup --remote` bullet, and I did not trace which verbs reach `destroy.go:768`.

Findings:
- LOW: F4's claim changed in the steer and both directives, but not in `internal/shellguard/doc.go:100`. It still says "Its way forward is a plain commit, which lym pushes after that check." That is unqualified, while the steer now says a commit made outside a run is left unpushed.
- LOW: the same twin in `internal/editdirective/doc.go:20`: "It tells a role to commit and never to push, since lym pushes the commits." The directive now limits this to the commits of a run and adds the outside-a-run sentence.

F1 and F2 agree with what I searched. The `AllowPush` mentions in the engine code and docs, and the spec and `PATTERN` text, are consistent. The leads in the rewrite-coordinator spec commit nothing, so refusing them the push breaks no step there.

Outside this change set: `fabriccore/failedpush.go` still gives raw `git push` as a way forward (`CodeDivergedWayForward` for the prime, `RewoundWayForward`), which a guarded session is refused.

No throwaway repositories created.

Tool calls made:
1. grep for "lym pushes" claims: my context held only the narrower "pushes your commits" search.
2. grep for `AllowPush` and push-guard mentions: the full set of sites was not in context.
3. Lines of `editdirective/doc.go` and `shellguard/doc.go`, plus a grep for `shuttle run`: neither file nor those docs were in context.
4. grep for the kept-reason callers and the guide's remote verbs: the call chain was not in context.
5. `destroy.go` spans and remote-delete callers: not in context.
6. grep of `rewrite-coordinator-spec.md`: the review cites it, but its text was not in context.

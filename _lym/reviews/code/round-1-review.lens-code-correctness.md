```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code the diff changes, one concrete case per function, branch and error path.

I ran the guard cases with GNU grep 3.12 against a hand-built copy of the top-level alternatives in `publish.go:131-133`. The two shell `-c` scopes I only traced by reading.

## List

**`githubclient.TrustsAuthor`** (`trust.go`)
- Author `""` with a `""` trusted login: false. Correct.
- Author equal to the token login: true. Correct.
- `colleague` against `Colleague`: true. Correct.
- Nil trusted logins with a stranger: false. Correct.

**`Repo.trusts`** (`hubissues.go`)
- Same inputs give the same results as the old body, and the argument order is right. Correct.

**`Client.SortedComments`**
- `Login` fails or names no login: wrapped error and no lists. Correct.
- Any one list call fails (404 on pull request 99): error, never a partial list. Correct.
- No comments: both lists are empty and non-nil, so JSON prints `[]`. Correct.

**`Client.comments`**
- User missing: author `""`, so the comment is outside. Correct.
- Review with an empty body: skipped. Correct.
- Equal timestamps: stable sort. Correct.
- The token account's own pending review: **not correct**, finding 2.
- Outdated line comment, or a reply in a line thread: **loses information**, finding 3.

**`allPages`**
- One page, two pages and an error on page 2: all correct. `resp` is only read when `err` is nil.

**`prComments`**
- No record: refused with its own way forward. Correct.
- Undecodable record, config read failure, unopenable pair, no origin, non-GitHub origin, GitHub failure: each returns exit 1 with the cause kept. Correct.
- Hung request: `authRT` bounds each request at 30 seconds. Correct.

**`prCommentsCmd`**
- Extra argument: refused by `cobra.NoArgs`. Correct.
- Aborted context: returns with nothing printed, as `pr-continue` does. Correct.

**`editdirective.Directive`**
- Known engine: the fragment is written in place with its comment dropped. Correct.
- Missing fragment: wrapped error. Correct.

**`scanFor` and the three new guard alternatives**

| Case | Result |
|---|---|
| `--comments`, `-c`, `view -c 3`, `$(gh pr view 3 --comments)` | denied, correct |
| Quoted REST path with `&`; path holding `$(gh pr view …)`; path followed by `2>&1 \| head` | denied, correct |
| Quoted `-H` header before the path | denied, correct |
| `\| wc -c`, `-t "… -c x"`, `--json reviewDecision`, `--json statusCheckRollup`, `--search "review:approved"`, `pulls/3/files` | allowed, correct |
| `contents/…/comments.go` | denied; a stated limit in `rows.go` |
| `echo "$(gh pr view 3 --comments)"` | passes; a stated limit of `commandPositionPattern` |
| Backslash line continuation before the comment word | passes, **not correct**, finding 1 |
| Redirect before the flag (`2>&1 --comments`, `2>/dev/null -c`) | passes; an unlikely form, noted under finding 1 |

## Findings

**1. MEDIUM, design: `internal/shellguard/publish.go:65-66` (`scanFor`), used at lines 131-133**
- **Summary:** a comment read split over lines with a backslash passes the guard.
- **Cause:** in the payload, `\` plus newline is `\\\n`. `scanFor` takes the escaped backslash, then stops at `\n`, because `\\[^"n]` excludes it. The `-c` alternative stops there too, since `ghArgumentsPattern` admits no backslash.
- **Driven, all pass:**
  - `gh pr view 3 \⏎ --comments`
  - `gh pr view 3 \⏎ --json title,comments`
  - `gh api \⏎ repos/o/r/pulls/3/comments`
  - `gh api -H "Accept: …" \⏎ /repos/o/r/pulls/3/comments`
  - `gh api graphql -F n=3 \⏎ -f query='query { reviewThreads }'`
- **Why it matters:** agents often write long `gh api` calls this way. The output then arrives unsorted, against `docs/security.md:27-29` and the PR-Review stencil's "a shell guard refuses a raw `gh` read of them".
- **Not a stated limit:** the limits at `rows.go:930-941` do not name it.
- **Fix:** let the scan and the argument run cross an escaped backslash followed by `\n`, and add a row to `TestRows_PatternsDenyAndAllow`. The `mutation` scan has the same gap and gains from the same change.

**2. LOW, design: `internal/pullrequest/comments.go:99-105`**
- **Summary:** the token account's unsubmitted review text is handed out as trusted.
- **Cause:** GitHub's review list includes the caller's own `PENDING` review. The loop filters only on an empty body, so a draft summary lands in `trusted`. It has no `submitted_at`, so `created_at` is `0001-01-01` and it sorts first.
- **Why it matters:** the session is told to act on `trusted`, so it could act on a review the operator has not submitted. `CommentReview` is documented as "the text a review was submitted with" (line 22), and `standingReviews` in `client.go` ignores `PENDING`.
- **Fix:** skip reviews whose state is `PENDING`.
- **Basis:** GitHub's behaviour is from my knowledge of its API; I did not run it.

**3. LOW, design: `internal/pullrequest/comments.go:29-39` and `106-109`**
- **Summary:** a line comment loses the fields that say what it refers to.
- **Cause:** `in_reply_to_id` is dropped, so a trusted reply such as "yes, do this" does not show which comment it answers, and that comment may sit in `outside`. For an outdated comment `line` is 0, and neither `original_line` nor `diff_hunk` is carried.
- **Why it matters:** the guard now refuses the raw read that would show these.
- **Fix:** carry the replied-to comment's identity, and `OriginalLine` when `Line` is absent.
- **Evidence:** go-github's `PullRequestComment` has `InReplyTo`, `OriginalLine` and `DiffHunk` (`pulls_comments.go:19-28`).

## Tool calls

1. Ran `gh` forms against the guard pattern: no result, because the shell's `grep` is `ugrep`, which rejected the pattern.
2. Read `githubclient.go`, `transport.go`, the origin seam in `landingdeps.go`, `LoadConfig` callers and `OriginURL`: the request timeout and the verb's callees were not in context.
3. Searched the guard for a documented line-continuation limit, and read go-github's comment and review structs: neither was in context.
4. Reran the forms with GNU grep: this is the run reported above.

I created no throwaway repository and changed no file.

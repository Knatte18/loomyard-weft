```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fixer's change set for fix-consistency (agreement with sibling cards and cross-references).

Findings:

1. **MEDIUM** — Card 8, `startCmd` bullet, against `tentedStart`'s signature and the Create list.
   - `tentedStart` is declared as `func (c *loomCLI) tentedStart(ctx, out, driver string, bootstrapLock *lock.FileLock) bool`.
   - The Uses list has no `lock.FileLock` entry, and the plan never names `internal/lock`. The other Create signatures use only types already in the file or in Uses, so the card is inconsistent with its own conventions.
   - The bullet says the branch "releases the lock" and also that "the host runner takes the run's bootstrap lock itself". `tentedStart` must release the lock before `RunKind` on every path (Go arm, failure, success), and the bullet states this only for the arms in prose. That is acceptable.
   - Also, card 8's After list and the overview don't change, but `start.go` is a new target file that the Edit list never names as a file-level ratchet check. This is minor.

2. **MEDIUM** — Card 8's Intent first paragraph against the new `startCmd` bullet.
   - The Intent still says "every tented branch sits in the files below, each reaching the broker through `pairShuttleRunner`".
   - The `tentedStart` branch calls `RunKind` on `pairShuttleRunner`'s runner, which agrees. The "What it lets through" paragraph and the `doc.go` line ("names the tented branches and the kinds each reaches") are unchanged. They are still consistent, but `loomcli/doc.go` should also name the Go-arm refusal. It is a LOW omission, not a contradiction.

3. **MEDIUM** — Card 10 against Card 8's `tentedStart` Go-arm refusal and F3's ruling.
   - Card 10 is untouched, and it still says "`NoBrokerRequest` ... refuses verbs" for `reed list`, `status` and `remove` and for `orch status` and `stop`.
   - The parent's ruling (a) says these are routed and not refused. The overview's Shared Decision "orchcli" and the Card Index line for card 10 ("verbs with no broker request refuse") still carry the refusal wording. Card 11's docs paragraph also says a tented verb reaches reed only through the broker.
   - Until the parent's ruling is carried out or handed back, cards 10, 11 and the overview disagree with the recorded decision. The fixer must record this as deferred or handed back, not leave it silent.

4. **LOW** — Card 11, Intent line 40.
   - The line still reads "the note naming the reed sites outside this part's packages". The fix changed the note paragraph and the overview Shared Decision title to "Reed sites no card routes", and it now names sites inside this part's packages.
   - The Intent line is the twin that was left unchanged.

5. **LOW** — Card 1, Intent line 27 and the `doc.go` line against the retry change.
   - Line 27 says a tented verb "that finds no daemon answering ... retries". The Intent line and the `doc.go` line ("the broker call, its two retried cases and its way forward") are still correct.
   - The new "possibly served" error is a third documented outcome that `doc.go` does not list. This is a minor staleness.

6. **LOW** — Card 3, new `brokerdial.go` against the Create list.
   - The prose now names `internal/creelcli/brokerdial.go`, but the Create entry `plan:internal/creelcli#BrokerDial` carries no file.
   - Card 3's `Extends` still lists `internal/creelcli/doc.go` only, so the new file is not visible in the card's header. Card 11's Uses (`plan:internal/creelcli#BrokerDial`) is fine.

7. **LOW** — Card 7, new `--fresh` refusal against Card 7's D8 and the tests paragraph.
   - The text "this card adds no test" is unchanged. The `--fresh` refusal is a new refusal at a trust boundary and has no row. Card 7 also lists `NoBrokerRequest` in Uses already, so nothing is missing there.

8. **LOW** — Card 8, `stepStopRunner` paragraph against the Create and Uses lists.
   - The paragraph cites `gotoresume.go:72` and `stopStepRuns` / `stopOrphanedStepRuns` as callers. That is an enumerated-consumer list, which `prose` discourages ("Don't pin a perishable specific").
   - `tenting.Inside` is also used but `internal/tenting#Inside` is not in Uses. Other cards in this plan likewise use it without listing it, so the fix is consistent with them.

Throwaway repositories created: none.

Further tool calls: none. My context already held every file I checked.

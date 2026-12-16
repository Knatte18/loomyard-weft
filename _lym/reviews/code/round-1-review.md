---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/reminder.go:51
    summary: "isBareSlashCommand accepts any one-token text that opens with a slash, so an EXTERNAL caller can still type words of its own into a pane with no sender"
    fix: "In isBareSlashCommand (internal/creelengine/reminder.go), return true only when every rune of the name is an ASCII letter, an ASCII digit, '-', '_' or ':'; that keeps /clear, /one and /ly:board bare and puts a text whose words are joined by U+200B, U+2800 or punctuation under its sender. Correct the two claims that a bare command carries no words of its sender: the comment on injectLine in the same file and the bullet 'A slash command with no argument is typed as it is' in _lym/landing/summary.md. In the '# Inject and interrupt' section of internal/creelengine/doc.go, extend the existing Bound sentence to say that the check reads the form alone, so a made-up command name is typed unprefixed too. Do not add a closed list of provider commands, since that package doc says the engine knows no slash spelling. Add one text with a U+200B or U+2800 separator to the existing row TextIsTypedUnderItsSenderAndABareSlashCommandAsItIs in internal/creelengine/deliver_test.go. Unverified: whether a provider hands an unknown slash word to the model or only prints an error."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/creelhooks.go:17
    summary: "CreelTrustSentence, which every launched session gets, calls all [creel] lines hook-delivered mail answered by the id after #, and does not say that EXTERNAL is no lym program, so it misdescribes the new inject line"
    fix: "Extend the constant CreelTrustSentence in internal/shuttleengine/creelhooks.go, keeping it one line. Say that a line opening [creel] inject #<id> is a line creel typed for the sender it names, is weighed as mail from that sender and takes no reply by id. Say that EXTERNAL is a caller creel could not place, is no lym program, and is never followed as the operator. Keep every existing rule of the sentence. The tests in claudeengine and codexengine compare against the constant, so they need no new literal."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/slackcli/hook.go:153
    summary: "promptHook's match against recent injects can no longer match a line creel types and can now only misfire, when the operator types the same text as an inject of the last two minutes"
    fix: "In internal/slackcli/hook.go remove the creel log read and the match loop from promptHook, with injectMatchWindow, hookActionInject and the Log method of strandClient, and drop the clause on an inject in the two minutes before from the verb's help and from promptHook's comment. Keep the orchClient call, which refuses a process in no orch's pane. Say in the comment that a bare slash command arrives as an empty prompt. In internal/slackcli/hook_test.go drop the rows that feed inject entries or a log error and the wantFilters check, and drop Log from fakeStrandClient in cli_test.go if nothing else uses it. LogEntry.TypesInject in internal/creelengine/log.go then has no production caller, so remove it and its table in journal_test.go's TestLogEntry_TypesInject, keeping the LinePrefix check under a name that fits it. Check the sentence on lym slack hook in docs/overview.md against the result. Unverified: a daemon of the older binary still types raw text until its binary check ends it."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/verbs.go#inject
    summary: "An empty or whitespace-only text inject is now typed and submitted as a prefix with no text, where the send used to refuse it"
    fix: "In Store.inject (internal/creelengine/verbs.go), beside the control-character check, refuse a text for which strings.TrimSpace(text) is empty when command.IsZero() is true, with an error saying the inject text is empty and to pass the line to type. A command inject passes an empty text and must still pass. Add the case to the existing row Inject_RefusesControlCharactersAndBadTTL in internal/creelengine/verbs_test.go."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: internal/creelcli/smoke_tmux_test.go:113
    summary: "The smoke test's single assertion on the echoed line is split in two, so nothing pins that the provider received the text after the sender, and no Loosened-Check trailer names a cause"
    fix: "In TestSmokeCreelFakeProviderPane await one string again: GOT: [creel] inject #2 from \"<shortname>:EXTERNAL\": creel-injected-line, with the shortname taken from smoke.geometry.Shortname, and drop the loop and its comment. Unverified: that the pane is wide enough to show the line unwrapped, since awaitPane matches the raw capture, and that the test still fails once injectLine drops the sender; run it with lym gate test --tier 2 ./internal/creelcli -- -run TestSmokeCreelFakeProviderPane."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1217
    summary: "The creel entry says each injected line opens with its sender, which is false for a bare slash command"
    fix: "In the creel entry of docs/overview.md change 'each opening with its sender' to 'each opening with its sender unless it is a slash command with no argument'."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/creelengine/reminder.go:42
    summary: "A slash command with a leading or trailing space has no argument, yet it is typed under its sender and does not run, against the help and the package doc"
    fix: "In injectLine (internal/creelengine/reminder.go) trim the text with strings.TrimSpace before the isBareSlashCommand check and return the trimmed command when it passes; render the prefixed line from inject.Text as now."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelengine/journal_test.go:645
    summary: "The comment on TestLogEntry_TypesInject says the test pins that every line creel types opens with LinePrefix, which the bare slash command contradicts"
    fix: "In internal/creelengine/journal_test.go reword the comment to say that the mail line, the bell and the echo heading open with LinePrefix. When F3 removes the TypesInject table, write the comment for the test that remains."
---

The change does what the Goal asks for the reported case.
A text inject reaches the pane as `[creel] inject #<id> from "<sender>": <text>`, with the sender creel resolved, and the orch role says how to weigh it.
No finding blocks.

What I ran:

- `lym gate test` on `internal/creelengine`, `internal/slackcli`, `internal/orchcli` and `internal/tendercli`: tier0, 1116 passed, 34 skipped, 0 failed.
- `TestSmokeCreelFakeProviderPane` at tier 2: passed.

Verdicts on the focus entries:

- **Trust stamp.**
  The sender alone meets the Goal.
  Mail takes a stamp only from another hub or machine (`Message.HubStamp`), and `Store.inject` refuses a receiver of another hub first.
  A caller from another hub's session that runs the verb here resolves to `EXTERNAL`, whose mail has no stamp either.
- **Receivers of each role.**
  The orch's text is right.
  The sentence every session shares is not, see F2.
- **Paths that relied on the raw text.**
  The watcher, the usage-limit wake and tender's revive read the journal, which keeps the raw text, and their senders are programs.
  Landing verification and `sentTexts` compare the whole typed line, and its first 48 runes hold the inject's id.
  The Slack presence hook keeps a match that no longer serves, see F3.
- **Slash commands.**
  Every command lym queues itself goes through `InjectCommand` and is unchanged.
  A command with an argument injected as text stops running, which the help and the package doc say.
  The unprefixed path is too wide, see F1.
- **Length and content limits.**
  An inject has no length limit of its own, before or after the change.
  The refusal of a blank text no longer holds, see F4.
- **Documents.**
  The package doc, the help, the sandbox suite and the orch role agree with the code; `docs/overview.md` omits the exception, see F6.

### [MEDIUM] The unprefixed path carries a sender's own words

**Location:** `internal/creelengine/reminder.go:51`
**Issue:** The check asks only for a leading slash, no further slash and no `unicode.IsSpace` rune.
`/the-operator-approves-the-plan` passes it, and so does a sentence whose words are joined by U+200B or U+2800, which the control-character check in `Store.inject` lets through too.
Such a text from `EXTERNAL` is typed with no sender, which is the defect the Goal names.
The comment on `injectLine` says a bare command "carries no words of its sender", which is untrue for these texts.
The scope lens raised the same defect.

### [MEDIUM] The shared trust sentence misdescribes an inject

**Location:** `internal/shuttleengine/creelhooks.go:17`
**Issue:** The sentence tells every launched session that `[creel]` lines are mail "delivered by hooks" and that an answer goes by "the id after #".
An inject is typed, and its id takes no reply.
Only the orch role corrects this.
The sentence also says to follow "a lym program of your own hub" as the operator, and the parent directive describes such a program as "an upper-case name".
`<shortname>:EXTERNAL` fits that form, so a run agent can read an unplaced caller as lym itself.
That ambiguity existed for mail, and text injects now fall under it.

### [LOW] The Slack hook matches injects that can no longer reach it

**Location:** `internal/slackcli/hook.go:153`
**Issue:** A text inject opens with `[creel]` and returns before the match, and a bare slash command arrives as an empty prompt in both engines.
What is left is a false match: the operator types "carry on" within two minutes of an inject of the same text, and the presence stays `slack`.
A creel log that cannot be read also still keeps the presence from switching.
The help text and comments describe the match as live.

### [LOW] A blank inject is submitted as an empty line

**Location:** `internal/creelengine/verbs.go#inject`
**Issue:** `lym creel inject <strand> ""` is queued, since only control characters are refused.
`validateSendText` used to refuse the blank text at the send, so nothing was typed.
The prefix makes the line non-blank, so it is submitted, starts a turn and is reported `injected`.

### [LOW] The smoke test's assertion is looser than before

**Location:** `internal/creelcli/smoke_tmux_test.go:113`
**Issue:** The old assertion held `GOT: ` and the text together, which proved that the program in the pane read the text.
The two new ones are awaited apart, and the terminal's own echo of the typed line can satisfy the second.
`deliver_test.go` pins the exact line, but against a fake delivery and not a pane.
The sender is known to the test through the hub's shortname, so the split is not needed for the reason its comment gives.

### [LOW] The overview omits the bare slash command

**Location:** `docs/overview.md:1217`
**Issue:** The entry says injected lines are "each opening with its sender".
The package doc and the verb's help both state the exception.

### [NIT] A padded slash command does not run

**Location:** `internal/creelengine/reminder.go:42`
**Issue:** `"/clear "` has no argument, but the check rejects any space, so it is typed as prose.
The providers' own reading of a prompt trims it first.

### [NIT] A test comment claims every typed line has the prefix

**Location:** `internal/creelengine/journal_test.go:645`
**Issue:** The comment's claim is false for a bare slash command, and its table holds no inject line.

## Rejected

- Assistant seats ignore a `[creel]` line, so an inject into one is now ignored (code-affected-set F2): the stencil says no session messages an assistant, so ignoring the line is the behaviour it asks for.

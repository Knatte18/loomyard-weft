---
round: 2
focus:
  - "Tier reuse in `internal/configcli/presetadd.go` (`tierNumbersFor`, `languagesBeside`): in a hub set by hand, with a billed tier, a manual tier, or a tier that only counts a language's tests and names no scoper, which existing tiers and lists does a preset replace, and does some gate key run the added language's tests afterwards?"
  - "Shared settings in `internal/configcli/presetadd.go` (`gateSettingsBeside`, `presetForHub`): in a hub of several languages, for the row `gate.scoper` names and for any other row, which settings does a preset write or reset, and do the envelope in `internal/configcli/preset.go`, the verb's help, `internal/configcli/doc.go` and `docs/languages.md` say the same as the code does?"
  - "Gate keys in `internal/configcli/presetadd.go` (`gateKeysWith`): does every key that runs the hub's lowest tier, directly or through a tier's `Covers`, get the added tier, with keys of scope marked and the live gate key treated as intended?"
  - "Which languages count in `internal/gatecli/redfirstlanguage.go` (`runLanguagesRedFirst`, `mayHoldChangedTest`): for deleted files, inert files, another language's build files and a row with no source extension, can a file that holds no changed test change the joined exit, and can a file that does hold one be left out?"
  - "Refusal texts of red-first in `internal/gatecli/redfirst.go`, `internal/gatecli/redfirstcheckout.go` and `internal/loomshed/redfirstgate.go`: in a hub of several languages, does each name the tier and build of the language it refuses, and state truly what was judged?"
  - "Tests over every row in `internal/configcli/preset_test.go` and `internal/gatecli/scopekind_test.go`: would a new language row be covered with no test edit, and does each test still fail when the code it covers breaks?"
---

The first two entries and the fourth cover the areas of this round's gating findings.
The rest cover nearby code that a fix is likely to touch.

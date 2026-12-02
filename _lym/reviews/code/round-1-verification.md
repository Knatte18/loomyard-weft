---
round: 1
entries:
  - key: legacy-number-loses-listed-status-before-launch
    status: closed
    finding: F1
    reason: "0b1e77871: checkTaskSetting answers a legacy number as its decimal text, resolveSetting writes accountRow{Value: value, Letter: choice.letter}, usable reads r.Value and accepts letter or legacy forms whose letter equals r.Letter, and the A-list twice-launch row in accountrow_test.go wants {2, B, 2}."
  - key: claude-config-module-name-declared-twice
    status: closed
    finding: F2
    reason: "9350a4f3a and 5e594194c: keynames.go sets configModule = beamsetting.AccountLettersModule, ConfigSpec uses Name: configModule, and accountLettersKeyName is built with keyName(accountLettersKey)."
  - key: account-forms-text-literal-auto
    status: closed
    finding: F3
    reason: "988b4b68f: beamsetting.go declares AccountFormsText = AccountAuto + \", a letter A to Z, or a legacy account number 1 to 26\"."
---

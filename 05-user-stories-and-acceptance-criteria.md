# User Stories and Acceptance Criteria Guide

## Story format
```
Title: [Role] can [action] so that [benefit]

As a <role>
I want <capability>
So that <business value>
```

## Acceptance criteria format (Gherkin)
```
Scenario: <short name>
  Given <starting state>
  And <more state>
  When <action>
  Then <expected result>
  And <logged / alarm / notification result>
```

## Rules for good stories here
1. One story = one role + one outcome. Split by role, device type or online/offline if it gets large.
2. Each story has **at least**: 1 happy path, 2 negative cases, 1 offline or failure case.
3. Reference business rules: add `@BR-xx` tags on scenarios.
4. Always state what is **logged** (access event / audit log / alarm).
5. Use fake data only: `TEST-CARD-0001`, `+91 90000 00000`, `KA-00-XX-0000`.
6. Story is "ready" only when: AC written, BR checked, UI link added, test data known, device/firmware version known.

## Issue labels (GitHub / GitLab)
`type::story` `type::bug` `type::test` · `area::access` `area::gate` `area::video` `area::visitor` `area::alarm` `area::platform` · `priority::P1`–`P4` · `mode::offline`

## Example

**Title:** Visitor can enter through the main gate using a QR pass

As a visitor
I want to scan the QR pass sent to my phone at the gate
So that I can enter without waiting at the guard booth

```gherkin
@BR-13 @BR-10
Scenario: Valid QR pass inside time window
  Given visitor "TEST-VISITOR-001" has a QR pass for "Main Gate" valid 10:00–12:00 today
  And the time is 10:30
  When the visitor scans the QR pass at the "Main Gate" reader
  Then the flap barrier opens
  And an access event "Granted – Visitor pass" is recorded
  And the host receives an arrival notification

@BR-13
Scenario: QR pass used before start time
  Given the visitor's pass is valid 10:00–12:00 today
  And the time is 09:40
  When the visitor scans the QR pass
  Then access is denied with reason "Pass not yet valid"
  And the reader shows "Pass valid from 10:00"

@BR-13
Scenario: QR pass used at a gate not on the pass
  Given the pass allows "Main Gate" only
  When the visitor scans it at "Warehouse Gate"
  Then access is denied with reason "Gate not allowed"

@BR-11
Scenario: Gate controller offline
  Given the "Main Gate" controller has lost connection to the server
  And the pass was synced to the controller before the outage
  When the visitor scans the valid QR pass
  Then the barrier opens
  And the access event is stored locally and synced when the connection returns

Scenario: Screenshot of an already used single-entry pass
  Given the pass is "single entry" and was already used at 10:30
  When the same QR is scanned again at 10:45
  Then access is denied with reason "Pass already used"
  And an alert is shown on the guard app
```

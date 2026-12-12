# Functional Test Standards

## Test case format
| Field | Notes |
|---|---|
| TC ID | `TC-<AREA>-<NNN>` e.g. `TC-VIS-014` |
| Title | Short, starts with a verb: "Deny expired visitor pass" |
| Linked story / BR | Issue number + `BR-xx` |
| Type | Positive / Negative / Boundary / Offline / Failure / Security / Usability |
| Priority | P1 (life safety, security) → P4 (cosmetic) |
| Preconditions | Site, devices, firmware, user, data |
| Steps | Numbered, one action per step |
| Expected result | Including the access event / audit log / alarm expected |
| Test data | Fake data only |
| Environment | Simulator / test bench (HIL) / staging site |

## Techniques to apply on every feature
- **Equivalence classes:** valid / expired / not-yet-valid / revoked / blacklisted credential.
- **Boundary values:** exactly at start/end time, schedule change at midnight, door-held-open timer limit, max users per access group, max cameras per NVR.
- **State transitions:** door states (locked → unlocked → open → held open → closed), alarm states (new → acknowledged → closed).
- **Decision tables:** access result for combinations of schedule, APB, interlock and credential status.

## Security-domain checklist (add the relevant rows to every test plan)
| Area | What to test |
|---|---|
| Offline | Controller offline: decisions still work; events sync later in correct order with no duplicates |
| Power | Power cut and restore: fail-safe/fail-secure behaviour, no trapped people, config retained |
| Fire | Fire signal releases escape doors; reset needs authorised user |
| Time | Time-zone, daylight saving (for overseas sites), NTP drift, schedule crossing midnight |
| Credentials | Cloned/duplicate card, reused single-entry QR, screenshot QR, lost-card deactivation timing |
| Tailgating | Two people/vehicles on one grant at turnstile/barrier |
| Alarms | Forced door, held open, tamper, camera blocked – alarm time, acknowledgement, linked video |
| Video | Stream loss, NVR disk full, retention overwrite, playback across day boundary, export watermark |
| Roles | Each role sees only allowed sites/screens/APIs; privilege escalation attempts |
| Privacy | Masking in UI, logs and exports; data deletion request |
| Load | Many simultaneous entries (shift change), many cameras live at once |
| Usability | Guard app usable with gloves, in sunlight and in a dark control room |

## Traceability
Keep a matrix: `Requirement (FR) → Story (issue) → Test cases (TC) → Automated test (file path) → Last result`.

## Bug report format
```
Title: [Area] Short description of the wrong behaviour
Environment: build / firmware / device model / site type
Steps to reproduce: 1. 2. 3.
Expected: (quote the AC or BR)
Actual:
Frequency: always / intermittent (x of y)
Evidence: logs, access event ID, video clip time, screenshots
Severity: S1 safety/security · S2 major · S3 minor · S4 cosmetic
```

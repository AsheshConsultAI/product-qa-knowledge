# Domain Glossary

Use these terms exactly in PRDs, stories, test cases and code comments.

## Access control
| Term | Meaning |
|---|---|
| Credential | Anything a person uses to prove identity at a reader: card, PIN, QR code, mobile (BLE/NFC) credential, fingerprint, face template. |
| Access level / access group | A set of doors/gates plus a time schedule that a user is allowed to use. |
| Schedule / time zone | Days and times when an access level is valid (e.g. Mon–Fri 08:00–20:00). |
| Access event | Any record created at a door/gate: granted, denied, door forced, door held open, tamper, etc. |
| Access granted / denied | Result of a credential check. Denied events must always store a reason code. |
| Anti-passback (APB) | Rule that stops a credential being used to enter twice without exiting (prevents passing a card back). Hard APB = deny; soft APB = allow but log. |
| Door forced open | Door opened without a valid grant or exit request. Raises an alarm. |
| Door held open (DOTL) | Door left open longer than the allowed time. Raises an alarm. |
| REX (request to exit) | Exit button or sensor that allows exit without a credential. |
| Fail-safe lock | Unlocks when power is lost (used for fire exits). |
| Fail-secure lock | Stays locked when power is lost (used for high-security rooms). |
| Two-person rule | Access is granted only when two authorised credentials are presented. |
| Interlock / mantrap | Two doors where the second can open only after the first has closed. |
| Offline mode | Controller keeps deciding access locally when it loses connection to the server, and syncs events later. |
| Wiegand / OSDP | Reader-to-controller communication protocols. OSDP supports encryption; Wiegand does not. |

## Gate and entrance
| Term | Meaning |
|---|---|
| Boom barrier | Arm barrier for vehicles. |
| Turnstile / flap barrier | Pedestrian gates allowing one person per valid credential. |
| Tailgating | A second person or vehicle passing on one valid credential. |
| Safety loop / IR beam | Sensor that stops a barrier closing on a vehicle or person. |
| Manual override | Guard opens the gate without a credential. Must always be logged with reason. |
| ANPR / LPR | Automatic number plate recognition. |

## Video surveillance
| Term | Meaning |
|---|---|
| NVR | Network video recorder. |
| VMS | Video management software (live view, playback, export, user rights). |
| ONVIF | Industry standard so cameras and NVRs from different makers can work together. |
| RTSP stream | Video stream URL from a camera. |
| Main stream / sub stream | High-quality recording stream / low-bandwidth live-view stream. |
| Retention period | Number of days recordings are kept before overwrite. |
| Event-linked video | Video clip attached to an access event or alarm. |
| PTZ | Pan-tilt-zoom camera. |
| Privacy mask | Blurred/blocked area in a camera view. |
| Video export | Saving a clip from the VMS, normally with a watermark and audit-log entry. |

## Visitor and alarms
| Term | Meaning |
|---|---|
| Host | Employee/resident who invites or approves a visitor. |
| Visitor pass | Time-limited QR code or OTP that works as a credential. |
| Blacklist / watchlist | People or vehicles who must be denied and flagged. |
| Alarm | Event needing operator action (forced door, tamper, intrusion, panic). |
| Alarm acknowledgement | Operator confirms they have seen the alarm; must store who and when. |
| Tamper | Device cover opened, wire cut or camera blocked/moved. |

## Product and QA terms used here
| Term | Meaning |
|---|---|
| Site | One customer location (building, campus, society). |
| Device | Any controller, reader, camera, NVR, barrier or panel. |
| Firmware / OTA | Device software / over-the-air update. |
| HIL test | Hardware-in-the-loop test with a real device on the test bench. |
| Device simulator | Software that pretends to be a controller/camera for automated tests. |

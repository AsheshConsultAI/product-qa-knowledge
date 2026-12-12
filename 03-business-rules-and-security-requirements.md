# Business Rules and Security Requirements

Every PRD, story and test plan must be checked against these rules.
Rule IDs (BR-xx) should be referenced in acceptance criteria and test cases.

> Template note: these are sensible starting rules for a security-systems company.
> Your product, legal and compliance teams must confirm or change them.

## A. Life safety (highest priority – never trade off)
- **BR-01** On a fire-alarm signal, all doors on escape routes must unlock (fail-safe) and stay unlocked until reset by an authorised user.
- **BR-02** Exit from any door on an escape route must always be possible without a credential (REX or mechanical release).
- **BR-03** Barriers, gates and flap barriers must not close while their safety sensor detects a person or vehicle.
- **BR-04** Loss of power or network must never trap a person inside.

## B. Access decisions
- **BR-10** Every access attempt creates an access event with: timestamp, device, door/gate, credential ID (masked), user, result, and a reason code when denied.
- **BR-11** Access decisions must work in offline mode using the last synced rules. Offline events must sync to the server when the connection returns, in the right time order, with no loss or duplicates.
- **BR-12** A deactivated, expired, lost or blacklisted credential must be denied at all devices within [60 seconds – TBD] when online.
- **BR-13** Visitor passes must have a start time, end time and allowed gates. They must not work outside that window.
- **BR-14** Manual overrides (gate open by guard, remote unlock) must record who, when, where and a reason.
- **BR-15** Anti-passback, interlock and two-person rules are configured per door and must be tested for both online and offline modes.

## C. Alarms
- **BR-20** Door forced, door held open, tamper, intrusion and panic events must raise an alarm visible to operators within [3 seconds – TBD].
- **BR-21** An alarm cannot be closed without acknowledgement by a named operator, with a comment for high-priority alarms.
- **BR-22** Alarms must link to video from the nearest camera when one is mapped.

## D. Video
- **BR-30** Recording continues during network loss to the central server (NVR/SD card), and syncs or remains available afterwards.
- **BR-31** Retention period is configurable per site; footage is overwritten only after the retention period ends.
- **BR-32** Every video view, playback and export is recorded in the audit log. Exported clips carry a watermark with user and time.
- **BR-33** Camera stream loss or tamper (blocked, moved, defocused) raises an alarm.
- **BR-34** Privacy masks must be applied to live view, recordings and exports.

## E. Data protection and privacy
- **BR-40** Personal data (names, phone numbers, face templates, fingerprints, vehicle numbers, video) is collected only for a stated purpose and kept only for the configured retention period.
- **BR-41** Biometric templates are stored encrypted and are never shown or exported as images from the platform.
- **BR-42** Credential numbers, phone numbers and vehicle numbers are masked in UI lists and logs (e.g. `****4821`).
- **BR-43** Users with the right role can view, export and delete personal data for a person on request. [Compliance team to confirm process under applicable law, e.g. India's DPDP Act.]
- **BR-44** Test environments use synthetic data only. No customer video or personal data in test systems.

## F. Platform security
- **BR-50** All communication between devices, server and apps is encrypted (TLS). Prefer OSDP Secure Channel over Wiegand for new reader designs.
- **BR-51** No default passwords on devices after installation; first login forces a password change.
- **BR-52** Role-based access control on every screen and API. Users see only their own sites.
- **BR-53** Firmware updates must be signed; devices reject unsigned or downgraded firmware.
- **BR-54** All admin actions (user, credential, rule, device changes) are written to a tamper-evident audit log.
- **BR-55** Device and server clocks stay in sync (NTP). Events show the site's local time zone.

## G. Performance (targets – confirm per product)
| Item | Target |
|---|---|
| Card/QR read to door unlock | ≤ [500 ms] |
| Face recognition decision | ≤ [1 s] |
| Alarm shown to operator | ≤ [3 s] |
| Live video start in app | ≤ [3 s] on 4G |
| Turnstile throughput | ≥ [25 people/min] |
| ANPR read accuracy (day) | ≥ [95%] – confirm with analytics team |

# Visitor QR Pass for Gate Entry – PRD (training sample)

> Sample PRD used in the training exercises. All data is fictional.

| Field | Value |
|---|---|
| Product area | Visitor management + Access control |
| Status | Draft |
| Version and date | v0.1 – 12-12-2026 |

## 1. Problem
At large residential societies and corporate campuses, visitors wait 3–8 minutes at the guard booth while the guard calls the host, writes in a register and opens the gate manually. Hosts want to pre-approve guests; guards want fewer calls; facility managers want a reliable digital record.

## 2. Goals and success metrics
| Goal | Metric | Target |
|---|---|---|
| Faster entry | Average visitor wait at gate | < 30 seconds |
| Less guard workload | Manual gate opens for visitors | −60% |
| Better records | Visitor entries with digital record | 100% |

## 3. Non-goals
- Face recognition for visitors (later phase).
- Paid parking for visitor vehicles.

## 4. Users and roles
Host (employee/resident), Visitor, Security guard, Site admin.

## 5. Sites and devices
Main pedestrian gate (flap barrier + QR reader), vehicle gate (boom barrier + QR reader + ANPR camera). Online and offline.

## 6. Main journey
1. Host creates an invite in the mobile app: visitor name, phone, date, time window, gate(s), single or multiple entry, vehicle number (optional).
2. Visitor receives a link by SMS/WhatsApp with a QR pass.
3. Visitor scans QR at the gate reader → barrier opens → host gets an arrival notification.
4. On exit, visitor scans again (or exits via REX) → exit recorded.

**Alternate flows:** walk-in visitor without pass (guard creates pass after host approves in app); host rejects; pass expired; reader offline.

## 7. Functional requirements
| ID | Requirement | Priority | BR |
|---|---|---|---|
| FR-01 | Host can create a visitor invite with time window and allowed gates | Must | BR-13 |
| FR-02 | System sends QR pass by SMS and WhatsApp | Must | |
| FR-03 | QR is valid only inside time window and only at allowed gates | Must | BR-13 |
| FR-04 | Single-entry passes cannot be reused | Must | |
| FR-05 | Every scan creates an access event with reason code | Must | BR-10 |
| FR-06 | Passes sync to gate controllers to work offline | Must | BR-11 |
| FR-07 | Host gets arrival notification | Should | |
| FR-08 | Guard can see expected visitors for today | Should | |
| FR-09 | Blacklisted phone numbers / vehicles are denied and alert the guard | Must | |
| FR-10 | Host can cancel a pass; cancellation reaches devices within 60 s | Must | BR-12 |
| FR-11 | Visitor vehicle number checked by ANPR against the pass | Could | |

## 8. Security, safety and privacy
- QR codes are signed and time-limited; a screenshot shared with someone else must still be limited to the window, gate and entry count.
- Visitor phone numbers masked in guard and admin lists (BR-42).
- Visitor data deleted after [90 days – TBD] (BR-40).
- Barrier safety sensor rules apply (BR-03).

## 9. Non-functional
QR scan to barrier open ≤ 500 ms. Support 500 passes/day per site. Works on Android 10+ and iOS 15+.

## 10. Open questions
1. Should multi-entry passes enforce anti-passback?
2. What happens if the host's account is deactivated while a pass is active?
3. Is WhatsApp delivery confirmation needed?

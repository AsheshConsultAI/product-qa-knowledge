# Company and Product Overview

> Template: replace the `[ ]` placeholders and remove products you don't sell.
> Copilot uses this file to understand what the company builds and for whom.

## 1. Company
- **Name:** [Company]
- **Business:** Advanced security systems – access control, gate automation, video surveillance and integrated security software.
- **Markets:** [e.g. India + Middle East]
- **Customer segments:** Corporate offices, gated residential societies, factories and warehouses, hospitals, schools/universities, data centres, government sites, parking operators.
- **Sales model:** [Direct / channel partners / system integrators]

## 2. Product families

| Family | Products | Notes |
|---|---|---|
| Access control | Door controllers, readers (RFID card, PIN, QR, BLE/mobile, fingerprint, face), electromagnetic locks | Online and offline modes |
| Gate & entrance | Boom barriers, sliding/swing gate motors, turnstiles, flap barriers, bollards | Integrated with access control and ANPR |
| Video surveillance | IP cameras (bullet, dome, PTZ), NVRs, VMS software | Recording, live view, playback, video analytics |
| Video analytics | ANPR (number plate recognition), face recognition, intrusion/line-cross, people counting | Runs on camera, NVR or server |
| Visitor management | Visitor pre-registration, QR/OTP passes, kiosk, host approval | Web + mobile |
| Intrusion & alarms | Alarm panels, PIR/door sensors, sirens, panic buttons | Alarm monitoring |
| Software platform | Central management web portal, mobile app (admin, guard, resident/employee), APIs and integrations | Cloud or on-premise |

## 3. Main user roles

| Role | What they do | Where |
|---|---|---|
| Super admin | Sets up sites, devices, licences, roles | Web portal |
| Site admin / facility manager | Manages users, credentials, schedules, reports | Web portal |
| Security guard / operator | Watches live video, handles alarms, approves visitors, opens gates manually | Guard booth tablet, control-room screens |
| Employee / resident | Uses card/mobile/face to enter; invites visitors | Mobile app |
| Visitor | Receives QR/OTP pass, enters through gate | SMS/WhatsApp/email link |
| Installer / technician | Installs, configures and updates devices | Installer app, device web UI |
| Support engineer | Diagnoses issues, reads device logs | Support portal |

## 4. System architecture (simple view)

```
Readers / cameras / sensors
        │
Door & gate controllers ── NVR / edge analytics
        │                         │
        └──── Site network / internet ────┐
                                          │
                       Central platform (cloud or on-prem)
                       • Access engine  • VMS  • Visitor mgmt
                       • Alarm engine   • Reports  • APIs
                                          │
                     Web portal · Mobile apps · 3rd-party integrations
                     (HRMS, ERP, parking billing, fire alarm, lift control)
```

## 5. Key integrations
- HRMS / Active Directory for employee sync
- Fire alarm panel (doors must release on fire signal)
- Lift/elevator control (floor access)
- Parking billing and payment systems
- SMS / WhatsApp / email gateways for visitor passes and alerts
- [Add others]

## 6. Current product priorities
- [e.g. Mobile credentials (BLE/NFC) for all readers]
- [e.g. Cloud VMS with 30-day cloud backup]
- [e.g. ANPR-based ticketless parking]
- [Add the roadmap themes for this quarter]

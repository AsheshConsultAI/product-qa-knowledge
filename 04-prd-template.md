# PRD Template

Use this structure for every PRD. Keep each section short; use tables where possible.

---

# [Feature name] – PRD

| Field | Value |
|---|---|
| Product area | Access control / Gate / Video / Visitor / Alarms / Platform |
| Author | |
| Status | Draft / In review / Approved |
| Version and date | v0.1 – DD-MM-YYYY |
| Linked epic | GitHub/GitLab issue link |

## 1. Problem
What problem are we solving, for whom, and how do we know (customer requests, support tickets, sales feedback)?

## 2. Goals and success metrics
| Goal | Metric | Target |
|---|---|---|
| | | |

## 3. Non-goals
What this release will NOT do.

## 4. Users and roles affected
List roles from `01-company-and-product-overview.md`.

## 5. Site types and devices affected
| Site type | Devices / firmware | Online / offline / both |
|---|---|---|
| | | |

## 6. User journeys
Step-by-step main flow, then alternate flows.

## 7. Functional requirements
| ID | Requirement | Priority (MoSCoW) | Business rule |
|---|---|---|---|
| FR-01 | | Must | BR-xx |

## 8. Security, safety and privacy checks
Answer each one:
- Life-safety impact (BR-01 to BR-04)?
- What happens offline / on power loss?
- What is logged in the audit log?
- What personal data is collected, masked, retained?
- Which roles can see/do this?

## 9. Non-functional requirements
Performance, scale (devices per site, events per second), availability, supported browsers/apps.

## 10. UI/UX notes
Screens affected, links to Figma, guard/operator usability needs (large touch targets, works in dark control rooms, alarm colours).

## 11. Dependencies and integrations
Firmware, hardware, third-party systems, other teams.

## 12. Risks and open questions
| # | Question / risk | Owner | Due |
|---|---|---|---|

## 13. Release plan
Phases, pilot sites, feature flags, migration of existing sites.

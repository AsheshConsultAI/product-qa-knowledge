# Prompt Library (for use inside the Space)

## PRD
1. "Here are rough meeting notes: <paste>. Turn them into a PRD using the PRD template. List assumptions at the top and open questions at the end."
2. "Review this PRD against the business rules. List every rule it breaks or does not mention, with the BR ID."
3. "What offline, power-failure and tampering cases are missing from this PRD?"

## User stories
4. "Split FR-01 to FR-06 of the Visitor QR Pass PRD into user stories with Gherkin acceptance criteria. Include at least 2 negative and 1 offline scenario per story. Tag BR IDs."
5. "Write these stories as GitHub/GitLab issues in markdown with labels from the guide."

## Functional testing
6. "Create a test case table for the 'Valid QR pass' story using equivalence classes and boundary values. Use the TC format from the test standards."
7. "Build a decision table for access result covering: schedule valid/invalid, credential active/revoked/blacklisted, APB on/off, controller online/offline."
8. "Write 3 exploratory test charters for the guard app during a shift change rush."
9. "Turn this bug description into a proper bug report using our format: <paste>."

## Code testing
10. "Write pytest unit tests for `check_pass` covering every reason code. Follow the AI-generated test rules."
11. "Convert these Gherkin scenarios into a Playwright test for the web portal, using the controller simulator for the QR scan."
12. "Review this PR diff for missing tests, missing audit logging and any business-rule violations: <paste or link PR>."
13. "Write API tests for POST /visitor-passes covering auth, role permissions, validation errors and time-window edge cases."

## UI/UX
14. "Review this guard-app screen (image) for use in a dark guard booth on a tablet: touch targets, contrast, alarm visibility, number of taps to open a gate."
15. "Suggest the screen list and main components for the host 'Invite visitor' flow."

## Documentation
16. "Write customer-facing release notes from these merged PRs: <links>. Group by New, Improved, Fixed. No internal jargon."
17. "Write a weekly status update for the Visitor QR Pass project: done, in progress, risks, help needed."

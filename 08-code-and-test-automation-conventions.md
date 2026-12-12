# Code and Test Automation Conventions

> Template: change the tool names to match your real stack.

## Assumed stack (edit to match)
| Layer | Tech | Test tools |
|---|---|---|
| Backend APIs | [Node.js / Java / Python] | Unit: [Jest / JUnit / pytest]; API: [pytest + requests / Postman-Newman / REST Assured] |
| Web portal | [React] | Unit: [Jest + Testing Library]; E2E: Playwright |
| Mobile apps | [Flutter / React Native / native] | [Appium / Detox / Flutter integration tests] |
| Device firmware | [C/C++] | [Unity / GoogleTest] + HIL bench |
| Device simulation | Controller & camera simulators | Used for API and E2E tests without hardware |
| CI | GitHub Actions / GitLab CI | Runs unit + API on every PR/MR; E2E nightly; HIL weekly |

## Test pyramid
- **Unit (most):** access decision logic, schedule maths, APB rules, pass validity, masking functions.
- **API/integration:** credential CRUD, event ingestion, offline event sync, role permissions.
- **E2E (few, critical):** visitor invite → QR scan (simulated) → event visible in portal; alarm → acknowledge.
- **HIL (bench):** real reader/controller/barrier for release candidates.

## Naming
- Test files: `<module>.test.ts` / `test_<module>.py` / `<Module>Test.java`
- Test names describe behaviour: `denies_pass_before_start_time`, `syncs_offline_events_in_order`.
- Tag tests with story and rule: `# story: #123  rule: BR-13`.

## Rules for AI-generated tests (Copilot / Duo)
1. A human reviews every generated test before merge.
2. Each generated test must assert a **specific** expected value; no tests that only check "no error".
3. Cover negative and boundary cases, not just the happy path.
4. Use fixtures/factories with fake data; never real credentials, keys, phone numbers or video.
5. Never weaken an assertion just to make a failing test pass. If the code is wrong, raise a bug.
6. Time-based tests must freeze/mock the clock (no `sleep`).
7. Tests must not depend on real devices or internet; use the simulators.

## Example unit test (Python, pytest)
```python
# story: #123  rule: BR-13
from datetime import datetime
from access.visitor_pass import VisitorPass, check_pass

def make_pass(**kw):
    base = dict(pass_id="TEST-PASS-001", gates={"MAIN"},
                start=datetime(2026, 12, 12, 10, 0), end=datetime(2026, 12, 12, 12, 0),
                single_entry=True, used=False, revoked=False)
    base.update(kw)
    return VisitorPass(**base)

def test_grants_inside_window_at_allowed_gate():
    assert check_pass(make_pass(), "MAIN", datetime(2026, 12, 12, 10, 30)).granted

def test_denies_before_start_time():
    r = check_pass(make_pass(), "MAIN", datetime(2026, 12, 12, 9, 59))
    assert not r.granted and r.reason == "PASS_NOT_YET_VALID"

def test_denies_exactly_at_end_time():
    r = check_pass(make_pass(), "MAIN", datetime(2026, 12, 12, 12, 0))
    assert not r.granted and r.reason == "PASS_EXPIRED"

def test_denies_reused_single_entry_pass():
    r = check_pass(make_pass(used=True), "MAIN", datetime(2026, 12, 12, 10, 45))
    assert not r.granted and r.reason == "PASS_ALREADY_USED"

def test_denies_gate_not_on_pass():
    r = check_pass(make_pass(), "WAREHOUSE", datetime(2026, 12, 12, 10, 30))
    assert not r.granted and r.reason == "GATE_NOT_ALLOWED"
```

## Pull / merge request checklist
- [ ] Linked issue and BR IDs in description
- [ ] Unit tests added/updated; API tests for new endpoints
- [ ] Offline/failure case covered where relevant
- [ ] No secrets, real personal data or customer site names
- [ ] Audit log / access event written for new actions
- [ ] Release note line added

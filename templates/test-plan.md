# Test plan — [feature name]

**Feature:** [name]  
**Owner:** [name]  
**Date:** [YYYY-MM-DD]  
**Release target:** [version / date]

## 1. In scope

[List the user journeys, APIs, and edge cases this plan covers. Be specific:
"guest checkout with saved card" not "checkout."]

## 2. Out of scope

[Explicitly list what this plan does not cover and why: third-party payment
sandbox unavailable, admin panel v2 not yet built, performance below X RPS.]

## 3. Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [risk] | High/Med/Low | High/Med/Low | [what we do about it] |

## 4. Test cases

| ID | Case | Type | Data | Automation? | Pass criteria |
|----|------|------|------|-------------|---------------|
| [TC-1] | [one behavior] | E2E / API / manual | [fixture name] | Yes / No | [observable outcome] |

Every automated case names its fixture and its observable pass criterion.

## 5. Test data

[List fixtures, seeded users, and any data setup. State how data is reset
between runs.]

## 6. Environments

| Environment | Used for | Notes |
|-------------|----------|-------|
| Local dev | Case authoring, quick iteration | |
| Preview (per PR) | E2E on every change | Deploys automatically |
| Staging | Release-candidate run | Mirrors production |

## 7. Schedule

| Milestone | Date | Owner |
|-----------|------|-------|
| Plan review | [date] | [name] |
| Test cases written | [date] | [name] |
| Automation complete | [date] | [name] |
| Release-candidate run green | [date] | [name] |
| Sign-off | [date] | [name] |

## 8. Exit criteria

- [ ] All automated cases green on preview.
- [ ] No new tests with `retries`, `waitForTimeout`, or `.only`.
- [ ] Critical journeys pass end to end.
- [ ] Product and engineering sign-off recorded above.

# Risk matrix — [project name]

Scores: likelihood and impact are each High / Medium / Low. Priority =
likelihood × impact. Review the matrix at the start of every audit sprint and
after each production incident.

## Scoring

| Likelihood \ Impact | Low | Medium | High |
|---------------------|-----|--------|------|
| High | Medium | High | Critical |
| Medium | Low | Medium | High |
| Low | Low | Low | Medium |

## Register

| ID | Risk | Likelihood | Impact | Priority | Mitigation | Owner | Review date |
|----|------|------------|--------|----------|------------|-------|-------------|
| R-1 | Login test flakes on slow CI runners | High | High | Critical | Replace waitForTimeout with response wait; retries: 0 | [name] | [date] |
| R-2 | Suite runs serial (`mode: serial`) | Medium | High | High | Run fully parallel; isolate test state | [name] | [date] |
| R-3 | Tests assert implementation details (class names) | High | Medium | High | Switch to role-based locators and data-testid | [name] | [date] |
| R-4 | Test data collides between parallel runs | Medium | Medium | Medium | Seeded, unique-per-run fixture data | [name] | [date] |
| R-5 | No assertions on API response shape | Medium | Medium | Medium | Add Zod/JSON schema checks | [name] | [date] |

## Escalation

Critical-priority risks are raised at the engagement kickoff and reviewed
weekly until mitigated. Medium and Low risks are reviewed at sprint
boundaries.

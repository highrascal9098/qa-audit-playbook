# Test strategy — [project name]

**Prepared by:** [name, role]  
**Prepared for:** [stakeholders]  
**Date:** [YYYY-MM-DD]  
**Status:** Draft / Reviewed / Approved

## 1. Purpose and scope

This strategy defines how [product] is tested, what quality means for it, and
where effort is spent. It covers [in scope: platforms, user journeys,
integrations] and explicitly excludes [out of scope: e.g. third-party
services we don't control, performance below load-test threshold, mobile
tablet landscape].

One sentence the whole team can quote: "[one-sentence quality aim]."

## 2. Quality goals

| Goal | Target | How we measure |
|------|--------|----------------|
| Critical journeys succeed in production | 99.9% of key actions complete without error | Synthetic probes + error tracking |
| Feedback on a merged PR | < 10 minutes for unit/lint, < 20 minutes for E2E | CI timings |
| Flaky tests | Zero tests with retries enabled; < 1% suite rerun rate | CI reruns per week |
| Suite maintenance time | < 10% of a sprint | Team estimate |

## 3. Risk-based coverage

Not everything needs a test. Coverage follows risk: likelihood × impact on
the user and the business.

| Area | Risk | Coverage | Method |
|------|------|----------|--------|
| Sign-up / sign-in | High | Every path, incl. lockouts and expired tokens | E2E + API |
| Checkout / payments | High | All card types, declines, retries | E2E + contract tests |
| Search & filters | Medium | Core queries, zero results, pagination | E2E |
| Marketing pages | Low | Links, SEO meta, accessibility smoke | Light E2E |

See `templates/risk-matrix.md` for the full scoring.

## 4. Environments and test data

- **Local:** each developer runs the suite against a local stack with seeded fixtures.
- **Preview:** every PR deploys a preview environment; E2E runs there before merge.
- **Staging:** mirrors production config; used for the audit sprint and release-candidate runs.
- **Production:** synthetic probes only, no write-heavy journeys that create real customer records.

Test data is deterministic: fixed users, fixed dates, seeded IDs. Never
generate test data with `Math.random()` or timestamps derived from `Date.now()`
in assertions. Personal data is never used in test environments.

## 5. Automation approach

- Framework: Playwright + TypeScript (see
  `github.com/highrascal9098/playwright-ts-framework` for the reference shape).
- UI tests use role-based locators (`getByRole`, `getByLabel`) or
  `data-testid` attributes. No `:nth-child`, no brittle class chains.
- No `waitForTimeout`, no `setTimeout`, no `page.pause`, no `networkidle`.
  Wait for a response or a UI state instead.
- `retries: 0`. A flaky test is fixed or deleted, not retried into green.
- Tests run fully parallel in CI; each test owns its setup and tears down
  its own state. No shared session between tests unless the product
  requires it (then one login per session, not per test).
- One behavior per test; test names read like sentences.

## 6. Entry and exit criteria

**Entry:** build deploys to preview, test credentials exist, one person can
answer product questions.

**Exit:** suite green on main with no `fixme`/`skip` left behind, all
critical journeys automated, findings logged in the issue tracker with
owners and due dates.

## 7. Metrics that matter

- Pass/fail rate per run on main.
- Flake rate: tests that pass on rerun without code change.
- Mean time to detect (MTTD): minutes from breaking change to failing CI.
- Coverage of critical journeys (% of revenue-critical paths automated).
- Suite runtime trend (should not grow by more than 10% per month).

## 8. Review cycle

Reviewed every quarter and after any production incident where tests failed
to detect the problem. Owner: [QA lead].

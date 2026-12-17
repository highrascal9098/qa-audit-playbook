# Audit report — Acme Storefront (sample)

**STATUS: FICTIONAL SAMPLE.** Acme Storefront is an invented e-commerce site.
This report is a worked example only — it describes no real client, no real
codebase, and no real metrics. Names, numbers, and findings are fabricated
for illustration.

**Audited by:** Unnamed QA contract team (sample)  
**Date:** 2026-01-12  
**Suite:** acme-storefront / e2e (Playwright, TypeScript)  
**Status:** Final (sample)

## Executive summary

The Acme Storefront suite has 118 tests and is green 84% of the time on
main. Four tests — all in the login flow — account for 61% of all reruns,
and the suite runs with `retries: 2`, which means failures are quietly
retried into green. The login test itself uses `waitForTimeout` after the
submit click, so it passes when the network is slow and fails when it isn't.
Recommendation: a two-week fix sprint focused on the login flow, retries
removed, and `networkidle` replaced with response waits before any new
coverage is added.

## 1. Suite health scorecard

| Metric | Value | Target | Verdict |
|--------|-------|--------|---------|
| Total tests | 118 | — | — |
| Pass rate (main, last 30 runs) | 84% | ≥ 99% | Fail |
| Flaky tests (rerun without change) | 7 | 0 | Fail |
| Tests with retries enabled | 118 (suite-level `retries: 2`) | 0 | Fail |
| Average suite runtime | 14:22 | < 15 min | Pass |
| Critical journeys covered | 5 of 5 | 100% | Pass |
| Tests missing assertions | 3 | 0 | Fail |

## 2. Flaky test register

| Test (file:line) | Failure mode | First seen | Reruns | Disposition |
|------------------|--------------|------------|--------|-------------|
| login.spec.ts:22 | redirects to `/account` before the form posts; race | 2025-11-20 | 18 | Fix |
| login.spec.ts:47 | password field not attached after redirect back to login | 2025-11-21 | 12 | Fix |
| cart.spec.ts:89 | cart count updated by a background polling request | 2025-12-02 | 9 | Fix |
| checkout.spec.ts:14 | `networkidle` never fires because of a heartbeat request | 2025-11-28 | 7 | Fix |
| profile.spec.ts:31 | uploaded avatar CDN URL varies by environment | 2025-12-10 | 5 | Delete |

## 3. Coverage gaps

| User journey | Covered? | Gap | Recommendation |
|--------------|----------|-----|----------------|
| Guest checkout | Yes | — | — |
| Saved-card payment | Partial | decline path not covered | Add API + E2E decline cases |
| Password reset | No | no test at all | Add E2E journey |
| Order history | Yes | — | — |

## 4. Keep / fix / delete

| Test or file | Decision | Reason | Effort |
|--------------|----------|--------|--------|
| login.spec.ts | Fix | Covers a real risk; flaky due to waits | 1 day |
| cart.spec.ts:89 | Fix | Brittle polling assertion | 2 hours |
| checkout.spec.ts:14 | Fix | `networkidle` unsuitable | 1 hour |
| profile.spec.ts:31 | Delete | Tests CDN behavior outside our control | 30 min |

## 5. Prioritized 2-week plan (sample)

| Week | Action | Owner | Done when |
|------|--------|-------|-----------|
| 1 | Rewrite login waits: wait for `/session` response, not fixed sleep | QA lead | Login tests stable 10 runs |
| 1 | Set `retries: 0` in `playwright.config.ts`; fix or delete failures it exposes | QA lead | Config committed, suite green |
| 1 | Replace `networkidle` in checkout with `waitForResponse('/order')` | QA lead | Checkout test stable |
| 2 | Add password-reset E2E journey with assertions | QA engineer | New test passes on preview |
| 2 | Delete profile avatar test; add contract check for avatar upload API | QA engineer | Suite count reduced by 1 |

## 6. Sign-off

QA: [sample] — 2026-01-12  
Product/engineering: [sample] — 2026-01-12

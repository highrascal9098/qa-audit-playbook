# Playwright code review checklist

Apply to every PR that touches tests. Review the diff, not the whole suite,
unless it's the first review of a new file.

## Locators

- [ ] Role-based first: `getByRole`, `getByLabel`, `getByPlaceholder`,
  `getByTestId`.
- [ ] No `:nth-child`, `:nth-of-type`, or positional `li[n]` selectors.
- [ ] No brittle chains like `.nav .menu li a[href*="checkout"]`.
- [ ] Locators live in page objects, not inline in tests (or have a clear
  reason to be inline).

## Waits and timing

- [ ] No `waitForTimeout`, `setTimeout`, or `page.pause` anywhere.
- [ ] No `networkidle`; wait for a specific response/request or UI state.
- [ ] Actions rely on Playwright's auto-waiting; no manual sleeps "just in
  case."
- [ ] Assertions use auto-waiting matchers (`toBeVisible`,
  `toContainText`, `toHaveCount`).

## Fixtures and isolation

- [ ] Each test seeds its own state; no shared cart/user/session between
  tests unless the product genuinely shares it.
- [ ] No `.only`, `fit`, or `describe.only` left in the diff.
- [ ] Fixtures are typed (`test.extend`) and named for what they provide.
- [ ] Test data is deterministic: no `Math.random()`, no `Date.now()` in
  assertions.

## Assertions

- [ ] Every test has at least one assertion.
- [ ] Assertions check product behavior, not implementation (text/role,
  not CSS classes).
- [ ] One behavior per test; test names read like sentences.
- [ ] Negative paths covered: invalid input, declined card, expired token.

## CI and parallelism

- [ ] `retries: 0` in config (or a documented exception with an issue
  linked).
- [ ] Tests run fully parallel; no `mode: serial`.
- [ ] Suite runtime stays within the agreed budget; slow tests flagged.
- [ ] Failures leave trace/screenshot/video on failure only.

## Readability

- [ ] A new engineer can tell what a test verifies from its name alone.
- [ ] Page-object methods expose intent (`addTodo`, `checkout.payWithCard`),
  not selectors.
- [ ] No commented-out code or debug leftovers in the diff.

## Severity guide for review comments

- **Block:** flakiness risk (waitForTimeout, retries > 0, .only committed),
  missing assertions, tests that can't run in CI.
- **Major:** brittle locators, networkidle, shared mutable state between
  tests.
- **Minor:** naming, formatting, missing tags.

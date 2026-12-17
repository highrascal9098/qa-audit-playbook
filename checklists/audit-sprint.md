# Audit sprint — 1–2 week plan

Use this to structure a suite audit. Days are working days; adjust for the
engagement length. Outputs: suite health scorecard, flaky test register,
keep/fix/delete decisions, and a prioritized 2-week plan (see
`templates/audit-report.md`).

## Prep (before day 1)

- [ ] Repo access and one product contact booked.
- [ ] CI access so you can see run history and flake patterns.
- [ ] `qa-flake-audit` run against the suite; save the report as an input,
  not as the conclusion.

## Day 1 — Kickoff and scope

- [ ] 30-minute call: what breaks, what's slow, what the team trusts.
- [ ] Inventory: test count, frameworks, browsers, CI provider, run cadence.
- [ ] Define "critical journeys" with the team (usually 5–10).
- [ ] Deliverable: written scope and audit schedule.

## Days 2–3 — Read the suite

- [ ] Run the suite locally on main; note failures and setup time.
- [ ] Read `playwright.config.ts` (or equivalent): retries, workers,
  `fullyParallel`, timeout values.
- [ ] Run `qa-flake-audit` and review every rule hit: waitForTimeout,
  .only, page.pause, networkidle, nth-child, Math.random, setTimeout,
  retries, serial mode.
- [ ] Check test naming: does each name say what it verifies?
- [ ] Deliverable: annotated list of smells with file:line references.

## Days 4–5 — Flaky test register

- [ ] Pull CI run history (last 20–30 runs on main).
- [ ] Identify tests that pass on rerun without code change.
- [ ] Reproduce each locally 3–5 times.
- [ ] Classify: race condition, bad locator, shared state, external
  dependency, or retry-masked.
- [ ] Deliverable: flaky test register with first-seen date and rerun count.

## Day 6 — Coverage gaps

- [ ] Map critical journeys to tests; mark covered / partial / missing.
- [ ] Check for tests without assertions.
- [ ] Check API coverage: are there schema/contract checks below the UI?
- [ ] Deliverable: coverage-gap table with recommendations.

## Day 7 — Keep / fix / delete

- [ ] For every flagged test decide: keep, fix, or delete.
- [ ] Create one issue per fix/delete with file:line, steps, expected vs
  actual, severity.
- [ ] Deliverable: keep/fix/delete table with effort estimates.

## Days 8–9 — Draft the audit report

- [ ] Write the executive summary and scorecard (`templates/audit-report.md`).
- [ ] Prioritize the 2-week plan by risk and effort.
- [ ] Review draft with the team; incorporate corrections.

## Day 10 — Walkthrough and handover

- [ ] 60-minute walkthrough: findings, register, plan.
- [ ] Agree owners and due dates for every fix.
- [ ] Commit the report and link it from the retro/release notes.

## Rules of thumb

- A test that fails for the wrong reason is worse than no test.
- Delete tests that test dead code or duplicate another test one-for-one.
- Never "fix" flakiness with retries.

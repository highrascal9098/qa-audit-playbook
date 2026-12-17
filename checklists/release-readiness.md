# Release readiness

Run this checklist before tagging a release or shipping a new suite version.

## Suite health

- [ ] Suite green on `main` for the last 10 consecutive runs.
- [ ] No flaky failures (pass-on-rerun without change) in the last 10 runs.
- [ ] `retries: 0` across all projects in config.
- [ ] No `.only`, `fit`, or `describe.only` anywhere.
- [ ] Average runtime within budget; no single test over [30s].

## Coverage

- [ ] All critical journeys ([list]) automated and passing.
- [ ] Every automated test has at least one assertion.
- [ ] API contract checks run for changed endpoints.
- [ ] Coverage gaps from the last audit have tickets or accepted-risk notes.

## Environments and data

- [ ] Release candidate deployed to staging; full suite run there.
- [ ] Test data reset between runs; no production data in test environments.
- [ ] Credentials used by tests are non-privileged and rotated.

## Rollback and observability

- [ ] Rollback plan documented and tested (previous tag known good).
- [ ] Synthetic probes configured for post-release smoke checks.
- [ ] On-call knows how to disable the suite if it misfires.

## People

- [ ] QA sign-off: [name, date]
- [ ] Engineering sign-off: [name, date]
- [ ] Product aware of release date and scope: [name, date]

If any box is unchecked, the release does not ship.

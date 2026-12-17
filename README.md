# qa-audit-playbook

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Practical QA audit templates and checklists: test strategy, audit report,
audit sprint, risk matrix, Playwright code review, release readiness.

Working documents for the Unnamed QA contract team — Sriniketh (QA
Architect, Playwright + TypeScript) and Nithya (Business Manager). Copy a
template into your engagement repo, fill in the bracketed fields, and commit
it next to the code it describes. An audit output is a record: review it,
act on it, don't file it.

## Contents

| File | What it is |
|------|------------|
| `templates/test-strategy.md` | Scope, quality goals, risk-based coverage, environments/data, automation approach, entry/exit criteria, metrics that matter |
| `templates/audit-report.md` | Executive summary, suite health scorecard, flaky test register, coverage gaps, keep/fix/delete, prioritized 2-week plan |
| `templates/test-plan.md` | Feature, in/out of scope, risks, test cases, data, environments, schedule |
| `templates/risk-matrix.md` | Likelihood × impact scoring with mitigations |
| `checklists/audit-sprint.md` | Day-by-day plan for a 1–2 week audit sprint |
| `checklists/playwright-code-review.md` | Locators, waits, fixtures, isolation, test data, assertions, CI/parallelism, readability |
| `checklists/release-readiness.md` | Pre-release checks before shipping a suite or release |
| `examples/sample-audit-report.md` | Clearly fictional "Acme Storefront" sample report |

## Using the templates

1. Duplicate the template into your engagement repo (for example
   `docs/audits/<client-slug>/`).
2. Replace every `[bracketed field]`. Delete sections that don't apply; don't
   invent content to fill space.
3. Commit the finished audit next to the suite it covers, and link it from
   the sprint retro or release notes.

## Related

- `github.com/highrascal9098/qa-flake-audit` — flakiness audit CLI referenced
  by the audit-sprint checklist and Playwright code review.
- `github.com/highrascal9098/playwright-ts-framework` — reference framework
  the templates assume you are auditing or building toward.

## License

MIT © 2026 Unnamed

# Audit report — [suite / project name]

**Audited by:** [name]  
**Date:** [YYYY-MM-DD]  
**Suite:** [repo + branch/commit]  
**Status:** Draft / Final

## Executive summary

Two to four sentences: overall health, the biggest risk, and the single
recommended next step. Include the suite health scorecard number (see
section 2).

> Example framing: "The suite has 142 tests and is green 82% of the time on
> main. Three tests account for half of all reruns. Recommend a two-week
> fix sprint before adding new coverage."

## 1. Suite health scorecard

| Metric | Value | Target | Verdict |
|--------|-------|--------|---------|
| Total tests | [n] | — | — |
| Pass rate (main, last 30 runs) | [%] | ≥ 99% | Pass / Watch / Fail |
| Flaky tests (rerun without change) | [n] | 0 | — |
| Tests with retries enabled | [n] | 0 | — |
| Average suite runtime | [m:ss] | < 15 min | — |
| Critical journeys covered | [%] | 100% | — |
| Tests missing assertions | [n] | 0 | — |

## 2. Flaky test register

| Test (file:line) | Failure mode | First seen | Reruns | Disposition |
|------------------|--------------|------------|--------|-------------|
| [spec.ts:12] | [e.g. login race after redirect] | [date] | [n] | Fix / Delete / Retire |

Each entry links to the issue created for it.

## 3. Coverage gaps

| User journey | Covered? | Gap | Recommendation |
|--------------|----------|-----|----------------|
| [journey] | Yes / No / Partial | [what's missing] | [add API test / add E2E / accept risk] |

## 4. Keep / fix / delete

| Test or file | Decision | Reason | Effort |
|--------------|----------|--------|--------|
| [file] | Keep | Valuable, stable | — |
| [file] | Fix | Flaky but covers a real risk | [hours] |
| [file] | Delete | Duplicates another test, or tests dead code | — |

## 5. Prioritized 2-week plan

| Week | Action | Owner | Done when |
|------|--------|-------|-----------|
| 1 | Fix or delete the top 5 flaky tests | [name] | Suite rerun rate < 1% |
| 1 | Remove retries from config; set `retries: 0` | [name] | CI config committed |
| 2 | Add missing assertions to [n] tests | [name] | Zero tests without assertions |
| 2 | Automate [critical journey] end to end | [name] | Test passes on preview |

## 6. Sign-off

QA: [name] — [date]  
Product/engineering: [name] — [date]

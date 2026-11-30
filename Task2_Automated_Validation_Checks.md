# Task 2: Automated Validation Checks
## Digital Oral History Archive

Each check below maps to a criterion in Task 1. The actual-result column contains **illustrative sample output** to demonstrate how a CI report can be completed. It is not execution evidence from a real application.

| Quality attribute | Automated validation check | Expected result | Actual result (sample) | Pass/Fail |
|---|---|---|---|---|
| Functional correctness | Integration test calls `POST /interviews/{id}/publish` for an interview with no permission, expired permission, and permission limited to internal use. | Each unauthorized publication request returns a rejection (for example HTTP 403/422); publication state remains `draft` or `restricted`. | 3 negative cases rejected; status remained `draft` in all cases. | Pass |
| Security | API integration test creates private, restricted, unpublished, and public interviews, then queries public search and checks records, snippets, facets, and counts. | Only public and published interviews are returned or reflected in public metadata. Direct unauthenticated access to private records is denied. | Public search returned 2 eligible records; 0 private/unpublished records leaked; private direct request returned 404. | Pass |
| Functional correctness | Parameterized API test omits each required metadata field one at a time and attempts to save the interview. | Every incomplete request is rejected with a field-specific validation message; database contains no invalid record. | 5/5 incomplete submissions rejected; 0 invalid records stored. | Pass |
| Performance | Load test searches 10,000 indexed interviews with 50 concurrent virtual users for 5 minutes; capture p95 latency and error rate. | p95 latency ≤ 2.0 seconds and error rate < 1%. | p95 = 1.42 seconds; error rate = 0.3%. | Pass |
| Reliability | Automated regression test repeats create, update, permission-check, and search operations 100 times; inspect exceptions and data consistency. | 100/100 iterations complete without unhandled exceptions, data corruption, or inconsistent permission state. | 100/100 iterations completed; 0 unhandled exceptions; consistency assertions passed. | Pass |
| Maintainability | CI runs `ruff check .` (or equivalent linter), static type checking, and unit tests with coverage reporting. | No lint/type errors and line coverage ≥ 80%. | Lint: 0 errors; type check: 0 errors; line coverage: 86%. | Pass |
| Security | CI runs dependency vulnerability and static application security scans; fail the build for critical/high findings or exposed secrets. | 0 critical/high vulnerabilities and 0 detected secrets in the change. | 0 critical; 0 high; 1 medium dependency advisory recorded for triage; 0 secrets detected. | Pass |
| Usability | Browser automation checks required-field labels, validation messages, tab order, and keyboard-only form submission. | All required fields have accessible labels; errors are understandable; all form controls are keyboard operable. | 5/5 required labels found; error messages associated with fields; keyboard submission successful. | Pass |

### Example failing outcomes
The pipeline must also demonstrate that quality gates detect regressions. Examples:

| Failure scenario | Expected automated outcome | Example actual result | Pass/Fail |
|---|---|---|---|
| Publication attempted without permission, but API publishes it | Test expects rejection and unchanged publication state. | API returned HTTP 200 and status `published`. | Fail |
| Private interview appears in public search | Test expects zero private records in results and metadata. | 1 private interview appeared in results. | Fail |
| Search p95 exceeds the threshold | Test expects p95 ≤ 2.0 seconds. | p95 = 2.8 seconds. | Fail |

A failed mandatory check must fail the CI job and block merging. The pipeline should preserve the failing test name, assertion/error message, relevant logs, commit SHA, and run ID so the defect can be reproduced.

### Suggested test implementation approach
- **Unit tests:** permission-rule evaluation, required-field validation, and search visibility predicates.
- **Integration/API tests:** publication endpoint, interview creation endpoint, public search endpoint, and direct-record authorization.
- **Performance tests:** a repeatable load-test script against a seeded 10,000-record dataset.
- **Reliability tests:** repeated workflow execution and database consistency assertions.
- **Static checks:** formatter/linter, type checker, dependency scanner, and secret scanner.
- **UI tests:** browser automation for labels, error feedback, and keyboard navigation.

Use test fixtures with fictional interviewees and synthetic recordings. Never use real private interview data in CI.

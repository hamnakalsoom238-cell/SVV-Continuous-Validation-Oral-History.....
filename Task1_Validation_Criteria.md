# Task 1: Software Quality Validation Criteria
## Digital Oral History Archive

The following criteria convert the archive's known quality problems into measurable and testable requirements.

| Quality attribute | Validation criterion | Expected result |
|---|---|---|
| Functional correctness | Attempt to publish an interview with no permission record, an expired permission, or a permission that does not authorize public release. | The publication request is rejected with a clear validation error; the interview remains unpublished. Only an active permission explicitly authorizing the requested publication scope allows publication. |
| Security | Submit a public-search request for an interview marked private, restricted, or unpublished. Also inspect the response payload and result count. | No private or unpublished interview appears in public results, snippets, autocomplete, facets, or result counts. Unauthorized direct access is denied. |
| Functional correctness | Submit interview records with each required field missing in turn: interview title, interviewee name, interview date, recording reference, and permission status/reference. | Server-side validation rejects incomplete records and identifies the missing fields. No incomplete record is persisted. |
| Performance | Run a representative search over 10,000 indexed interviews with 50 concurrent virtual users for 5 minutes. Measure response time. | Search response time is at most 2 seconds at the 95th percentile (p95), and error rate is below 1% during the test. Record the test environment and dataset size. |
| Reliability | Execute the critical interview create, update, permission-check, and search test suite 100 times in a controlled test environment. | All 100 iterations complete without an unhandled exception, data corruption, or inconsistent permission state. Transient failures are logged and handled safely. |
| Maintainability | Run automated linting and static type checks, and measure unit-test line coverage. | Lint and type checks report no errors; unit-test line coverage is at least 80%. Any approved exception is documented and reviewed. |
| Security | Run dependency and static application security scans on each pull request. | No unresolved critical or high-severity vulnerability or secret exposure is present in the proposed change. Medium/low findings are recorded and triaged. |
| Usability | Verify that the interview submission form labels required fields, explains validation errors, and supports keyboard-only completion. | All required fields have programmatic labels; errors identify the field and corrective action; the complete form can be operated using a keyboard. |

### Measurement notes
- Performance tests must use a documented, repeatable dataset and test environment. The 2-second p95 target is a proposed service-level threshold for this lab.
- Permission must be checked on the server at publication time; hiding a button in the user interface is not sufficient.
- Public-search filtering must be enforced before results, snippets, facets, and counts are generated.
- Coverage is a supporting maintainability indicator, not proof that the tests are effective. Permission and privacy tests must explicitly cover negative/denied cases.

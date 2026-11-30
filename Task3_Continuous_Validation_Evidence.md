# Task 3: Continuous Validation Evidence
## Digital Oral History Archive

For every CI execution, the pipeline should generate and preserve the following evidence. Each evidence package must be linked to the repository, branch, commit SHA, workflow run ID, and execution timestamp.

| Evidence required | Information to be recorded |
|---|---|
| Validation test results | Total tests executed, passed, failed, skipped, and errored; test names; duration; JUnit/XML or equivalent machine-readable report. |
| Quality check outcomes | Each quality attribute/check name, requirement or threshold, measured result, and whether the criterion was satisfied. |
| Failed validation conditions | Failed test/check name, expected versus actual result, assertion or error message, relevant log excerpt, severity, and failure timestamp. Avoid storing passwords, tokens, or private interview content. |
| Software version | Full Git commit SHA, branch or pull-request identifier, repository name, and (if applicable) release tag. |
| Pipeline execution status | Workflow name, run ID, trigger type, start/end time, duration, runner/environment, and final status (`success`, `failure`, or `cancelled`). |
| Validation report | Human-readable summary of all checks, pass/fail status, quality-gate decision, notable warnings, and links/names of detailed reports. |
| Code coverage report | Line/branch coverage percentages, coverage threshold, uncovered files/lines, and machine-readable coverage artifact. |
| Performance test report | Dataset size, virtual-user/concurrency count, test duration, p50/p95/p99 latency, throughput, error rate, and pass/fail against the defined threshold. |
| Security scan report | Scanner/tool and version, scan scope, dependency/static-analysis findings by severity, secret-scan result, and remediation/exception references. |
| Build and test logs | Build output, test runner logs, environment/dependency versions, and diagnostic logs required to reproduce failures, with secrets redacted. |

### Evidence storage and retention
1. Upload reports as CI artifacts at the end of every run, including failed runs (`always()` behavior).
2. Use stable, traceable artifact names such as `validation-evidence-<run-id>-<short-commit-sha>`.
3. Retain evidence for at least 90 days, or longer if the organization's audit or records-retention policy requires it.
4. Restrict access to logs and artifacts that could contain confidential metadata. Do not include interview audio, private transcripts, credentials, or personal data in routine CI artifacts.
5. Keep machine-readable reports (for example JUnit XML, coverage XML, JSON security reports) alongside a concise Markdown/HTML summary.
6. Preserve the commit SHA and run ID in the summary so a reviewer can trace evidence back to the exact source revision.
7. Protect the main branch so required CI checks must pass before a pull request can be merged.

### Example validation summary (illustrative)
| Item | Example recorded value |
|---|---|
| Repository | `SVV-Continuous-Validation-Oral-History` |
| Commit | `a1b2c3d4e5f6...` (illustrative SHA only) |
| Workflow run | `#128` (illustrative run ID only) |
| Tests | 125 total: 123 passed, 2 failed, 0 skipped |
| Coverage | 86% (target ≥ 80%) |
| Performance | p95 = 1.42 s (target ≤ 2.00 s) |
| Security | 0 critical/high findings; 1 medium finding recorded |
| Pipeline status | Failure (two tests failed) |
| Quality-gate decision | Merge blocked until failures are fixed and pipeline is rerun |

**Important:** The summary above is an example of the evidence format, not a real pipeline execution. In a real run, the values must be populated directly from the CI test and scan reports. A pipeline should be marked failed whenever any mandatory quality gate fails, even if other checks pass.

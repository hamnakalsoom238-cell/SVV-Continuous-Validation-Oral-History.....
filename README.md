# SVV – Continuous Validation Evidence in CI Pipelines
## Digital Oral History Archive

### Lab objective
This submission defines measurable software quality criteria, automated validation checks, and evidence to retain for every Continuous Integration (CI) pipeline execution for a Digital Oral History Archive.

The archive stores interviews, manages interviewee publication permissions, and exposes only approved public interviews through search. The pipeline should run automatically for every pull request and every push to the main branch. A change must not be merged when a required quality gate fails.

### Repository contents
| File | Purpose |
|---|---|
| `Task1_Validation_Criteria.md` | Measurable quality attributes, criteria, and expected results |
| `Task2_Automated_Validation_Checks.md` | Automated tests, expected results, example actual results, and pass/fail status |
| `Task3_Continuous_Validation_Evidence.md` | Evidence artifacts and records to preserve per pipeline run |

### CI validation flow
1. Developer pushes a commit or opens/updates a pull request.
2. CI checks out the exact commit and installs pinned dependencies.
3. Static checks run (formatting, linting, type checks, and dependency/security scan).
4. Unit, integration, authorization, and regression tests run.
5. Performance tests run against a controlled test dataset.
6. CI collects test reports, logs, coverage, security scan output, and performance measurements.
7. Quality gates determine the pipeline result. A failed mandatory check blocks merging.
8. Evidence is uploaded as a pipeline artifact and associated with the commit and run ID.

### Example quality gates
- Publication is denied unless explicit, valid permission is recorded.
- Public search returns only interviews whose status is `published` and whose visibility is `public`.
- Required interview metadata is validated on both client and server.
- Search of 10,000 indexed test interviews completes within 2 seconds at the 95th percentile under the defined test environment.
- No critical or high-severity security findings are allowed in the release build.
- Unit/integration test suite and static checks must pass; line coverage target is at least 80%.

### Suggested GitHub Actions workflow
Save the following as `.github/workflows/ci.yml` when implementing the repository. Replace the example commands with the actual project commands and test framework.

```yaml
name: Continuous Validation
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest pytest-cov ruff
      - name: Lint
        run: ruff check .
      - name: Unit and integration tests
        run: pytest --junitxml=validation-results.xml --cov --cov-report=xml --cov-report=term
      - name: Upload validation evidence
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: validation-evidence-${{ github.run_id }}
          path: |
            validation-results.xml
            coverage.xml
            .coverage
          if-no-files-found: warn
```

This workflow is a template: performance, dependency scanning, secret scanning, and application-specific security tests should be added using the project's actual stack. The artifact upload step uses `if: always()` so reports are retained even when a validation step fails.

### Important note about sample results
The `Actual result` and `Pass/Fail` entries in Task 2 are **illustrative sample pipeline results** prepared for this lab. They are not claims that the archive's real source code has been executed. Replace them with observed CI output when the application and tests are available.

### Definition of done
- All criteria in Task 1 have a corresponding automated check in Task 2.
- Every required check has a measurable threshold or unambiguous expected behavior.
- CI records the commit SHA, workflow/run ID, timestamp, test counts, failed checks, and final status.
- Reports and logs are retained as downloadable CI artifacts.
- A failed mandatory quality gate prevents merging to the protected main branch.

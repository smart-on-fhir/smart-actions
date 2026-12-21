# smart-actions
Reusable GitHub workflows and related assets


## Linting Template

The [linting template](./.github/workflows/linting-template.yaml) can be used to lint Python and/or SQL files. The template is not opinionated
about the versions of packages used during linting, but does have a default Python version of
`3.13` if not overridden.

Python linting uses `ruff`, and `pylint` can be enabled to enforce [Google style package imports](https://google.github.io/styleguide/pyguide.html#22-imports).

SQL (including Jinja templates) linting uses `sqlfluff`. 


Calling repositories can reference this template using YAML similar to the following examples.

Default (Run ruff, skip pylint and skip sqlfluff)
```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint:
    uses: smart-on-fhir/smart-actions/.github/workflows/linting-template.yaml@main
```

Set Python version to `3.11`, run ruff, run pylint, run sqlfluff
```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  lint:
    uses: smart-on-fhir/smart-actions/.github/workflows/linting-template.yaml@main
    with:
      PYTHON_VERSION: "3.11"
      SHOULD_LINT_PYTHON: true
      SHOULD_LINT_SQL: true
      SHOULD_RUN_PYLINT: true
```

Pylint linting also supports overriding `PYLINT_PATHS`, a space-separated string of paths to lint,
`PYLINT_PYTHONPATH`, to override the `PYTHONPATH` for pylint, and `RUNNER` to override the
runner used in the job.

## Unit Testing Template 

The [unit testing template](./.github/workflows/unit-testing-template.yaml) can be used to execute
unit tests implemented using pytest, uv, and a `dev` dependency group. This template supports the
following arguments:

- `PYTHON_VERSIONS`: An array of the version of python to unit test against, like ["3.11"],
["3.11", "3.12"].
- `PROJECT_NAME`: The name of the project to generate coverage statistics for, like `cumulus_library`.
- `THRESHOLD_ALL`: Minimum coverage for all python files, Default .98
- `THRESHOLD_NEW`: Minimum coverage for new files in the Pull Request, Default 1
- `THRESHOLD_MODIFIED`: Minimum coverage for modified files in the Pull Request, Default 1
- `USE_XDIST`: Set to `true` to use `pytest-xdist` with `-n auto`.
- `RUNNER`: The runner for the job. Defaults to `ubuntu-24.0.4-arm`.


Calling repositories can reference this template using YAML similar to the following examples.

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  unit-test:
    uses: smart-on-fhir/smart-actions/.github/workflows/unit-testing-template.yaml@main
    permissions:
      contents: read
      pull-requests: write
    with:
      PYTHON_VERSIONS: '["3.11", "3.12"]'
      PROJECT_NAME: cumulus_library
```
        
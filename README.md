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
and `PYLINT_PYTHONPATH`, to override the `PYTHONPATH` for pylint.

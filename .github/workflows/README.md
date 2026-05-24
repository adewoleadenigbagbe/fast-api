# GitHub Workflows

This directory contains CI/CD workflows for the FastAPI application.

## CI Workflow

The `ci.yml` workflow runs on every push and pull request to `main` and `develop` branches.

It performs:
- Code linting with flake8
- Format checking with black
- Type checking with mypy
- Unit tests with pytest
- Coverage reporting

### Running Locally

To test workflows locally, you can use [act](https://github.com/nektos/act):

```bash
act push
```

## Adding New Workflows

Follow the [GitHub Actions documentation](https://docs.github.com/en/actions) when creating new workflows.

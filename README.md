# semantic-pypi-template

Publication-only extension of [semantic-basic-template](https://github.com/disafronov/semantic-basic-template) for Python distributions.

The shared `.github/workflows/pypi.yml` publishes distributions when a release tag is pushed. It does not define linting, tests, dependency audits, or release policy; consumers own those checks and inherit the common semantic-release workflow separately.

## Publication contract

| Git tag | Required `[project].version` | Destination |
| --- | --- | --- |
| `v1.2.3-rc.1` | `1.2.3rc1` | [TestPyPI](https://test.pypi.org/) |
| `v1.2.3` | `1.2.3` | [PyPI](https://pypi.org/) |

Tags use the same strict SemVer / RC pattern as `semantic-docker-template`. Other `v*` tags fail validation. Versions with leading zeros, arbitrary prerelease identifiers, and build metadata are not accepted.

The workflow verifies the static `[project].version` in `pyproject.toml`, builds an sdist and wheel using `uv build`, validates distribution metadata with `twine check --strict`, and publishes the exact uploaded build artifacts. It does not require a specific build backend.

The publishing job alone receives GitHub Actions `id-token: write`. Repositories without a root `pyproject.toml` skip the build and publication jobs (the same manifest guard used by `semantic-npm-template`). A present manifest is treated as a package declaration and must contain a static `[project].version` matching the tag. This also keeps the template repository from trying to publish itself.

## Trusted Publishing setup for consumers

Register a GitHub Actions **Trusted Publisher** for the package in **both** [PyPI](https://pypi.org/) and [TestPyPI](https://test.pypi.org/), using:

- GitHub owner: the consumer repository owner.
- Repository: the consumer repository name.
- Workflow filename: `pypi.yml`.
- GitHub environment: leave unset (the workflow does not declare one).

The publishers are configured separately for PyPI and TestPyPI; no API tokens are required.

When migrating an existing consumer, update its Trusted Publisher registrations from `publish.yml` / `publish-rc.yml` to `pypi.yml` **and remove the old workflows**, so that one tag does not trigger duplicate publication attempts.

The `semantic-basic-template` files are inherited through the existing template synchronizer. This repository contributes only the additional publishing workflow.

<!-- Keep this repository marked as a GitHub template so inherited workflow updates trigger downstream releases. -->

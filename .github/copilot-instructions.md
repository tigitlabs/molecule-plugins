# Project Guidelines

## Overview

Monorepo of [Ansible Molecule](https://molecule.readthedocs.io/) driver plugins (azure, containers, docker, ec2, gce, openstack, podman, vagrant). Each plugin lives in `src/molecule_plugins/<name>/` with a `driver.py` subclassing `molecule.api.Driver`, a `cookiecutter/` template, and optional `playbooks/`.

## Code Style

- **Python**: Formatted with **ruff** (line length 88, Black style). Target: Python 3.10+.
- **JSON/TOML**: Formatted with **Biome** (sorted keys, unsafe mode).
- **Ansible playbooks**: Linted with **ansible-lint**; mock module `vagrant`.
- **Spell check**: cspell + codespell; custom dictionary in `.config/dictionary.txt`.
- Use `from molecule import logger; LOG = logger.get_logger(__name__)` for logging.
- Type hints marker (`py.typed`) is present but strict typing is not enforced.

## Architecture

- All drivers register as entry points under `[project.entry-points."molecule.driver"]` in `pyproject.toml`.
- Driver classes inherit from `molecule.api.Driver` and are in `src/molecule_plugins/<name>/driver.py`.
- Playbooks for create/destroy live in `src/molecule_plugins/<name>/playbooks/`.
- Cookiecutter templates for `molecule init scenario` live in `src/molecule_plugins/<name>/cookiecutter/`.
- Plugins must **not** declare Ansible as a direct dependency.

## Build and Test

```bash
# Install dev dependencies (uses uv)
uv sync --all-extras

# Run full test suite
tox -e py

# Run linting (pre-commit + template generation)
tox -e lint

# Run specific test file
pytest test/docker/test_driver.py -v

# Build and validate package
tox -e pkg

# Run pre-commit hooks directly
pre-commit run -a
```

- **Package manager**: uv (lock file: `uv.lock`).
- **Test runner**: pytest with `pytest-helpers-namespace`. Fixtures in root `conftest.py` and per-driver `test/<name>/conftest.py`.
- **CI**: GitHub Actions via reusable workflows from `ansible/team-devtools`. Envs: lint, pkg, py310–py313, devel. Pre-run: `tools/test-setup.sh`.

## Conventions

- **Versioning**: CalVer tags (`vYY.MM.DD`). Version auto-managed by `setuptools_scm`.
- **Test structure**: Unit tests in `test/<name>/test_driver.py`, functional tests in `test/<name>/test_func.py`. Scenarios in `test/<name>/scenarios/`.
- **Driver fixture**: Each test suite provides a `DRIVER` or `driver_name` fixture returning the driver name string (e.g., `"docker"`).
- **Functional tests** may skip if the provider is unavailable (Docker daemon, Podman, Vagrant, cloud credentials).
- **Template generation**: Run `bash tools/generate-templates.sh` to regenerate cookiecutter templates (part of lint).
- **Dependency updates**: Managed by Renovate (config extends `ansible/actions`).

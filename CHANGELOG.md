# Change Log
All notable changes to this project will be documented in this file.

1.4.0 - 2026-12-18
==================
- **Fixed Dependabot security alerts** by updating `urllib3` 2.7.0 → 2.8.1 and `black` 26.5.1 → 26.12.0 in `poetry.lock`, and raised the `black` constraint to `^26.10` so a fresh resolve cannot pick a vulnerable release
- **Added Python 3.15 support** (classifier, CI test matrix, README)
- **Dropped Python 3.12 support**; minimum is now Python 3.13
- **Single source for tool versions**: `.tool-versions` now sets the lint Python version, the Codecov upload version and the Poetry version (updated from 1.8.4 to 2.2.1 to match `poetry.lock`) used by CI
- **Pinned all GitHub Actions** (including `actions/*`, `github/codeql-action/*`, `codecov/codecov-action`, `dependabot/fetch-metadata`) to commit SHAs with the release version in a comment
- **Updated Black `target-version`** to `py313` and moved the lint and coverage jobs from Python 3.14 to 3.15
- **Updated Cursor rule** to list Python 3.13+

1.3.1 - 2026-06-22
==================
- **Fixed compatibility with saml2aws < 2.37.0** — `--stdin-password` is now detected at runtime via `saml2aws login --help`; older binaries fall back to passing the password as a CLI argument

1.3.0 - 2026-06-21
==================
- **Added `awslogin clean` command** to remove expired credentials from `~/.aws/credentials`
- **Fixed credential exposure** — `saml2aws` password is now passed via stdin (not command-line args)
- **Fixed `load_saml2aws_config`** to use `ConfigParser` instead of csv reader, correctly handling values containing `=` (e.g. URLs with query strings)
- **Fixed ARN parsing crash**: use `dict.get()` so an ARN line appearing before its `Account:` line falls back to the account ID as alias instead of raising `KeyError`
- **Fixed `pre_select_options` duplicate entries** when a profile matches both last-selected and a keyword
- **Updated Python support** to 3.12, 3.13, 3.14 (dropped 3.10 and 3.11)
- **Updated dependencies**: `boto3 ^1.43`, `click ^8.4`, `pytest ^9.1`, `black ^26.5`, `flake8 ~7.3`, `yamllint ~1.38`
- **Removed `pytest-gitignore`** (unmaintained, incompatible with pytest 9); replaced with `norecursedirs` config
- **Configured Black** via `[tool.black]` in `pyproject.toml` with `target-version = ["py312", "py313"]`
- **CI improvements**: add Poetry install step to test job; pin Poetry to `1.8.4`; pin all action refs to commit SHAs (`snok/install-poetry`, `gitleaks-action`, `trufflehog`, `snyk/actions`)
- **Restructured documentation**: development workflow and project structure moved from README to CONTRIBUTING

1.2.0 - 2025-10-18
==================
- **Modernized project structure** to match python-repo-template best practices
- **Updated Python support** to 3.10, 3.11, 3.12, and 3.13
- **Changed build system** from setuptools to poetry-core for cleaner, modern builds
- **Moved tests directory** from `saml2awsmulti/tests/` to `tests/` at repo root
- **Updated Makefile** with comprehensive targets matching template:
  - Added `setup-init` for first-time setup
  - Added `install`, `install-dev`, `install-test`, `install-all` targets
  - Renamed `test-coverage` to `test-with-coverage`
  - Renamed `yamllint` to `lint-yaml`
  - Added `lint-python` for Python linting
  - Added `format-python` for code formatting with black
  - Added `pre-commit` for running all quality checks
- **Updated GitHub workflows**:
  - Renamed `build-and-test.yml` to `ci.yml`
  - Added Snyk vulnerability scanning workflow
  - Added Python linting to CI pipeline
  - Improved CI/CD with better path filtering and concurrency controls
- **Updated dependabot.yml** to use Poetry ecosystem only (removed redundant pip)
- **Added cursor rules** (`.cursor/rules/`) for development workflow documentation
- **Added black** to dev dependencies for code formatting
- **Removed setuptools/wheel** from dev dependencies (no longer needed with poetry-core)
- **Updated README.md** with modern structure, badges, and comprehensive documentation
- **Streamlined pyproject.toml** by removing duplicate metadata and using poetry-core

1.1.1 - 2025-10-12
==================
- Migrated from `uv` to Poetry for dependency management to enable Dependabot support
- Added `make update-deps` and `make lock` targets for dependency management
- Updated build system to use Poetry while maintaining setuptools compatibility

1.1.0 - 2024-12-21
==================
- Supported new option `--browser-autofill|-b` to enable browser-autofill in saml2aws

1.0.1 - 2024-05-21
==================
- Test with Python 3.12.
- No longer test with Python 3.8 and Python 3.9.

1.0.0 - 2023-02-15
==================
- Replaced `PyInquirer` with [InquirerPy](https://github.com/kazhala/InquirerPy) - https://github.com/kyhau/saml2aws-multi/issues/20
- Updated to use and support major version updates of `flake8` and `tox`.
- Test with Python 3.11.
- No longer test with Python 3.7.

0.4.0 - 2022-01-25
==================
- Updated `awslogin chained` to support option `--from-profile|-p` for showing chained roles from the ~/.aws/config for the given profile (specified with `from-profile|-p`).

0.3.1 - 2021-10-20
==================
- Support parsing info of AWS account that does not have account alias when calling `saml2aws list-roles`.

0.3.0 - 2021-05-08
==================
- Renamed `--keyword|-k` to `--pre-select|-s`.
- Supported new option `--shortlisted|-l` to show the list of roles having profile name matching the given keyword(s).

0.2.0 - 2020-09-01
==================
- Supported new commands `chained` and `whoami`.
- Fixed loading previously selected role no longer exists.

0.1.0 - 2019-09-30
==================
- Initial version of saml2awsmulti.

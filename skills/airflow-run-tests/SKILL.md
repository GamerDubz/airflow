---
name: airflow-run-tests
description: Run Apache Airflow unit and integration tests with uv and Breeze. Use when choosing pytest commands, picking a --project path, running provider tests, or verifying a change before commit.
---

<!-- SPDX-License-Identifier: Apache-2.0
     https://www.apache.org/licenses/LICENSE-2.0 -->

# Run Airflow tests

`<PROJECT>` is the directory that contains the package's `pyproject.toml`
(e.g. `airflow-core`, `task-sdk`, `providers/amazon`). Prefer the Commands list in
root `AGENTS.md`; it is generated from contributing docs.

## Fast path — uv against workspace sources

```bash
# Single test
uv run --project <PROJECT> pytest path/to/test.py::TestClass::test_method -xvs

# One file / package
uv run --project <PROJECT> pytest path/to/test.py -xvs
uv run --project <PROJECT> pytest path/to/package -xvs

# Scripts distribution
uv run --project scripts pytest scripts/tests/ -xvs
```

If uv fails for missing system dependencies, switch to Breeze:

```bash
breeze run pytest <tests> -xvs
```

## Parallel / matrix suites — Breeze

```bash
breeze testing core-tests --run-in-parallel
breeze testing providers-tests --run-in-parallel
breeze testing core-tests --run-db-tests-only --run-in-parallel
breeze testing core-tests --skip-db-tests --use-xdist
breeze testing providers-tests --test-type "Providers[amazon]"
breeze testing helm-tests --use-xdist
breeze testing task-sdk-tests
```

Helm Kubernetes versions for `breeze testing helm-tests` use a **bare** version
(e.g. `1.35.8`). The separate `breeze k8s` commands use a **`v` prefix**
(e.g. `v1.35.8`) — do not mix them up.

## Static checks before push

```bash
prek run ruff --from-ref <target_branch>
prek run ruff-format --from-ref <target_branch>
prek run --from-ref <target_branch> --stage pre-commit
```

`<target_branch>` is usually `main`. Selective CI preview:

```bash
breeze ci selective-check --commit-ref <commit_with_squashed_changes>
breeze verify          # add --full for the default matrix cell minus static checks
```

## Testing conventions (when writing tests)

- Pytest style, not `unittest.TestCase`.
- Mock with `spec` / `autospec`; prefer `@mock.patch` decorators.
- Use `conf_vars` for config overrides; in `async def` tests use it as a context manager.
- Use `time_machine` for time; do not call `datetime.now()` in tests.
- Mark DB tests with `@pytest.mark.db_test`.
- Cover exactly the behaviour the change introduces — every new behaviour needs a test that
  fails without the change.
- Prefer structured `caplog` assertions over raw `caplog.text` string matching.

SQLite is the default backend; pass `--backend postgres` or `--backend mysql` when the test
needs those. Details: `contributing-docs/09_testing.rst`.

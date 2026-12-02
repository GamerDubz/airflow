---
name: airflow-work-with-providers
description: Develop or change Apache Airflow provider packages (layout, provider.yaml, tests, sync, docs). Use when editing providers/, adding operators or hooks, or preparing provider-only changes.
---

<!-- SPDX-License-Identifier: Apache-2.0
     https://www.apache.org/licenses/LICENSE-2.0 -->

# Work with Airflow providers

Providers live under `providers/` as separate distributions in this uv workspace monorepo.
Guide: `contributing-docs/12_provider_distributions.rst`.

## Layout

```text
providers/<name>/                 # or providers/<org>/<name>/
  pyproject.toml
  provider.yaml                   # integration metadata, deps, optional extras
  src/airflow/providers/...
  docs/
  tests/
    unit/
    integration/
    system/
```

Sync a provider's dev environment:

```bash
uv sync --package apache-airflow-providers-amazon
```

Import provider code from `airflow.providers.<...>` (hooks, operators, sensors, transfers).
Task SDK / core imports stay on `airflow.sdk` / `airflow-core` as documented in `AGENTS.md`.

## Tests for a provider change

```bash
# Focused unit tests via uv
uv run --project providers/amazon pytest providers/amazon/tests/unit -xvs

# Full provider type via Breeze
breeze testing providers-tests --test-type "Providers[amazon]"
breeze testing providers-tests --test-type "Providers[amazon,google]"

# Against a released Airflow version
breeze shell --use-airflow-version <VERSION> --mount-sources providers-and-tests
# then inside the shell: pytest providers/<provider>/tests/...
```

Type-check provider code with Breeze: `breeze run mypy path/to/code`.

## Docs and changelog rules

- Provider docs live in that provider's `docs/` tree; build with `breeze build-docs` when needed.
- **Do not** add newsfragments under `providers/` or `airflow-ctl/`. Release managers regenerate
  provider changelogs from git history. For a user-visible note, edit
  `providers/<provider>/docs/changelog.rst` directly (see `dev/README_RELEASE_PROVIDERS.md`).
- `airflow-core` newsfragments are only for significant upgrade-impacting changes; ordinary
  provider work does not get an `airflow-core` newsfragment.

## Related specialized skills

Repo-local skills under `.agents/skills/` cover narrow maintainer workflows (for example
`upgrade-fab-provider`, `prepare-providers-documentation`). Use those when the task matches
their descriptions; use this skill for general provider development.

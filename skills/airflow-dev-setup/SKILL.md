---
name: airflow-dev-setup
description: Set up and use the Apache Airflow contributor environment (prek, Breeze shim, uv, remotes). Use when cloning the monorepo, installing hooks, running Breeze, or when AGENTS.md environment rules apply.
---

<!-- SPDX-License-Identifier: Apache-2.0
     https://www.apache.org/licenses/LICENSE-2.0 -->

# Airflow contributor environment

Follow this skill when preparing a machine or agent session to develop in this repository.
Canonical detail lives in `AGENTS.md` and `contributing-docs/03a_contributors_quick_start_beginners.rst`.

## One-time setup

From the repo root (your fork of `apache/airflow`):

```bash
git remote add upstream https://github.com/apache/airflow.git   # if missing
uv tool install prek
prek install -f
prek install -f --hook-type pre-push
./scripts/tools/setup_breeze
```

`scripts/tools/setup_breeze` installs `~/.local/bin/breeze`, which runs Breeze via
`uv run --locked` from this worktree's `dev/breeze` (see ADR 0017).

Optional IDE source roots:

```bash
uv run dev/ide_setup/setup_idea.py      # IntelliJ / PyCharm
uv run dev/ide_setup/setup_vscode.py    # VS Code
```

## Hard rules from AGENTS.md

- **Never** run `pytest`, `python`, or `airflow` CLI commands directly on the host for
  Airflow itself — use `breeze` (or the `uv run --project <PROJECT> ...` test commands
  documented in `AGENTS.md`).
- Local Kubernetes clusters go through `breeze k8s` only. Do not run `kind create cluster`
  or `helm install` of this chart from the host; use `breeze k8s shell ... -c 'kubectl ...'`.
- If Breeze cannot run (Docker missing or socket refused), **stop** and report the failure.
  Do not invent a host virtualenv with a released Airflow wheel as a substitute.
- Put temporary helper scripts under `dev/` (mounted as `/opt/airflow/dev/` inside Breeze).
- Claude Code needs v2.1.281+ to read `AGENTS.md` reliably (`claude --version`).

## Naming

In prose write **Dag** (title case). Keep literal code tokens as they are (`DAG`, `dag_id`,
`airflow dags list`, path segments like `dag_processing/`).

## Where to read next

- Commands cheat sheet: the generated Commands section in root `AGENTS.md`
- First PR walkthrough: `contributing-docs/03a_contributors_quick_start_beginners.rst`
- Static checks: `contributing-docs/08_static_code_checks.rst`
- Agent-assisted / Magpie plugins: `contributing-docs/33_agent_assisted_contribution.md`

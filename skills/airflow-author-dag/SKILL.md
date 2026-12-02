---
name: airflow-author-dag
description: Author or edit Apache Airflow Dags with the Task SDK (airflow.sdk). Use when writing @dag/@task TaskFlow pipelines, operators, assets, task mapping, or example Dags in this repo.
---

<!-- SPDX-License-Identifier: Apache-2.0
     https://www.apache.org/licenses/LICENSE-2.0 -->

# Author Dags with the Task SDK

Users author Dags with **`airflow.sdk`** (not legacy `airflow.decorators` / `airflow.models.DAG`
imports for new code). Docs: `task-sdk/docs/examples.rst` and the TaskFlow tutorial in core docs.
Examples under `airflow-core/src/airflow/example_dags/`.

## Minimal TaskFlow Dag

```python
from __future__ import annotations

import pendulum

from airflow.sdk import dag, task


@dag(
    schedule=None,
    start_date=pendulum.datetime(2021, 1, 1, tz="UTC"),
    catchup=False,
    tags=["example"],
)
def my_pipeline():
    @task
    def extract() -> dict[str, float]:
        return {"a": 1.0, "b": 2.0}

    @task
    def load(data: dict[str, float]) -> None:
        print(sum(data.values()))

    load(extract())


my_pipeline()
```

Patterns to prefer (see `task-sdk/docs/examples.rst`):

| Need | API |
| --- | --- |
| Dag factory | `@dag` / `airflow.sdk.dag` |
| Python task | `@task` / `airflow.sdk.task` |
| Task group | `@task_group` |
| Setup / teardown | `@setup`, `@teardown` |
| Dynamic mapping | `my_task.expand(...)` |
| Data artifact | `@asset`, `AssetAlias` |
| Classic operator base | `airflow.sdk.BaseOperator` |
| Sensor base | `airflow.sdk.Sensor` |

Provider operators stay in provider packages, e.g.
`from airflow.providers.standard.operators.bash import BashOperator`.

## Architecture boundaries (do not violate)

1. Dag authors use the Task SDK.
2. The Dag File Processor parses Dag files and stores serialized Dags; the **scheduler never
   runs user code**.
3. Workers execute tasks via the Task SDK and talk to the **Execution API** — they must not
   open the metadata DB directly.
4. Example and test Dags for this repo live under paths the test docs describe; follow
   `contributing-docs/28_example_dag_review_checklist.rst` when adding examples.

## Quick local checks

```bash
# Parse / smoke a Dag file inside Breeze (preferred for CLI)
breeze run airflow dags list
breeze run airflow dags test <dag_id>

# Or exercise a Dag's .test() helper when writing unit-style Dag tests
# (see contributing-docs/testing/dag_testing.rst)
```

Write **Dag** in prose; keep code tokens (`DAG`, `dag_id`, `airflow dags test`) unchanged.

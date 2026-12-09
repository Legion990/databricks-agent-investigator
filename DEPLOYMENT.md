# Deploying on Databricks Free Edition

This guide covers how I deployed the incident investigation agent end to end on **Databricks Free Edition** (serverless only, AWS us-east-2), and the issues I fixed along the way.

## What runs where

| Component | Databricks resource |
| --- | --- |
| Investigator | Serverless Python-wheel job `incident-investigator` |
| Poller | Serverless scheduled job `incident-poller` (deployed paused) |
| UI | Databricks App `incident-agent-app` (Streamlit) |
| State | Unity Catalog schema `agent_demo.incident_agent` (incidents, monitored_jobs, agent_settings, poller_state) + volume `reports` |
| Model | Foundation Model endpoint `databricks-gpt-oss-120b` |
| SQL | Serverless Starter Warehouse (2X-Small) |
| Demo pipeline | `demo_ingest`, `demo_daily_sales` (push handler), `demo_daily_sales_nohandler` |

## Process flow

```
Job task fails
 ├─ Push: handler task (run_if AT_LEAST_ONE_FAILED) → Run Job: incident-investigator
 ├─ Pull: incident-poller → failed runs of monitored jobs without an incident
 └─ Manual: App → Settings → Investigate
        ↓
Claim incident row (dedupe) → collect read-only evidence
(Jobs API · system.lakeflow · system.access lineage/audit · DESCRIBE HISTORY · time-travel schema diff)
        ↓
Rules → failure class (9 classes) → deterministic confidence (LOW/MEDIUM/HIGH)
        ↓
LangGraph + gpt-oss-120b: hypotheses → optional extra check → cited report (template fallback)
        ↓
incidents table + Markdown report in UC volume → Streamlit app
```

## Setup steps

```bash
# 1. Local environment (macOS: use python3)
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev,databricks,app]" build
pytest                                  # 109 unit tests
python -m build --wheel && cp dist/*.whl app/

# 2. Databricks CLI v1.x and login
brew tap databricks/tap && brew trust databricks/tap && brew upgrade databricks
databricks auth login --host https://<workspace>.cloud.databricks.com --profile DEFAULT

# 3. Bundle variables (needed by every `bundle` command)
export BUNDLE_VAR_warehouse_id=<WAREHOUSE_ID>
export BUNDLE_VAR_model_endpoint=databricks-gpt-oss-120b
export BUNDLE_VAR_poller_pause_status=PAUSED

# 4. Catalog, demo schemas and notebook (before deploy)
python scripts/setup_demo.py --warehouse-id $BUNDLE_VAR_warehouse_id

# 5. Deploy and start the app
databricks bundle validate -t dev
databricks bundle deploy -t dev
databricks bundle run incident_app -t dev

# 6. Agent tables and volume (single user, so no service principals for the jobs)
python scripts/setup.py --warehouse-id $BUNDLE_VAR_warehouse_id --skip-grants
```

Then grant the app's service principal access (`USE CATALOG`, `USE SCHEMA`/`SELECT` on the agent schema, `MODIFY` on `monitored_jobs` and `agent_settings`, `READ VOLUME` on `reports`) and give it `CAN_VIEW` on the jobs it should monitor.

## Issues fixed

| Problem | Fix |
| --- | --- |
| `zsh: command not found: python` on macOS | Use `python3` to create the venv |
| `Warning: unknown field: config` on the app resource | Old CLI (v0.278); upgraded to v1.30, which supports the app `config` block |
| `stored credentials from older CLI versions are no longer used` | Re-ran `databricks auth login` after the upgrade |
| `no value assigned to required variable model_endpoint` on `bundle run` | Exported `BUNDLE_VAR_*` so every bundle command gets the variables |
| App: `INSUFFICIENT_PERMISSIONS ... USE CATALOG` | Granted Unity Catalog privileges to the app service principal |
| Demo jobs missing from the app's job picker | Granted `CAN_VIEW` to the app service principal on each job |
| Dev mode renames jobs to `[dev <user>] …` | Settings-based fault injections look jobs up by exact name; use the job IDs or deploy to prod |
| Free Edition compute quota | Deployed the poller paused; ran the push path for the demo |

## Demo result

Dropping the `amount` column from `raw.orders` made `transform_sales` fail. The handler task triggered the investigator automatically, and the incident appeared in the app.

## Screenshots

| | |
| --- | --- |
| Incident report | `docs/screenshots/incident.png` |
| Failed run with handler task | `docs/screenshots/job-run.png` |
| Dashboard | `docs/screenshots/dashboard.png` |
| Evidence (schema diff) | `docs/screenshots/evidence.png` |

# ${{ values.name }}

${{ values.description }}

A Python web service made from the platform's **Python (FastAPI) starter**. It was
created by the Create page in one run: this repository, its first commit, and the
platform Component that builds and deploys it.

## What is here

| Path | What it is |
|---|---|
| `app/main.py` | the service: one endpoint, `GET /echo`, with no tracing code in it |
| `app/requirements.txt` | the dependencies (FastAPI and its server) |
| `Dockerfile` | how it is built: a plain image that listens on 8080 |
| `workload.yaml` | the one file the platform reads: the endpoint it exposes |
| `catalog-info.yaml` | this repository's entry in the platform's catalog |

## Run it

```sh
pip install -r app/requirements.txt
uvicorn app.main:app --port 8080
```

Then open <http://localhost:8080/echo>.

## Traces, logs and metrics

Nothing here sets them up. The platform adds tracing when the Component is deployed,
so the service is traced with no OpenTelemetry package or code of its own. Logs and
metrics are collected the same way. See the Component's page in the portal.

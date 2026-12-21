# OpenRiti starters

Software templates for the OpenChoreo portal's **Create** page. Each directory is one
template: a `template.yaml` and the starter it copies.

| Directory | What it creates |
|---|---|
| `python-fastapi` | A new GitHub repository from the Python (FastAPI) starter, and the Component that builds and deploys it |

## Use one

Register the template in the portal (`/catalog-import`, the URL of its `template.yaml`),
then choose it on the **Create** page.

## What a starter is

A small, plain app: one endpoint, a Dockerfile, and `workload.yaml` (the one file the
platform reads). It carries no tracing, logging or metrics code: the platform adds those
when the Component is deployed.

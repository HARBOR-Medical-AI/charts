# ![logo](./logo_chris.png) _ChRIS_ Helm Chart

[![Version](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FHARBOR-Medical-AI%2Fcharts%2Fmaster%2Fcharts%2Fchris%2FChart.yaml&query=%24.version&label=version)](https://harbor-medical-ai.github.io/charts)
[![Unit Tests](https://github.com/HARBOR-Medical-AI/charts/actions/workflows/test-unit.yml/badge.svg)](https://github.com/HARBOR-Medical-AI/charts/actions/workflows/test-unit.yml)

Production deployment of [_ChRIS_](https://chrisproject.org/) on [_Kubernetes_](https://kubernetes.io/)
using [Helm](https://helm.sh/).

Documentation: https://chrisproject.org/docs/run/helm

## Install

```shell
helm repo add fnndsc https://harbor-medical-ai.github.io/charts
helm repo update
helm install --create-namespace -n chris chris fnndsc/chris
```

The chart runs CUBE 6.11.0 with pfcon 5.3.1.

## Architecture

The [_ChRIS_ backend](https://github.com/FNNDSC/ChRIS_ultron_backEnd) is a Python Django application.
It depends on a Postgres database, RabbitMQ, and several ancillary services (celery workers).
Postgres and RabbitMQ are created via subcharts packaged by Bitnami. The ancillary services are defined as Deployments.

### `heart.yml`

The most important resources are defined in `templates/heart.yml`, which includes:

- The [celery beat](https://docs.celeryq.dev/en/stable/userguide/periodic-tasks.html) scheduler
- A `gunicorn` web server for the HTTP API, referred to in code and documentation as the "private server"
- initContainers to wait for the database to be ready, run database migrations, and "provisioning" steps such as creating [creating an admin user](#admin-user-creation)

Every _ChRIS_ backend service depends on the conditions of the initContainers defined in `heart.yml`,
hence the "private server" is used to notify other deployments that they are ready to start.

The celery beat process, database migrations, and provisioning _must not_ be replicated. Hence, `replicas: 1` is set.
This is the difference between the "private server" and the other `gunicorn` deployment defined in `templates/server.yml`.
The (not private) "server" from `templates/server.yml` is "scalable" and intended for ingress.

### pfcon

The [pfcon](https://github.com/FNNDSC/pfcon) subchart (`charts/pfcon`, packaged into this chart) is the compute resource CUBE registers as `innetwork`.
It is one container: pfcon (5.3 and later) runs each plugin instance itself, as a Kubernetes Job in the release's namespace that mounts the storebase PersistentVolumeClaim CUBE and pfcon share.
pfcon's ServiceAccount has a Role in that namespace to create, read and delete Jobs, list their Pods and read their logs.
The Jobs are configured under `pfcon.jobs` (node selector, labels, image pull secrets, container user).
With a ReadWriteOnce storebase and `cube.enablePodAffinityWorkaround=true`, set both `pfcon.nodeSelector` and `pfcon.jobs.nodeSelector` to the same node.

### Upgrading from 1.0.x

1.1.0 replaces pfcon 5.2.3 and pman 6.1.0 with pfcon 5.3.1, which merged pman.
There is no `pfcon.pman` any more; the chart refuses an install that still sets it. Move:

| 1.0.x | 1.1.0 |
|-------|-------|
| `pfcon.pman.extraEnv.NODE_SELECTOR` (`key=value`) | `pfcon.jobs.nodeSelector` (a map) |
| `pfcon.pman.extraEnv.JOB_LABELS` | `pfcon.jobs.labels` (a map) |
| `pfcon.pman.extraEnv.REMOVE_JOBS` | `pfcon.jobs.removeJobs` |
| `pfcon.pman.extraEnv.ENABLE_HOME_WORKAROUND` | `pfcon.jobs.enableHomeWorkaround` |
| `pfcon.pman.extraEnv.CONTAINER_USER` | `pfcon.jobs.containerUser` |
| `pfcon.pman.setSecurityContext` | `pfcon.jobs.setSecurityContext` |
| `pfcon.pman.image`, `.resources`, `.secretKey`, `.podman`, `.containerPort`, `.hostPort`, `.securityContext` | removed |
| `pfcon.pman.extraEnv.IGNORE_LIMITS` | removed (pfcon ignores it on Kubernetes) |

## Notes on Development

### Initial Secret Generation

On the initial installation of `chris`, we need to generate some secrets.
Ideas on how to do this were taken from here: https://github.com/helm/helm-www/issues/1259

### Choices and Limitations

- Currently, only filesystem storage is supported. Object storage is not supported.
- We chose bitnami/postgresql for the database. See also: [bitnami/postgresql-ha](https://github.com/bitnami/charts/tree/main/bitnami/postgresql-ha), [Crunchy PGO](https://github.com/CrunchyData/postgres-operator)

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

The chart runs CUBE 6.12.0 with pfcon 7.0.0.

## Architecture

The [_ChRIS_ backend](https://github.com/FNNDSC/ChRIS_ultron_backEnd) is a Python Django application.
It depends on a Postgres database, RabbitMQ, a shared cache, and several ancillary services (celery workers).
Postgres and RabbitMQ are created via subcharts packaged by Bitnami. The ancillary services are defined as Deployments.

### Celery workers

CUBE (6.12 and later) gives each class of Celery task a queue of its own. The chart runs five workers, as CUBE's own `docker-compose.yml` does:

| Deployment | Queues | Values |
|---|---|---|
| `worker-mains` | `submit`, `status` | `cube.workerMains` |
| `worker-register` | `register` | `cube.workerRegister` |
| `worker-heavy` | `register_large`, `delete` | `cube.workerHeavy` |
| `worker-background` | `cleanup`, `pacs` | `cube.workerBackground` |
| `worker-periodic` | `periodic` | `cube.workerPeriodic` |

`worker-register` and `worker-heavy` stop with a cold shutdown after ten seconds (`REMAP_SIGTERM=SIGQUIT`, `CUBE_CELERY_SOFT_SHUTDOWN_TIMEOUT=10`), which gives the broker their running registrations back.

### Shared cache

CUBE (6.12 and later) needs `CACHE_URL`: a Redis-protocol server of its own, never the Celery broker's, that evicts when full and keeps nothing.
The chart runs one (`templates/cache.yml`): Dragonfly in cache mode, `cache.maxmemory` (256mb) on one thread, its `/data` an emptyDir, as the image's `dfly` user (999) or, on OpenShift, the UID the SCC assigns.
With `cache.enabled=false`, set `cube.config.CACHE_URL` (or `cube.secrets.CACHE_URL`, when it carries a password) to a server of your own; the chart refuses an install with neither.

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
pfcon 6 runs each data operation of a job (the copy of its inputs, the upload of its outputs, the deletion of its files) as a Job too, from `pfcon.pfcon.opJobImage` (`ghcr.io/fnndsc/pfconopjob`, tagged with pfcon's version), as the UID pfcon runs as.
pfcon's ServiceAccount has a Role in that namespace to create, read and delete Jobs, list their Pods and read their logs.
The Jobs are configured under `pfcon.jobs` (node selector, labels, image pull secrets, container user).
With a ReadWriteOnce storebase and `cube.enablePodAffinityWorkaround=true`, set both `pfcon.nodeSelector` and `pfcon.jobs.nodeSelector` to the same node.

### Upgrading from 1.2.x

1.3.0 moves to pfcon 7.0.0 (the pfcon chart 4.0.0) and Orthanc 1.12.9 (the orthanc chart 4.1.0), and makes `pfdcm.enabled` with `orthanc.enabled` work as installed.

- pfcon 6.0.7 wrote each job's environment to its log, a user's CUBE token among it. Logs kept from before the upgrade still hold them.
- pfcon runs its copy, upload and delete jobs with resources of their own, and asks a whole core for each. `OP_JOB_CPU_LIMIT` (millicores) under `pfcon.pfcon.extraEnv` lowers it.
- A `pfcon.pfcon.extraEnv.GUNICORN_CMD_ARGS` of your own should gain `--no-control-socket` and lose `--timeout`, which has another meaning with pfcon's ASGI worker.
- PFDCM names this release's Orthanc after `orthanc.config.DicomAet`, `ORTHANC` unless set, and reaches it at the Service the orthanc chart makes. Remove `orthanc.config.dicomAet` and an `orthanc.fullnameOverride` set only to work around the old address.
- oxidicom registers its series through the queue `pfdcm.listener.config.queueName`, `pacs` unless set. Remove an `OXIDICOM_QUEUE_NAME` from `pfdcm.listener.env`: a variable named twice is refused by Helm 4.
- The Route of `pfdcm.route.enabled` is `<release>-chris-pfdcm`; the second one, `<release>-pfdcm`, which led nowhere, is gone.
- CUBE's pods restart when `cube.config` changes, and PFDCM's when its PACS change. A changed value under `cube.secrets` still needs a `kubectl rollout restart`.

### Upgrading from 1.1.x

1.2.0 moves to CUBE 6.12.0 and pfcon 6.0.7 (the pfcon chart 3.0.0). The pair goes together: pfcon 6 renamed its jobs API, which CUBE 6.11 still calls, and CUBE 6.12 calls the new one.

- `cube.workerMains.command` consumed `main1,main2`, queues CUBE 6.12 no longer has. A values file that sets it must name `submit,status`; the other queues have workers of their own (above).
- CUBE needs `CACHE_URL`; the chart runs a cache unless `cache.enabled=false`.
- Download tokens are signed with HS512 from CUBE 6.12, so a link made before the upgrade (10 minutes long) stops working at it. Nothing else is asked of the upgrade: the key is derived from the same `DJANGO_SECRET_KEY`.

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

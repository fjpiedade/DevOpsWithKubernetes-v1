# Todo GitOps configuration

This repository holds the Kubernetes configuration for the Todo project. Application code and build automation live in [DevOpsWithKubernetes](https://github.com/fjpiedade/DevOpsWithKubernetes/tree/main/exercises/4.10).

- `base/` holds shared Kubernetes resources.
- `overlays/staging/` logs events and omits the backup CronJob.
- `overlays/production/` retains Discord forwarding and daily PostgreSQL backups.
- `argocd/` holds the Applications watching both overlays on `main`.

Pushes to the source repository's `main` update staging. Source tags matching `todo-v*` update production. The workflow writes the image tags here after publishing the images. Kubernetes Secrets are provisioned outside Git.

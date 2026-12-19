# Portfolio — durczok.ovh

Personal portfolio website built with [Hugo](https://gohugo.io/) and the [hugo-profile](https://github.com/gurusabarish/hugo-profile) theme.

## Local Development

```bash
hugo server -D
```

Open [http://localhost:1313](http://localhost:1313).

## Configuration

All content is driven from `hugo.yaml` — edit sections, toggle them on/off, or reorder them directly in the config file.

## Docker (local)

```bash
docker compose up --build
```

Serves at [http://localhost:8080](http://localhost:8080).

## Deployment

Publishing a release triggers the GitHub Actions pipeline:

1. Builds Hugo site inside a Docker multi-stage build.
2. Pushes `durczokj/portfolio:<release-tag>` to DockerHub.
3. Deploys the image to the `prod` Kubernetes namespace, or to `dev` for a prerelease.

The workflow can also be run manually with an image tag; it builds the selected
workflow ref and deploys to `dev`. The dev deployment is not exposed by the
current VM ingress configuration.

### Required GitHub Secrets

| Secret | Purpose |
|---|---|
| `DOCKERHUB_USERNAME` | DockerHub login |
| `DOCKERHUB_TOKEN` | DockerHub access token |
| `SERVER_HOST` | VM IP / hostname |
| `SERVER_USER` | SSH user on VM |
| `SERVER_SSH_KEY` | SSH private key |

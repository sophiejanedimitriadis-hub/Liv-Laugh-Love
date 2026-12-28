# deploy

Everything needed to host the site at <https://liv-laugh-love.sophiedimitriadis.com>.
The site itself is the HTML files and `images/` in the repo root; there is no build step.

| File | What it does |
|---|---|
| `Dockerfile` | Copies the HTML and `images/` into an unprivileged nginx image (port 8080) |
| `Dockerfile.dockerignore` | Keeps unused files out of the image (`images - Copy`, `.HEIC` originals) |
| `nginx.conf` | Web server config: caching, `/healthz`, and page URLs with or without `.html` |
| `RUNBOOK.md` | How to update, release, roll back and troubleshoot |

`../.github/workflows/release.yml` has to stay where it is for GitHub to run it. On every
push to `main` it tags the next version and publishes
`ghcr.io/sophiejanedimitriadis-hub/liv-laugh-love:<version>`.

The Kubernetes config lives in Noah's `goose-nest-deploy` repo, under `apps/liv-laugh-love/`.

    push to main → GitHub Actions builds the image → tag bumped in goose-nest-deploy → live

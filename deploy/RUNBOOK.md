# Runbook

## Update the site

1. Edit the HTML or add photos to `images/`, then push to `main`.
2. Wait for the **Release** workflow to finish and note the new version:
   `git ls-remote --tags origin`
3. In `goose-nest-deploy`, set `tag:` in `apps/liv-laugh-love/values.yaml` to that version.
4. Commit and push that change, then deploy:
   `helmfile sync -l name=liv-laugh-love`

A push here does **not** go live until steps 3 and 4 are done.

## Photos

- Names must match the HTML exactly, including case: `dons.JPG` and `dons.jpg` are different
  files on the server, even though they look the same on a Mac or Windows PC.
- Use `.jpg`, `.png` or `.webp`. `.HEIC` files are left out of the image.
- Photos are cached for an hour, so a replaced photo can take that long to appear.

Still needed in `images/` (the pages work without them, but show a gap or placeholder):

- `letter.jpg`
- `letter-why.jpg`
- `letter-ending-01.jpg` to `letter-ending-10.jpg`

## Test locally

From the repo root:

    docker build -f deploy/Dockerfile -t liv-laugh-love .
    docker run --rm -p 8080:8080 liv-laugh-love

Then open <http://localhost:8080>.

## Roll back

Set `tag:` back to the previous version in `goose-nest-deploy` and run the same
`helmfile sync` command.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| A photo is missing | Wrong name or case, or the file isn't in `images/` |
| Change isn't showing | The tag wasn't bumped or deployed; for photos, also the one-hour cache |
| 404 from nginx on every page | The hostname isn't on the app's Ingress |
| 502 from Cloudflare | The tunnel can't reach the cluster; compare the route with a working app's |
| Pod in `ImagePullBackOff` | That version doesn't exist, or the cluster lost access to the package |

    kubectl get pods,ingress -n liv-laugh-love
    kubectl logs -n liv-laugh-love deploy/liv-laugh-love

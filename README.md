# web-sandbox

A static page for testing a cookie consent banner. It has no real content and will be deleted after the test.

Site: https://ian-theori.github.io/web-sandbox/ (second banner: https://ian-theori.github.io/web-sandbox/b/)

## Layout

| Path | Contents |
| --- | --- |
| `site/` | The files served on GitHub Pages. Nothing outside this folder is deployed. |
| `site/b/` | Second test page with a different consent banner, for comparison. |
| `.github/workflows/deploy.yml` | Deploys `site/` when a release is published. |
| `CHANGELOG.md` | Changes per version. Release notes are taken from here. |

## Release and deploy

`main` holds the source. Nothing is deployed on a push to `main`; a deployment happens only when a release is published.

1. Commit the change to `main`, and add it under `[Unreleased]` in `CHANGELOG.md`.
2. Move the `[Unreleased]` entries under a new version heading, then commit.
3. Publish a release with that version's notes:
   ```sh
   gh release create v0.2.0 --target main --title "v0.2.0" --notes-file <notes.md>
   ```
4. The workflow deploys the release tag to GitHub Pages.

To roll back, run the workflow by hand (Actions → Deploy to GitHub Pages → Run workflow) and choose an earlier tag.

## Protections

- The `github-pages` environment accepts deployments only from `v*` tags.
- `main` cannot be deleted or force-pushed.
- `v*` tags cannot be deleted or moved.

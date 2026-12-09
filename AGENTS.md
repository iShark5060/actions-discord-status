# actions-discord-status

Posts a GitHub Actions conclusion to a Discord webhook. Input behavior is in `src/` and `tests/`.

## CI and publish

Forgejo at `git.darkavianlabs.com/shark5060/actions-discord-status` is the repo. GitHub `iShark5060/actions-discord-status` is the mirror people install from.

Checks run on Forgejo. `.forgejo/workflows/ci.yml` uses `build-node26`. `.forgejo/workflows/dependencies.yml` uses `light-node26`. Forgejo skips `.github` workflows when `.forgejo/workflows` is present, and GitHub skips `.forgejo` workflows. CI stays on those two labels. `release.yml` stays on GitHub-hosted runners.

`.github/workflows/release.yml` runs when a GitHub release is published. It builds the bundle, `actions-build-and-tag` commits that bundle onto the tag, and the workflow pushes the tags back to Forgejo. Publishing the release on Forgejo does not run this workflow.

## Bundle and runtime

Source is ESM. The published entry stays CommonJS at `dist/index.cjs`. GitHub Actions loads `runs.main` with `require()`, and the release commit has no `package.json`, so an ESM bundle does not run. `dist/` is gitignored and is present only on the published tag. Consumers pin a published tag such as `@v1`. `@main` has no bundle.

`action.yml` uses `node24`, and the esbuild target is `node24`. That is the Actions runtime. Development and CI use Node 26. Leave the action runtime on `node24`.

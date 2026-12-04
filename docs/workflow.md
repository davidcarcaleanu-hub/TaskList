# Workflow

How a change gets from an idea to the main branch. Read this before opening a
pull request or making a release.

## For each task

1. Write or update the spec in docs/specs/, starting from docs/specs/TEMPLATE.md.
2. Ask the agent for a plan first, then for the code.
3. Read the diff, run the project, run bin/check.
4. Write what happened in docs/ai-log.md.
5. Commit, push, open a pull request.

## Releases

GitHub Pages is deployed on pushes to `main` or by manually running the
deployment workflow in GitHub Actions. The workflow installs dependencies
using the committed Yarn lockfile, builds the app and publishes `dist/`.
Generated files in `dist/` are not committed.

The GitHub Pages publishing source must be set to GitHub Actions.

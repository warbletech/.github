# Shared GitHub Actions (warbletech)

Reusable workflows for post-GKE hosting.

## Cloudflare Pages

```yaml
jobs:
  deploy:
    uses: warbletech/.github/.github/workflows/reusable-pages-deploy.yml@main
    with:
      project_name: my-pages-project
      directory: dist
      build_command: npm ci && npm run build
      working_directory: .
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
      CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

Repo secrets required: `CLOUDFLARE_API_TOKEN` (Pages write), `CLOUDFLARE_ACCOUNT_ID`.

## Railway

```yaml
jobs:
  deploy:
    uses: warbletech/.github/.github/workflows/reusable-railway-deploy.yml@main
    with:
      service: api
      environment: production
    secrets:
      RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
```

## Semver GitHub Release

```yaml
name: Release
on:
  workflow_dispatch:
    inputs:
      tag:
        description: Semver tag (vX.Y.Z)
        required: true
jobs:
  release:
    uses: warbletech/.github/.github/workflows/reusable-semver-release.yml@main
    with:
      tag: ${{ inputs.tag }}
    permissions:
      contents: write
```

Cut a release: Actions → Release → Run workflow → `v1.0.0`.

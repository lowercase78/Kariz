# Personal container automation

`private-image` checks upstream every 15 minutes, at minutes 7, 22, 37 and 52 UTC.
GitHub may delay scheduled runs. Upstream pushes cannot directly trigger a fork
without upstream cooperation. Pushes to this fork's `main` branch and manual
runs on `main` also trigger the workflow.

Each run merges upstream `main` into `main` and `image`, without force-pushing.
Sync commits include `[skip actions]` to prevent recursive runs. Main conflicts
fail the sync; image conflicts leave that branch unchanged with a warning.

Builds use unmodified upstream version tags, following LICENSE section 2.2, rather
than untagged commits. Packaging comes from the `image` branch. The newest stable
version is published as `ghcr.io/lowercase78/kariz:<version>` and `:latest`. Newer
prereleases get version tags without changing `:latest`. Each manifest contains
Linux amd64, arm64 and ARMv7; incomplete manifests are rebuilt automatically.

The GHCR package must already exist and be **private**. The workflow checks its
visibility before each publishing job pushes. Build records and attestations are
disabled. Artifacts contain only digests and expire after one day.

## Credentials

- `GHCR_TOKEN`: existing token for private package metadata, pulls and pushes,
  with `read:packages` and `write:packages`.
- `UPSTREAM_SYNC_SSH_KEY`: write deploy key registered only on this fork, passed
  only to the sync job. It permits syncing upstream workflow-file changes, which
  GitHub's default workflow token cannot push.

## Manual rebuild and use

In Actions, select `private-image`, then **Run workflow** on `main`. Leave `tag`
empty for the newest release, or specify an existing upstream tag such as
`v3.1.0`. Enable `force` to rebuild an existing complete image. Historical tags
are available manually; automatic runs check the newest stable and any newer
prerelease.

On your server, authenticate with a token granting `read:packages`, passed to
`docker login ghcr.io -u lowercase78 --password-stdin`. Then:

```sh
docker pull ghcr.io/lowercase78/kariz:latest
```

Use that image with `docs/docker.md` on the `image` branch. Recreate containers
after pulling, preserving volumes. Publishing does not restart your servers.

GitHub may disable schedules in public repositories after 60 days without
repository activity. Re-enable the workflow in Actions if that happens.

# photon-stack

A public Docker image for Photon, `ghcr.io/versatiles-org/photon`, with an
example `docker-compose.yml`. README.md is written for people outside the
project who want to run Photon; this file holds what to keep in mind when
changing the image.

The server geocode.versatiles.org runs this image, but its setup (nginx,
certbot, cron jobs, index updates, monitoring) lives in the private
`geocode.versatiles.org` repo (`../geocode.versatiles.org`). Keep anything
specific to that server out of this repo, and don't link the private repo from
here: outsiders can't open it.

## Easy to break

- **No `mem_limit`**, the index on **local disk**, as a **bind mount**: see
  README, "Performance". The example compose must keep showing this.
- **Photon upgrades can't be undone by default.** Each release embeds an
  OpenSearch version (`opensearchVersion` in komoot/photon's `build.gradle`),
  and an older one refuses an index a newer one has opened. Say so in the
  upgrade issue; geocode.versatiles.org backs up the metadata first.
- **The healthcheck uses bash's `/dev/tcp`**, not curl or wget: `eclipse-temurin`
  images don't promise either.
- **The image runs under any uid** that owns the index: `/photon/tmp` is
  world-writable with the sticky bit. Don't write anywhere else in the image.

## Checks

- `shellcheck` on the files `.github/workflows/image.yml` lists.
- `docker build -t photon-test .` and `tests/smoke.sh photon-test` after any
  change to the image.

## Publishing

A push to `main` publishes the image (`.github/workflows/image.yml`), tagged
with the Photon version, `latest` and `sha-<commit>`. A new Photon version
reaches geocode.versatiles.org only when it is set there by hand.

# photon-stack

A Docker image for **[Photon](https://github.com/komoot/photon)**, the
OpenStreetMap geocoder, published as `ghcr.io/versatiles-org/photon` for
`linux/amd64` and `linux/arm64`.

There is no official Photon image, so this repo builds a thin one: a pinned
Photon release on a JRE, with a healthcheck and a clear error when the index is
missing. It is the image behind <https://geocode.versatiles.org>, which runs a
planet index. How to use that service (endpoints,
parameters, rate limit, attribution) is in the guide at
<https://docs.versatiles.org/guides/use_geocode_versatiles_org>.

## Quick start

Photon needs an index. GraphHopper publishes ready-made ones, rebuilt about
weekly: the planet (about 63 GB to download, 92 GB unpacked) or single regions,
such as Andorra for a quick try:

```bash
mkdir -p /var/lib/photon
curl -fsSL https://download1.graphhopper.com/public/europe/andorra/photon-db-andorra-1.0-latest.tar.bz2 \
  | tar -xj -C /var/lib/photon             # creates /var/lib/photon/photon_data
chown -R 1000:1000 /var/lib/photon/photon_data

docker run -d --name photon -p 127.0.0.1:2322:2322 -v /var/lib/photon:/photon/data \
    ghcr.io/versatiles-org/photon:1.3.0 -cors-any

curl "http://127.0.0.1:2322/api?q=andorra&limit=1"
```

The planet dump is `…/public/photon-db-planet-1.0-latest.tar.bz2`; the 1.0
format is the one Photon 1.x reads. For the planet, unpack with `lbzip2`
(`tar -x --use-compress-program=lbzip2`), which is several times faster than
`bzip2`, and stream it as above: no archive on disk.

## Using the image

- **Tags:** the Photon version (such as `1.3.0`), `latest`, and
  `sha-<commit>` for each build. A rebuild of the same Photon version (a new
  base image, say) moves the version tag; the sha tag of the build before stays.
- **The index** is mounted at `/photon/data` and must contain `photon_data/`.
  Without it the container stops at once and says so.
- **Arguments** after the image name are passed to `photon serve`, after the
  image's own (`-data-dir`, listen address and port), for example `-cors-any`,
  `-query-timeout 5`, `-max-results 20`, `-default-language en`.
- **JVM options**, such as the heap size, go into `JAVA_TOOL_OPTIONS`.
- **User:** the container runs as uid 1000. OpenSearch writes into the index
  folder, so the uid has to own it; give `--user` (or `user:` in compose) if
  the index belongs to someone else.
- **Healthcheck:** the image asks Photon's `/status`. Opening a planet index
  takes a minute or more after a start, longer with a cold disk.

`docker-compose.yml` and `template.env` are a complete example for one
server: `cp template.env .env`, adjust, `docker compose up -d`.

## Running it in production

Put a reverse proxy in front of Photon, such as nginx. geocode.versatiles.org
does, and these are the parts that matter:

- **TLS**, which Photon doesn't do itself.
- **A response cache.** Answers only change with a new index, so a cache of a
  few GB for days is safe. On geocode.versatiles.org, 99.6 % of requests are
  answered from the cache (November 2026), and searches keep working from it
  while Photon is down for an index update.
- **A rate limit per client address.** In Docker, check that the proxy sees
  the real client address, also over IPv6: without IPv6 on the compose
  network, Docker forwards IPv6 connections through a proxy of its own, and
  every IPv6 client looks like the same address.
- **Monitoring on `/status`,** passed to Photon uncached: every other path may
  be answered from the cache while Photon is down.

## Performance

A planet index is 92 GB, usually more than the server's RAM, so only part of
it stays in the page cache, and every query that misses it pays a disk seek.
Everything else follows from that:

- **The index must sit on local NVMe or SSD,** not a network volume. On
  Hetzner, local NVMe seeks took 0.19 ms, a network volume 1.08 ms: 5.8× on
  every cache miss.
- **No memory limit on the container.** On cgroup v2, the page cache of the
  mmapped Lucene index is charged to the container. A memory limit tells the
  kernel to reclaim exactly the pages Photon depends on.
- **A bind mount, not a named volume,** which keeps the index off the overlay2
  graph driver.
- **A small heap** (`-Xmx4g`). The measured peak for a planet index was 1.9 GB,
  with no full GC in 428 days; every GB of heap is a GB the kernel can't use to
  cache the index.

With a planet index on a 15 GB server, expect about 60–90 ms for a cold query
and 8–25 ms for a warm one.

## Upgrading Photon

`.github/workflows/photon-release.yml` checks weekly for a new release and
opens an issue with the new `PHOTON_VERSION` and `PHOTON_SHA256` for the
`Dockerfile`. Dependabot keeps the base image current.

**There is no way back by default.** Each Photon release embeds an OpenSearch
version, and OpenSearch records it in the index on start: after 1.3.0
(OpenSearch 3.8) has opened an index, 1.2.1 (3.7) refuses it with `cannot
downgrade a node`. The Lucene segments, nearly all of the index, stay
untouched; only the metadata (`_state`, `translog`, logs, a few MB) changes.
So before an upgrade, with Photon stopped, keep that metadata:

```bash
tar -C /var/lib/photon -cf /root/photon-state.tar \
    --exclude='photon_data/node_1/data/nodes/0/indices/*/*/index' photon_data
```

To go back, with Photon stopped: move everything written since the backup into
a second archive (GNU tar's `--remove-files`), unpack the backup, and start the
old version again:

```bash
cd /var/lib/photon && find photon_data \
    -path 'photon_data/node_1/data/nodes/0/indices/*/*/index' -prune -o \
    -type f -newer /root/photon-state.tar -print0 \
  | tar --null -T - --remove-files -cf /root/photon-state-new.tar
tar -C /var/lib/photon -xf /root/photon-state.tar
```

## Development

`.github/workflows/image.yml` builds the image on every push and pull request
and runs `tests/smoke.sh` against it on amd64 and arm64: it starts the image
with the Andorra index and sends it a search. On `main` it publishes the image.
`.github/workflows/scan-images.yml` scans the published image for known
vulnerabilities every Monday; findings are under Security → Code scanning.

```bash
docker build -t photon-test .
tests/smoke.sh photon-test
```

| File                 | What it is                                                                            |
|----------------------|---------------------------------------------------------------------------------------|
| `Dockerfile`         | `eclipse-temurin:25-jre` + the Photon jar (1.x embeds OpenSearch 3.x, needs Java 21+) |
| `entrypoint.sh`      | starts `photon serve`; fails fast and loudly if the index is missing                  |
| `healthcheck.sh`     | asks `/status` with bash's `/dev/tcp`, since the base image promises no curl or wget  |
| `docker-compose.yml` | an example deployment; read the `mem_limit` comment before editing                    |
| `template.env`       | the example's settings: version, index path, port, heap                               |
| `tests/smoke.sh`     | the image against a small real index                                                  |
| `.github/`           | build, test and publish, weekly Photon release check and vulnerability scan, Dependabot |

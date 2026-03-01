# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is a Docker image project (bash scripts + Dockerfile) that packages SingleStoreDB into a dev-friendly container. There is no application-level language runtime (no Node.js, Python, etc.). The core artifacts are a `Dockerfile`, bash scripts in `scripts/`, and an integration test suite in `test/test.sh`.

### Prerequisites

- **Docker** must be running (the entire dev workflow is Docker-based).
- Docker-in-Docker in cloud VMs requires `fuse-overlayfs` storage driver and `iptables-legacy`. These are configured during initial setup.

### Lint

```bash
shellcheck scripts/*.sh build.sh test/test.sh
```

Shellcheck reports many `SC2086` (info-level) quoting warnings — these are expected and pre-existing in the codebase.

### Building the image from source

Requires `BOOTSTRAP_LICENSE` (a valid SingleStore license key, base64-encoded). See `build.sh`:

```bash
export BOOTSTRAP_LICENSE="your-license-key"
./build.sh
```

This produces `ghcr.io/singlestore-labs/singlestoredb-dev:local`.

### Running the container

The pre-built GHCR image includes a default free developer license and can run without secrets:

```bash
docker run -d --name singlestoredb-dev \
    -e ROOT_PASSWORD=test \
    -p 3306:3306 -p 8080:8080 -p 9000:9000 \
    ghcr.io/singlestore-labs/singlestoredb-dev:latest
```

Ports: 3306 (MySQL), 8080 (Studio web UI), 9000 (Data API).

### Running tests

Tests require Docker and a `SINGLESTORE_LICENSE` env var. The default free license from the GHCR image works:

```bash
export SINGLESTORE_LICENSE="BDBkMTllNTkxYmJlNDRlN2U5ZWYyM2YzZDRmN2YwY2FmAAAAAAAAAAAEAAAAAAAAACgwNQIZALfDACVybqBaHxUHdjHEfTPECqOfdquMVwIYUKDroCKPtLk0qAuwzFHh5L6GxwTw9vDzAA=="
./test/test.sh ghcr.io/singlestore-labs/singlestoredb-dev:latest
```

To run a specific test: `./test/test.sh <image> <test_filter>` (e.g., `test_sanity`, `test_http_api`).

### Gotchas

- The test suite starts/stops Docker containers internally. Each test creates and cleans up its own container, so no manual container management is needed.
- The `test_upgrade` test pulls from GHCR and may fail if the network is unavailable.
- The `test_switch_version` test downloads a different SingleStore version at runtime and takes longer.
- Starting Docker daemon in cloud VMs: `sudo dockerd &>/tmp/dockerd.log &` — then `sudo chmod 666 /var/run/docker.sock` to allow non-root access.

# publisher-docker

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-docker?label=version&color=blue)](https://github.com/SemRels/publisher-docker/releases/latest)
[![CI](https://github.com/SemRels/publisher-docker/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-docker/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-docker)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-docker/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-docker)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-docker)](https://api.reuse.software/info/github.com/SemRels/publisher-docker)

`@semrel/publisher-docker` publishes one image that already exists in a
Docker-compatible local daemon. It does not build the image. Semrel starts the
standalone `semrel-plugin-publisher-docker` binary during the release phase and
calls it over the semrel gRPC plugin protocol (see [Protocol](#protocol)).

The primary documentation is in English. See the [central German
documentation](https://semrel.io/de/plugins/publishers/publisher-docker/).

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin) and implements the `PublisherPlugin` service. It requires
a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)); the legacy
env/stdout/exit-code protocol is no longer supported.

Running the binary directly prints a hint and exits with code `2`;
`--version` prints the plugin name and version. `Publish` returns the immutable
`repository@sha256:...` reference in `published`.

## Prerequisites

- a `docker` CLI on `PATH`;
- a reachable Docker-compatible daemon containing the source image;
- authentication configured before semrel runs, for example with `docker login`
  or a CI credential helper.

The plugin never accepts credentials and never runs `docker login`. When semrel
itself runs in a container, the container needs a Docker CLI, the daemon socket,
and the relevant Docker authentication configuration. Access to the Docker
daemon socket is effectively root-equivalent host access; only mount it into
trusted jobs and containers.

## Installation

```sh
semrel plugin install @semrel/publisher-docker
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

```bash
go install github.com/SemRels/publisher-docker/cmd/plugin@latest
mv "$(go env GOPATH)/bin/plugin" \
  "$HOME/.semrel/plugins/semrel-plugin-publisher-docker"
```

Released archives contain the platform binary. The published plugin container
also includes the Docker CLI, but still requires an explicitly mounted daemon
socket and authentication configuration.

## Configuration

```yaml
plugins:
  - uses: "@semrel/publisher-docker"
    phase: release
    args:
      image: acme-api:build
      ref: ghcr.io/acme/api:{version}
```

Build and authenticate before invoking semrel:

```bash
docker build --tag acme-api:build .
printf '%s' "$GHCR_TOKEN" | docker login ghcr.io --username "$GHCR_USER" --password-stdin
semrel release
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes `args` to the plugin in the gRPC release context. You can also set the
environment variable shown in the table directly (for example in your CI
environment); `args` take precedence over the environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `image` | `SEMREL_PLUGIN_IMAGE` | Required | Existing local image reference or image ID. | - |
| `ref` | `SEMREL_PLUGIN_REF` | Required | Destination reference with an explicit tag and a `{version}` placeholder, for example `registry.example:5000/team/app:{version}`. Digest destinations are rejected. | - |

Release context (from the gRPC request, never from the process environment):

| Field | Required | Description |
| --- | --- | --- |
| `version` | One version field | Release version. One leading `v` is removed and SemVer `+` is encoded as `_` for the Docker tag. |
| `next_version` | Fallback | Used only when `version` is empty. |
| `dry_run` | No | Inspects both images and reports the plan without tagging or pushing. Defaults to `false`. |

All references are validated before Docker mutation. Empty values, control
characters such as CR/LF, unresolved placeholders, digest destinations, and
invalid Docker references fail closed.

## Publication behavior

1. Inspect the source image.
2. Inspect the destination tag and decide whether it must be created, replaced,
   or kept.
3. Tag only when the destination does not already identify the source image.
4. Inspect the destination again and verify its image ID.
5. Execute exactly one `docker image push`.
6. Report the immutable `repository@sha256:...` manifest reference obtained from
   the push result or the matching `RepoDigests` entry.

Example:

```text
publisher-docker: published ghcr.io/acme/api:1.4.0 as ghcr.io/acme/api@sha256:...
```

Docker command diagnostics are not relayed verbatim, preventing accidental
credential disclosure. Errors identify the failed stage, including missing CLI,
unavailable daemon, missing image, authentication, tagging, pushing, or digest
verification.

## Dry-run

Dry-run still requires the source image and Docker daemon. It performs source
and destination inspection, then reports the exact tag/push plan without
creating or replacing a tag and without contacting the registry with a push.

Validate the publication plan through semrel instead of running the binary
directly:

```bash
semrel plugin call semrel-plugin-publisher-docker --phase release \
  --version 1.4.0 --dry-run \
  --arg image=acme-api:build \
  --arg 'ref=ghcr.io/acme/api:{version}'
```

## Explicit non-goals

The MVP does not build images, authenticate, sign, retry, manage tag policies,
create channel tags, or assemble multi-platform images/manifests.

## Development

```bash
go test ./...
go test -race ./...
go build ./cmd/plugin
golangci-lint run ./...
```

The Linux integration gate requires Docker and a local `registry:2.8.3` service:

```bash
SEMREL_TEST_DOCKER_REGISTRY=localhost:5000 \
  go test -count=1 -tags=integration -timeout=5m ./cmd/plugin
```

When the integration tag is selected, missing prerequisites fail the test rather
than skipping it.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-docker/

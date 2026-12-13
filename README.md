# cs-image-tools

> Production hardening and rendering experiments for censhare image tooling in containerized Service-Client workflows.

[![CI](https://github.com/ahu-services/cs-image-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/ahu-services/cs-image-tools/actions/workflows/ci.yml)
[![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/)
[![Java](https://img.shields.io/badge/Java-11%2F17%2F21%2F25-007396?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![License](https://img.shields.io/github/license/ahu-services/cs-image-tools)](LICENSE)

[![Support via bunq](https://img.shields.io/badge/Support-bunq-00A1E0?style=flat-square&logo=bunq&logoColor=white)](https://bunq.me/ahuservices?description=cs-image-tools-maintenance-support)

This repository provides a Docker image and entrypoint to run the censhare-Service-Client with a consistent, containerized setup. It supports dynamic configuration at runtime or pre-configuration during image build.

## Overview

- Runs censhare-Service-Client in a container with common media tooling
- Dynamic or pre-installed Service-Client (repository credentials as runtime variables or BuildKit build secrets)
- Flexible configuration via environment variables and JSON volume config
- Graceful shutdown handling for data integrity
- Automatic Java runtime selection (Corretto 11/17/21/25) matching Service-Client version

## Prerequisites

- Docker installed: see https://docs.docker.com/get-docker/

## Quick Start

Build the base image:

```bash
docker build -t cs-image-tools:v1.0 .
```

Run and download Service-Client at startup:

```bash
docker run -d --name csclient1 \
  -e REPO_USER=repo_user -e REPO_PASS=repo_password -e VERSION=2025.2.0 \
  -e SVC_USER=user -e SVC_PASS=password -e SVC_HOST=host.example.com \
  cs-image-tools:v1.0
```

Published images never contain censhare software or censhare credentials. The Service-Client is downloaded at container start (above), or baked in by a private build of your own that goes only to a private registry.

Optional private build with the Service-Client and the matching Corretto JDK pre-installed (repository credentials as BuildKit secrets, so they stay out of the image and the build cache):

```bash
docker buildx build --platform linux/arm64 \
  --secret id=repo_user,env=REPO_USER --secret id=repo_pass,env=REPO_PASS \
  --build-arg VERSION=2021.1.11 -t <repo>:<tag> --load .
```

Run it with the connection settings only (`SVC_USER`, `SVC_PASS`, `SVC_HOST`).

### Keeping an image patched

Debian publishes security updates for the base packages between releases of this image. Rebuild the image regularly (for example monthly, and when a scanner reports a fixed Critical) instead of patching a running image:

```bash
docker buildx build --pull --no-cache-filter final --platform linux/arm64 \
  --secret id=repo_user,env=REPO_USER --secret id=repo_pass,env=REPO_PASS \
  --build-arg VERSION=2026.1.0 -t <repo>:<tag>-<date> --load .
```

`--pull` fetches the current Debian base image, `--no-cache-filter final` re-runs the final stage, whose `apt-get upgrade` installs the published updates; the compiled tools (ImageMagick, Ghostscript, FFmpeg, ...) come from the build cache. Give every rebuild its own tag (immutable registries refuse to overwrite one).

What a scanner reports and what applies:

- The final image contains runtime libraries only, no `-dev` packages, compilers or kernel headers.
- A finding for a Debian package names the source package; check whether the vulnerable program is installed at all (for example, the libtiff command-line tools such as `tiffcrop` are not).
- The entrypoint runs as root only to prepare the configuration (ImageMagick policy, ICC profiles, `hosts.xml`); the Service-Client and every tool it starts run as the unprivileged user `corpus` (uid 861).
- Libraries bundled with the censhare Service-Client (`/opt/corpus/censhare/censhare-Service-Client/lib`) come from censhare and are updated with the Service-Client version. Building for a different architecture than the build host runs under QEMU and can take hours.

Note: If an `iccprofiles` folder exists in the build context, it is copied into the image. On container start its contents are copied to `/opt/corpus/censhare/censhare-Service-Client/config/iccprofile`.

## Configuration

### Build-time variables and secrets

- `VERSION` (build arg): Service-Client version to pre-install; also selects the Corretto JDK baked into the image.
- `repo_user` / `repo_pass` (BuildKit secrets, optional): repository credentials for a private pre-installed build, both required. `--build-arg REPO_USER/REPO_PASS` is not supported.

### Runtime variables

- `SVC_USER`: Username for the Service-Client connection/config.
- `SVC_PASS`: Password for the Service-Client.
- `SVC_HOST`: Hostname or IP of the censhare server to connect to.
- `SERVICECLIENT_RMI_PORT`: RMI server port range start (also the default end). Default `30550`.
- `SERVICECLIENT_RMI_PORT_TO`: Optional RMI server port range end; defaults to `SERVICECLIENT_RMI_PORT`.
- `SERVICECLIENT_CALLBACK_HOST`: Optional public/host IP or DNS name for callbacks; the entrypoint injects `-Djava.rmi.server.hostname=<value>` into `SERVICECLIENT_JAVA_OPTIONS`. If unset, the container auto-detects its host IP (host networking assumed).
- `CLIENT_MAP_HOST_FROM` / `CLIENT_MAP_HOST_TO`: Explicitly override the RMI host mapping baked into the stub (advanced NAT/PAT).
- `CLIENT_MAP_PORT_FROM` / `CLIENT_MAP_PORT_TO`: Explicitly override RMI port mapping if the external callback port differs; otherwise left empty.
- `SVC_INSTANCES`: Number of parallel worker instances. Default `4`.
- `IMAGEMAGICK_POLICY_AUTOCONFIG`, `IMAGEMAGICK_POLICY_<NAME>`, `CONTAINER_MEMORY_LIMIT`: Optional ImageMagick tuning, see [ImageMagick policy](#imagemagick-policy).
- `OFFICE_URL`: URL of an office conversion service. If unset or unreachable, office previews are disabled.
- `OFFICE_VALIDATE_CERTS`: Validate SSL certificates for `OFFICE_URL`. Set to `false` to disable validation.
- `VOLUMES_INFO`: JSON string to fully replace the `volumes` section in `hosts.xml`.
- `REPO_USER`, `REPO_PASS`, `VERSION`: Download the Service-Client at start if it is not pre-installed.

Credentials (`REPO_USER`, `REPO_PASS`, `SVC_PASS`, `VOLUMES_INFO`) are removed from the environment before the Service-Client starts; inject them from a secret store where your platform offers one.

### Tool-specific timeouts

Override processing timeouts with `<TOOLNAME>_TIMEOUT` (seconds). If not set, defaults from `serviceclient-preferences-service-client.xml` are used.

| Tool        | Default Timeout | Example               |
|-------------|------------------|-----------------------|
| ffmpeg      | 600              | `FFMPEG_TIMEOUT=1800` |
| video       | 600              | `VIDEO_TIMEOUT=1800`  |
| imagemagick | 300              | `IMAGEMAGICK_TIMEOUT=600` |
| exiftool    | 120              | `EXIFTOOL_TIMEOUT=90` |
| pngquant    | 120              | `PNGQUANT_TIMEOUT=60` |

Example (set longer ffmpeg/video timeouts):

```bash
docker run -d --name csclient1 \
  -e REPO_USER=repo_user -e REPO_PASS=repo_password -e VERSION=2025.2.0 \
  -e SVC_USER=user -e SVC_PASS=password -e SVC_HOST=host.example.com \
  -e FFMPEG_TIMEOUT=1800 -e VIDEO_TIMEOUT=1800 \
  cs-image-tools:v1.0
```

## Networking and callbacks

- Default behavior switches to `port-range` mode and sets the server port window to `SERVICECLIENT_RMI_PORT`–`SERVICECLIENT_RMI_PORT_TO` (default `30550` for both). Allow inbound TCP on these ports.
- Host networking (`--network host`) is the simplest and default assumption; the entrypoint auto-detects the host IP and injects it into `SERVICECLIENT_JAVA_OPTIONS` for RMI callbacks.
- In bridge/NAT mode, set `SERVICECLIENT_CALLBACK_HOST` to the externally reachable host/IP and forward the RMI port(s) accordingly; the entrypoint maps this into `SERVICECLIENT_JAVA_OPTIONS`.
- For complex NAT/PAT, override `CLIENT_MAP_HOST_FROM/TO` and `CLIENT_MAP_PORT_FROM/TO` explicitly so the RMI stub is rewritten to the right public address/port (otherwise these stay blank).

## Storage and ICC Profiles

### Custom ICC profiles

Mount ICC profiles at `/iccprofiles`. All files are copied to the Service-Client ICC profile directory on start.

```bash
docker run -d --name csclient1 \
  -e REPO_USER=repo_user -e REPO_PASS=repo_password -e VERSION=2025.2.0 \
  -e SVC_USER=user -e SVC_PASS=password -e SVC_HOST=host.example.com \
  -v "${PWD}/custom_iccprofiles:/iccprofiles" \
  cs-image-tools:v1.0
```

### Volume configuration with `VOLUMES_INFO`

By default, the Service-Client uses RMI to transfer files to and from the censhare Server. Supplying `VOLUMES_INFO` and mounting the asset storage into the container lets the Service-Client access those paths locally (via the filesystem) instead. This reduces RMI traffic and can improve throughput and latency, provided the `physicalurl` values map to mounted paths and permissions are set correctly.

Provide a JSON string to replace the `volumes` section in `hosts.xml`.

Example definition (as YAML for readability):

```yaml
VOLUMES_INFO: >
  {
    "assets": {"physicalurl": "file:///opt/corpus/work/assets/", "filestreaming": true},
    "assets-temp": {"physicalurl": "file:///opt/corpus/work/assets-temp/", "filestreaming": true},
    "assets-s3": {"endpoint": "s3.amazon.com", "bucket-name": "assets-s3", "secret": "foobar"},
    "temp": {"physicalurl": "file:///opt/corpus/work/temp/", "filestreaming": false}
  }
```

Run example using `VOLUMES_INFO` and a mounted host path for assets:

```bash
docker run -d --name csclient1 \
  -e REPO_USER=repo_user -e REPO_PASS=repo_password -e VERSION=2025.2.0 \
  -e SVC_USER=user -e SVC_PASS=password -e SVC_HOST=host.example.com \
  -e VOLUMES_INFO='{"assets": {"physicalurl": "file:///assets/", "filestreaming": false}, "assets-temp": {"physicalurl": "file:///assets/assets-temp/", "filestreaming": false}, "assets-s3": {"endpoint": "s3.amazon.com", "bucket-name": "assets-s3", "secret": "foobar"}, "temp": {"physicalurl": "file:///opt/corpus/work/temp/", "filestreaming": true}}' \
  -v /opt/corpus/work/assets:/assets \
  cs-image-tools:v1.0
```

## Office Previews (Collabora)

Use Collabora Online to create previews for office documents. Example `docker-compose.yml`:

```yaml
services:
  censhare-service-client:
    image: cs-service-client:2025.2.0
    environment:
      SVC_USER: 'service-client'
      SVC_PASS: 'password'
      SVC_HOST: 'host.example.com'
      SVC_INSTANCES: '2'
      OFFICE_URL: 'http://collabora:9980/cool/convert-to/pdf'
    depends_on:
      - collabora

  collabora:
    image: collabora/code
    ports:
      - "9980:9980"
```

## Java Runtime Selection

The image keeps the Service-Client and Java runtime in sync automatically:

- `2019.2` — `2022.1` use Corretto 11
- `2022.2` — `2024.3` use Corretto 17
- `2025.1` — `2025.x` use Corretto 21
- `2026.1` and newer use Corretto 25

Only the major release component (first two numbers of `VERSION`, e.g. `2025.3`) is used to pick the JDK.

When you pass `VERSION` during image build, the Dockerfile fetches and installs the matching Corretto release so the image is ready to run out of the box. If you skip pre-installation, the base image stays slim and the entrypoint fetches the appropriate Corretto version on container start using the same compatibility matrix.

## Tools Included

| Tool         | Version   |
|--------------|-----------|
| ImageMagick  | 7.1.2-36  |
| Ghostscript  | 10.08.0   |
| ExifTool     | 13.64     |
| FFmpeg       | 9.1       |
| pngquant     | 3.0.3     |
| wkhtmltoimage| 0.12.6.1-3|

ImageMagick features and delegates:

```
Features: Cipher DPC HDRI Modules OpenMP(4.5)
Delegates (built-in): bzlib cairo djvu fftw fontconfig fpx freetype gvc heic jbig jng jp2 jpeg jxl lcms ltdl lzma openexr pangocairo png raqm raw rsvg tiff uhdr webp wmf xml zip zlib zstd
```

### ImageMagick policy

The bundled [`imagemagick-policy.xml`](imagemagick-policy.xml) works without any configuration. The start log lists every effective value with its source (bundled, autoconfig or env), the detected memory limit, `SVC_INSTANCES`, the ImageMagick facility timeout and the free temp space. After the start, a growing container memory peak and every OOM kill (cgroup `memory.events`) are logged.

| Setting | Default | Setting | Default |
|---|---|---|---|
| `memory` | 2GiB | `width` / `height` | 32KP (larger images are rejected) |
| `map` | 4GiB | `area` | 400MP (larger images are cached to disk) |
| `disk` | 10GiB | `time` | 120 s |
| `thread` | 2 | `list-length` | 256 |
| `file` | 768 | `max-memory-request` | 1536MiB |

`max-memory-request` is the largest single allocation, not a cache budget: layered Photoshop TIFF masters carry their layers in one block of up to about 1 GB that cannot spill to disk.

**Overrides:** `IMAGEMAGICK_POLICY_<NAME>` sets one value, with the name in upper case and `-` as `_`: `MEMORY`, `MAP`, `DISK`, `AREA`, `WIDTH`, `HEIGHT`, `TIME`, `THREAD`, `LIST_LENGTH`, `FILE`, `THROTTLE`, `TEMPORARY_PATH`, `MAX_MEMORY_REQUEST` (e.g. `IMAGEMAGICK_POLICY_MAX_MEMORY_REQUEST=2GiB`). Invalid values are ignored with a warning.

**Auto-configuration** (`IMAGEMAGICK_POLICY_AUTOCONFIG=true`, default `false`): sizes `memory`, `map`, `disk` and `thread` per instance from the memory limit, the CPU quota, `SVC_INSTANCES` and the free temp space. It keeps room for half of the instances to read a large layered TIFF at once (about 3 GiB each) and never lowers `max-memory-request`. The memory limit comes from the cgroup, then `CONTAINER_MEMORY_LIMIT` (e.g. `8GiB`), then the ECS task metadata; without one, nothing is changed and a warning is logged. Examples:

| Container | `SVC_INSTANCES` | memory | map | disk¹ | thread | Large TIFFs at once |
|---|---|---|---|---|---|---|
| 8 GB, 1 vCPU | 4 | 512MiB | 1GiB | 9GiB | 1 | 2 |
| 16 GB, 2 vCPU | 8 | 512MiB | 1GiB | 4608MiB | 1 | 4 |

¹ With 45 GiB free temp space.

### ImageMagick security policy

The bundled [`imagemagick-policy.xml`](imagemagick-policy.xml) is based on ImageMagick's `secure` policy with these deliberate deviations:

- **SVG input is allowed** so censhare can create previews for SVG assets. SVG is rendered by librsvg (`rsvg-convert`), which loads no network resources and only resolves files below the temporary directory ImageMagick renders from (`/tmp`). ImageMagick's internal MSVG renderer and MVG/MSL input remain disabled. If a system must not process SVG, disallow the file type in censhare rather than in this image.
- **No delegate allowlist.** Since ImageMagick 7.1.2-32 every argument of a delegate command is checked against the delegate policy, so an allowlist of program names blocks all delegates. Only the commands defined in ImageMagick's `delegates.xml` can run (e.g. `rsvg-convert`, `potrace`, `ffmpeg`, `gs`).

## Customization

You can adjust the behavior in `entrypoint.py` and the Dockerfile to fit your needs. The entrypoint handles environment variables for flexible runtime configuration.

## Development

Linting and formatting are managed with [pre-commit](https://pre-commit.com/) so local checks and CI use the exact same hooks and versions: [ruff](https://docs.astral.sh/ruff/) (Python lint + format), [hadolint](https://github.com/hadolint/hadolint) (Dockerfile), [shellcheck](https://www.shellcheck.net/), [yamllint](https://yamllint.readthedocs.io/), and a set of general file-hygiene hooks.

```bash
pip install pre-commit
pre-commit install --install-hooks   # run hooks automatically on commit
pre-commit run --all-files           # check the whole repo on demand
```

The `hadolint` hook runs in a container. Without a local Docker daemon, skip it:

```bash
SKIP=hadolint-docker pre-commit run --all-files
```

## Governance

- Contribution guide: [CONTRIBUTING.md](CONTRIBUTING.md)
- Security policy: [SECURITY.md](SECURITY.md)
- AI-agent guide: [AGENTS.md](AGENTS.md)
- License: [LICENSE](LICENSE)

## Support

If this Docker image is useful to you, you can [support its ongoing maintenance via bunq](https://bunq.me/ahuservices?description=cs-image-tools-maintenance-support). Support is voluntary and appreciated, but does not create any entitlement to support, features, consulting, an SLA, or invoice-based work.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

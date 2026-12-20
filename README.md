# build-cache-sync

Automated container build and remote execution helper.

## Overview

Provides a lightweight, stateless container runtime with dual light and browser profiles for isolated automated command execution.

## Container Profiles

- `light`: Go runtime (`cache-sync`) + CLI utilities (`Dockerfile.light`)
- `browser`: Playwright Chromium + CLI utilities (`Dockerfile.browser`)

## Automation Workflows

- `.github/workflows/container-build.yml` (Container Build): Builds and publishes `ghcr.io/joule-jip/build-cache-sync:light` and `:browser`
- `.github/workflows/dispatch-job.yml` (Dispatch Job): On-demand dispatch runner

## Local Development

```bash
make test
make build
```

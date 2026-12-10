# Development

Guide for building, testing, and contributing to helios-lb.

<br/>

## Table of Contents

- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Build](#build)
- [Testing](#testing)
- [Demo](#demo)
- [Docker](#docker)
- [Workflow](#workflow)
- [CI/CD Workflows](#cicd-workflows)
- [Conventions](#conventions)

<br/>

## Prerequisites

- Go 1.26+
- Make
- Docker (for container builds)
- Kind (for e2e tests)
- kubectl

<br/>

## Project Structure

```
.
├── cmd/
│   └── main.go                       # Entry point
├── api/
│   └── v1/                           # HeliosConfig CRD types
├── internal/
│   ├── controller/                   # Reconciliation logic
│   ├── loadbalancer/                 # LB algorithms (not wired into the controller yet)
│   ├── metrics/                      # Prometheus metrics
│   └── network/                      # Network interface management
├── config/
│   ├── crd/                          # CRD definitions
│   ├── default/                      # Default kustomize overlay
│   ├── manager/                      # Manager deployment
│   ├── rbac/                         # RBAC manifests
│   ├── prometheus/                   # Prometheus ServiceMonitor
│   └── samples/                      # Sample HeliosConfig YAMLs
├── helm/
│   └── helios-lb/                    # Helm chart
├── hack/                             # Helper scripts
│   ├── bump-version.sh
│   ├── find-free-ip.sh
│   └── test-integration.sh
├── test/
│   └── e2e/                          # End-to-end tests
├── docs/                             # Documentation
├── .github/workflows/                # CI/CD pipelines
├── Dockerfile                        # Multi-stage build (distroless)
└── Makefile                          # Build, test, deploy
```

<br/>

### Key Directories

| Directory | Description |
|-----------|-------------|
| `cmd/` | Controller manager entry point |
| `api/v1/` | HeliosConfig CRD type definitions |
| `internal/controller/` | Kubernetes reconciliation logic |
| `internal/loadbalancer/` | Load balancing algorithms (not wired into the controller yet) |
| `internal/network/` | IP range parsing and allocation |
| `internal/metrics/` | Prometheus metrics collectors |
| `config/` | Kustomize manifests for CRDs, RBAC, deployment |
| `helm/` | Helm chart for production deployment |

<br/>

## Build

```bash
make build               # Build binary → bin/manager
make run                  # Run controller locally
make docker-build         # Build Docker image
make docker-buildx        # Multi-arch build (arm64, amd64, s390x, ppc64le)
```

<br/>

## Testing

```bash
make test                 # Unit tests with envtest (coverage → cover.out)
make test-e2e             # E2E tests on Kind cluster
make test-integration     # Integration tests on live cluster
make test-helm            # Helm chart tests (lint, install, sync, uninstall)
make lint                 # Run golangci-lint
make find-free-ip         # Scan for available IPs before testing
```

<br/>

## Demo

The GIF in the README replays output saved from a real run, because the recording container has no cluster. `capture.sh` creates a kind cluster named `helios-lb-demo` with its own kubeconfig, installs the chart in `helm/helios-lb` with its published image, applies the Service and the HeliosConfig in `examples/demo/`, and deletes the cluster on exit. When the output changes, regenerate both:

```bash
examples/demo/capture.sh
docker run --rm -v "$PWD:/vhs" ghcr.io/charmbracelet/vhs examples/demo/demo.tape
```

<br/>

## Docker

```bash
make docker-build IMG=somaz940/helios-lb:v0.2.6
make docker-push
make docker-buildx        # Multi-platform build + push
```

- **Builder**: golang:1.26 with BuildKit cache
- **Runtime**: gcr.io/distroless/static:nonroot

<br/>

## Deployment

```bash
make manifests            # Generate CRDs, RBAC, webhooks
make generate             # Generate DeepCopy methods
make install              # Install CRDs to cluster
make deploy               # Deploy controller to cluster
make undeploy             # Remove controller from cluster
make build-installer      # Generate consolidated install.yaml
```

<br/>

## Version Management

```bash
make version                        # Show current version
make bump-version VERSION=v0.3.0    # Bump version across all files
```

<br/>

## Workflow

```bash
make check-gh                              # Verify gh CLI is installed and authenticated
make branch name=ip-allocation             # Create feature branch from main
make pr title="feat: add IP allocation"    # Test → push → create PR
```

<br/>

## CI/CD Workflows

| Workflow | Trigger | Description |
|----------|---------|-------------|
| `test.yml` | push, PR, dispatch | Unit tests + manifest verification |
| `test-e2e.yml` | push, PR, dispatch | E2E tests on Kind cluster |
| `lint.yml` | dispatch | golangci-lint |
| `release.yml` | tag push `v*` | GitHub release with git-cliff changelog |
| `helm-release.yml` | tag push, dispatch | Package & publish Helm chart |
| `changelog-generator.yml` | after release, PR merge | Auto-generate CHANGELOG.md |
| `contributors.yml` | after changelog | Auto-generate CONTRIBUTORS.md |
| `gitlab-mirror.yml` | push to main | Mirror to GitLab |
| `stale-issues.yml` | daily cron | Auto-close stale issues |
| `dependabot-auto-merge.yml` | PR (dependabot) | Auto-merge minor/patch updates |
| `issue-greeting.yml` | issue opened | Welcome message |

<br/>

## Conventions

- **Commits**: Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `ci:`, `chore:`)
- **Framework**: Kubebuilder with controller-runtime
- **Testing**: Ginkgo/Gomega + envtest
- **Docker**: Multi-stage distroless, multi-arch support
- **Tools**: controller-gen, kustomize, envtest, golangci-lint
- **Unwired CRD fields**: `spec.method`, `spec.service` and `spec.protocol` are validated (CRD enum, webhook weights check) but the controller never reads them, and `cmd/main.go` hardcodes RoundRobin; the enum value `Random` also differs from the `random` constant in `internal/loadbalancer/types.go`. Every fix is a design decision with a release cost: wiring `method` changes behaviour for existing configs (MINOR), removing `service` / `protocol` is a breaking schema change (MAJOR or a new API version), and documenting them as reserved is a PATCH. Decide before editing `api/v1/heliosconfig_types.go` or `cmd/main.go`. (Deferred 2026-06-02.)

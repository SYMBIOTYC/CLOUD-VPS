# CLOUD-VPS

## Purpose

Repository boundary for persistent VPS and edge-service workloads in the Symbiotyc Compute Federation. This repository is a bootstrap surface; it does not provision or operate production servers yet.

## Host baseline

Target persistent hosts: Ubuntu Server 24.04 LTS or Debian stable, x86-64 or ARM64 as workload-compatible. Require unattended security updates, SSH key authentication, least-privilege service accounts, a host firewall, time synchronization, disk and memory monitoring, and a documented recovery path.

## Separation from Linux CI

- Repository validation runs on temporary GitHub-hosted `ubuntu-24.04` runners.
- Persistent VPS hosts are provisioned and monitored independently.
- Public pull-request workflows must never execute on persistent/self-hosted hosts.
- Do not store permanent cloud keys, SSH private keys, or production tokens in this public repository.

## Baseline

The initial CI workflow validates repository metadata and emits a run receipt. It is not evidence that a VPS exists or that a persistent worker is online.

## Documentation

[Host and edge contract](docs/host-and-edge-contract.md)


## Bootstrap CI status

The Ubuntu 24.04 workflow validates the repository baseline and emits a short-lived CI execution receipt. A passing hosted CI run proves only that repository validation executed; it does not prove that a persistent VPS, edge service, or registered worker is deployed.

## SYMBIOTYC Cloud — Documentation & Integration

### Canonical Documentation
- [Public API Wiki](https://github.com/SYMBIOTYC/CLOUD)
- [Public Site](https://symbiotyc.github.io/CLOUD/) — target URL; live publication not verified — target URL; live publication not verified

### Component Documentation
- Sector: Compute Infrastructure / Security and IAM
- [Sector Wiki] (private Cloud Wiki; access-controlled)
- [Component Wiki] (private Cloud Wiki; access-controlled)

### Ownership
- Platform architecture: private Cloud Wiki
- Public API contracts and catalogs: SYMBIOTYC/CLOUD
- Component implementation: this repository
- Cross-project inventory and relationships: SYMBIOTYC/Ecosystem-Registry


## Persistent Ubuntu host lifecycle

Persistent VPS hosts are managed independently from GitHub Actions CI. The canonical Ubuntu host agent and continuity contract live in [SYMBIOTYC/UBUNTU-TIME](https://github.com/SYMBIOTYC/UBUNTU-TIME).

- Cloud-Compute Worker Registry provides host identity, worker credential, heartbeat sequence and 120-second host-presence lease.
- UBUNTU-TIME runs on the persistent Ubuntu host as a dedicated systemd service.
- Cloudflare Access + the staged `ubuntu-time-desktop` Tunnel provide the intended authenticated desktop ingress.
- UBUNTU-RUNNER jobs remain disposable automation executors and must not control the lifetime of the VPS, desktop, browser, application processes, volumes or Tunnel.

The Registry heartbeat API and credential rotation are deployed. The Access app and Tunnel route are staged. **No production VPS/Ubuntu host is currently provisioned or enrolled**, and the Tunnel has no connector or DNS record. This repository remains a provisioning/bootstrap contract, not proof that a VPS is online.

See [UBUNTU-TIME installation and recovery](https://github.com/SYMBIOTYC/UBUNTU-TIME/blob/main/docs/host-agent-installation.md).

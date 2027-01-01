# VPS and Edge Worker Boundary

## Purpose
Define the boundary for persistent VPS and edge workloads. This repository does not provision production hosts.

## Host baseline
Ubuntu Server 24.04 LTS or Debian stable; supported x86-64/ARM64; unattended security updates; SSH key authentication; non-root service accounts; host firewall; time synchronization; disk/memory monitoring; documented backup and recovery.

## Workload lifecycle
Provision -> harden -> register -> heartbeat -> schedule -> drain -> patch/restart -> re-register. Host identity must be independent from a mutable IP address. Secrets belong in a managed secret store and must never be committed.

## Isolation
- Public pull-request workflows use ephemeral GitHub-hosted runners only.
- Persistent hosts do not execute untrusted PR code.
- Edge services expose only explicitly approved ports and authenticated health endpoints.
- Worker dispatch must enforce per-tenant quotas, job limits and audit records.

## Current status
The bootstrap CI workflow validates this repository only. No VPS, gateway, CDN, storage, messaging service or persistent worker is claimed as deployed.


## Ubuntu Time / Worker Registry integration

A persistent Ubuntu VPS must not be hosted by a GitHub Actions Runner. Its lifecycle is separate:

- Stable host ID is bound to the enrolled Cloud-Compute Worker Registry worker ID.
- UBUNTU-TIME host agent sends a heartbeat every 30 seconds; Registry presence TTL is 120 seconds.
- Expired host presence prevents new compute assignments only. It does not stop, reboot or replace the Ubuntu host or its user workloads.
- Cloudflare Tunnel connector and desktop services are host-owned systemd services.
- Runner A→B→C rotation must not change host ID/generation, volumes, browser profile, user services or stable hostname.

Production Worker Registry support is deployed (migration 0005, Worker v12; E2E #53126100175 passed). Cloudflare Access app and Tunnel route are staged for `desktop.symbiotyc.net`, but no host is enrolled, no DNS record exists and the Tunnel has no connector. Do not claim VPS availability until a real host has been provisioned, enrolled and verified.

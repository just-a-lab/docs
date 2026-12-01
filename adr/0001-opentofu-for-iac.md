# 0001. Use OpenTofu for infrastructure as code

- **Status:** Accepted
- **Date:** 2026-12-01

## Context

The lab must be reproducible: if the host breaks, every VM, network and disk should be rebuilt with one command instead of clicking through `virt-manager`. The tool also has to be relevant for the job market, where Terraform-style HCL is the standard.

## Decision

Use **OpenTofu** with the `dmacvicar/libvirt` provider to declare the storage pool, network, disks and VMs.

## Alternatives considered

- **Terraform:** same language and providers, but under the Business Source License since 2023. OpenTofu is the open-source (MPL) fork under the Linux Foundation and stays compatible.
- **Shell scripts with `virt-install`:** quick to start, but imperative, hard to make idempotent and no plan/diff before changing things.
- **Vagrant:** good for dev boxes, less common for describing long-lived infrastructure.

## Consequences

- `tofu plan` shows exactly what will change before applying it.
- The HCL skills transfer directly to Terraform on AWS/GCP/Azure.
- State is stored locally in `infra/tofu`; it is git-ignored and must not be lost (a remote backend can come later).

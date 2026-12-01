# 0002. Pin the libvirt provider to 0.8.3

- **Status:** Accepted
- **Date:** 2026-12-01

## Context

The community `dmacvicar/libvirt` provider is the only mature way to manage KVM from OpenTofu. Its newer releases introduced a rewritten schema that is not compatible with most existing examples and documentation.

## Decision

Pin the provider to the exact version `0.8.3` in `versions.tf` and commit `.terraform.lock.hcl`.

## Alternatives considered

- **Floating constraint (`~> 0.8` or latest):** risks a breaking change on the next `tofu init`.
- **Newest major version:** more future-proof, but fewer references and higher setup cost for an MVP.

## Consequences

- Every `tofu init` installs the same provider build, on any machine.
- Upgrading is a deliberate change with its own PR and, if needed, a new ADR.
- The registry has no GPG keys for this provider, so signature validation is skipped; the lock file hashes still protect against a changed binary.

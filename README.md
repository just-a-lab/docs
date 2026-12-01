# Just-a-Lab docs

Engineering documentation for **Just-a-Lab**, a fictional company built from scratch on a home KVM host to practice platform engineering and QA automation end to end.

## Repositories

| Repo | What lives there |
|---|---|
| [infra](https://github.com/just-a-lab/infra) | VMs, network and storage as code (OpenTofu + libvirt), node configuration (Ansible), k3s cluster |
| [platform](https://github.com/just-a-lab/platform) | Internal tools on Kubernetes: Git, registry, CI, secrets, observability |
| [app](https://github.com/just-a-lab/app) | The product: expense and reimbursement manager (Node/TypeScript + Postgres) with an AI support chatbot |
| [qa-automation](https://github.com/just-a-lab/qa-automation) | Playwright + TypeScript UI/API tests and Python AI evals (pytest + DeepEval) |
| [docs](https://github.com/just-a-lab/docs) | This repo: decisions, runbooks and troubleshooting |

## Contents

- **[Architecture decision records](adr/)**: why each technical choice was made
- **[Runbooks](runbooks/)**: step-by-step procedures
  - [Host setup](runbooks/host-setup.md): preparing the KVM host from a bare PC
- **[Troubleshooting](troubleshooting.md)**: problems found along the way, their cause and fix

# EAIP Frontend

**The user interface for EAIP — the Enterprise Autonomous Intelligence Platform.**
One monorepo, five apps, and a shared design system for operating AI agents at enterprise scale.

> **Status:** foundation. The five apps are scaffolded and the shared packages (design system, API, auth, realtime, agent, workflow) are in place. Product screens land alongside the [EAIP platform](https://github.com/EAIP-Technologies-2026/eaip-platform) runtime.

---

## What it is

EAIP helps teams build, run and govern autonomous AI agents with the controls an enterprise needs: auditable decisions, cost budgets, policies and per-tenant isolation. This repository is everything people see and click.

| App | Who it's for | What it will do |
|---|---|---|
| **Workspace** | Everyday users | Work with agents: run tasks, review results, follow up. |
| **Mission Control** | Operators | Watch agents live: runs, traces, failures and costs. |
| **Enterprise Console** | Admins & leads | Manage tenants, teams, policies and budgets. |
| **Administration** | Platform owners | Platform-level settings, access and audit. |
| **Mobile** | People on the go | The essentials of Workspace on a phone. |

## Built to scale

- **24 shared packages** under `@eaip/*`, so every app looks and behaves the same:
  - **Design system:** `design-tokens`, `theme`, `typography`, `icons`, `ui-primitives`, `ui-foundation`, `ui-enterprise`, `ui-visualizations`, `accessibility`
  - **Data & platform:** `api`, `auth`, `realtime`, `agent`, `workflow`, `memory`, `knowledge`, `state` (Zustand), `feature-flags`
  - **Quality & ops:** `telemetry`, `logging`, `testing`, `config`, `hooks`, `utilities`
- **Stack:** Next.js + React + TypeScript, pnpm workspaces, Turborepo, Vitest, Storybook, Playwright (e2e), Changesets, Husky, ESLint and Prettier.
- **CI** runs on every change (`.github/workflows/ci.yml`).

## Quick start

Requirements: Node 20+, pnpm 9+.

```bash
pnpm install
pnpm dev          # all apps in development mode
pnpm build        # build everything
pnpm test         # unit tests
pnpm typecheck
pnpm storybook    # browse the design system
```

Copy `.env.example` to `.env` before running apps that call the platform API.

## Repository layout

```text
apps/       administration · enterprise-console · mission-control · mobile · workspace
packages/   @eaip/* shared libraries (design system, data, quality)
```

## Related

- **Backend:** [eaip-platform](https://github.com/EAIP-Technologies-2026/eaip-platform) — agent runtime, control plane and adapters (Python).
- **Built by** [Subham Panigrahi](https://subhampanigrahi.in).

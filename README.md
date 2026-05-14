# Agentic AI Enterprise Case Studies

Spec-driven design and (eventually) implementation of agentic AI products for
real enterprise problems. Each case study lives under `specs/` and is authored
with [GitHub Spec Kit](https://github.com/github/spec-kit).

## Active case study

### 001 · AI-Native Procurement Portal

Multi-tenant SaaS that runs the end-to-end procure-to-pay loop for Indian
interiors / construction firms. Vendors and site staff stay on WhatsApp;
internal users work in a portal; agents draft RFQs, chase deliveries, and
prep negotiations; compliance (GST, IRN, e-way, TDS, MSME 43B(h), DPDPA) is
enforced as workflow gates, not reports.

- Constitution: [`.specify/memory/constitution.md`](.specify/memory/constitution.md)
- Spec: [`specs/001-ai-procurement-portal/spec.md`](specs/001-ai-procurement-portal/spec.md)
- Plan: [`specs/001-ai-procurement-portal/plan.md`](specs/001-ai-procurement-portal/plan.md)
- Research: [`specs/001-ai-procurement-portal/research.md`](specs/001-ai-procurement-portal/research.md)
- Data model: [`specs/001-ai-procurement-portal/data-model.md`](specs/001-ai-procurement-portal/data-model.md)
- Contracts: [`specs/001-ai-procurement-portal/contracts/`](specs/001-ai-procurement-portal/contracts/)
- Quickstart (e2e validation): [`specs/001-ai-procurement-portal/quickstart.md`](specs/001-ai-procurement-portal/quickstart.md)
- Tasks: [`specs/001-ai-procurement-portal/tasks.md`](specs/001-ai-procurement-portal/tasks.md)

## Spec Kit workflow

This repository follows `constitution → specify → clarify → plan → tasks →
analyze → implement`. The corresponding slash commands are installed:

- `/speckit-constitution`
- `/speckit-specify`
- `/speckit-clarify` (optional)
- `/speckit-plan`
- `/speckit-tasks`
- `/speckit-analyze` (optional)
- `/speckit-implement`

## CLI

```bash
# Install Spec Kit (one-time, persistent)
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# Inspect status
specify check
```

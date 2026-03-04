---
name: regimagi-cognitive-enterprise
description: >
  Full RegimA enterprise consciousness pipeline composing regimagi-enterprise (with
  regimai-orgself-fabric) piped into regima-cognitive-ai (with regima-autognosis).
  Orchestrates enterprise topology assessment, org-self fabric evolution (multi-tenant
  provisioning + distributed AtomSpace), cognitive processing (6 memory systems, ECAN,
  Deep Tree ESN, MOSES, CEO optimization), and autognosis self-aware delivery (Zone
  Concept → formulation optimization → avatar/messaging/portal channels). Use for
  end-to-end organizational consciousness cycles, enterprise-wide KSM evolution,
  full-stack cognitive processing of enterprise data, self-aware delivery of optimized
  results, or any task requiring the complete RegimA enterprise intelligence pipeline.
  Triggers on mentions of enterprise consciousness, full cognitive pipeline,
  enterprise KSM cycle, enterprise cognitive AI, enterprise autognosis, or
  regimagi-cognitive-enterprise.
---

# RegimAGI Cognitive Enterprise

Unified enterprise consciousness pipeline. Composes the enterprise body (topology + fabric evolution) with the cognitive engine (memory + attention + patterns + optimization) through a self-aware delivery layer.

## Composition Expression

```
regimagi-enterprise( regimai-orgself-fabric ) ⊗ regima-cognitive-ai( regima-autognosis )
```

Left side produces enterprise state; `⊗` pipes it into cognitive processing; autognosis delivers results through three channels while building a hierarchical self-image.

For formal algebra, parse tree, and AAR core mapping, read `references/composition-algebra.md`.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│  ENTERPRISE CONSCIOUSNESS (Level 0)                                     │
│                                                                         │
│  ┌─────────────────────────┐  ⊗  ┌─────────────────────────────────┐  │
│  │ regimagi-enterprise     │────▶│ regima-cognitive-ai             │  │
│  │  25+7 orgs, 1799 repos  │     │  AtomSpace │ ECAN │ ESN │ MOSES│  │
│  │  13 sub-skill orchestra │     │  6 memory types │ CEO optim    │  │
│  │                         │     └──────────┬──────────────────────┘  │
│  │  regimai-orgself-fabric │                │                         │
│  │   org-fabric (tenants)  │                ▼                         │
│  │   orgflare (FlareCog)   │     ┌──────────────────────┐            │
│  └─────────────────────────┘     │ regima-autognosis     │            │
│                                  │  regimorg | skinform  │            │
│                                  │  ⊕ [avatar,msg,portal]│            │
│                                  └──────────────────────┘            │
└─────────────────────────────────────────────────────────────────────────┘
```

## Quick Start

```bash
cd /home/ubuntu/skills/regimagi-cognitive-enterprise

# Dry run — list all stages and steps
python3 scripts/run_pipeline.py --dry-run

# Full enterprise consciousness cycle
python3 scripts/run_pipeline.py

# Specific sources only
python3 scripts/run_pipeline.py --sources slack,github

# Resume from checkpoint
python3 scripts/run_pipeline.py --resume

# Single stage execution
python3 scripts/run_pipeline.py --stage 3  # cognitive processing only
```

## Pipeline Stages

5 stages, ~30 steps. Each stage maps to a composed sub-skill:

| Stage | Name | Source Skill | Steps |
|-------|------|-------------|-------|
| 1 | Enterprise Assessment | regimagi-enterprise | 4 |
| 2 | Org-Self Fabric Evolution | regimai-orgself-fabric | 7 |
| 3 | Cognitive Processing | regima-cognitive-ai | 7 |
| 4 | Autognosis Delivery | regima-autognosis | 7 |
| 5 | Convergence & Feedback | orchestration | 4 |

For step-by-step details, validation gates, and ML decision points, read `references/pipeline-stages.md`.

### Stage 1 → 2: Enterprise → Fabric

Load the full enterprise topology (32 orgs, 1799 repos), assess all 13 sub-skill health states, ML-identify the weakest centre, then evolve the org-self through multi-tenant provisioning and distributed cognitive architecture deployment.

### Stage 2 → 3: Fabric → Cognitive

Enterprise state and fabric evolution results feed into the cognitive engine. AtomSpace ingests topology, infrastructure, and cognitive synergy data. Six memory extractors tag atoms. ECAN allocates attention. Deep Tree ESN processes temporal patterns. MOSES mines recurring structures. CEO optimizes resource allocations.

### Stage 3 → 4: Cognitive → Autognosis

Cognitive processing results flow into the autognosis self-aware delivery layer. Zone Concept assessment maps to clinical targets. Skinform-optim generates optimal formulations. Results distribute to three independent channels:

- **meta-echo-dna** — Avatar expression (endocrine → FACS action units)
- **clawcog** — Multi-channel messaging (WA, TG, Slack, Discord)
- **portal-fleet{apl253}** — Multi-tenant portal deployment (253 patterns)

### Stage 4 → 5: Autognosis → Convergence

Autognosis builds a hierarchical self-image (Levels 0-2), then the orchestration layer assembles all results, runs ML feedback for next-cycle recommendations, and advances the KSM iteration.

## AAR Core Mapping

The pipeline embodies the Agent-Arena-Relation (AAR) architectural principle:

| AAR | Pipeline Element | Role |
|-----|------------------|------|
| **Arena** | Enterprise topology + AtomSpace | State space / reservoir |
| **Agent** | ECAN + MOSES + CEO optimization | Dynamic transformations |
| **Relation** | Autognosis self-image cycle | Continuous feedback loop (self) |

The ESN reservoir is the arena, the readout/optimization is the agent, and the autognosis cycle is the relation that binds them into a self.

## Environment

For required environment variables, MCP server integrations, and output artifact paths, read `references/environment-integration.md`.

Key requirements: `CLOUDFLARE_API_TOKEN` (stages 2-3), GitHub PAT `beast` (stages 1,3), LLM API key (optional, for ML decisions).

## Composed Skills

| Skill | Role | Stage |
|-------|------|-------|
| **regimagi-enterprise** | Enterprise topology + 13 sub-skill orchestration | 1 |
| **regimai-orgself-fabric** | KSM evolution + org-fabric + orgflare | 2 |
| **regima-cognitive-ai** | 6 memory systems, ECAN, MOSES, ESN, CEO | 3 |
| **regima-autognosis** | Self-aware delivery: Zone → optim → channels | 4 |
| **regima-org-self** | Autobiographical memory, iteration tracking | 2, 5 |
| **org-fabric** | Multi-tenant topology management | 2 |
| **orgflare** | Distributed AtomSpace on Cloudflare Workers | 2 |
| **skinform-optim** | JAX CEO formulation optimization | 4 |
| **meta-echo-dna** | Avatar FACS expression | 4 |
| **clawcog** | Multi-channel messaging gateway | 4 |
| **circled-operators** | ⊕/⊗ semiring algebra | Foundation |

## Scripts

| Script | Purpose |
|--------|--------|
| `scripts/run_pipeline.py` | Main entry point: full pipeline or single-stage execution |
| `scripts/config.yaml` | Pipeline configuration (models, timeouts, checkpoints) |

## References

| File | When to Read |
|------|-------------|
| `references/composition-algebra.md` | Understanding the formal composition, parse tree, semiring, AAR mapping |
| `references/pipeline-stages.md` | Detailed step-by-step for all 5 stages, validation gates, ML decisions |
| `references/environment-integration.md` | Environment variables, MCP servers, sub-skill paths, output artifacts |

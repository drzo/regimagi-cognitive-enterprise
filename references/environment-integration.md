# Environment & Integration

## Table of Contents

1. [Required Environment Variables](#required-environment-variables)
2. [MCP Server Integrations](#mcp-server-integrations)
3. [Sub-Skill Paths](#sub-skill-paths)
4. [Output Artifacts](#output-artifacts)

## Required Environment Variables

| Variable | Service | Stage | Required |
|----------|---------|-------|----------|
| `MS_GRAPH_ACCESS_TOKEN` | Microsoft Graph (Entra ID) | 2 | For tenant provisioning |
| `CLOUDFLARE_API_TOKEN` | Cloudflare | 2, 3 | For Workers/D1/KV/R2 |
| `AZURE_TENANT_ID` | Entra AD Zone | 2 | For tenant auth |
| `AZURE_CLIENT_ID` | Entra AD Zone | 2 | For tenant auth |
| `AZURE_CLIENT_SECRET` | Entra AD Zone | 2 | For tenant auth |
| `beast` | GitHub PAT | 1, 3 | For repo access |
| `ANTHROPIC_API_KEY` or `OPENROUTER_API_KEY` | LLM | 1, 3, 5 | For ML decisions (optional) |

## MCP Server Integrations

| MCP Server | Stage | Usage |
|------------|-------|-------|
| `slack` | 3 | Ingest Slack channels and messages |
| `gmail` | 3 | Ingest email conversations |
| `quickbooks-online` | 3 | Ingest financial transactions |
| `cloudflare` | 2 | Deploy FlareCog workers, manage D1/KV/R2 |
| `notion` | 3 | Ingest knowledge base pages |
| `stripe` | 3 | Ingest payment/subscription data |
| `xero` | 3 | Ingest accounting data |

## Sub-Skill Paths

| Skill | Path | Stage |
|-------|------|-------|
| regimagi-enterprise | `/home/ubuntu/skills/regimagi-enterprise/` | 1 |
| regimai-orgself-fabric | `/home/ubuntu/skills/regimai-orgself-fabric/` | 2 |
| regima-cognitive-ai | `/home/ubuntu/skills/regima-cognitive-ai/` | 3 |
| regima-autognosis | `/home/ubuntu/skills/regima-autognosis/` | 4 |
| regima-org-self | `/home/ubuntu/skills/regima-org-self/` | 2, 5 |

## Output Artifacts

All outputs saved to `scripts/output/`:

| File | Stage | Content |
|------|-------|---------|
| `enterprise_state.json` | 1 | Enterprise topology snapshot, sub-skill health |
| `fabric_state.json` | 2 | Topology manifest, FlareCog deployment, synergy results |
| `cognitive_state.json` | 3 | AtomSpace summary, ECAN map, ESN predictions, MOSES patterns, CEO allocations |
| `autognosis_state.json` | 4 | Self-image, channel delivery reports, insights |
| `final_report.json` | 5 | End-to-end execution report |
| `ml_feedback.json` | 5 | Optimization recommendations for next cycle |
| `pipeline_result.json` | 5 | Full pipeline context (all stages) |

Side effect: each run creates a new iteration directory:
```
/home/ubuntu/skills/regima-org-self/iterations/{N}_cognitive_enterprise_{focus}/
```

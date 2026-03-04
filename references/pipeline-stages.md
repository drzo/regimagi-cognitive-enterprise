# Pipeline Stages

## Table of Contents

1. [Stage 1: Enterprise Assessment](#stage-1-enterprise-assessment)
2. [Stage 2: Org-Self Fabric Evolution](#stage-2-org-self-fabric-evolution)
3. [Stage 3: Cognitive Processing](#stage-3-cognitive-processing)
4. [Stage 4: Autognosis Delivery](#stage-4-autognosis-delivery)
5. [Stage 5: Convergence & Feedback](#stage-5-convergence--feedback)
6. [Validation Gates](#validation-gates)
7. [ML Decision Points](#ml-decision-points)

## Stage 1: Enterprise Assessment

**Source skill:** `regimagi-enterprise`

| Step | Type | Action |
|------|------|--------|
| 1.1 | config | Load enterprise topology (25+7 orgs, 162+1637 repos) |
| 1.2 | execute | Assess all 13 sub-skill health states |
| 1.3 | ml-decide | Identify weakest enterprise centre |
| 1.4 | validate | Verify enterprise state loaded, weakest centre identified |

**Inputs:** `references/enterprise_topology.json`, `references/autognosis_self_image.json` from regimagi-enterprise.

**Outputs:** Enterprise state snapshot, weakest centre classification, sub-skill health map.

## Stage 2: Org-Self Fabric Evolution

**Source skill:** `regimai-orgself-fabric`

| Step | Type | Action |
|------|------|--------|
| 2.1 | config | Load autobiographical memory from iterations/ |
| 2.2 | execute | Authenticate Entra ID + Cloudflare |
| 2.3 | execute | Provision multi-tenant topology (register tenants, snapshot state) |
| 2.4 | execute | Deploy distributed cognitive architecture (FlareCog workers) |
| 2.5 | execute | Seed AtomSpace with organizational concept atoms |
| 2.6 | execute | Run cognitive synergy cycle (ECAN + PLN + PatternMatching) |
| 2.7 | validate | Verify topology provisioned, cognitive architecture healthy |

**Known tenants:** RégimA SA (regima.com), ReZonAi (rzo.ai), RegimA Zone Portal (regimazone.org).

**Outputs:** Topology manifest, FlareCog deployment state, cognitive synergy results.

## Stage 3: Cognitive Processing

**Source skill:** `regima-cognitive-ai`

| Step | Type | Action |
|------|------|--------|
| 3.1 | execute | Ingest enterprise + fabric state into AtomSpace |
| 3.2 | execute | Extract 6 memory types from ingested atoms |
| 3.3 | execute | Run ECAN attention allocation (spreading, rent, wages) |
| 3.4 | execute | Process with Deep Tree ESN reservoir (3-layer hierarchical) |
| 3.5 | execute | Mine patterns with MOSES (metapopulation evolutionary search) |
| 3.6 | execute | Optimize with CEO auto-differential (JAX gradient descent) |
| 3.7 | validate | Verify all 6 memory types populated, ECAN active, MOSES converged |

**Six memory types:** sensory-motor, semantic, episodic, procedural, perspectival, participatory.

**Outputs:** Populated AtomSpace, ECAN attention map, ESN predictions, MOSES patterns, CEO allocations.

## Stage 4: Autognosis Delivery

**Source skill:** `regima-autognosis`

| Step | Type | Action |
|------|------|--------|
| 4.1 | execute | Observe system state (Autognosis Level 0) |
| 4.2 | execute | Consult Zone Concept + optimize formulations (regimorg → skinform-optim) |
| 4.3 | execute | Distribute to avatar channel (meta-echo-dna: endocrine → FACS) |
| 4.4 | execute | Distribute to messaging channel (clawcog: WA/TG/Slack) |
| 4.5 | execute | Distribute to portal channel (portal-fleet{apl253}: multi-tenant deploy) |
| 4.6 | execute | Reflect and build hierarchical self-image (Levels 0-2) |
| 4.7 | validate | Verify all channels delivered, self-image updated |

**Outputs:** Updated self-image, channel delivery reports, autognosis insights.

## Stage 5: Convergence & Feedback

**Source:** Orchestration

| Step | Type | Action |
|------|------|--------|
| 5.1 | orchestrate | Assemble all stage results into unified report |
| 5.2 | ml-decide | ML feedback loop: optimization recommendations for next cycle |
| 5.3 | execute | Advance KSM iteration (create new iteration directory) |
| 5.4 | validate | End-to-end final validation |

**Outputs:** `final_report.json`, `ml_feedback.json`, new iteration in regima-org-self/iterations/.

## Validation Gates

| Gate | Stage | Checks |
|------|-------|--------|
| V1 | 1→2 | Enterprise topology loaded, weakest centre identified |
| V2 | 2→3 | Topology provisioned, FlareCog deployed, synergy healthy |
| V3 | 3→4 | 6 memory types populated, ECAN focus > 0, MOSES converged, CEO optimized |
| V4 | 4→5 | All 3 channels delivered, self-image updated |
| V5 | 5→done | KSM iteration advanced, final report generated |

## ML Decision Points

| Point | Stage | Model | Fallback |
|-------|-------|-------|----------|
| Weakest centre | 1.3 | LLM classification | Rule-based: lowest health score |
| MOSES fitness | 3.5 | LLM-guided representation building | Random knob exploration |
| Feedback loop | 5.2 | LLM optimization recommendations | Heuristic: focus on weakest subsystem |

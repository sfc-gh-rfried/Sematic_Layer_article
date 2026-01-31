# AGENTS.md - Semantic Layer Foundations

## Source Reference
**Search here for existing work:** `~/Documents/Development/CursorWorkspace/Semantic_Layer_Foundations/`

## Project Overview
**Type:** Presentation & Research - "Semantic Layers in the Age of AI"
**Status:** Paused / Ready for Review
**Version:** Presentation v2.3.0 (26 slides)

## The Central Question
> "Given that LLMs are now so powerful, why are we investing in developing semantic layers? Why don't we just point the LLMs at a data warehouse and let them figure everything out?"

## The Answer (Thesis)
**The semantic layer is the necessary bridge between probabilistic AI and deterministic business data.**

It acts as a **translation engine** that converts statistical probability (AI) into governed truth (Data).

## Key Documents
| File | Purpose |
|------|---------|
| `semantic_layer_presentation_v2_3_0.html` | Main presentation (26 slides) |
| `semantic_layer_project_guidelines_v1_0_0.md` | Project guidelines (v1.6.0) |
| `snowflake_semantic_view_generation_rules_v1_1_0.md` | AI-optimized semantic view reference |
| `semantic_layer_visualization_prompts_v1_1_0.md` | Image generation prompts |
| `snowflake_style_guide_2026_v1_0_0.md` | Brand guidelines |

## Core Arguments
1. **LLMs need curated context** - Raw schema metadata is insufficient
2. **New metadata sources help but aren't enough** - Query histories capture WHAT, not SHOULD
3. **Human expertise remains irreplaceable** - Domain knowledge can't be automated
4. **Human-AI partnership is optimal** - Bidirectional relationship
5. **Semantics is now AI infrastructure** - Must-have context for autonomous agents

## Bidirectional Themes
| Theme | Direction | Examples |
|-------|-----------|----------|
| **A** | LLMs → Semantic Layer | Schema mapping, YAML generation, metric suggestion |
| **B** | Semantic Layer → LLMs | Hallucination prevention, guardrails, governance |

## Key Evidence
**Sequeda et al. (2023)** - arXiv:2311.07509
- GPT-4 zero-shot on enterprise SQL: **16.7%** accuracy
- With semantic layer: **54.2%** accuracy (3x improvement)
- High schema complexity without context: **0%** accuracy

## Semantic View Quick Reference

### DDL vs YAML Decision
- **Simple (≤3 tables)**: Use DDL `CREATE SEMANTIC VIEW`
- **Cortex Analyst features**: Use YAML (verified_queries, custom_instructions)
- **Validation only**: `SYSTEM$CREATE_SEMANTIC_VIEW_FROM_YAML` with verify_only=TRUE

### Clause Order (CRITICAL)
```
TABLES → RELATIONSHIPS → FACTS → DIMENSIONS → METRICS
```

### Fact vs Dimension vs Metric
- **FACT**: Numeric value at row level, not for grouping (e.g., CREDITS_USED)
- **DIMENSION**: Categorical/text/time or numeric for grouping (e.g., WAREHOUSE_NAME)
- **METRIC**: Aggregated value, table-scoped (e.g., SUM(CREDITS_USED))
- **DERIVED METRIC**: Combines metrics, model-scoped, no alias

## Coco Built-in Skills
- `semantic-view-optimization` - Create/debug semantic views
- `create_semantic_view` - Interactive semantic view builder
- `improve_semantic_view` - VQR suggestions and optimization

## Snowflake SQL Patterns (CRITICAL)

### VARIANT Columns
```sql
-- WRONG
INSERT INTO table VALUES (PARSE_JSON('{}'));

-- CORRECT
INSERT INTO table SELECT PARSE_JSON('{}');
```

### Memory Safety
Always LIMIT before `to_pandas()` in Python.

## File Naming Convention
Format: `{domain}_{category}_{topic}_{type}_v{major}_{minor}_{patch}.{ext}`
- All lowercase, underscores only
- Version suffix required

## Excluded Terminology
Intentionally excluded from presentation:
- Vector Database, Headless Architecture, Neural-Symbolic
- Universal Semantic Layer, Data Virtualisation

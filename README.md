# Why Your AI Can Read Your Database But Still Can't Answer Simple Questions

**Using Snowflake Cortex Analyst and the Next-Generation Semantic Layer to Successfully Deliver AI Access to Data**

---

## Overview

This repository contains the article, supporting materials, and visualization assets for understanding why semantic layers are critical for AI-powered analytics.

**Key insight:** LLMs achieve ~20% accuracy on raw database schemas. A well-designed semantic layer makes 90%+ accuracy achievable.

## Article

| Format | File | Description |
|--------|------|-------------|
| **HTML** | [semantic_layer_article_v1_0_0.html](semantic_layer_article_v1_0_0.html) | Full article with Medium-inspired styling |
| **Markdown** | [semantic_layer_article_medium_v1_0_0.md](semantic_layer_article_medium_v1_0_0.md) | Medium.com optimized version with publishing notes |

## Supporting Materials

| File | Description |
|------|-------------|
| [semantic_layer_definitions_v1_0_0.md](semantic_layer_definitions_v1_0_0.md) | Core terminology and definitions |
| [semantic_layer_visualization_prompts_v1_1_0.md](semantic_layer_visualization_prompts_v1_1_0.md) | AI image generation prompts for all visuals |
| [semantic_layer_project_guidelines_v1_0_0.md](semantic_layer_project_guidelines_v1_0_0.md) | Project structure and conventions |
| [snowflake_style_guide_2026_v1_0_0.md](snowflake_style_guide_2026_v1_0_0.md) | Snowflake brand colors and styling |
| [author_profile_roger_fried.md](author_profile_roger_fried.md) | Author bio and background |

## Images

All visualization assets are in the [`images/`](images/) folder, organized by category:

| Prefix | Category | Examples |
|--------|----------|----------|
| `01-07` | **Article visuals** | Hero, iceberg, failure modes, partnership |
| `08-14` | **Diagrams** | Semantic model, metadata sources, flow |
| `15-23` | **Conceptual visualizations** | AI vs warehouse, benchmark chart, ecosystem |
| `24-27` | **Pillar icons** | Entities, relationships, measures, dimensions |
| `28-35` | **Tempting shortcuts & costs** | Schema-only, speed, trust erosion |
| `36-42` | **Metadata & state-of-art** | Query history, BI models, documentation |
| `43-47` | **Library icons** | Warehouse, catalog, semantic layer |
| `48-52` | **Logos & conclusion** | Snowflake logos, conclusion slide |

## Key Concepts

The article covers:

1. **The Knowledge Iceberg** — Why schemas are only 10% of what LLMs need
2. **Three Failure Modes** — Hallucinated joins, aggregation ambiguity, semantic mismatch
3. **Three-Tier Accuracy Progression** — Raw schema (~16%) → Semantic context (~54%) → Full semantic layer + VQR (90%+)
4. **Semantic Layer vs Semantic Model** — The menu analogy
5. **Next-Generation Semantic Layer** — Custom instructions, verified queries, synonyms
6. **Human-AI Partnership** — Why domain experts remain irreplaceable

## Author

**Roger Fried** — Solution Architect, Public Sector at Snowflake

*The opinions expressed in this article are the author's own and do not represent official positions of Snowflake.*

## License

Content is provided for educational purposes. Please attribute if sharing.

# Semantic Layer Foundations - Project Guidelines

**Version:** 1.7.0  
**Project:** Semantic Layer Article & Presentation  
**Last Updated:** January 31, 2026  
**Status:** Article Published / Presentation Paused

> **Note:** Filename (`_v1_0_0.md`) reflects initial version. See Version History for content evolution.

---

## Project Status

| Artifact | Current Version | Status |
|----------|-----------------|--------|
| **Article HTML** | v1.0.0 | Complete - Healthcare theme |
| **Article Markdown** | v1.0.0 | Medium.com optimized version |
| Presentation HTML | v2.3.0 | Complete (26 slides: 23 main + 3 appendix) |
| Visualization Prompts | v1.1.0 | Enhanced with healthcare theme |
| Generated Images | 55 total | Complete - renamed with numbered convention |
| Style Guide | v1.0.0 | Complete |
| Author Profile | v1.0.0 | Complete |
| Project Guidelines | v1.7.0 | Current document |

### GitHub Repository
**URL:** https://github.com/sfc-gh-rfried/Sematic_Layer_article

**Rendering options:**
- GitHub Pages: `https://sfc-gh-rfried.github.io/Sematic_Layer_article/semantic_layer_article_v1_0_0.html`
- HTMLPreview: `https://htmlpreview.github.io/?https://github.com/sfc-gh-rfried/Sematic_Layer_article/blob/main/semantic_layer_article_v1_0_0.html`

### Recent Changes (v1.7.0 - Article Publication)
- Created `semantic_layer_article_v1_0_0.html` - Full article with Medium-inspired styling
- Created `semantic_layer_article_medium_v1_0_0.md` - Medium.com publishing version with notes
- Applied healthcare/medical theme throughout (encounters, patients, claims, readmission rates)
- Renamed all 55 images to numbered convention: `{NN}_{category}_{description}.{ext}`
- Updated visualization prompts for healthcare context (layer_vs_model, entities, portfolio icons)
- Created `author_profile_roger_fried.md` with full LinkedIn-based profile
- Created `README.md` for GitHub repository
- Published to GitHub: https://github.com/sfc-gh-rfried/Sematic_Layer_article
- Created LinkedIn announcement post

### Previous Changes (v2.3.0 - Presentation)
- Added `what-is-metadata` slide (defines metadata vs data vs logs)
- Added `data-layers` slide (Physical/Logical/Semantic abstraction stack)
- Added `catalog-vs-layer` and `catalog-synergy` slides (Data Catalog distinction)
- Added `dd-ontology` appendix slide (Ontology vs Semantic Layer)
- Added `dd-glossary-1` and `dd-glossary-2` appendix slides (18 key terms)
- Removed excluded terminology: Vector Database, Headless Architecture, Neural-Symbolic, Universal Semantic Layer, Data Virtualisation from presentation and glossary
- Streamlined glossary to 18 essential terms across 6 categories

### Remaining Work (When Resumed)
- Enable GitHub Pages for permanent article hosting
- Regenerate healthcare-themed images (pending): `24_icon_pillar_entities.jpg`, `42_icon_sota_portfolio.jpg`
- Submit article to Medium publication (Towards Data Science or similar)
- Generate remaining presentation images using prompts from `semantic_layer_visualization_prompts_v1_1_0.md`
- Review prompts file for excluded terminology and update if needed
- Final review and polish

---

## Purpose

This document serves as a touchstone for decision-making throughout the project. Reference these guidelines when creating content, designing visuals, or making editorial choices.

---

## The Central Question

> **"Given that LLMs are now so powerful, why are we investing in developing semantic layers? Why don't we just point the LLMs at a data warehouse and let them figure everything out?"**

This is the question the presentation answers. Every slide should contribute to building a compelling, evidence-based response.

---

## The Answer (Thesis)

**The semantic layer is the necessary bridge between probabilistic AI and deterministic business data.**

It acts as a **translation engine** that converts statistical probability (AI) into governed truth (Data).

### Core Arguments

1. **LLMs need curated context** - Raw schema metadata is insufficient; LLMs excel at syntax but struggle with business semantics.

2. **New metadata sources help but aren't enough** - Query histories, BI models, and documentation capture what people DID, not what they SHOULD do.

3. **Human expertise remains irreplaceable** - Domain knowledge, business rules, and organizational context cannot be fully automated.

4. **The optimal model is Human-AI partnership** - This relationship is bidirectional (see next section for details).

5. **Semantics is now AI infrastructure** - What was once a BI convenience is now a must-have context window for autonomous agents.

---

## Target Audience

Understanding our audience helps frame *why* the bidirectional relationship matters.

### Primary Audience
- **Data & Analytics Leaders** (CDOs, VPs of Data, Analytics Directors)
- **Enterprise Architects** making technology investment decisions
- **Technical Decision Makers** evaluating AI/ML strategies

### Audience Characteristics
- Familiar with data warehousing concepts
- Aware of LLM capabilities and limitations
- Concerned about AI governance and reliability
- Making budget/resource allocation decisions

### Audience Questions
- "Should we invest in semantic layer tooling?"
- "How do we make our data AI-ready?"
- "What's the role of our domain experts in an AI world?"
- "Is this just vendor hype or a real architectural requirement?"

---

## The Bidirectional Relationship

The presentation explores two complementary themes that frame the symbiotic relationship between LLMs and semantic layers. These themes directly address our audience's questions about ROI and strategic value.

### Theme A: LLMs Help Build the Semantic Layer

LLMs accelerate semantic layer development by:
- **Automated schema mapping** - Transforming cryptic table names (e.g., `TRX_001_A`) into business terms (`Global_Sales`)
- **YAML/SML generation** - Drafting and debugging semantic modeling language definitions
- **Documentation synthesis** - Extracting tribal knowledge from wikis, Slack, and historical documentation
- **Metric suggestion** - Proposing initial definitions based on schema patterns and query history

**Key slides:** `domain-experts`, `partnership`, `snowflake-example`

### Theme B: Semantic Layers Support LLMs

The semantic layer grounds LLMs and prevents failures by:
- **Hallucination prevention** - Pre-defined metrics replace guessing; system uses known definitions
- **Contextual guardrails** - Business rules and required filters are embedded (e.g., "Revenue must filter by Order Status = Completed")
- **Governance enforcement** - Security (RBAC/ABAC), audit trails, and version control at query time
- **Fail fast behavior** - System refuses to answer rather than fabricating data when definitions don't exist

**Key slides:** `reality`, `iceberg`, `answer`, `dd-mcp`

---

## Narrative Structure

*Theme annotations: [A] = LLMs help build semantic layer | [B] = Semantic layer supports LLMs*

### Prologue: Vocabulary Foundation
**Slides:** `title`, `what-is-semantic-layer`, `what-is-semantic-model`, `data-layers`, `vocabulary`, `semantic-drift`, `catalog-vs-layer`, `catalog-synergy`

Establish terminology before the main argument. Define semantic layer, semantic model, and the data abstraction stack (Physical/Logical/Semantic layers). Clarify overlapping vocabulary. Warn about "semantic drift" across organizations. Clarify the difference between Data Catalogs and Semantic Layers and how they work together.

### Act 1: The Question
**Slides:** `question`, `tempting`

Pose the provocative question and acknowledge the tempting argument that LLMs should "just figure it out."

### Act 2: The Reality **[B]**
**Slides:** `reality`, `iceberg`, `with-without`, `evidence`, `cost`

Present evidence that the naive approach fails. Use benchmarks, failure modes, and the "knowledge iceberg" metaphor. *Demonstrates why LLMs need semantic layer support.*

### Act 3: The Context **[A] [B]**
**Slides:** `what-is-metadata`, `new-metadata`, `domain-experts`

Define metadata (vs data vs logs), explain what context LLMs actually need, what new metadata sources are available, and why human expertise remains critical. *Shows both how LLMs can help gather context [A] and what context they need [B].*

### Act 4: The Partnership **[A]**
**Slides:** `partnership`

Present the Human-AI partnership model as the optimal approach. *Primary coverage of how LLMs accelerate semantic layer development.*

### Act 5: The Answer **[A] [B]**
**Slides:** `answer`, `state-of-art`, `snowflake-example`, `takeaways`

Deliver the conclusion: semantic layers are AI infrastructure, not just BI features. Snowflake example shows both themes in practice. Provide key takeaways. *Synthesizes both themes.*

### Appendix
**Slides:** `dd-ontology`, `dd-glossary-1`, `dd-glossary-2`

Reference material for deeper understanding:
- **Ontology vs. Semantic Layer** - Clarifies the philosophical vs. practical distinction
- **Glossary (2 slides)** - 18 key terms organized by category: Data Architecture Layers, Semantic Model Components, Metadata & Cataloging, Governance Challenges, Design & Modeling, AI & Knowledge, Protocols & Standards

> **Note:** Technical deep-dive slides on API, Headless Architecture, and MCP Protocol were removed in v2.2.0 to streamline the presentation.

---

## Key Metaphors & Analogies

Use these consistently throughout the presentation:

| Metaphor | Concept | Usage |
|----------|---------|-------|
| **Restaurant Menu** | Semantic Layer hides kitchen complexity, shows business-friendly options | `what-is-semantic-layer` - defining semantic layer |
| **Library Index** | Semantic Model is the categorization system and definitions | `what-is-semantic-model` - defining semantic model |
| **Semantic Drift** | Same concept, different labels across organizations | `semantic-drift` - vocabulary warning |
| **Knowledge Iceberg** | Visible schema (~10%) vs. hidden business knowledge (~90%) | `iceberg` - why raw metadata isn't enough |
| **Menu vs. Guessing** | Semantic layer as structured menu vs. LLM guessing from ingredients | `with-without` - what semantic layers provide |
| **USB-C for AI** | MCP as universal connector standard | `dd-mcp` - technical architecture |
| **Bridge** | Semantic layer as *architecture* connecting two worlds (structural) | `answer` - what it IS |
| **Translation Engine** | Semantic layer as *active process* converting probability to truth (functional) | `answer`, `takeaways` - what it DOES |
| **Building Floors** | Data abstraction stack as floors (Physical=basement, Logical=wiring, Semantic=living space) | `data-layers` - layered architecture |
| **Library System** | Catalog=card index, Semantic Layer=librarian who explains books | `catalog-vs-layer` - catalog distinction |

---

## Evidence & Citations

### Primary Research Citation
> Sequeda, J.F., Allemang, D., & Jacob, B. (2023). "A Benchmark to Understand the Role of Knowledge Graphs on Large Language Model's Accuracy for Question Answering on Enterprise SQL Databases." arXiv:2311.07509

**Key Findings:**
- GPT-4 zero-shot on enterprise SQL: **16.7%** accuracy
- With Knowledge Graph/semantic layer: **54.2%** accuracy (3x improvement)
- High schema complexity without semantic context: **0%** accuracy

### Benchmark References
- **BIRD-SQL**: Complex enterprise queries
- **Spider**: Standard Text-to-SQL benchmark
- **NLQ Benchmark**: Enterprise natural language queries

### Always cite sources for statistical claims.

---

## Snowflake Integration Guidelines

### DO:
- Use Snowflake as ONE example illustrating industry-wide principles
- Frame as "reflects the state of the art" not "is the best"
- Focus on the architectural balance it demonstrates
- Connect features back to big-picture principles

### DON'T:
- List product features without connecting to principles
- Compare to competitors
- Use sales language ("industry-leading," "only solution," etc.)
- Spend more than 1-2 slides on Snowflake specifics

### Snowflake Concepts to Reference
- **Cortex Analyst**: Natural language to SQL with semantic context
- **Semantic Views**: Declarative semantic model definition
- **Verified Query Repository (VQR)**: Human-validated query patterns
- **Cortex Agent**: Multi-step reasoning orchestration

---

## Presentation Style

### Format
- **Aspect Ratio:** Horizontal (16:9 widescreen)
- **Output:** HTML with embedded CSS (portable, version-controlled)
- **Duration:** ~1 hour for main content, appendix optional

### Visual Design
- Follow **Snowflake 2026 Brand Guidelines** (see `snowflake_style_guide_2026_v1_0_0.md`)
- Clean, "airy" layouts with generous white space
- Line-art icons, geometric shapes
- Data visualizations in brand colors

### Content Density
- **Titles:** Short, impactful
- **Bullet Points:** 3-5 per slide maximum
- **Tables:** 2-4 columns
- **Visualizations:** 0-1 per slide
- **Text:** Prefer short paragraphs over nested bullets

### Tone
- **Professional but accessible** - avoid unnecessary jargon
- **Evidence-based** - cite sources for claims
- **Balanced** - acknowledge complexity, avoid oversimplification
- **Actionable** - connect concepts to decisions

---

## Decision-Making Principles

When making content or design decisions, ask:

### 1. Does it answer the central question?
Every element should contribute to answering "why semantic layers matter in the age of LLMs."

### 2. Does it serve the audience?
Prioritize what helps decision-makers understand trade-offs and make informed choices.

### 3. Is it evidence-based?
Prefer cited research and benchmarks over assertions. Acknowledge limitations.

### 4. Does it maintain balance?
Avoid sales language. Present Snowflake as an example, not the only solution.

### 5. Is it visually clear?
Favor simplicity. If a visualization needs extensive explanation, simplify it.

### 6. Does it follow brand guidelines?
Consistency builds credibility. Follow the style guide.

---

## Content Prioritization

When trimming or expanding content:

### Must Include (Core Message)
- **Vocabulary foundation** (what is a semantic layer/model, terminology clarification)
- **Bidirectional LLM relationship:**
  - Theme A: How LLMs help build semantic layers (automation, acceleration)
  - Theme B: How semantic layers support LLMs (grounding, governance, guardrails)
- The central question and answer
- Key failure modes of naive LLM approach
- Benchmark evidence
- Human-AI partnership model
- Key takeaways

### Should Include (Supporting Arguments)
- Knowledge iceberg metaphor
- New metadata sources
- Domain expert irreplaceability
- Semantic hallucination warning
- Semantic drift warning

### Nice to Have (Depth)
- Technical architecture details
- MCP protocol explanation
- Snowflake-specific features
- Historical evolution of semantic layers

### Cut First (If Time-Constrained)
- Appendix slides (offer as follow-up)
- Detailed technical specifications
- Multiple examples of same concept

---

## File Structure

```
Semantic_Layer_Foundations/
├── README.md                                   # GitHub repo overview
├── semantic_layer_article_v1_0_0.html          # Main article (healthcare theme)
├── semantic_layer_article_medium_v1_0_0.md     # Medium.com version with publishing notes
├── author_profile_roger_fried.md               # Author bio from LinkedIn
├── semantic_layer_definitions_v1_0_0.md        # Core terminology and definitions
├── semantic_layer_project_guidelines_v1_0_0.md # This file (v1.7.0 content)
├── semantic_layer_visualization_prompts_v1_1_0.md # Image generation prompts (healthcare)
├── snowflake_style_guide_2026_v1_0_0.md        # Brand guidelines
├── AGENTS.md                                   # Cortex Code project config
├── .gitignore                                  # Git ignore rules
└── images/                                     # 55 visualization assets
    ├── 01-07_*                                 # Article visuals (hero, iceberg, etc.)
    ├── 08-14_diagram_*                         # Diagrams
    ├── 15-23_viz_*                             # Conceptual visualizations
    ├── 24-27_icon_pillar_*                     # Pillar icons
    ├── 28-35_icon_*                            # Tempting shortcuts & costs
    ├── 36-42_icon_*                            # Metadata & state-of-art
    ├── 43-47_icon_*                            # Library icons
    └── 48-52_logo_*                            # Logos & conclusion
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | Jan 2026 | Initial guidelines document |
| 1.1.0 | Jan 2026 | Added Vocabulary Foundation section to narrative structure; added new metaphors (Restaurant Menu, Library Index, Semantic Drift) |
| 1.2.0 | Jan 2026 | Added "The Bidirectional Relationship" section documenting Theme A (LLMs build semantic layer) and Theme B (semantic layer supports LLMs); added theme annotations to narrative structure; added Translation Engine metaphor |
| 1.3.0 | Jan 2026 | Flow improvements: reordered sections (Target Audience before Bidirectional); consolidated thesis to reduce redundancy; differentiated Bridge vs Translation Engine metaphors; updated slide references to use IDs; added bidirectional theme check to checklist |
| 1.4.0 | Jan 2026 | Project status update: presentation now at v2.2.0 (appendix removed); visualization prompts enhanced to v1.1.0 (30 individual images, richer descriptions); updated file structure; 18 of 30 images generated and integrated |
| 1.5.0 | Jan 2026 | Added two new slides: `catalog-vs-layer` (Data Catalog vs Semantic Layer comparison) and `catalog-synergy` (How They Work Together with library analogy); presentation now v2.3.0 |
| 1.6.0 | Jan 2026 | Project close-out update: Added `what-is-metadata`, `data-layers`, `dd-ontology`, `dd-glossary-1`, `dd-glossary-2` slides (26 total); removed excluded terminology (Vector Database, Headless Architecture, Neural-Symbolic, Universal Semantic Layer, Data Virtualisation); streamlined glossary to 18 terms; 22 images generated |
| 1.7.0 | Jan 31, 2026 | Article publication: Created HTML article with healthcare theme; Medium-optimized markdown version; renamed 55 images to numbered convention; created author profile; published to GitHub repo; created LinkedIn announcement |

---

## Excluded Terminology

The following terms were intentionally excluded to keep the presentation focused:

**Removed from entire presentation:**
- Vector Database
- Headless Architecture
- Neural-Symbolic (replaced with "hybrid AI + rules architecture")
- Universal Semantic Layer
- Data Virtualisation

**Removed from glossary only:**
- Data Quality
- Observability
- Data Lineage
- Data Pipeline

These terms, while valid, were deemed either too technical, too tangential, or potentially confusing for the target audience.

---

## Quick Reference Checklist

Before finalizing any content, verify:

- [ ] Addresses the central question
- [ ] Supports one of the five core arguments
- [ ] Covers relevant bidirectional theme: [A] LLMs build semantic layer, [B] semantic layer supports LLMs, or both
- [ ] Has appropriate evidence/citation if making claims
- [ ] Follows Snowflake brand guidelines
- [ ] Serves the target audience's decision-making needs
- [ ] Maintains balanced, non-sales tone
- [ ] Fits within time/space constraints

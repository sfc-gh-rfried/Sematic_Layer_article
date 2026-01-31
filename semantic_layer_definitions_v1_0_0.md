# Semantic Layer Terminology - Definitions and Analogies

**Version:** 1.0.0  
**Purpose:** Source of truth for consistent terminology across all semantic layer documentation  
**Last Updated:** January 2026

---

## Core Concepts

| Term | What It Is | Menu Analogy |
|------|------------|--------------|
| **Semantic Model** | Business logic for one domain | A menu (breakfast, lunch, drinks) |
| **Semantic Layer** | All models + their infrastructure | The restaurant's complete menu system |

**Start with the Semantic Model** — it's the more intuitive concept. A semantic model is like a menu: it defines what you can "order" from a specific business domain.

**The Semantic Layer** is the complete collection of semantic models plus the infrastructure that stores and serves them. If semantic models are menus, the semantic layer is the restaurant's entire menu system—all the menus organized together, kept consistent, and made available to everyone who needs them.

---

## The Evolution: BI Era to AI Era

The semantic layer is not a static concept—it's **evolving** due to the demands and capabilities of modern LLMs.

| Era | Purpose | Primary Users | Elements Required |
|-----|---------|---------------|-------------------|
| **BI Era (2000s-2010s)** | Support static dashboards & reports | BI developers | Fewer: dimensions, measures, joins, filters |
| **AI/LLM Era (2020s+)** | Empower dynamic natural language queries | End-users directly | More: + Custom Instructions, VQR, Synonyms, Sample Values, Document Search |

### Why the Evolution Happened

**BI tools followed pre-defined paths:**
- Dashboards had fixed queries built by developers who knew the schema
- Users consumed pre-built reports; they didn't ask arbitrary questions
- Fewer elements needed because the query paths were constrained

**LLMs face unconstrained queries:**
- End-users ask questions in natural language with ambiguity and synonyms
- No pre-defined paths—AI must generate queries on the fly
- More elements needed to guide AI through the ambiguity that BI tools never faced

### New AI-Native Elements

These elements didn't exist in traditional BI semantic layers:

| Element | Why LLMs Need It |
|---------|-----------------|
| **Custom Instructions** | Human-to-LLM guidance for edge cases and business rules |
| **Verified Query Repository** | Pre-approved SQL for complex patterns (retrieval > generation) |
| **Synonyms** | Map user vocabulary to schema objects |
| **Sample Values** | Show AI what valid filter values look like |
| **Document Search** | Retrieve context from unstructured docs |

---

## Core Terms

### Semantic Model

**Definition:** The business logic and definitions for a specific domain. Defines what you can "ask" or "order" from that domain—the metrics, dimensions, and relationships that make sense together.

**Analogy:** A menu at a restaurant. Just like a breakfast menu defines what morning items you can order (eggs, pancakes, coffee), a Sales semantic model defines what Sales questions you can ask (revenue, quotas, pipeline).

**Domain examples:**
- **Breakfast menu** → Sales semantic model (revenue, quotas, pipeline)
- **Lunch menu** → Marketing semantic model (campaigns, leads, conversions)
- **Dinner menu** → Customer Success semantic model (churn, NPS, health)

**Key properties:**
- Domain-specific (one model per business area)
- Contains entities, relationships, measures, and dimensions
- Multiple models coexist within one layer
- Vendor-agnostic concept (implementation varies by platform)

---

### Semantic Layer

**Definition:** The complete collection of semantic models plus the infrastructure that stores and serves them. The system that makes all models accessible to consumers.

**Analogy:** The restaurant's complete menu system—all the menus (breakfast, lunch, dinner, drinks, happy hour, holiday specials) organized together, kept consistent, and made available to everyone who needs them.

**Key properties:**
- Contains multiple semantic models
- Provides storage and serving infrastructure
- Single point of access for all consumers (humans, BI tools, AI)
- Ensures consistency across all models

---

## The Menu Analogy - Complete Mapping

| Concept | Menu Analogy | Data World |
|---------|-------------|------------|
| Semantic Model | A menu (breakfast, lunch, drinks) | Domain-specific business logic |
| Semantic Layer | The restaurant's complete menu system | All models + infrastructure |
| Entities | Menu categories (Appetizers, Entrees) | Business objects (Customers, Orders) |
| Measures | Dish prices, calorie counts | Calculations (Revenue, Count) |
| Dimensions | Dietary tags (vegetarian, GF) | Attributes (Region, Category) |
| Custom Instructions | Server's expertise ("chef recommends...") | Human-to-LLM rules |
| Verified Queries | "The usual" for regulars | Pre-approved SQL patterns |

---

## Vendor-Specific Terms

### Semantic View (Snowflake Cortex Analyst)

**Definition:** The specific YAML file artifact that implements a semantic model in Snowflake's Cortex Analyst. 

**Note:** This term is introduced when discussing Snowflake's implementation specifically. It represents the concrete file that contains the semantic model definition.

**Examples:** 
- `sales_semantic_view.yaml` (implements the Sales semantic model)
- `marketing_semantic_view.yaml` (implements the Marketing semantic model)

Other vendors may use different terms for their implementation artifacts (e.g., LookML files in Looker, semantic models in Power BI).

---

## Why This Distinction Matters

### Semantic Model vs Semantic View

- You might revise the printed menu (view) without changing what the breakfast menu conceptually should contain (model)
- Multiple versions of a view can implement the same model concept
- The model is vendor-agnostic; the view is Snowflake-specific

**Example:**
- **Model:** "The Sales domain needs revenue, pipeline, and quota metrics"
- **View v1.0:** Implements with basic revenue calculation
- **View v1.1:** Adds new quota attainment metric (same model concept, new version)
- **View v2.0:** Major restructure of how revenue is calculated (model evolved)

---

## What NOT to Say

| Wrong | Why | Say Instead |
|-------|-----|-------------|
| "The semantic layer is like a restaurant" | Too broad—the layer is the menu system, not the whole restaurant | "The semantic layer is the collection of all semantic models" |
| "You have one semantic model" | Organizations have multiple, one per domain | "You have multiple semantic models" |
| "A semantic model is like a restaurant" | The model is a menu, not the restaurant | "A semantic model is like a menu" |

---

## Quick Reference

```
Semantic Layer (the complete menu system)
├── Sales Semantic Model (the Sales menu: revenue, quotas, pipeline)
├── Marketing Semantic Model (the Marketing menu: campaigns, leads, conversions)
├── Customer Success Semantic Model (the CS menu: churn, NPS, health)
└── [Additional domain models...]

In Snowflake Cortex Analyst, each model is implemented as a semantic view (.yaml file)
```

---

## Usage Guidelines

When writing documentation or discussing semantic concepts:

1. **Lead with the semantic model** — it's the more intuitive concept (like a menu)
2. **Use the analogy consistently:** Model = menu, Layer = complete menu system
3. **Introduce semantic view only when discussing Snowflake** — it's a vendor-specific term
3. **Reference this document:** When terminology questions arise, defer to these definitions
4. **Update centrally:** If terminology needs to evolve, update this document first, then propagate

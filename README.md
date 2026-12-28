# falconbi · articles

Open, vendor-agnostic notes on enterprise planning, EPM and FP&A — written to make the choices legible to the people who sign off on them, not just the people who build them.

Published via GitHub Pages: **https://falconbi.github.io/articles/**

## Articles

### Kārearea
- **[Kārearea Executive Summary — Draft](https://falconbi.github.io/articles/karearea/summary.html)** — executive overview of Kārearea: readable model files, sample models and apps, governed approvals, the self-hosted stack, web interface and optional spreadsheet add-ins.
- **[Building with AI in Kārearea](https://falconbi.github.io/articles/karearea/building-with-ai.html)** — how an AI assistant builds or changes a model through MCP: a plain brief, isolated Git change set, automatic checks and human review before anything goes live.
- **[Inside a Kārearea model — Draft](https://falconbi.github.io/articles/karearea/files.html)** — what a model folder contains, what “based on readable files” means, and how the files become a DAG, the Model map and a quick read of a model.
- **[Why Kārearea uses both SQLite and DuckDB](https://falconbi.github.io/articles/karearea/duckdb-sqlite.html)** — the record of planning decisions in SQLite, the calculation engine in DuckDB, how they stay consistent, the publication model and measured results.
- **[Lenses in Kārearea — and the groundwork from TM1_IDE](https://falconbi.github.io/articles/karearea/lenses.html)** — what Lenses are, how the sandbox, bridge, kit and patterns work, and what was reused and adapted from TM1_IDE.

### Cost Apportionment & Reciprocal Allocation
- **[Reciprocal apportionment — when cost flows both ways](https://falconbi.github.io/articles/reciprocal-apportionment.html)** — deep dive into mutual service departments, the three allocation methods (direct / step-down / reciprocal), Leontief origins, worked example, and how modern planning systems handle the circular problem.
- **[Cost apportionment, explained — executive briefing](https://falconbi.github.io/articles/cost-apportionment-executive.html)** — what each service really costs. Five-stage overview, assurance mechanisms, and why the numbers can be trusted — framed for decision-makers.
- **[Cost Apportionment in Pigment — a five-stage engine](https://falconbi.github.io/articles/cost-apportionment.html)** — full technical reference: dimension model, transaction lists, five-stage chain (including reciprocal settlements), control layer, boards, and data flow in Pigment.
- **[Activity Based Cost Apportionment in TM1](https://falconbi.github.io/articles/tm1-apportionment/)** — full TM1 implementation: 10-cube data model, five-stage chain (TM1 rules + Python reciprocal iteration), VAL validation gate, and RC reconciliation checks.

### Architecture
- **[One Big Server? Rethinking TM1 architecture](https://falconbi.github.io/articles/tm1-server-per-module/)** — a discussion, not a recommendation: one TM1 server per module, linked by simple contracts. Why TM1 has been one server, what v12 and AI change, how it could work, and the pros and cons. With diagrams.

### Deployment
- **[Shipping a TM1 change: change sets, releases and drift](https://falconbi.github.io/articles/shipping-tm1-changes/)** — the operating model: personal change sets, one release at a time, the catch-up exception, what goes into a release, the deployment wizard, and drift. With diagrams.
- **[When PROD drifts: baselines, reseed and recovery](https://falconbi.github.io/articles/deploy-drift-recovery/)** — what drift means, why reseed does not clear it, how baselines differ from the last received version, and the two ways to recover.
- **[Deploying Lenses: a separate path from Git](https://falconbi.github.io/articles/deploying-lenses/)** — why Lenses are a separate deploy path, how compare uses content fingerprints, what blocks a deploy, and how approval, checking and history work.

### Financial Consolidation
- **[Financial Consolidation Hierarchy Design in TM1](https://falconbi.github.io/articles/consolidation-hierarchy-design/)** — design notes covering consolidation dimension structure, ownership hierarchies, minority interest, intercompany eliminations, and the translation stage in Planning Analytics.

### Cash Flow
- **[Forecast Cash Flow & Balance Sheet — Design](https://falconbi.github.io/articles/cash-flow-direct-method/)** — a posting-engine approach for integrated direct-method cash flow and balance sheet forecasting. Platform-agnostic design with TM1 implementation notes.
- **[Does Pigment meet the design?](https://falconbi.github.io/articles/pigment-meets-CF-design.html)** — maps the posting-engine brief requirement-by-requirement against what a Pigment build delivers. Verdict, engine pipeline diagram, account routing architecture, 80/20 complexity profile, and where discovery effort dominates.

### Pigment Patterns & Hierarchy Design
- **[IF() Dimensional Scope Contamination — Case Study](https://falconbi.github.io/articles/pigment-if-scope.html)** — a 13-branch IF formula silently inflated reconciliation totals by exactly 12×. How eager evaluation, dimension alignment, and default aggregation combine to produce a silent multiplier.
- **[Ragged Hierarchies — Concepts & Patterns](https://falconbi.github.io/articles/Hierarchy%20Patterns/00_ragged_hierarchies_concepts.html)** — what ragged hierarchies are, why they break standard consolidation logic, and the three principal patterns for handling them in Pigment.
- **[Balanced Hierarchy Pattern](https://falconbi.github.io/articles/Hierarchy%20Patterns/balanced_hierarchy_pattern.html)** — design pattern for equal-depth hierarchies with predictable roll-up behaviour and clean formula paths.
- **[Lean Hierarchy Pattern](https://falconbi.github.io/articles/Hierarchy%20Patterns/lean_hierarchy_pattern.html)** — a leaner approach that preserves correct aggregation while reducing dimension maintenance cost.
- **[COA Leaf-Gate Correction](https://falconbi.github.io/articles/Hierarchy%20Patterns/COA_Leaf_Gate_Correction.html)** — isolating and correcting double-count errors at the chart-of-accounts leaf level.
- **[Self-referencing COA to tiered reporting dimensions](https://falconbi.github.io/articles/Hierarchy%20Patterns/coa-to-reporting-tiers.html)** — full implementation pattern for converting a flat, self-referencing chart of accounts into standalone reporting-level dimensions: frame model, leaf detection, composite mapping, and a validation net — for tools without native ragged consolidation.

### Platform Selection
- **[IBM Planning Analytics vs Pigment — Weighted Decision Scorecard](https://falconbi.github.io/articles/planning-platform-scorecard.html)** — an interactive scorecard for the AI-era planning-platform choice. Adjust the weights, or switch lens, and watch the winner change.
- **[Two kinds of governance](https://falconbi.github.io/articles/two-governances-combined.html)** — the trade-off every EPM platform makes against itself. Control governs form; proximity governs meaning — and the gate between them is the pivot, not a feature. Walks through the grid, the sweet spot, and why the open API is the only mechanism that lets you close the gap.
- **[Pigment and TM1: matching the engine to the work](https://falconbi.github.io/articles/pigment-vs-tm1-plain.html)** — a plain-language comparison of the two calculation engines. How each scales, how each handles calculations that depend on their own result, and an interactive cost-of-change matrix covering hierarchy reshaping, logic change, scale, sharing, and circular calculations.

## About

Part of [falconbi](https://falconbi.github.io) — independent EPM/FP&A methodology, published in the open.

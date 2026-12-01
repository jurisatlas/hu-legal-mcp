---
name: hu-legal-mcp-skill
description: Official Hungary (HU) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.1
author: JurisAtlas
license: MIT
---

# Hungary Legal Research & Multi-Tier Case Law Skill (`hu-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Hungary (HU)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `ECLI:HU:KURI:2024:100 or 2013. évi V. törvény`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** 113 Járásbíróságok (District Courts across Hungary)
   - **Tier 2 — Regional & Appellate Courts (Törvényszékek & Ítélőtáblák):** 20 Törvényszékek (Regional Courts) & 5 Ítélőtáblák (Regional Courts of Appeal: Budapest, Debrecen, Győr, Pécs, Szeged)
   - **Tier 3 — Supreme & Constitutional:** Kúria (Supreme Court of Hungary) & Alkotmánybíróság (Constitutional Court)
   - **Primary Tiered Database:** Bírósági Határozatok Gyűjteménye BHGY (eakta.birosag.hu — Járásbíróságok, Törvényszékek, Ítélőtáblák & Kúria) (`https://eakta.birosag.hu/anonimizalt-hatarozatok`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.

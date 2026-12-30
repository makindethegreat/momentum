# Vevnit Growth Intelligence

A continuously refreshable research and editorial intelligence application for Vevnit, following the lightweight PWA and GitHub Pages deployment pattern used by Momentum.

## Product goal

Monitor changes across SEO, AEO, GEO, B2B SaaS content marketing, GTM engineering, positioning, organic growth, marketing research and case studies. Convert verified source material into practical strategic implications and defensible editorial opportunities.

This is not a generic news feed. It must distinguish original evidence from interpretation and avoid inventing an angle where none is supported.

## Proposed architecture

- **Frontend:** static, mobile-first PWA served by GitHub Pages.
- **Research runner:** Python invoked by GitHub Actions on a two-day schedule and via workflow dispatch.
- **Ingestion:** RSS/Atom adapters first, followed by official APIs or configured search-provider APIs.
- **Storage:** structured JSON artefacts in the repository for the initial release; database migration can follow when needed.
- **Deduplication:** canonical URL and content fingerprint.
- **Notion:** sync qualified evidence into the existing Vevnit Research Evidence Log and promote editorial opportunities into the existing Content CRM. Notion integration credentials must be provisioned as Actions secrets.
- **Refresh state:** last successful run, sources checked, records added, errors and coverage notes.
- **No browser secrets:** provider keys and Notion tokens must never be placed in static frontend code.

## Research areas

1. SEO and search systems.
2. Answer Engine Optimisation (AEO) and AI answer systems.
3. Generative Engine Optimisation (GEO).
4. B2B SaaS content marketing.
5. GTM engineering and organic acquisition.
6. Brand positioning and product marketing.
7. Marketing research, benchmarks and case studies.
8. Content distribution and audience development.

## Editorial scoring

Weight candidates using:
- Relevance to Vevnit: 30%.
- Novelty: 25%.
- Evidence strength: 20%.
- Strategic implication: 15%.
- Editorial potential: 10%.

A score must never override weak evidence.

## Story schema

Each story should retain:
- id, headline, source_name, source_url, canonical_url
- published_at, event_date (when distinct), discovered_at, last_verified_at
- primary_category, secondary_categories
- summary, confirmed_facts, evidence_status, evidence_strength, limitations
- methodology, sample_size, population, fieldwork_period, sponsor (when relevant)
- vevnit_relevance, strategic_implication
- linkedin_angle, angle_confidence, suggested_treatment
- editorial_score, priority, tags, duplicate_of
- archived_in_notion, notion_page_url

## Briefing structure

Each deep briefing contains:
1. Opening signal and pattern.
2. Five to ten meaningful developments where available; fewer is acceptable.
3. Original source and publication date.
4. Factual summary and evidence limitations.
5. Why it matters to Vevnit.
6. Differentiated LinkedIn angle or explicit statement that no defensible angle is apparent.
7. Three actionable implications and content opportunities.
8. Coverage notes and important unknowns.

## Development stages

### Foundation
- Static dashboard, navigation and responsive layout.
- Configurable source registry and source taxonomy.
- RSS/Atom ingestion, URL canonicalisation and deduplication.
- Briefing/story JSON archive.
- GitHub Actions schedule and manual refresh.
- Run status and honest coverage/error reporting.

### Intelligence
- Research-provider adapter for search and deeper verification.
- Fact extraction, evidence assessment and weighted prioritisation.
- Briefing synthesis.
- Human review and editorial promotion controls.

### Integrations
- Notion API integration using GitHub Actions secrets.
- Existing Research Evidence Log and Content CRM mapping.
- Optional external storage/database if repository JSON is no longer sufficient.

## Constraints

RSS ingestion is not equivalent to comprehensive web crawling. Public LinkedIn access is limited; private communities and authenticated posts must not be represented as monitored. Source failures, paywalls, stale feeds and missing APIs must be visible in run reports. AI-generated summaries require source links and evidence labels.

## Deployment

Use GitHub Pages with the GitHub Actions deployment workflow. Run the ingestion workflow manually for testing and on a two-day schedule once configured. See the repository workflow and config files for implementation details.

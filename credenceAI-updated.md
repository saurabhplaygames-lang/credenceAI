  # CredenceAI — Free-First Open-Source Search Intelligence Platform with Agentic AI Layer

CredenceAI is a free-first, open-source, AI-assisted search intelligence platform that turns messy public web, news, research, archive, and entity data into verified, deduplicated, source-traceable, searchable intelligence.

---

## 1. Final Project Vision

This project will build a **free-first, open-source, AI-assisted search intelligence platform**.

The platform will collect search results, enrich them with open datasets, crawl approved sources, extract structured information, resolve entities, remove duplicates, score quality, index validated content, and continuously test whether each architectural improvement actually improves performance.

The system will be designed to work entirely with open-source and free components by default. Paid SERP APIs will remain optional, controlled, replaceable, and used only when benchmarks prove their value.

The final objective is:

> Build a modular, self-hostable, intelligence-grade discovery, crawling, enrichment, and indexing platform that uses open-source sources first, agentic AI for decision-making and quality control, and measurable experiments to improve continuously.

---

## 2. Core Operating Model

The platform must follow this process:

- Discover widely
- Normalize strictly
- Score aggressively
- Deduplicate early
- Enrich intelligently
- Crawl safely
- Extract accurately
- Validate critically
- Index only trusted data
- Benchmark continuously
- Improve through A/B testing

The most important architectural rule is:

> Raw data can be stored, but only scored, deduplicated, policy-approved, and validated data should become trusted searchable intelligence.

---

## 3. Final High-Level Architecture

```text
User / API / Scheduler / Agent Planner
        |
        v
Job API
        |
        v
Intent Classifier
        |
        v
Source Orchestrator
        |
        +---------------------- Search Sources ----------------------+
        |                                                            |
        v                                                            v
   SearXNG Adapter                                      Optional Paid SERP APIs
   Free default                                         SerpApi / ValueSERP
        |
        +------------------- Open-Source Sources --------------------+
        |                                                            |
        v                                                            v
   Wikidata Adapter                                  Common Crawl Adapter
   Wikipedia Adapter                                 GDELT Adapter
   OpenAlex Adapter                                  Crossref Adapter
   arXiv Adapter                                     Internet Archive Adapter
   OpenStreetMap / Nominatim Adapter
        |
        v
Source Normalizer
        |
        v
Quality Scoring Layer
        |
        v
Deduplication Layer
        |
        v
Entity Resolution Layer
        |
        v
AI Critic / Validation Agents
        |
        v
Crawl Policy Service
        |
        v
Crawl Scheduler
        |
        +---------------------- Crawlers -----------------------------+
        |                     |                    |                  |
        v                     v                    v                  v
   Scrapy Worker       Playwright Worker      Nutch Worker      Heritrix Worker
   static pages        JS fallback            large crawls      archival/WARC
        |
        v
Document Extractor / Media Worker
        |
        v
AI Extraction Validator
        |
        v
Storage and Indexing
        |
        +--------------------+--------------------+------------------+
        |                    |                    |                  |
        v                    v                    v                  v
     Postgres              MinIO              OpenSearch            Kafka
     metadata              raw files          search index          event bus
        |
        v
Monitoring / Benchmarking / A-B Testing / Admin Review / Agent Feedback Loop
```

### Architecture Layers

1. **Interfaces and control**: user/API clients, Job API, Admin Console, Intent Classifier, Agent Planner, and Source Orchestrator.
2. **Discovery and source layer**: free/open sources such as SearXNG, Wikidata/Wikipedia, Common Crawl, GDELT, OpenAlex/Crossref/arXiv, OpenStreetMap/Nominatim, and Internet Archive, with optional paid SERP APIs. This layer includes source normalization, quality scoring, deduplication, entity resolution, and AI critic/validation agents.
3. **Crawl governance and execution**: crawl policy service, crawl scheduler, crawler workers, media/document extraction, and extraction validation.
4. **Storage, indexing, and data plane**: Postgres for metadata, MinIO for raw payloads and files, OpenSearch for search indexing, and Kafka as an event bus.
5. **Monitoring, benchmarking, and improvement**: observability/monitoring, benchmarking, A/B testing, admin review queue, and agent feedback loop.

> CredenceAI is modular, free-first, open-source, and agent-assisted — built for transparent, trustworthy search intelligence at scale.

---

## 4. CredenceAI Compared to Existing Solutions

| Current solution type | What it does | Limitation | CredenceAI advantage |
|---|---|---|---|
| SERP APIs | Return search results | Costly, vendor-dependent, not trust-aware | Free-first, scored, deduplicated, validated |
| Crawlers | Collect web pages | Unsafe/noisy without policy and scoring | Safe selective crawling with validation |
| Search indexes | Retrieve stored data | Need clean input data | CredenceAI prepares trusted indexed data |
| Vector databases | Semantic retrieval | Can retrieve bad or stale chunks | Quality-scored, source-traceable chunks |
| AI search tools | Search and summarize | Often less auditable | Evidence-backed, governed intelligence pipeline |
| Research APIs | Provide scholarly metadata | Fragmented and source-specific | Unified scholarly intelligence with conflict handling |

---

## 5. Community and User Groups

| Community / User Group | Who inside this community | Main problem they face | How CredenceAI helps | Example outputs | Why it matters |
|---|---|---|---|---|---|
| Market Research Teams | Business analysts, strategy teams, consulting teams, category researchers | Research is scattered across news, websites, blogs, reports, competitor pages, and search results | Collects results from free/open sources, deduplicates them, scores quality, resolves companies/entities, and indexes trusted findings | Market landscape brief, competitor list, trend summary, source-backed research collection | Reduces manual searching and gives cleaner intelligence faster |
| Competitive Intelligence Teams | Product managers, strategy heads, founders, GTM teams | Competitor updates are spread across websites, news, docs, hiring pages, product launches, and archives | Monitors competitors continuously, detects new pages/news, groups duplicates, creates entity-level intelligence cards | Competitor profile, product update timeline, recent announcements, risk/opportunity signals | Helps teams react faster to market movement |
| Brand and PR Teams | Brand managers, PR teams, communications teams | Brand mentions are noisy, duplicated, stale, or from low-reliability sources | Tracks brand mentions, scores source reliability, removes duplicate articles, links mentions to entities, and surfaces risk signals | Brand mention dashboard, PR risk alerts, negative coverage report, source confidence score | Protects reputation and avoids overreacting to low-quality noise |
| R&D Teams | Innovation teams, technical scouting teams, corporate research teams | Hard to track emerging technologies, papers, projects, companies, and related entities across sources | Combines scholarly sources, web search, news, and open datasets into structured research intelligence | Technology trend map, research collection, paper/company/entity cards, evidence-backed summaries | Speeds up innovation scouting and technical due diligence |
| Academic Researchers | Professors, PhD students, research assistants, librarians | Scholarly information is fragmented across OpenAlex, Crossref, arXiv, publisher pages, and institutional profiles | Aggregates scholarly metadata, detects duplicates, links papers/authors/institutions, and flags conflicting metadata | Paper cards, citation trails, author profiles, metadata conflict reports | Improves literature discovery and research organization |
| AI / RAG Engineering Teams | AI engineers, ML engineers, data engineers, platform teams | RAG systems fail when source documents are stale, duplicated, badly extracted, or untrusted | Produces clean, chunkable, source-traceable, quality-scored documents for retrieval systems | RAG-ready dataset, chunks with citations, metadata JSON, source confidence scores | Gives AI systems better context instead of feeding them internet compost |
| Data Science Teams | Data scientists, data analysts, analytics engineers | Building datasets from public web data is messy and difficult to validate | Automates discovery, extraction, deduplication, normalization, provenance, and quality scoring | Curated datasets, JSON/CSV/Parquet exports, quality reports | Reduces dataset cleaning effort and improves downstream model quality |
| OSINT Researchers | Investigative analysts, journalists, NGOs, threat researchers | Need to track public information, entities, archived pages, events, and source relationships | Combines live search, news/event sources, archives, crawling, entity resolution, and evidence tracking | Investigation timeline, source map, entity graph, archived evidence bundle | Helps turn public information into structured evidence |
| Journalists and Media Researchers | Reporters, editors, fact-checkers, newsroom researchers | Stories require source verification, timeline building, duplicate detection, and entity tracking | Finds source material, validates credibility, groups syndicated duplicates, tracks original sources and changes | Evidence table, claim/source map, timeline, related entities | Supports faster and more reliable reporting |
| Fact-Checking Organizations | Fact-checkers, misinformation analysts, policy researchers | Claims spread across many sites, often duplicated or slightly modified | Tracks claim sources, compares versions, identifies duplicates, attaches evidence and confidence | Claim evidence graph, source reliability score, duplicate clusters | Helps verify what is true, repeated, or manipulated |
| Compliance Teams | Compliance officers, audit teams, legal operations | Need reliable monitoring of regulatory updates, public notices, vendor risks, and policy-sensitive sources | Uses safe crawling, audit logs, source provenance, crawl policy checks, and quality decisions | Compliance monitoring dashboard, evidence-backed alerts, audit trail | Reduces regulatory blind spots and supports defensible decisions |
| Risk Intelligence Teams | Enterprise risk teams, supply-chain risk teams, geopolitical analysts | Risk signals are fragmented across news, official notices, company pages, and public datasets | Monitors entities, vendors, countries, domains, and events with source confidence and severity tagging | Vendor risk card, risk timeline, alert severity, supporting sources | Helps detect risks earlier with evidence attached |
| Cyber Threat Intelligence Teams | CTI analysts, SOC teams, security researchers | Public threat signals can be noisy, duplicated, and unsafe to crawl blindly | Applies safe crawl controls, private IP blocking, MIME validation, source scoring, and evidence storage | Threat source collection, domain intelligence, suspicious URL metadata, crawl decision logs | Improves external threat enrichment while reducing crawling risk |
| Procurement and Vendor Management Teams | Procurement teams, vendor risk managers, sourcing teams | Vendor information changes across websites, news, lawsuits, certifications, and public mentions | Creates vendor intelligence cards with recent mentions, risks, official sources, and source confidence | Vendor profile, risk alerts, source-backed summary, change history | Helps choose and monitor vendors more safely |
| Investors and VC Analysts | Venture capital analysts, PE teams, investment researchers | Startup and company signals are scattered across web pages, news, hiring, research, and founder profiles | Tracks companies, founders, products, funding-like mentions, market signals, and competitor relationships | Company intelligence card, market map, founder/entity profile, trend signal report | Improves deal sourcing and diligence workflows |
| Startup Founders | Founders, small strategy teams, product builders | Need competitor and market research without large paid tools | Uses free-first sources to generate structured competitor and market intelligence | Competitor tracker, market summary, launch monitoring, product comparison | Makes high-quality intelligence more affordable |
| Product Managers | PMs, product strategy teams, growth teams | Need to monitor competitors, customer pain points, product trends, and market shifts | Tracks product pages, announcements, reviews, articles, and entity changes | Product intelligence report, competitor feature tracker, trend alerts | Helps product decisions become less guesswork-flavored |
| Sales and GTM Teams | Sales ops, account executives, growth teams | Need account intelligence, company changes, news triggers, and context before outreach | Builds company/entity cards from trusted sources and tracks changes over time | Account brief, recent news, buying signal alerts, company summary | Improves personalized outreach and account prioritization |
| Legal Research Teams | Legal analysts, legal tech teams, policy researchers | Public legal and regulatory information is scattered and needs traceability | Gathers official pages, notices, policy changes, documents, and stores evidence with audit trails | Legal update monitor, policy evidence pack, source history | Supports traceable legal research |
| Government and Public Policy Researchers | Policy analysts, civic tech teams, think tanks | Need to monitor public data, official documents, policy debates, and event narratives | Tracks official sources, media coverage, public datasets, entities, and timelines | Policy monitor, public source index, issue timeline, entity relationship map | Helps understand public issues with better evidence |
| Healthcare and Life Sciences Researchers | Medical researchers, pharma intelligence teams, healthcare analysts | Need to track research papers, public health news, organizations, and regulatory signals | Combines scholarly search, news monitoring, entity resolution, and source confidence | Research topic map, trial/publication tracking, healthcare entity card | Useful for research intelligence, though clinical decisions still need validated medical workflows |
| Education and Library Communities | University libraries, research librarians, academic support teams | Students and researchers need curated source discovery and credible references | Builds structured research collections with source metadata, quality scores, and deduplication | Reading list, research collection, source credibility report | Helps users find better sources without drowning in search results |
| NGOs and Civil Society Groups | Advocacy groups, humanitarian researchers, watchdog organizations | Need low-cost tools for monitoring public issues, companies, media, and policy changes | Free-first design allows low-cost intelligence collection from public and open sources | Issue tracker, media narrative timeline, evidence bundle | Gives smaller organizations stronger research capability |
| Open-Source Intelligence Builders | Developers, civic technologists, open-data communities | Need modular infrastructure for search, crawling, indexing, and evidence tracking | Provides reusable adapters, scoring logic, crawl policy, and indexing architecture | Self-hosted intelligence pipeline, reusable data workflows | Encourages transparent and auditable information systems |
| Enterprise Knowledge Teams | Knowledge managers, enterprise search teams, internal AI platform teams | Internal search/RAG systems need trusted external context and curated datasets | Converts external public data into searchable, source-backed, structured knowledge | External knowledge index, AI-ready document store, entity-enriched search | Improves enterprise search and AI assistant quality |
| Monitoring and Alerting Teams | Ops intelligence teams, alerting platform teams, analysts | Need reliable alerts, not a thousand duplicate notifications from the same story | Deduplicates, scores severity, attaches evidence, and sends only meaningful updates | News alert, competitor alert, risk alert, entity change alert | Reduces alert fatigue |
| Dataset Builders and Data Vendors | Data product teams, data marketplaces, dataset companies | Need repeatable pipelines for collecting and cleaning public data | Builds validated, normalized, exportable datasets with provenance and quality metadata | Curated dataset, export files, source audit report, metadata catalog | Enables commercial or internal data products |
| Search Product Builders | SaaS teams, vertical search startups, internal platform teams | Search products need clean data before indexing | Provides upstream discovery, cleaning, validation, entity linking, and document preparation | Vertical search index, API-ready data, entity-aware search results | Makes search products more accurate and defensible |
| Enterprise Security and Governance Teams | Security teams, platform governance teams, infra reviewers | Crawling and external data ingestion can create security/compliance risks | Adds robots enforcement, SSRF checks, MIME validation, audit logging, rate limits, and policy gates | Crawl policy logs, blocked URL reports, audit evidence | Prevents the product from becoming a beautifully indexed liability |

---

## 6. Main Architecture Layers

### 6.1 Job and Intent Layer

The Job API receives external requests.

Supported job types:

```text
search_query
entity_lookup
url_crawl
news_monitoring
scholarly_search
media_discovery
archive_lookup
geo_lookup
competitor_monitoring
brand_monitoring
risk_monitoring
research_collection
dataset_building
```

Example job:

```json
{
  "job_type": "search_query",
  "input": "open source search engines",
  "vertical": "web",
  "priority": "normal",
  "routing_mode": "free_first",
  "freshness_required": "medium",
  "crawl_depth": 1,
  "enable_ai_validation": true
}
```

Internal functions:

```text
submit_job()
classify_intent()
validate_job_payload()
assign_priority()
assign_experiment_variant()
create_trace_id()
publish_job_event()
```

---

### 6.2 Intent Classifier

The Intent Classifier determines what type of information the user or system is asking for.

| Input | Intent |
|---|---|
| "Tesla latest safety news" | news/entity monitoring |
| "OpenAI research papers" | scholarly search |
| "archive this website" | archival crawl |
| "Apple official website" | entity disambiguation |
| "best open-source metasearch engines" | web search |
| DOI input | scholarly DOI lookup |
| URL input | crawl/archive lookup |

Output schema:

```json
{
  "intent": "scholarly_search",
  "entities": ["OpenAI"],
  "vertical": "research",
  "requires_freshness": true,
  "requires_crawling": true,
  "requires_entity_resolution": true,
  "risk_level": "low"
}
```

---

## 7. Source Orchestration Design

### 7.1 Purpose

The Source Orchestrator decides which source or combination of sources should be used.

It must not blindly call every source. It should route intelligently.

### 7.2 Routing Modes

```yaml
routing_modes:
  free_only:
    paid_enabled: false
    default_search_provider: searxng

  free_first:
    paid_enabled: false
    enrich_with_open_sources: true

  hybrid:
    paid_enabled: true
    paid_usage:
      - high_priority
      - searxng_degraded
      - google_fidelity_required

  paid_primary:
    paid_enabled: true
    primary_provider: paid_serp
    fallback_provider: searxng
```

### 7.3 Source Routing Table

| Input Type | Primary Source | Secondary Source | Fallback |
|---|---|---|---|
| General web search | SearXNG | Common Crawl | paid SERP optional |
| News/events | GDELT | SearXNG news | live crawl |
| Entity identity | Wikidata | Wikipedia | manual review |
| Historical page | Common Crawl | Internet Archive | live crawl |
| Academic paper | OpenAlex | Crossref/arXiv | SearXNG |
| DOI lookup | Crossref | OpenAlex | arXiv |
| Location | Nominatim | Wikidata/OSM | review |
| Media discovery | SearXNG images | page crawl | media extractor |
| URL crawl | Scrapy | Playwright | Common Crawl |

---

## 8. Source Adapters

Each source must have a small stateless adapter.

Recommended adapters:

```text
searxng-adapter
wikidata-adapter
wikipedia-adapter
commoncrawl-adapter
gdelt-adapter
openalex-adapter
crossref-adapter
arxiv-adapter
internetarchive-adapter
nominatim-adapter
serpapi-adapter optional
valueserp-adapter optional
```

Each adapter must perform:

```text
1. Receive normalized request
2. Call source
3. Store raw payload in MinIO
4. Emit normalized response envelope
5. Update provider health metrics
```

Adapter output:

```json
{
  "source": "openalex",
  "source_type": "scholarly",
  "input_type": "query",
  "input_value": "transformer attention paper",
  "results": [],
  "raw_payload_ref": "s3://raw/openalex/job_123.json",
  "status": "success",
  "confidence": 0.84,
  "fetched_at": "2026-06-16T00:00:00Z",
  "schema_version": "v1"
}
```

---

## 9. Quality Scoring Layer

### 9.1 Purpose

The Quality Scorer decides whether a result deserves crawling, enrichment, indexing, rejection, or manual review.

### 9.2 Score Formula

```text
quality_score =
  source_reliability_score
+ relevance_score
+ freshness_score
+ authority_score
+ entity_match_score
+ crawlability_score
+ extraction_likelihood_score
- duplicate_penalty
- staleness_penalty
- risk_penalty
- spam_penalty
```

### 9.3 Decision Table

| Score | Decision |
|---:|---|
| 0.85–1.00 | Accept, crawl, index |
| 0.70–0.84 | Accept, enrich first, then crawl |
| 0.55–0.69 | Store metadata, low-priority crawl |
| 0.40–0.54 | Manual review or enrich more |
| Below 0.40 | Reject or quarantine |

### 9.4 Internal Scoring Functions

```text
calculate_source_reliability()
calculate_relevance_score()
calculate_freshness_score()
calculate_authority_score()
calculate_entity_match_score()
calculate_crawlability_score()
calculate_spam_penalty()
calculate_duplicate_penalty()
calculate_risk_penalty()
make_quality_decision()
```

---

## 10. Deduplication Layer

### 10.1 Purpose

Avoid crawling, storing, and indexing duplicates.

### 10.2 Deduplication Targets

```text
URLs
documents
media files
entities
scholarly papers
news articles
archived pages
search results
```

### 10.3 Deduplication Stages

```text
1. Normalize URL
2. Remove tracking parameters
3. Resolve redirects
4. Compare canonical URL
5. Compare content hash
6. Compare SimHash / MinHash
7. Compare title + author + publish date
8. Merge duplicate entities/documents
```

### 10.4 Edge Cases

| Case | Handling |
|---|---|
| Same article syndicated across sites | Keep all sources, choose canonical document |
| Same URL with UTM parameters | Strip tracking params |
| HTTP and HTTPS versions | Prefer HTTPS unless content differs |
| Mobile and desktop pages | Merge if content equivalent |
| arXiv and journal version of same paper | Link as related versions, not exact duplicates |
| PDF and HTML version of same paper | Store both, group under same document |
| URL redirects to different domain | Store redirect chain |
| Same image resized | Perceptual hash comparison |
| Same entity with multiple aliases | Merge through entity resolver |

---

## 11. Entity Resolution Layer

### 11.1 Purpose

Resolve mentions, aliases, organizations, people, places, and scholarly entities into canonical records.

### 11.2 Entity Resolver Flow

```text
mention detected
    |
    v
candidate generation
    |
    v
candidate scoring
    |
    v
context comparison
    |
    v
confidence decision
    |
    v
entity link / reject / manual review
```

### 11.3 Entity Scoring Formula

```text
entity_score =
  name_similarity
+ alias_match
+ external_id_match
+ context_similarity
+ domain_match
+ location_match
+ type_match
+ source_consistency
- ambiguity_penalty
```

### 11.4 Entity Decision Policy

| Confidence | Action |
|---:|---|
| 0.90–1.00 | Auto-link |
| 0.75–0.89 | Link with confidence flag |
| 0.55–0.74 | Enrich more or manual review |
| Below 0.55 | Do not link |

### 11.5 Corner Cases

| Corner Case | Example | Handling |
|---|---|---|
| Ambiguous entity | Apple | Use context and entity type |
| Same name, different country | Springfield | Use location signals |
| Person vs company | Tesla | Use surrounding terms |
| Rebranded company | Twitter/X | Store aliases and time validity |
| Merged/acquired company | WhatsApp/Meta | Link parent-child relationships |
| Different spellings | Mohammed/Muhammad | Alias and language-aware matching |
| Acronyms | WHO | Expand through context |
| Fake/low-quality entity | spam domains | Reduce confidence |

---

## 12. Crawl Policy and Safety Layer

### 12.1 Purpose

Crawling must be controlled, safe, and auditable.

No URL should be crawled without a policy decision.

### 12.2 Crawl Policy Checks

```text
robots_txt_check()
domain_rate_limit_check()
private_ip_check()
content_type_check()
file_size_check()
mime_validation_check()
source_terms_check()
malware_risk_check()
download_safety_check()
user_agent_policy_check()
```

### 12.3 Crawl Decision

```json
{
  "url": "https://example.com/page",
  "robots_allowed": true,
  "rate_limit_ok": true,
  "private_ip_blocked": false,
  "content_type_allowed": true,
  "risk_score": 0.09,
  "decision": "allowed",
  "crawler_type": "scrapy"
}
```

### 12.4 Crawl Edge Cases

| Case | Handling |
|---|---|
| robots.txt unavailable | Use conservative default |
| robots.txt blocks path | Do not crawl |
| site returns 429 | Backoff and reduce domain rate |
| infinite calendar pages | Detect URL patterns and stop |
| login page | Skip unless explicitly allowed |
| paywalled content | Store metadata only |
| CAPTCHA page | Stop and mark blocked |
| soft 404 | Detect low-content error page |
| redirect loop | Stop after max redirects |
| huge file | Skip after size threshold |
| private IP redirect | Block as SSRF risk |
| misleading MIME type | Validate file signature |

---

## 13. Crawling Strategy

### 13.1 Crawler Selection

| Scenario | Crawler |
|---|---|
| Normal HTML | Scrapy |
| JavaScript-heavy page | Playwright |
| Large domain crawl | Nutch |
| Archival WARC crawl | Heritrix |
| Historical copy | Common Crawl |
| Media extraction | Media Worker |

### 13.2 Default Strategy

```text
1. Try Scrapy
2. If extraction quality is low, check if JS rendering is needed
3. If yes, route to Playwright
4. If large crawl, route to Nutch
5. If archival copy needed, route to Heritrix/Common Crawl
```

### 13.3 Browser Crawling Rule

Playwright must be fallback only.

Use Playwright when:

```text
static extraction failed
important content hidden behind JS
page has high quality score
job priority is high
browser budget is available
```

Do not use Playwright for:

```text
low-quality pages
duplicate pages
blocked domains
large low-priority batches
known static websites
```

---

## 14. Document Extraction Layer

### 14.1 Extracted Fields

```text
title
main_text
canonical_url
description
author
publish_date
language
content_type
structured_data
headings
links
media_urls
entities
content_hash
readability_score
extraction_quality_score
```

### 14.2 Extraction Functions

```text
extract_title()
extract_main_text()
extract_metadata()
extract_structured_data()
extract_links()
extract_media()
detect_language()
calculate_content_hash()
calculate_readability()
calculate_extraction_quality()
```

### 14.3 Extraction Corner Cases

| Case | Handling |
|---|---|
| Empty body | Mark extraction failed |
| Boilerplate-heavy page | Use main-content extraction |
| Infinite scroll | Playwright only if high priority |
| Wrong language | Flag language mismatch |
| Duplicated page sections | Clean repeated blocks |
| PDF document | Route to PDF extractor |
| Image-only page | Route to OCR only if allowed |
| Video page | Extract metadata only |
| Thin content | Low extraction quality |
| Multiple publish dates | Choose best source with confidence |

---

## 15. Media Processing Layer

### 15.1 Supported Media

```text
images
PDFs
thumbnails
videos metadata
audio metadata
documents
screenshots
```

### 15.2 Media Functions

```text
validate_media_url()
check_file_size()
download_media()
validate_mime_type()
calculate_content_hash()
calculate_perceptual_hash()
extract_image_metadata()
extract_pdf_text()
generate_thumbnail()
store_media_object()
link_media_to_document()
```

### 15.3 Media Edge Cases

| Case | Handling |
|---|---|
| Same image in different sizes | Perceptual hash |
| CDN-signed URL expires | Store page reference |
| Media blocked by hotlink policy | Mark inaccessible |
| Huge video | Metadata only |
| PDF has scanned images | OCR only if allowed |
| MIME mismatch | Reject |
| Duplicate thumbnails | Merge |
| Unsafe file type | Quarantine |

---

## 16. Agentic AI Capabilities

The system should include AI agents as internal assistants, not uncontrolled autonomous actors.

Agents should recommend, score, validate, critique, and prioritize. They should not bypass policy, compliance, or storage rules.

### 16.1 Agent Architecture

```text
Planner Agent
     |
     v
Source Selection Agent
     |
     v
Quality Critic Agent
     |
     v
Entity Resolution Agent
     |
     v
Crawl Strategy Agent
     |
     v
Extraction Validation Agent
     |
     v
Experiment Agent
     |
     v
Ops Recovery Agent
```

### 16.2 Planner Agent

Purpose: break a user/system goal into executable jobs.

Example:

```text
Goal:
  Monitor Tesla safety news.

Planner output:
  - entity lookup: Tesla Inc.
  - news query: Tesla safety recall
  - GDELT monitoring query
  - SearXNG query
  - crawl official regulator pages
  - schedule daily monitoring
```

Functions:

```text
decompose_goal()
identify_entities()
select_verticals()
define_success_metrics()
create_job_plan()
```

### 16.3 Source Selection Agent

Purpose: recommend the best source mix for each job.

| Job | Agent Recommendation |
|---|---|
| Scholarly search | OpenAlex + Crossref + arXiv |
| Breaking news | GDELT + SearXNG news |
| Entity lookup | Wikidata + Wikipedia |
| Historical page | Common Crawl + Internet Archive |

Functions:

```text
rank_sources()
predict_source_value()
avoid_unnecessary_sources()
recommend_fallbacks()
```

### 16.4 Quality Critic Agent

Purpose: critique results before crawling or indexing.

It asks:

```text
Is this relevant?
Is this fresh enough?
Is this source reliable?
Is this duplicate?
Is the entity match correct?
Is the result worth crawling?
```

Output:

```json
{
  "decision": "crawl",
  "reason": "High relevance, trusted source, fresh result, not duplicate",
  "quality_score": 0.87,
  "risks": []
}
```

### 16.5 Entity Resolution Agent

Purpose: handle ambiguous and complex entity matching.

It compares:

```text
name
aliases
context
official website
location
type
external IDs
co-mentioned entities
```

Example:

```text
Input:
  Apple releases new model... Possible entities:
  Apple Inc.
  apple fruit
  Apple Records

Decision:
  If context includes iPhone, Mac, Tim Cook, Cupertino → Apple Inc.
  If context includes farming, fruit, harvest → apple fruit
  If context includes Beatles, music label → Apple Records
```

### 16.6 Crawl Strategy Agent

Purpose: choose the cheapest safe crawl strategy.

Possible decisions:

```text
skip
metadata only
Scrapy crawl
Playwright crawl
Common Crawl lookup
Internet Archive lookup
Nutch crawl
Heritrix archival crawl
```

Example:

```json
{
  "url": "https://example.com/article",
  "strategy": "scrapy",
  "reason": "Static article page, high crawlability, no JS required"
}
```

### 16.7 Extraction Validation Agent

Purpose: check whether extracted content is useful.

It detects:

```text
empty extraction
boilerplate-only extraction
wrong language
CAPTCHA pages
login pages
soft 404
paywall pages
truncated content
```

Output:

```json
{
  "extraction_valid": false,
  "reason": "Detected CAPTCHA page",
  "next_action": "do_not_retry"
}
```

### 16.8 Experiment Agent

Purpose: design and monitor A/B tests.

It recommends:

```text
what to test
which metrics to track
when to stop an experiment
whether variant B should replace variant A
```

Example:

```text
Experiment:
  Scrapy only vs Scrapy + Playwright fallback

Decision:
  Adopt fallback for news sites only.
  Reject fallback for blogs due to high CPU cost.
```

### 16.9 Ops Recovery Agent

Purpose: monitor failures and recommend operational actions.

It detects:

```text
provider degradation
Kafka lag
crawler failure spikes
OpenSearch indexing delays
Postgres write failures
MinIO storage errors
DLQ growth
```

Actions:

```text
reduce provider weight
pause low-priority crawls
scale workers
switch fallback provider
alert operator
```

---

## 17. 10x Thinking Expansion

The platform should not merely collect pages. It should become an intelligence engine.

### 17.1 10x Opportunity Areas

| Area | 10x Idea |
|---|---|
| Search | Combine live SERP + open datasets + archives |
| Quality | Score every result before trusting it |
| Cost | Use Common Crawl before live crawl |
| Crawling | Use Playwright only when value justifies cost |
| Entity intelligence | Build canonical entity graph |
| Research | Combine OpenAlex + Crossref + arXiv |
| News | Use GDELT for event intelligence |
| Benchmarking | Treat every source as measurable |
| Productization | Expose search intelligence API |
| Defensibility | Build proprietary quality and entity layer |

### 17.2 Advanced Product Features

```text
entity monitoring
brand monitoring
competitor intelligence
scholarly alerting
news/event tracking
domain intelligence
source reliability scoring
historical page comparison
media intelligence
dataset generation
research collection builder
risk signal detection
```

### 17.3 High-Value Future Feature: Intelligence Cards

For each entity, create an automatically updated intelligence card.

Example:

```text
Entity: Tesla Inc.

Sections:
- canonical profile
- official website
- aliases
- recent news
- scholarly mentions
- source confidence
- related entities
- archived pages
- media assets
- risk signals
- timeline
```

---

## 18. Critic-Kill Gates

The system should include strict gates that can stop bad data or bad architecture choices.

### 18.1 Data Kill Gates

Reject or quarantine data when:

```text
quality_score < 0.40
source is known unreliable
entity match is too ambiguous
robots policy blocks crawling
content is duplicate
payload is unsafe
file is too large
MIME type is suspicious
source terms prohibit use
```

### 18.2 Provider Kill Gates

Disable or downgrade provider when:

```text
timeout_rate exceeds threshold
error_rate exceeds threshold
duplicate_rate becomes too high
freshness drops below threshold
schema contract fails
quota is exhausted
cost per useful result is too high
```

### 18.3 Crawler Kill Gates

Stop crawling when:

```text
domain returns repeated 429
robots disallows path
redirect loop detected
CAPTCHA detected
login required
private IP redirect detected
storage budget exceeded
browser CPU budget exceeded
```

### 18.4 Product Kill Gates

Do not ship feature if:

```text
benchmark quality does not improve
A/B test fails
manual review load increases too much
latency becomes unacceptable
cost increases without quality gain
compliance risk is unresolved
```

---

## 19. Edge Cases and Corner Cases

### 19.1 Search Edge Cases

| Edge Case | Handling |
|---|---|
| Query returns zero results | Retry with relaxed query |
| Query is ambiguous | Trigger entity disambiguation |
| Query has typo | Generate corrected variant |
| Query is multilingual | Detect language and use language-specific sources |
| Search provider fails | Fallback provider |
| Search results are duplicates | Deduplicate before crawl |
| Search results are stale | Increase freshness penalty |
| Search result has tracking URL | Canonicalize URL |
| SERP has low-confidence snippets | Enrich from other sources |

### 19.2 Source Adapter Edge Cases

| Edge Case | Handling |
|---|---|
| Provider schema changes | Contract test fails, route to DLQ |
| Provider times out | Retry with backoff |
| Provider returns partial data | Mark partial success |
| Provider returns malformed JSON | Store raw payload, mark parsing failure |
| Provider quota exceeded | Disable provider temporarily |
| Provider returns irrelevant bulk data | Quality scorer filters |
| Provider freshness unknown | Apply uncertainty penalty |

### 19.3 Crawling Edge Cases

| Edge Case | Handling |
|---|---|
| Infinite crawl loop | URL pattern detection |
| Calendar traps | Crawl-depth and URL-shape limits |
| Session IDs in URL | Strip or normalize |
| URL redirects to malware-like file | Reject |
| Page requires login | Skip |
| Page is paywalled | Metadata only |
| CAPTCHA | Stop and mark blocked |
| JavaScript required | Route to Playwright only if valuable |
| Soft 404 | Detect and reject |
| Multi-page article | Crawl pagination only if allowed |
| Duplicate content | Merge |
| Wrong content language | Flag mismatch |
| Broken canonical tag | Compare URL and content hash |

### 19.4 Entity Edge Cases

| Edge Case | Handling |
|---|---|
| Same name, different entity | Context scoring |
| Alias collision | Require stronger evidence |
| Rebranded entity | Maintain alias timeline |
| Merged organization | Parent-child relationship |
| Fake entity | Low confidence and review |
| Multiple official sites | Rank by source evidence |
| Local business duplicates | Geospatial disambiguation |
| Person with common name | Use affiliation and context |
| Paper author ambiguity | Use ORCID/OpenAlex IDs |

### 19.5 Scholarly Edge Cases

| Edge Case | Handling |
|---|---|
| Same paper on arXiv and journal | Link versions |
| DOI missing | Infer from title/authors |
| Conflicting publication dates | Store all with source confidence |
| Retraction status conflict | Flag for review |
| Author name variants | Use ORCID/OpenAlex IDs |
| Preprint updated | Version tracking |
| Abstract missing | Enrich from another source |
| Conference/journal duplicate | Group under scholarly work |

### 19.6 Media Edge Cases

| Edge Case | Handling |
|---|---|
| Same image in different sizes | Perceptual hash |
| CDN-signed URL expires | Store page reference |
| Media blocked by hotlink policy | Mark inaccessible |
| Huge video | Metadata only |
| PDF has scanned images | OCR only if allowed |
| MIME mismatch | Reject |
| Duplicate thumbnails | Merge |
| Unsafe file type | Quarantine |

### 19.7 Storage Edge Cases

| Edge Case | Handling |
|---|---|
| MinIO write fails | Retry and pause downstream |
| Postgres conflict | Idempotent upsert |
| OpenSearch indexing fails | Retry indexing event |
| Raw payload missing | Mark audit gap |
| Storage budget exceeded | Apply retention policy |
| Duplicate Kafka delivery | Idempotency key |
| Partial transaction | Use outbox pattern |

---

## 20. Internal APIs

### 20.1 Submit Job

```http
POST /jobs
```

Payload:

```json
{
  "job_type": "search_query",
  "input": "open source search engines",
  "priority": "normal",
  "routing_mode": "free_first"
}
```

### 20.2 Get Job Status

```http
GET /jobs/{job_id}
```

Response:

```json
{
  "job_id": "job_123",
  "status": "completed",
  "results_count": 42,
  "failed_events": 0,
  "quality_summary": {
    "accepted": 30,
    "rejected": 8,
    "manual_review": 4
  }
}
```

### 20.3 Search Internal Index

```http
GET /search?q=example
```

Response:

```json
{
  "query": "example",
  "results": [
    {
      "title": "Example Document",
      "url": "https://example.com",
      "quality_score": 0.86,
      "entities": [],
      "source": "searxng"
    }
  ]
}
```

### 20.4 Entity Lookup

```http
GET /entities?name=Tesla
```

Response:

```json
{
  "canonical_name": "Tesla Inc.",
  "entity_type": "organization",
  "aliases": ["Tesla Motors"],
  "confidence": 0.94,
  "related_documents": []
}
```

### 20.5 Admin Review Queue

```http
GET /review/queue
```

Used for:

```text
ambiguous entities
low-confidence documents
policy conflicts
schema failures
source conflicts
```

---

## 21. Database Schema Additions

### 21.1 `ab_experiments`

```sql
id
name
description
status
variant_a
variant_b
success_metric
started_at
ended_at
created_at
```

### 21.2 `ab_assignments`

```sql
id
experiment_id
job_id
input_hash
variant
assigned_at
```

### 21.3 `quality_scores`

```sql
id
result_id
quality_score
relevance_score
freshness_score
authority_score
entity_match_score
duplicate_penalty
risk_penalty
decision
created_at
```

### 21.4 `crawl_policy_decisions`

```sql
id
url
domain
robots_allowed
rate_limit_ok
content_type_allowed
risk_score
decision
reason
created_at
```

### 21.5 `agent_decisions`

```sql
id
agent_name
job_id
input_ref
decision
reason
confidence
created_at
```

### 21.6 `source_conflicts`

```sql
id
entity_id
document_id
field_name
source_a
value_a
source_b
value_b
resolution_status
created_at
```

---

## 22. Kafka Topic Map

```text
job-submitted
intent-classified
source-requests
source-results-raw
source-results-normalized
quality-scored-results
dedup-requests
dedup-results
entity-resolution-requests
entity-resolution-results
ai-critic-requests
ai-critic-results
crawl-policy-requests
crawl-policy-results
crawl-requests-static
crawl-requests-browser
crawl-requests-archive
crawl-results
document-extraction-requests
document-extraction-results
media-requests
media-results
indexing-requests
indexing-results
benchmark-events
ab-test-events
agent-decisions
dead-letter-events
```

---

## 23. A/B Testing Framework

### 23.1 Purpose

A/B tests will verify whether improvements actually work.

### 23.2 Core Experiments

#### Experiment 1: SearXNG Only vs SearXNG + Enrichment

| Variant | Pipeline |
|---|---|
| A | SearXNG only |
| B | SearXNG + Wikidata + GDELT + Common Crawl |

Success:

```text
relevance improves by >= 10%
duplicate rate drops by >= 15%
latency increase remains acceptable
```

#### Experiment 2: Scrapy Only vs Scrapy + Playwright Fallback

| Variant | Pipeline |
|---|---|
| A | Scrapy only |
| B | Scrapy first, Playwright fallback |

Success:

```text
extraction success improves by >= 20%
browser CPU cost remains below threshold
```

#### Experiment 3: Live Crawl vs Common Crawl First

| Variant | Pipeline |
|---|---|
| A | Always live crawl |
| B | Common Crawl first, live crawl only if stale/missing |

Success:

```text
live crawl volume drops by >= 30%
freshness loss remains acceptable
```

#### Experiment 4: OpenAlex Only vs OpenAlex + Crossref + arXiv

| Variant | Pipeline |
|---|---|
| A | OpenAlex only |
| B | OpenAlex + Crossref + arXiv |

Success:

```text
metadata completeness improves by >= 20%
conflicts are measurable and resolvable
```

#### Experiment 5: SearXNG vs Paid SERP

| Variant | Pipeline |
|---|---|
| A | SearXNG |
| B | Paid SERP API |

Success:

```text
quality improves by >= 15%
or failure rate reduces by >= 30%
or critical-query success improves significantly
```

---

## 24. Benchmarking Strategy

### 24.1 Benchmark Datasets

Create labeled datasets for:

```text
general web queries
ambiguous entity queries
company/entity queries
news/event queries
scholarly queries
historical URL queries
multilingual queries
media-heavy queries
high-risk crawling queries
```

### 24.2 Benchmark Metrics

```text
top_10_precision
unique_relevant_url_count
duplicate_rate
freshness_score
crawl_success_rate
extraction_success_rate
entity_resolution_accuracy
metadata_completeness
source_conflict_rate
latency_p95
cost_per_query
storage_per_query
manual_review_rate
```

---

## 25. Observability

### 25.1 Metrics

```text
provider_success_rate
provider_error_rate
provider_timeout_rate
provider_latency_p95
provider_duplicate_rate
provider_freshness_score
crawl_success_rate
crawl_failure_rate
crawl_robots_block_rate
browser_cpu_seconds_per_page
extraction_success_rate
entity_match_rate
entity_conflict_rate
duplicate_rate
quality_rejection_rate
manual_review_rate
kafka_lag_by_topic
dead_letter_count
postgres_write_latency
minio_write_latency
opensearch_index_latency
```

### 25.2 Dashboards

```text
Provider Health Dashboard
Crawl Operations Dashboard
Data Quality Dashboard
Entity Resolution Dashboard
A/B Experiment Dashboard
Benchmark Dashboard
DLQ Dashboard
Resource and Cost Dashboard
Security and Compliance Dashboard
```

---

## 26. Security and Compliance

### 26.1 Mandatory Protections

```text
robots.txt enforcement
domain-level rate limits
private IP blocking
SSRF protection
MIME validation
file-size limits
sandboxed browser execution
secret redaction in logs
takedown workflow
source-terms registry
audit logging
admin access control
```

### 26.2 Security Kill Conditions

Stop processing if:

```text
URL resolves to private IP
file is executable
MIME type does not match signature
domain repeatedly rate-limits
robots.txt disallows path
payload exceeds size budget
content appears malicious
browser worker detects suspicious script behavior
```

---

## 27. Development Iterations

| Iteration | Main focus | What improves | Main output |
|---|---|---|---|
| 1 | Core MVP pipeline | Basic functionality | Searchable normalized results |
| 2 | Quality, dedup, entities | Accuracy and trust | Scored, deduplicated, entity-linked results |
| 3 | Safe crawling and extraction | Coverage and content depth | Crawled, extracted, validated documents |
| 4 | Agentic validation and intelligence cards | Usefulness and decision quality | Evidence-backed intelligence outputs |
| 5 | Scale, benchmarking, optimization | Speed, efficiency, production readiness | Production-grade measurable platform |

---

## 28. Iteration Architectures

### Iteration 1 Architecture

**End result:** Core MVP end-state for the first development iteration.

The Iteration 1 architecture focuses on the minimum end-to-end pipeline: input and access, request processing, storage and indexing, serving, and MVP operations.

**Iteration 1 end result must have:**

- Query submission through Job API
- Basic intent classification
- Free-first search via SearXNG
- Normalized result schema
- Raw payload storage in MinIO
- Metadata storage in Postgres
- Searchable indexing in OpenSearch
- Result retrieval through API
- Basic admin visibility for job status

**Iteration 1 outcome:** a working end-to-end MVP that can accept search jobs, fetch free-source results, normalize them, store them, index them, and return searchable output.

### Iteration 2 Architecture

**End result:** Quality-scored, deduplicated, entity-resolved, trusted search intelligence.

The Iteration 2 architecture adds quality scoring, deduplication, entity resolution, source reliability, trust scoring, evidence/provenance, and stronger output/access flows.

---

### Iteration 3 Architecture

**End result:** Safe crawling, content extraction, freshness scoring, and indexed trusted documents.

Iteration 3 extends the pipeline with safe and policy-driven crawling, robots enforcement, crawl scheduling, crawler workers, extraction/processing, content quality and freshness scoring, crawl cache, content hash storage, and trusted document indexing.

### Iteration 4 Architecture

**End result:** Agentic validation, evidence-backed intelligence outputs, and vertical intelligence packs.

Iteration 4 adds agentic and intelligence-layer capabilities such as planner agents, source selection agents, quality critic agents, entity resolution agents, evidence rankers, summarization, synthesis, source provenance, and vertical intelligence packs.

---

### Iteration 5 Architecture

**End result:** Production-ready, scalable, optimized, and self-improving search intelligence platform.

Iteration 5 emphasizes multi-model execution, latency-aware planning, hybrid retrieval and reranking, adaptive crawling, A/B testing, benchmarking, cost and quota optimization, enterprise security and compliance, and continuous improvement.

**Iteration 5 goals:**

- Sub-2s result model responses
- High accuracy and deduplication
- Safe, policy-compliant crawling
- Evidence-backed intelligence
- RAG-ready datasets
- Auto-optimized for cost and latency
- A/B-tested and benchmarked
- Fully observable and alerting
- Enterprise-ready security
- Scalable, reliable, and self-improving

---

## 29. Implementation Roadmap (Phase Details)

### Phase 0: Architecture Freeze

Deliverables:

```text
source contracts
normalized schemas
Kafka topic map
database schema
routing policy
quality scoring spec
crawl policy spec
agent decision schema
benchmark plan
```

Exit criteria:

```text
all critical schemas defined
all service boundaries clear
MVP scope frozen
```

### Phase 1: Core Free-First MVP

Build:

```text
job-api
intent-classifier-basic
source-orchestrator
searxng-adapter
source-normalizer
quality-scorer-basic
dedup-worker-basic
crawl-policy-service-basic
scrapy-worker
document-extractor
postgres
minio
kafka
opensearch
prometheus
grafana
```

Exit criteria:

```text
100 test queries run end-to-end
>= 90% normalization success
>= 70% crawl success for accessible pages
>= 80% obvious duplicate suppression
100% failed jobs visible in DLQ
```

### Phase 2: Open-Source Enrichment

Add:

```text
wikidata-adapter
wikipedia-adapter
gdelt-adapter
commoncrawl-adapter
entity-resolver-basic
source-confidence-scoring
```

Exit criteria:

```text
entity match rate measurable
GDELT improves news/event coverage
Common Crawl reduces live crawling
benchmark quality improves
```

### Phase 3: Agentic AI Layer

Add:

```text
planner-agent
source-selection-agent
quality-critic-agent
entity-resolution-agent
crawl-strategy-agent
extraction-validation-agent
experiment-agent
ops-recovery-agent
agent-decision-logger
```

Exit criteria:

```text
agent decisions are logged
agent suggestions are explainable
agents cannot bypass policy service
critic agent reduces low-quality indexing
ops agent detects provider degradation
```

### Phase 4: Scholarly and Research Sources

Add:

```text
openalex-adapter
crossref-adapter
arxiv-adapter
scholarly-normalizer
doi-verifier
source-conflict-handler
```

Exit criteria:

```text
DOI metadata verified
s
ource conflicts logged
scholarly metadata completeness measured
```

### Phase 5: Advanced Crawling

Add:

```text
playwright-worker
nutch-worker
heritrix-worker
browser-routing-policy
WARC storage path
crawler-budget-manager
```

Exit criteria:

```text
Playwright improves JS-heavy extraction
browser cost measurable
Nutch handles domain-level crawls
Heritrix produces WARC archives
```

### Phase 6: Benchmarking and A/B Testing

Add:

```text
benchmark-runner
ab-test-router
benchmark datasets
experiment dashboard
quality trend reports
```

Exit criteria:

```text
every major change can be benchmarked
A/B tests have success metrics
quality trends visible over time
```

### Phase 7: Optional Paid SERP Upgrade

Add only if benchmarks justify it:

```text
serpapi-adapter
valueserp-adapter
quota-manager
cost-router
paid-provider-health-scoring
```

Exit criteria:

```text
paid provider used only for justified cases
cost per query tracked
fallback to SearXNG works
quality gain proven by A/B test
```

---

## 30. Final Priority Backlog

### Critical

```text
source contracts
source orchestrator
source normalizer
quality scorer
dedup worker
crawl policy service
DLQ and retry logic
benchmark dataset
provider health monitor
```

### High Priority

```text
entity resolver
OpenSearch indexing
admin review UI
observability dashboards
agent decision logging
source confidence scoring
```

### Medium Priority

```text
Playwright fallback
Common Crawl first strategy
A/B test router
scholarly adapters
AI critic agent
ops recovery agent
```

### Low Priority

```text
paid SERP APIs
Heritrix
self-hosted Nominatim
Nutch
advanced media intelligence
```

---

## 31. Final IQ200 Design Rules

Use these as strict design commandments:

1. **Do not crawl before scoring.**
2. **Do not index before validation.**
3. **Do not trust one source when multiple free sources can verify.**
4. **Do not use Playwright unless the value justifies the cost.**
5. **Do not add paid APIs until benchmarks prove ROI.**
6. **Do not let AI agents bypass policy or compliance gates.**
7. **Do not store untraceable data; every object needs source provenance.**
8. **Do not merge entities without confidence scoring.**
9. **Do not ship a source adapter without contract tests.**
10. **Do not call an architectural change an improvement without A/B evidence.**

---

## 32. Final Project Summary

The final system is a **free-first, open-source, AI-assisted search intelligence platform**.

It combines:

```text
SearXNG for live search
Wikidata/Wikipedia for entity intelligence
Common Crawl and Internet Archive for historical web evidence
GDELT for news/events
OpenAlex/Crossref/arXiv for scholarly intelligence
Scrapy/Playwright/Nutch/Heritrix for crawling
Postgres/MinIO/OpenSearch/Kafka for storage and processing
AI agents for planning, critique, routing, validation, and operations
Benchmarks and A/B testing for measurable improvement
```

The correct final operating model is:

> Discover broadly, verify with open sources, normalize every payload, score all results, deduplicate before expensive work, resolve entities carefully, crawl only when policy-approved, validate extracted content, index only trusted data, monitor everything, and let benchmarks decide what improves the system.

This design is scalable, modular, free-first, measurable, and ready for future paid upgrades only when they are proven useful.

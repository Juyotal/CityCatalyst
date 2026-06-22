# CityCatalyst Feature Research — 2026-06-22

This document captures the findings from a codebase exploration session and three
proposed features ready to be planned. Use it to bootstrap a new conversation thread
without re-running the full repo exploration.

---

## Project Overview

CityCatalyst is an open-source climate platform for cities built by the Open Earth
Foundation. It helps cities go from measuring emissions to unlocking climate finance,
organized around four journey stages: Assess & Analyze → Plan → Implement →
Monitor, Evaluate & Report.

**Three production modules:**
- **GHGI** — GPC-compliant greenhouse-gas inventory
- **CCRA** — Climate Risk & Vulnerability Assessment
- **HIAP** — High-Impact Actions & Plans (prioritization + plan generation)

**Monorepo structure:**

| Path | Service | Stack |
|---|---|---|
| `app/` | Main web app (UI + REST API `/api/v1`) | Next.js 15 / TypeScript / Chakra UI |
| `global-api/` | Emissions, risk & action data API | Python / FastAPI / PostGIS |
| `climate-advisor/` | Conversational AI advisor | Python / FastAPI / OpenAI Agents SDK |
| `hiap/` | Action prioritization & plan generation | Python / FastAPI / XGBoost / LangGraph |
| `hiap-meed/` | MEED scoring sub-service | Python / FastAPI |
| `k8s/` | Kubernetes manifests | YAML |

---

## App Architecture (app/)

- **Framework**: Next.js 15, App Router, React 18, TypeScript 5.8
- **UI**: Chakra UI v3, Nivo charts, Pigeon Maps, Framer Motion
- **State**: Redux Toolkit + RTK Query
- **Database**: PostgreSQL via Sequelize v6 ORM
- **Auth**: NextAuth v4 (credentials/JWT), PATs, OAuth 2.0 (client_credentials), service tokens
- **AI/LLM**: OpenAI SDK v4, HuggingFace Inference, MCP server via `@modelcontextprotocol/sdk`
- **File handling**: AWS S3, ExcelJS (eCRF imports), `@react-pdf/renderer` + jspdf (PDF)
- **i18n**: i18next, 5 locales (en, de, es, fr, pt), auto-translated in CI
- **Testing**: Jest (unit/API) + Playwright (E2E)
- **Observability**: Pino, Highlight.io, PostHog

**Tenancy model:** `Organization → Project → City → Inventory`

**Key model groups:**
- Users/Access: `User`, `CityUser`, `CityInvite`, `OrganizationAdmin`, `ProjectAdmin`, PATs, OAuthClient
- GPC hierarchy: `Sector → SubSector → SubCategory → Scope / ReportingLevel`
- Emissions data: `InventoryValue`, `ActivityValue`, `GasValue`, `ActivityData`, `EmissionsFactor`, `FormulaInput`
- Data sources: `DataSource`, `Catalogue`, `Methodology`, `GHGs`, `GasToCO2Eq`
- Planning/AI: `ActionPlan`, `HighImpactActionRanking`, `HighImpactActionRanked`, `UnrankedActionSelection`
- Product: `Module`, `ProjectModules`, `Version`, `ImportedInventoryFile`, `UserFile`, `Theme`

**API surface** (`app/src/app/api/v1/`):
`admin`, `assistants`, `auth`, `bulk-locations`, `chat`, `check`, `city`, `client`, `cron`,
`datasource`, `emissions-factor`, `internal`, `inventory`, `mcp`, `modules`, `oauth`,
`organizations`, `projects`, `public`, `sector`, `stationary-energy-drafts`, `subsector`,
`token`, `user`, `waste-composition`

**Feature flags** (`NEXT_PUBLIC_FEATURE_FLAGS`):
`PROJECT_OVERVIEW_ENABLED`, `ACCOUNT_SETTINGS_ENABLED`, `JN_ENABLED` (Journey Navigator),
`ANALYTICS_ENABLED`, `HIGHLIGHT_ENABLED`, `EMAIL_ENABLED`, `OAUTH_ENABLED`,
`UPLOAD_OWN_DATA_ENABLED`

---

## Python Microservices

### global-api
Pure data API — no LLM. Manages:
- GHG emissions (inventory, forecast, notation keys, emission factors)
- Climate risk (CCRA assessments, Adapta integration)
- Actions catalog (feasibility scores, legal assessments, action pathways)
- City context (boundaries, population, region codes, finance details)
- Formula inputs (parallel to emission factors for formula-based calculations)

Stack: FastAPI, SQLAlchemy, Alembic, geopandas, scipy, xarray, openclimate SDK, psycopg2, PostGIS.

### climate-advisor
Conversational chat service. Architecture:
- **Agent runtime**: OpenAI Agents SDK (`openai-agents 0.17.3`) + OpenRouter as LLM router, SSE streaming
- **RAG**: pgvector semantic search over a climate knowledge base (top-5 chunks, min score 0.6)
- **Tools available today**: `climate_vector_search` (RAG), `cc_inventory_query` (JWT calls to main app)
- **Persistence**: PostgreSQL-backed conversation threads + message history
- **Observability**: Optional LangSmith tracing; JWT token caching

### HIAP
Two pipelines:
- **Prioritizer**: Tournament-style + XGBoost ML ranking of mitigation/adaptation actions.
  Fetches city data, CCRA risk scores, and actions catalog from global-api at runtime.
  Generates multilingual LLM explanations (OpenAI). Supports bulk city processing with async tasks.
  Vector store context via ChromaDB/S3-backed national strategy retrieval. Filters by biome.
- **Plan Creator**: LangGraph + LangChain agent that generates detailed implementation plans
  for selected actions using vector stores for sub-actions, strategies, and indicators.

Stack: XGBoost, LangGraph, LangChain-OpenAI, ChromaDB, scikit-learn, LangSmith, boto3.

---

## MCP Server

Located at `app/src/lib/mcp/`, HTTP route at `app/src/app/api/v1/mcp/`.

**Six read-only tools today:**

| Tool | Purpose |
|---|---|
| `get_user_inventories` | List inventories with filters and optional emissions/details |
| `get_inventory_emissions` | Emissions data for an inventory |
| `get_user_cities` | List cities the user can access |
| `get_city_profile` | City demographics, inventories, collaborators, metadata |
| `get_climate_action_plans` | HIAP action plans |
| `get_climate_risk_assessment` | CCRA risk summary |

**Key doc**: `docs/AgenticModuleScope.md` — maps which workflows should become agentic.
`docs/plan.md` — current implementation plan for the first agentic slice (Stationary Energy).

The MCP server is explicitly flagged in `AgenticModuleScope.md` as a flat read-only list
with no workflow-specific scoped tool packs — this is a named gap in the roadmap.

---

## Key Gaps Identified

| Gap | Where it lives |
|---|---|
| HIAP and climate-advisor have no shared state | `climate-advisor/`, `hiap/`, `app/src/lib/mcp/` |
| MCP server is read-only; write tools needed | `app/src/lib/mcp/`, `app/src/app/api/v1/mcp/` |
| Agentic workflow only covers Stationary Energy | All other GHGI sectors + CCRA + HIAP + Import |
| climate-advisor RAG knowledge base is static | `climate-advisor/` |
| No AI-generated inventory narrative/report export | `app/` (PDF renderer + LLM already present) |

---

## Three Proposed Features

### Feature A — Conversational HIAP Explorer

**What:** Add a `hiap_ranked_actions` tool to the climate-advisor agent so cities can ask
"What should I prioritize and why?" and get their personalized HIAP action rankings
explained interactively in chat.

**Value:** Bridges the biggest cross-service gap. Cities currently get a ranked list in the
HIAP UI and separately have a chat interface — but the two never talk. This makes the
AI advisor genuinely useful for action planning.

**Spans:** `climate-advisor/` (new tool), `hiap/` (API consumed), `app/src/lib/mcp/`
(optional: surface via MCP too)

**Technically interesting:** Requires auth-forwarding from climate-advisor to HIAP,
prompt engineering to explain ML rankings in plain language, and handling the async
nature of HIAP ranking jobs.

---

### Feature B — MCP Write Tools with Confirmation Gates

**What:** Extend the MCP server with draft-and-confirm write operations:
connect a data source to a sector, save a notation key, submit an inventory value —
all requiring explicit user confirmation before committing.

**Value:** This is the next planned step in `docs/plan.md`'s agentic roadmap.
Enables AI agents (and external tools via MCP) to help cities fill in their inventory
without bypassing human oversight.

**Spans:** `app/src/app/api/v1/mcp/`, `app/src/lib/mcp/`, relevant inventory API routes

**Technically interesting:** Requires a two-phase commit pattern (draft → confirm),
scoped permissions on write tools, and careful API contract design so external MCP
clients can't bypass the confirmation gate.

---

### Feature C — AI-Powered GPC Inventory Report Generator

**What:** Generate a publication-ready narrative PDF from a completed GHGI inventory.
The LLM writes interpretive prose (what the numbers mean, sector highlights, year-over-year
changes) and the existing PDF renderer (`@react-pdf/renderer`) assembles the final document.

**Value:** Turns CityCatalyst from "measure emissions" into "communicate emissions."
Cities need to report to their stakeholders, national governments, and climate registries —
this automates the most time-consuming part of that obligation.

**Spans:** New `app/src/app/api/v1/inventory/[id]/report/` route, new React PDF template,
existing `AIInterpretationService` or a new `InventoryNarrativeService`

**Technically interesting:** Prompt design for GPC-compliant narrative, streaming the LLM
generation to give progress feedback, and building a PDF template that works across the
full GPC sector hierarchy.

---

## How to Resume in a New Conversation

1. Open a fresh Claude Code session in the CityCatalyst repo directory.
2. Say: `Read docs/feature-research-2026-06-22.md then run /compound-engineering:ce-plan for Feature [A / B / C]`
3. The plan skill will pick up the context from this doc and proceed directly to research
   and planning without re-exploring the full repo.

---
title: "feat: Conversational HIAP Explorer: surface action rankings in the climate advisor"
type: feat
date: 2026-06-22
status: proposal
audience: CityCatalyst maintainers (Open Earth Foundation)
---

# feat: Conversational HIAP Explorer

> **Proposal note.** This document is intended as a proposal for the CityCatalyst
> maintainers. Per the project's contribution guidelines, substantial changes should
> be discussed via an issue before a PR; this plan is written to serve as the basis
> for that discussion. It targets a small, additive, low-risk change to the
> `climate-advisor` service and adds no new write paths, no algorithm changes, and no
> new UI surface.

---

## Summary

The CityCatalyst conversational advisor (`climate-advisor`) and the action-prioritization
engine (HIAP) currently have **no shared state**. A city can chat with the advisor and,
separately, view a ranked list of high-impact climate actions in the HIAP UI, but the
advisor cannot see those rankings, cannot explain *why* an action ranked where it did,
and cannot help a user reason about their priorities in conversation.

This proposal closes that gap with a single new **read-only agent tool**:
`get_hiap_ranked_actions`. When a user asks the advisor questions like *"What should my
city prioritize, and why?"*, the agent fetches the city's already-computed HIAP rankings
through the CityCatalyst main app and explains them in plain language, in any supported
language, grounded in the real ranking data rather than the model's general knowledge.

The change is deliberately scoped to **reading and explaining existing rankings**. It
reuses the exact client/auth pattern the advisor already uses for inventory data, so it
adds no new authentication surface and requires no changes to the HIAP service itself.

---

## Problem Frame

**Who is affected:** City users of CityCatalyst who use both the AI advisor and the HIAP
module (the Plan stage of the climate journey).

**The gap (verified in code):**
- The `climate-advisor` agent (`climate-advisor/service/app/services/agent_service.py`)
  is constructed with exactly five tools: `get_user_inventories`, `get_inventory`,
  `get_all_datasources`, `city_inventory_search`, and `climate_vector_search`. None of
  them touch action rankings.
- A full-text search of the `climate-advisor` Python codebase for `hiap`, `prioritiz`,
  `ranked action`, and `high impact` returns **zero matches**. The advisor is structurally
  unable to discuss a city's prioritized actions.
- Meanwhile, the main app already **persists** HIAP rankings and **already exposes them
  over REST**, so the data the advisor needs is sitting one authenticated call away.

**Why it matters:** Action prioritization is the heart of the "Plan" stage, and the ranks
come from an ML model (XGBoost tournament ranking) whose output is opaque to a
non-technical city officer. A conversational interface that can *explain* the rankings,
e.g. "this action ranks high because your city has high flood-risk exposure and the action
has strong adaptation potential", turns a static list into an interactive planning aid. This
is the single highest-leverage cross-service integration available today.

---

## Requirements

- **R1.** The advisor agent can retrieve a city's existing HIAP rankings for a given
  inventory, action type (mitigation / adaptation), and language.
- **R2.** The tool reuses the advisor's existing CityCatalyst authentication pattern
  (service-key → short-lived user-scoped JWT) and adds no new auth mechanism.
- **R3.** The tool returns ranking data in a shape the agent can narrate: action name,
  rank, type, and any persisted explanation/detail fields.
- **R4.** When a city has **no** rankings yet, the tool returns a graceful, structured
  signal so the agent can suggest running prioritization rather than erroring or
  hallucinating a list.
- **R5.** The agent's prompt guidance teaches it *when* to call the tool and *how* to
  explain ML-derived ranks in plain, non-technical language, honoring the conversation
  language.
- **R6.** The change introduces no write operations, no HIAP service changes, and no new
  UI surface.

**Success criteria:** A user asking the advisor "what should we prioritize and why?" for
a city with existing rankings receives a grounded, plain-language explanation of the top
ranked actions. A user whose city has no rankings is told so and pointed toward running
prioritization.

---

## Key Technical Decisions

**KTD1: Retrieve rankings via the CityCatalyst main app, not HIAP directly.**
The advisor already talks to the main app (`citycatalyst_client.py`) and never to HIAP.
The main app persists rankings (`HighImpactActionRanking` / `HighImpactActionRanked`) and
serves them at `GET /api/v1/inventory/{inventory}/hiap`. Calling the main app reuses
existing auth, returns already-computed results (no async ranking job in the chat turn),
and avoids coupling the advisor to HIAP's unauthenticated internal API. *(Confirmed by
codebase audit, 2026-06-22.)*

**KTD2: Reuse the existing `GET /api/v1/inventory/{inventory}/hiap` endpoint with the
user-token flow (default).** The advisor obtains a user-scoped JWT via
`POST /api/v1/internal/ca/user-token` (service key → 1h JWT) and calls the HIAP endpoint
with that bearer token, exactly as it does for `get_inventory` today. This requires
**zero new main-app code**. The alternative (a dedicated service-key internal endpoint)
is documented under Alternatives Considered and can be adopted if maintainers prefer it.

**KTD3: Tool is read-only and additive.** It is registered through the existing
`build_cc_inventory_tools()` factory, so it auto-attaches to the agent with no change to
agent construction. This keeps the blast radius to two new functions plus prompt text.

**KTD4: Graceful empty-state contract.** The tool distinguishes "no rankings exist yet"
from "request failed" and returns a typed result the agent can act on, satisfying R4.

---

## High-Level Technical Design

The new tool slots into the existing request path. Nothing in the auth or transport layer
changes; only a new client method, a new tool wrapper, and prompt guidance are added.

```mermaid
sequenceDiagram
    participant U as City user (chat)
    participant A as Advisor agent
    participant T as get_hiap_ranked_actions (new tool)
    participant C as CityCatalystClient (existing)
    participant CC as CityCatalyst main app
    participant DB as HIAP ranking tables

    U->>A: "What should we prioritize, and why?"
    A->>T: call(inventory_id, action_type, language)
    T->>C: get_hiap_actions(...)
    Note over C,CC: reuse existing user-token + auto-refresh auth
    C->>CC: GET /api/v1/inventory/{id}/hiap?actionType&lng (Bearer JWT)
    CC->>DB: read persisted rankings
    DB-->>CC: ranked actions (or empty)
    CC-->>C: rankedActions / unrankedActions / scores
    C-->>T: parsed result (or empty-state signal)
    T-->>A: structured ranking data
    A-->>U: plain-language explanation of priorities
```

Directional guidance for reviewers, not an implementation specification.

---

## Implementation Units

### U1. HIAP rankings client method in `CityCatalystClient`

- **Goal:** Add a method that fetches a city's existing HIAP rankings from the main app
  and returns a parsed, typed result (including a clear empty state).
- **Requirements:** R1, R2, R3, R4
- **Dependencies:** none
- **Files:**
  - `climate-advisor/service/app/services/citycatalyst_client.py` (modify: add method)
  - `climate-advisor/service/tests/test_citycatalyst_client.py` (modify: add tests)
- **Approach:** Add `get_hiap_actions(inventory_id, action_type, language, token)` mirroring
  the existing `get_inventory()` method. Call `GET /api/v1/inventory/{inventory}/hiap`
  with query params `actionType` and `lng` via the existing `get_with_auto_refresh()`
  helper so token refresh / 401-retry behavior is inherited. Parse `rankedActions`,
  `unrankedActions`, and score fields from the response envelope. Treat an empty
  `rankedActions` list (or the main app's no-ranking response) as a distinct, non-error
  empty-state result rather than raising.
- **Patterns to follow:** `get_inventory()` and `get_with_auto_refresh()` in the same file;
  match their error handling, logging, and return-typing conventions.
- **Test scenarios:**
  - Happy path: a mocked 200 with several ranked actions returns a parsed structure with
    action name, rank, type, and explanation/detail fields preserved in order.
  - Query construction: the request is issued to the correct path with `actionType` and
    `lng` query params for each action type (mitigation, adaptation).
  - Empty state (R4): a mocked response with no rankings returns the typed empty-state
    result, not an exception.
  - Auth refresh: a mocked 401 then 200 triggers exactly one token refresh and succeeds
    (reuses the existing auto-refresh path: assert it is exercised, not reimplemented).
  - Failure path: a mocked 5xx surfaces as the client's standard error type/logging,
    consistent with sibling methods.
- **Verification:** New tests pass; the method returns parsed rankings for a populated
  inventory and the empty-state signal for an un-prioritized one, without new auth code.

### U2. Register `get_hiap_ranked_actions` agent tool

- **Goal:** Expose the client method to the agent as a callable tool that auto-registers
  through the existing factory.
- **Requirements:** R1, R3, R4, R6
- **Dependencies:** U1
- **Files:**
  - `climate-advisor/service/app/tools/cc_inventory_wrappers.py` (modify: add tool to
    `build_cc_inventory_tools()`)
  - `climate-advisor/service/tests/test_cc_inventory_tool.py` (modify: add tests)
- **Approach:** Add a `@function_tool`-decorated async function inside
  `build_cc_inventory_tools()` alongside the existing four wrappers, and append it to the
  factory's returned list so `agent_service.py`'s `tools.extend(...)` picks it up with no
  change to agent construction (R6). The tool accepts `inventory_id`, `action_type`, and
  optional `language` (defaulting to the conversation language), calls the U1 client
  method, and returns a compact, agent-friendly structure. On the empty state, return a
  clear message the agent can relay (e.g., "no rankings computed yet for this inventory").
  Write a precise tool docstring/description, since it is the agent's only signal for *when* to
  call this tool, so it must state that it returns **existing** rankings and does not
  trigger new prioritization.
- **Patterns to follow:** The four existing wrappers in `build_cc_inventory_tools()`
  (signature style, docstring shape, error-to-message handling, token/credential access).
- **Test scenarios:**
  - Happy path: invoking the tool with a populated inventory returns a structure
    containing top ranked actions with name, rank, and explanation, for a given action type.
  - Default language: when `language` is omitted, the conversation/default language is used
    in the downstream call.
  - Empty state (R4): an un-prioritized inventory yields a clear "no rankings yet" message
    rather than an error or an empty silent result.
  - Registration: the tool is present in the list returned by `build_cc_inventory_tools()`
    so it attaches to the agent (assert membership; no `agent_service.py` edit required).
  - Failure path: a client error surfaces as a graceful tool-level message, consistent with
    sibling tools, never an unhandled exception into the agent loop.
- **Verification:** The agent's tool set includes `get_hiap_ranked_actions`; calling it
  returns rankings for a populated inventory and a graceful signal otherwise.

### U3. Agent prompt guidance for explaining rankings

- **Goal:** Teach the agent when to call the new tool and how to explain ML-derived ranks
  in plain, non-technical language, honoring the conversation language.
- **Requirements:** R5
- **Dependencies:** U2
- **Files:**
  - `climate-advisor/prompts/default.md` (modify: add guidance; confirm during
    implementation whether `inventory_context.md` or `data_analysis.md` is the better host)
  - `climate-advisor/service/tests/test_stationary_energy_llm_prompt.py` or a sibling
    prompt test (modify/add: assert the guidance is present and budgeted)
- **Approach:** Add concise guidance that: (a) directs the agent to call
  `get_hiap_ranked_actions` when the user asks about priorities, what to do next, or *why*
  an action matters; (b) instructs it to explain ranks in plain language tied to the city's
  context (risk exposure, emissions profile) rather than exposing model internals;
  (c) reminds it the ranks come from CityCatalyst's prioritization model and that it should
  suggest running prioritization when none exist; (d) preserves the user's language. Keep
  the addition within the existing prompt-budget conventions.
- **Patterns to follow:** Existing tool-usage guidance in `climate-advisor/prompts/` and
  the prompt-budget discipline enforced by `service/app/utils/prompt_budget.py`.
- **Test scenarios:**
  - Presence: the prompt loaded by the agent contains the HIAP-tool guidance (assert
    substring/section exists).
  - Budget (if covered by existing tests): the augmented prompt stays within the
    established token budget.
  - Test expectation note: prompt content is largely non-behavioral; behavioral coverage
    of tool invocation lives in U2. Limit U3 tests to presence + budget.
- **Verification:** With the guidance in place, a manual or e2e chat asking "what should we
  prioritize and why?" causes the agent to call the tool and produce a grounded, plain-
  language explanation in the conversation language.

---

## Scope Boundaries

**In scope:** Reading and explaining a city's *existing* HIAP rankings in the advisor chat,
via the main app, with graceful empty-state handling and prompt guidance.

### Deferred to Follow-Up Work
- Triggering a *new* prioritization job from chat (HIAP ranking is async; doing it mid-turn
  is a separate, larger design problem).
- Surfacing per-action ML score breakdowns / feature importance (e.g. SHAP values); the
  current persisted/served data exposes `rank` but not score components.
- A dedicated service-key internal endpoint for service-to-service HIAP reads (see
  Alternatives); adopt only if maintainers prefer it over the user-token flow.
- Conversational access to full HIAP **implementation plans** (Plan Creator output), as
  opposed to the ranked-action list.

**Out of scope:** Any change to the HIAP service, the ranking algorithm, write operations,
or UI components.

---

## Alternatives Considered

- **Call the HIAP service directly from the advisor.** Rejected as the default: HIAP has
  no authentication, ranking is asynchronous (start → poll → fetch), and the caller must
  supply city emissions data. This would add latency and coupling inside a chat turn and
  duplicate orchestration the main app already performs.
- **Add a dedicated internal endpoint** `GET /api/v1/internal/ca/hiap/{inventory}` that
  accepts the `X-CA-Service-Key` directly (no user-token exchange). Architecturally cleaner
  for server-to-server reads and worth considering, but it requires new main-app code and
  is not necessary to ship the feature. Recommended as a fast-follow if maintainers want to
  reduce the per-call token exchange.
- **Surface rankings via the existing MCP server instead of an agent tool.** The MCP server
  already has an in-process `get_climate_action_plans` tool, but it serves external MCP
  clients and the conversational advisor is a separate runtime (OpenAI Agents SDK). Adding
  the capability where the advisor agent actually lives is the direct fit.

---

## Risks & Dependencies

- **Endpoint contract drift.** The plan depends on the response shape of
  `GET /api/v1/inventory/{inventory}/hiap`. *Mitigation:* U1 parses defensively and is
  covered by tests against a mocked contract; implementer should confirm the live shape.
- **Prompt over-eagerness.** The agent may call the tool when not needed. *Mitigation:* a
  precise tool description and targeted prompt guidance (U2/U3); tune during e2e testing.
- **Language coverage.** Explanations are persisted per language; a requested language may
  not exist yet for a given ranking. *Mitigation:* tool returns what exists and the agent
  falls back gracefully; full per-language backfill is out of scope.
- **Dependency:** Requires the main app reachable from the advisor with valid
  `CC_SERVICE_API_KEY`, already true for existing inventory tools, so no new dependency.

---

## System-Wide Impact

- **Services touched:** `climate-advisor` only (code). The main app is consumed via an
  existing endpoint; HIAP is untouched.
- **Operations:** No new env vars, migrations, or infra. Reuses existing service-key config.
- **Security:** No new auth surface; read-only; user-scoped JWT limits data access to what
  the user can already see.
- **Maintainers / reviewers:** Review concentrated in two Python files plus prompt text,
  with new unit tests in the established `service/tests/` layout.

---

## Sources & Research

- Codebase audit, 2026-06-22 (see `docs/feature-research-2026-06-22.md` for the broader
  exploration this proposal grew from).
- Verified anchors:
  - Advisor tool registration: `climate-advisor/service/app/services/agent_service.py`,
    `climate-advisor/service/app/tools/cc_inventory_wrappers.py`
  - Advisor → main app client/auth: `climate-advisor/service/app/services/citycatalyst_client.py`
  - Main app rankings endpoint: `app/src/app/api/v1/inventory/[inventory]/hiap/route.ts`
  - Main app persistence: `app/src/models/HighImpactActionRanking.ts`,
    `app/src/models/HighImpactActionRanked.ts`
  - Internal CA auth: `app/src/app/api/v1/internal/ca/user-token/route.ts`

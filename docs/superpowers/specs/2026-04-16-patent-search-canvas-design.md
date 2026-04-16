# Patent Search Canvas — Design Spec

**Date:** 2026-04-16
**Status:** Approved for implementation planning
**Working name:** flowleap Search (placeholder — final name TBD)
**Built on:** chatbot (Next.js + AI SDK + Vercel AI Gateway + Neon Postgres)
**Powered by:** flowleap-backend (USPTO + EPO/WIPO + BigQuery + OpenAlex + Wayback)

---

## 1. Executive Summary

A node-based, AI-native patent search canvas. Users drop typed smart cards (Search, Patent, Family, Citations, Chart, NPL, Translate, Summarize, Report, etc.) onto an infinite spatial canvas styled after Eden.so. Cards connect via curved edges that look like visual annotations but **carry typed data** when both endpoints are smart cards. A right-docked AI co-pilot sees the entire canvas, can `@-reference` any card as context, and can spawn / wire / re-run cards from natural-language commands. A "Deep Research" mode auto-builds entire investigation sub-graphs from a single prompt.

Positioning: **Lens.org-grade patent search, rendered as an AI-native node canvas.** Beats Lens.org / PatSnap / Espacenet on conversational ergonomics, spatial cognition, and cross-document synthesis. Patent-attorney workflows (invalidity, FTO, patentability) become saved templates rather than the entire product, broadening the addressable market while keeping firm-grade rigor (cite-anchoring, audit log, .docx export, DPA path).

---

## 2. Goals & Non-Goals

### Goals (v1)

- A spatial canvas where patent search becomes composable across USPTO, EPO/WIPO, BigQuery (JP/CN/KR), OpenAlex (NPL), and Wayback Machine
- Typed smart cards with auto-running data flow when wired to compatible upstream cards
- AI co-pilot dock with `@`-mention context and `/`-slash commands
- Deep Research mode that auto-builds full sub-graphs from a single prompt
- 5 built-in templates: Quick Prior Art, Landscape Report, Competitor Watch, Invalidity, FTO
- Cite-anchored AI output (no hallucinated patent numbers; every claim traceable to a card)
- Multi-tenant SaaS with single-user mode + invite-link collaboration
- Export: PDF (patent), CSV/RIS (collection), .docx (report)
- Audit log for legal-grade defensibility

### Non-Goals (v1)

- Real-time multiplayer cursors (deferred to v2)
- Mobile / tablet support (desktop-first; degrade gracefully)
- Self-serve template marketplace (curated only in v1)
- API access for customer integrations (v2)
- IP management system integrations (CPA, AppColl, FoundationIP) — backlog
- Litigation docket monitoring (backlog)

---

## 3. Target Users

| Tier | Audience | Primary need | ARPU |
|---|---|---|---|
| Free / Pro | Inventors, R&D engineers, IP analysts, students, journalists, investors | Fast, beautiful patent search; novelty checking; landscape exploration | $30–60/mo |
| Team / Firm | IP boutiques, corporate IP teams | Same product + shared canvases, audit log, .docx export, DPA, SSO/SOC2 path | $300–800/seat/mo |
| Enterprise | AmLaw 100 firms, Fortune 500 IP departments | BYO-cloud, dedicated tenant, custom LLM keys | $50k+ ACV |

Beachhead is Team/Firm. Free tier exists for viral growth + demo. Enterprise is the upsell path once the SaaS product has 5–10 reference customers.

---

## 4. Information Architecture

```
Org (Clerk) ── single-user defaults to "personal" org
  └─ Canvas         ← top-level work unit (replaces "matter" / "investigation")
      ├─ Cards      (smart + plain)
      ├─ Edges      (visual annotations; data-flow when both endpoints are typed)
      └─ Threads    (one or more co-pilot conversations attached to the canvas)
  └─ Templates      (saved canvases that duplicate as starting points; system + user-saved)
  └─ Pinned         (patents/searches/canvases reused across canvases)
```

**Left sidebar:** logo + `+ New canvas`; icon row (Home / Star / Library / Search); Recents (5); Workspace tree (current canvas expanded with card-type counts); Templates; Pinned; bottom (trash / billing / settings / org switcher).

**Canvas top bar:** breadcrumb (org / canvas) · "Edited Xs ago" · Share · Pin · Star · Info · ⋯

**Canvas main:** infinite zoomable canvas with dot-grid background. Bottom-center floating toolbar (pointer · `+` add · ✦ AI generate · A text · ▭ shape · ⊞ frame · 📁 folder · ▶ Run · 💾 Save as template). Bottom-left zoom controls. Right side is mutually exclusive — Inspector panel (when a node is selected) OR Chat dock (when toggled). Persistent toggle button on right edge.

---

## 5. Card Catalog

### Smart cards (typed, executable, patent-domain)

⭐ = ships in v1, ◯ = v2

| Card | Input | Output | Body | Inspector |
|---|---|---|---|---|
| ⭐ 🔍 Search | `Query` + filters | `PatentList` | Tabs Patents/NPL/Inventors · paginated rows · count badge | Query, sources (USPTO/EPO/BQ-multi), date, jurisdictions, IPC, sort, limit |
| ⭐ 🧠 Query Builder | NL prompt | `Query` | Generated query string + diff vs previous | NL prompt, target syntax (CQL/USPTO), edit-and-lock |
| ⭐ 📚 NPL / Scholar | `Query` + filters | `PaperList` | Paper rows | Sources (OpenAlex/arXiv/SemanticScholar), date, type |
| ⭐ ⏳ Wayback | URL + date range | `ArchivedPageList` | Snapshot rows + thumbnails | URL, snapshot date range |
| ⭐ ⬆ File / Doc | (upload) | `Document` | Filename + extracted-text preview | OCR toggle, language hint |
| ⭐ 📄 Patent | `PatentRef` | `Patent` | Tabs: Bib / Claims / Description / Family / Citations / Legal | Patent number, default tab |
| ⭐ 📋 Collection | `PatentList` (drag/drop) | `PatentList` | Patent rows + count | Name, sort, dedupe-by (number/family) |
| ⭐ 📊 Chart | `PatentList` \| `PaperList` | (visual) | SVG chart | Type (year/applicant/jur/IPC), bin size |
| ⭐ 🌳 Family | `PatentRef` | `PatentList` | Member rows + mini tree viz | Scope (simple/extended), jurisdictions |
| ⭐ 🕸 Citation Graph | `PatentRef` \| `PatentList` | `PatentList` | Force-directed mini-render | Direction (back/fwd/both), depth, collapse-by-family |
| ⭐ ⚖ Legal Status | `PatentRef` \| `PatentList` | `StatusList` | Timeline by jurisdiction | Date range |
| ⭐ 🌐 Translate | text \| `PatentRef` | `TranslatedText` | Translated content | Source lang (auto), target (en) |
| ⭐ ✦ Summarize | `PatentRef` \| `PatentList` \| text | `SummaryText` | Markdown summary | Style (exec/technical/plain), length |
| ⭐ 🔬 Claim Extractor | `PatentRef` + claim # | `StructuredClaim` | Element list | Patent ref, claim numbers |
| ⭐ 📝 Report Draft | mixed (refs + queries + notes) | `ReportDoc` | Editable markdown · cite-anchored | Template (memo/landscape/exec), sections |
| ⭐ ⊕ Merge | 2+ `PatentList` | `PatentList` | Merged count + dedupe stats | Dedupe-by (number/family) |
| ⭐ 🔀 Filter | `PatentList` | `PatentList` | Filter chips + filtered count | Filters (date, jur, IPC, applicant) |
| ◯ 👤 Applicant / Inventor | `EntityRef` | `EntityWithPortfolio` | Profile + portfolio rows | Entity name/ID, jurisdiction filter |
| ◯ 🏷 Classification | `IPCCode` | `PatentList` + meta | Class info + filing counts | IPC/CPC code, depth |
| ◯ 🔄 Compare | 2+ `PatentRef` | (visual) | Side-by-side or N-way diff | Sections (claims/desc/figs) |
| ◯ 🔁 Loop | `List` + sub-graph ref | `List of outputs` | Item count + progress | Sub-graph selection, parallelism |
| ◯ 🚦 Branch | any + condition | routed output | Condition state | Condition expression |

### Plain cards (Eden-style; v1)

📝 Note (markdown) · 💬 Chat (workspace-context co-pilot — also lives in dock) · 🔗 Link (URL preview) · 🖼 Image (OCR-able) · 🟨 Sticky · `#` Section header · ▭ Shape (rect / circle / arrow / line) · ⊞ Add from workspace (embed any existing item)

---

## 6. Connection / Data-Flow Semantics

1. **Default = visual annotation.** Any line between any two cards is just a curved gray line — Eden-style — with no execution effect.
2. **Typed promotion.** When you draw a line from a smart card whose **output** type matches an **input** type on the destination smart card, the line auto-promotes to a typed data wire. Visual: hover shows arrow; slight darker tint. Inspector on the destination shows the wire as a "linked input" instead of manual config.
3. **Auto-run on data change.** Once wired, downstream nodes re-run when upstream data changes. Streamed results render into card body as they arrive. Cascading re-runs are debounced (300 ms) and respect the cache: if upstream `output_hash` is unchanged after re-execution, downstream re-runs are skipped. Per-card "auto-run" can be toggled off in the inspector for expensive nodes (forces manual ▶).
4. **Multi-input slots.** Nodes that accept multiple inputs (Merge, Compare, Report Draft) show input slots in their inspector; users drag from a source to a slot.
5. **Drag-off (the killer move).** Drag a row out of a Search result body → creates a standalone Patent card + dashed annotation line back to the source Search. Patent runs independently; line is just a memory aid.
6. **Auto-spawn.** Right-click a Patent → "Show family" / "Show citations" / "Find similar" → spawns a connected smart card with the wire pre-made. Same when AI does it via chat command.
7. **Caching.** Each smart card caches its last successful output by input-hash. Re-running with identical inputs is instant + shows "cached Xs ago" badge. Cross-card sharing via `result_cache` table.
8. **Error / blocked states.** Failed node = red badge + body error message. Downstream nodes show "blocked" badge until upstream resolves. Right-click → retry.
9. **Type compatibility table** lives in code, not user-visible UI. Users discover compatibility by trying — incompatible drops just stay annotation-only.

### Type system (data carried on wires — internal)

`Query` · `PatentRef` · `PatentList` · `Patent` · `Paper` · `PaperList` · `Entity` · `IPCCode` · `Document` · `ArchivedPage` · `StructuredClaim` · `SummaryText` · `TranslatedText` · `ReportDoc` · `StatusList`

Each type has a Zod schema. Edge promotion checks output-type ⊂ input-type; assignable when source's output type matches target's expected input type (with documented coercions, e.g. a single `PatentRef` is assignable to a `PatentList` input as a list of one).

---

## 7. AI Co-Pilot Dock

Right-docked panel (280–320 px), toggleable via persistent button on the right edge. Mutually exclusive with the Inspector.

**Anatomy** (top-down): thread switcher → context pills row (`@`-mentioned cards, removable) → message stream (user / assistant / tool calls as collapsible blocks) → suggestion chips → input row with model selector ("Auto" by default).

**`@` mention picker:** lists every card on the current canvas + recent patents/searches/canvases. Selecting one stacks as a pill above input. Pills are the AI's context budget.

**`/` slash menu:** maps natural language to canvas-mutating actions.

### Slash command catalog (v1)

| Command | Effect |
|---|---|
| `/search <query>` | Spawn Search node + run |
| `/patent <number>` | Spawn Patent card |
| `/family @patent` | Spawn Family node wired to @-ref |
| `/cite @patent [back\|fwd\|both]` | Spawn Citation Graph |
| `/chart @list <type>` | Spawn Chart node |
| `/summarize @any [style]` | Spawn Summarize |
| `/translate @any [targetLang]` | Spawn Translate |
| `/explain @any` | Plain-English answer in chat (no new card) |
| `/improve-query @search` | Refine an existing Search's query |
| `/template <name>` | Instantiate a saved template at cursor |
| `/export @any <docx\|csv\|ris>` | Spawn export action |
| `/build <prompt>` | Deep Research mode — auto-build a sub-graph |

### Capabilities

- **READ:** enumerate cards on canvas, read each card's state and outputs
- **WRITE:** create new cards (with type-correct params) at sensible positions
- **WIRE:** draw connections (typed wires when output↔input types match)
- **RUN:** trigger smart card execution
- **ANSWER:** with cite-anchored prose — every patent/paper reference is a clickable `@`-ref back to the card it's grounded in

### Per-card chat (focused mode)

Right-click any card → "Chat with this card" (or 💬 icon on header) opens the dock with that card pre-pinned as the only `@`-context. Each canvas can have multiple persistent threads — switch via the dock header dropdown.

---

## 8. Tool Surface (AI SDK)

Two groups of tools, all defined with Zod schemas, used by the AI SDK in chatbot:

### Data tools (call flowleap-backend over HTTP with Org API Key)

```
searchPatents(query, sources[], filters)         → PatentList
searchNPL(query, filters)                        → PaperList
getPatent(number)                                → Patent (full)
getFamily(patentRef, scope)                      → PatentList
getCitations(patentRef, direction, depth)        → PatentList
getLegalStatus(patentRef)                        → StatusList
extractClaim(patentRef, claimNumber)             → StructuredClaim
buildQuery(naturalLanguage, syntax)              → Query
translateText(text|patentRef, targetLang)        → TranslatedText
summarize(content, style, length)                → SummaryText
searchWayback(url, dateRange)                    → ArchivedPageList
```

### Canvas mutation tools (call canvas runtime in chatbot)

```
getCanvasState()                                  → CanvasSnapshot
getCardData(cardId)                               → CardState
addCard(type, position, params)                   → cardId
wireCards(sourceCardId, targetCardId, slot?)      → edgeId
updateCardParams(cardId, params)                  → void
runCard(cardId)                                   → outputData
runGraph(rootCardId?)                             → void (streams)
addAnnotation(text|sticky, position, color?)      → cardId
```

The AI receives current canvas state in the system prompt (compressed snapshot of cards + edges) and decides which tools to call. Tool calls render in chat as collapsible blocks; outputs stream back into the affected cards.

### New endpoints to add to flowleap-backend

- `POST /v1/wayback` — Internet Archive CDX/Memento API wrapper
- `POST /v1/translate` — LLM-mediated text translation (JP/CN/KR → EN)

(Everything else maps to existing routes: `patent-search`, `patent-search-uspto`, `patent-search-bq`, `patent-rag-search`, `patent-semantic-search`, `npl-search`, `academic-search`, `citation-search`, `legal-search`, `analyze-claim`, `build-patent-query`, `build-uspto-query`, `patent-analytics-viz`, `ocr`.)

---

## 9. Deep Research Mode

- **Trigger:** `✦ AI` button in toolbar OR `/build <prompt>` in chat
- **Input:** a single prompt: *"Build me a landscape canvas for solid-state battery anodes 2018–2024"*
- **Plan phase:** AI emits an execution plan as a checklist (visible in chat) — what cards, what queries, what charts
- **Execute phase:** AI spawns cards in real-time on canvas; results stream into bodies as they arrive; user watches the canvas populate
- **Output:** a fully populated canvas + a Report Draft card + every claim cite-anchored
- **Time budget:** 5–15 min; user can interrupt / pause / refine mid-flight
- **Audit:** every action is a tool call in the chat log — defensible and replayable
- **Templates layer:** common Deep Research recipes (Quick Prior Art, Landscape Report, Competitor Watch, Invalidity, FTO) are *named templates* — `/template invalidity` does the same thing as `/build` but with a tighter, pre-tuned plan and standard output structure

---

## 10. Cite-Anchoring & Defensibility

Non-negotiable for legal-grade work.

- System prompt instructs: *"Every patent or paper you reference must be cited as `@card:<id>` — never invent patent numbers, claim text, or dates."*
- Tools always return data with stable IDs; the AI prose includes `@card:<id>` markers that render as clickable pills in the chat
- If the AI has nothing in context to cite, it must say so — never bluff
- UI shows an **"unverified" red badge** if the AI emits a patent number not present in any context card or tool result
- **Audit log** records: prompt + context cards + tool calls + final response (immutable per turn) — exportable as CSV per canvas for clients or regulators

---

## 11. Model Routing (via Vercel AI Gateway)

| Mode | Model | When |
|---|---|---|
| Auto (default) | Haiku 4.5 / Gemini Flash | Conversational replies, short tool chains |
| Auto | Sonnet 4.6 | Multi-tool reasoning, claim analysis, search refinement |
| Auto | Opus 4.6 | Deep Research planning, long synthesis, drafting |
| Manual override | (user-picked from dropdown) | Power user |

Model selection is rule-based on (a) presence of multi-step tool plan, (b) total context tokens, (c) explicit user override.

---

## 12. Canvas Runtime

**Choice: Reactflow / xyflow** (MIT licensed).

**Why over tldraw v3:**
- MIT vs. tldraw v3's commercial license (zero licensing risk)
- Custom node API maps 1:1 to our typed smart cards (each card is a React component)
- Native edge handles map to typed wires; can be hidden for Eden-aesthetic
- Built-in pan/zoom/minimap/dot-grid background
- Production-scale precedent (n8n, Stripe, Inngest)

**Eden-aesthetic styling on top of Reactflow:**
- Round cards, soft shadows, curved bezier edges, hidden handles by default (visible on hover/drag)
- Section frames via Reactflow's subflow / group nodes
- Sticky notes via custom node type
- Floating toolbar + zoom controls overlaid on the Reactflow viewport

**Performance:** viewport culling + node virtualization to handle 200+ nodes (Eden likely faces the same ceiling).

---

## 13. Data Model (Neon Postgres via Drizzle, already in chatbot)

```
orgs            (id, clerk_org_id, plan, …)
users           (id, clerk_user_id, default_org_id, …)
canvases        (id, org_id, owner_id, name, cover_url, is_template,
                 shared_link_token?, shared_permissions jsonb, …)
cards           (id, canvas_id, type, position jsonb {x,y,w,h,z,rotation},
                 params jsonb, output jsonb, output_hash, status,
                 cached_at, error_message, …)
edges           (id, canvas_id, source_card_id, target_card_id,
                 source_handle?, target_handle?, is_data_flow bool, …)
threads         (id, canvas_id, name, scoped_card_id?, …)
messages        (id, thread_id, role, content jsonb, context_card_ids[],
                 tool_calls jsonb, audit jsonb, …)
pins            (id, user_id, target_type, target_id, …)
audit_log       (id, org_id, user_id, action, resource_type, resource_id,
                 payload jsonb, ts)
result_cache    (hash, output jsonb, source_tool, expires_at)
```

`cards.output` is the per-card cached output; `result_cache` is the cross-card content-addressed cache so two Search cards with identical params share a single cache entry.

---

## 14. Auth & Multi-Tenancy

- **Migrate chatbot Auth.js → Clerk** (1–2 weeks). Replace session middleware, add org switcher to sidebar, write a one-time migration script to map existing chatbot users to Clerk users.
- **Single-user mode:** every user gets a default "personal" org so the data model is uniform.
- **All resources scoped to org:** canvases, cards, edges, threads, audit_log.
- **Invite-link collab:** `canvases.shared_link_token` (random) + `canvases.shared_permissions` JSONB ({can_edit: bool, expires_at: timestamp?}). Visiting a share link creates a temporary canvas-level membership for the visitor's Clerk user — clean RBAC at the canvas boundary; no org-level pollution.
- **Service auth chatbot → flowleap:** flowleap already accepts `OrgApiKey` security scheme. Chatbot holds an org-scoped API key per org and forwards user/org context in headers.

---

## 15. Chatbot ↔ Flowleap-Backend Integration

```
┌─────────────────────────────────┐         ┌────────────────────────────┐
│  CHATBOT (Next.js / Vercel)     │         │  FLOWLEAP-BACKEND (Express) │
│  - Canvas runtime (Reactflow)   │         │  - /v1/patent-search        │
│  - Chat dock (AI SDK)           │  HTTP   │  - /v1/patent-search-uspto  │
│  - Auth (Clerk)                 │ ──────► │  - /v1/patent-search-bq     │
│  - Persistence (Neon/Drizzle)   │  Org    │  - /v1/npl-search           │
│  - AI SDK tools wrap flowleap   │  API    │  - /v1/build-patent-query   │
│  - Vercel AI Gateway routing    │  Key    │  - /v1/analyze-claim        │
└─────────────────────────────────┘         │  - /v1/translate (NEW)      │
                                            │  - /v1/wayback (NEW)        │
                                            │  - /v1/legal-search         │
                                            │  - /v1/citation-search      │
                                            │  Polar billing + caches     │
                                            └────────────────────────────┘
```

Each AI SDK tool in chatbot is a thin wrapper around a flowleap endpoint, with a Zod schema for the model's input + output transformation to canvas types.

---

## 16. Deployment Posture

- **v1:** Multi-tenant SaaS — chatbot on Vercel + Neon, flowleap-backend on its existing Docker infra. Vercel AI Gateway routes models.
- **v1.1:** Sign DPA, switch to OpenAI/Anthropic zero-retention endpoints, kick off SOC2 plan.
- **v2:** BYO-cloud — deploy chatbot to customer's Vercel + Neon project, BYO LLM keys, isolated flowleap tenant. Pricing $50k+ ACV.

---

## 17. Error Handling

- Per-card error states: red badge in header + error message in body
- Downstream cards show "blocked" badge until upstream resolves
- Right-click → retry (with optional param tweaks)
- Rate-limit handling: queued retries with exponential backoff + visible "throttled" badge (Redis-backed throttle already in flowleap)
- AI hallucination guard: tools return data with stable IDs; system prompt mandates `@card:<id>` citing; UI flags any patent number not in context as "unverified"

---

## 18. Testing Strategy

- **Unit:** Zod schemas for tool inputs; type-compatibility checker for edges
- **Integration:** tool implementations hit a staged flowleap instance with recorded fixtures
- **E2E:** Playwright (already in chatbot) — drop card, wire it, run it, assert output renders
- **AI evals:** golden-set of prompts → expected tool calls (catches model regressions as Vercel AI Gateway updates)
- **Visual regression:** card-rendering snapshots via Chromatic or Percy on the smart-card library

---

## 19. MVP Scope Cut

| In v1 (~14–18 weeks) | Out (v2) | Backlog |
|---|---|---|
| All ⭐ smart cards (16) | Applicant / Inventor / Classification cards | Mobile-native app |
| All plain cards | Compare / Loop / Branch | Slack/Teams integration |
| Chat dock with `@`, `/`, multi-thread, per-card chat | Self-serve template marketplace | Litigation docket monitoring |
| Deep Research mode + 5 built-in templates | API access for customers | IP management system integrations (CPA, AppColl, FoundationIP) |
| Export: PDF / CSV / RIS / .docx | Real-time multiplayer cursors | |
| Share-by-link (read-only + co-edit) | Mobile/tablet view | |
| Clerk migration + Polar billing | | |
| Audit log + cite-anchoring | | |

---

## 20. Pricing Scaffold (informs scope, not finalizing now)

- **Free** — 1 canvas, capped queries/day, no export, watermarked share
- **Pro ($30–60/mo)** — unlimited canvases, export, full chat, no watermark
- **Team / Firm ($300–800/seat/mo)** — shared org, invite collab, audit log, DPA, .docx export, SSO/SOC2 path
- **Enterprise (BYO-cloud)** — dedicated tenant, custom LLM keys, $50k+ ACV

---

## 21. Open Risks

| # | Risk | Mitigation |
|---|---|---|
| 1 | Reactflow performance at 200+ nodes | Viewport culling + node virtualization |
| 2 | Deep Research cost ($1–5/run with Opus) | Auto-mode routing + per-tier rate limits + result caching |
| 3 | Citation hallucination | Tool design returns IDs · system prompt mandates citing · UI "unverified" badge · audit log |
| 4 | EPO/USPTO rate limits under heavy use | Redis-backed queue with backoff (already in flowleap) |
| 5 | Wayback ToS for archived product pages | Use official IA APIs; document attribution |
| 6 | Empty-canvas intimidation | Onboarding tour + prominent "Start from template" |
| 7 | Auth.js → Clerk migration data integrity | Dry-run script + per-user verification |

---

## 22. Glossary

- **Canvas** — A top-level work unit; a spatial document containing cards, edges, and chat threads.
- **Card** — A node on the canvas. Either a *smart card* (typed, executable, patent-domain) or a *plain card* (Eden-style: note, chat, link, image, sticky, header, shape).
- **Edge** — A connection between two cards. Visual annotation by default; auto-promotes to a typed data wire when both endpoints are smart cards with compatible output↔input types.
- **Smart card** — A typed card with declared input + output types, an execute function, body UI, and inspector config.
- **Plain card** — An Eden-style generic card with no execution semantics.
- **Inspector** — Right-side panel showing config + metadata for the currently selected card.
- **Chat dock** — Right-side panel with the AI co-pilot. Mutually exclusive with the Inspector.
- **Thread** — A persistent chat conversation attached to a canvas; canvases can have multiple threads.
- **Template** — A saved canvas that can be duplicated as a starting point for new work.
- **Deep Research** — Mode where AI auto-builds a sub-graph from a single prompt, spawning cards and wiring them in real-time.
- **Cite-anchoring** — The contract that AI prose must cite every patent/paper claim back to a card via `@card:<id>`; enforced by system prompt + UI verification.

---

## 23. Appendix A — Type-Compatibility Matrix

Source output type → assignable to these target input types:

| Source output | Assignable to |
|---|---|
| `Query` | Search.input · NPL.input |
| `PatentRef` | Patent.input · Family.input · Citations.input · LegalStatus.input · ClaimExtractor.input · Translate.input · Summarize.input |
| `PatentList` | Collection.input · Chart.input · Citations.input (multi) · LegalStatus.input (multi) · Filter.input · Merge.input · Summarize.input · ReportDraft.input |
| `Paper` | Summarize.input · Translate.input |
| `PaperList` | Chart.input · ReportDraft.input |
| `Document` | Summarize.input · ClaimExtractor.input (if it contains claim text) |
| `StructuredClaim` | QueryBuilder.input (used as basis for query construction) · ReportDraft.input |
| `SummaryText` / `TranslatedText` | ReportDraft.input · (display-only otherwise) |
| `StatusList` | ReportDraft.input · (display-only otherwise) |

Coercions:
- A single `PatentRef` is assignable to a `PatentList` input as a list of one.
- A `Document` containing extracted claim text is assignable to `ClaimExtractor.input`.

---

## 24. Appendix B — Built-in Templates (v1)

| Template | Triggered by | Auto-builds |
|---|---|---|
| Quick Prior Art | `/template quick-prior-art "<idea>"` | Query Builder → Search (multi-jur) → NPL Search → Merge → Filter (date) → Summarize → Note |
| Landscape Report | `/template landscape "<tech area>"` | Query Builder → Search (broad) → Chart by year + applicant + jur + IPC → Citation Graph (top 5) → Report Draft |
| Competitor Watch | `/template watch "<assignee>"` | Search (assignee filter) → Filter (date last 12mo) → Chart by year → Note (commentary) |
| Invalidity | `/template invalidity "<patent>" "<claim#>"` | Patent (asserted) → Claim Extractor → Query Builder → Search (multi-jur, date < priority) → NPL Search → Wayback (if URL given) → Merge → Filter → Summarize (top 5) → Report Draft |
| FTO | `/template fto "<product spec>"` | Doc upload → Claim Extractor (LLM extracts product features as claim-like) → Query Builder → Search (multi-jur, granted only) → Filter (active legal status) → Chart by jurisdiction → Report Draft |

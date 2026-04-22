# Agent Forge Skill — Design Spec
**Date:** 2026-04-21
**Status:** Approved
**Location:** `~/Claude Code Skills/Agent Builder/agent-forge.md`

---

## Overview

`agent-forge` is a Claude Code skill that takes a single keyword phrase (e.g., "ai agent for real estate") and guides the user end-to-end from market research through deployment. It is the **lifecycle coordinator** — it owns research, tool scouting, checkpoint gating, and the deploy/sell fork. Everything else delegates to existing skills.

**Invocation:**
```
/agent-forge ai voice agent for banks customer support
```

---

## Architecture

### Approach
Checkpointed pipeline with existing skill hooks (Approach 3). The skill owns what no other skill does — live market research, tool scouting, domain gap analysis, and full agent lifecycle orchestration. It delegates planning, building, and implementation to existing skills.

### Pipeline

```
Phase 0 │ AUTONOMY GATE      — hands-on / key-gates-only / full-auto
Phase 1 │ MARKET RESEARCH    — live WebSearch: landscape, competitors, communities, gaps
Phase 2 │ TOOL SCOUT         — live WebSearch: latest tools + curated stack recommendation
         ├── GATE 1: Approve research findings → proceed to planning
Phase 3 │ PLANNING           — delegates to brainstorm → writing-plans
         ├── GATE 2: Approve build plan → proceed to setup
Phase 4 │ TOOL SETUP         — interactive checklist, setup guidance, verification
Phase 5 │ BUILD              — delegates to superbuilder (simple) or hive (complex)
Phase 6 │ BATTLE TEST        — 4-track validation suite → battle-test-report.md
         ├── GATE 3: Deploy fork question
Phase 7A │ PERSONAL DEPLOY   — Docker, hosting, monitoring, runbook.md
Phase 7B │ COMMERCIAL LAUNCH — packaging, pricing, marketplace, onboarding, go/no-go list
```

### Hard Checkpoint Gates (always pause regardless of autonomy mode)
1. **Gate 1** — After Phase 1+2: present research synthesis, await approval
2. **Gate 2** — After Phase 3: present build plan, await approval
3. **Gate 3** — Before Phase 7: ask deploy vs. sell fork

---

## Phase Specifications

### Phase 0 — Autonomy Gate
Ask the user at the start:
> "How much do you want to be involved between phases?"
> - A: Hands-on — pause and check in at every step
> - B: Key gates only — autonomous within phases, hard stops at Gates 1/2/3
> - C: Full auto — run everything, only stop at the 3 gates

Store the choice and apply it throughout all phases.

---

### Phase 1 — Market Research

Five parallel research tracks using WebSearch + WebFetch:

| Track | Focus | Sources |
|---|---|---|
| Landscape | Existing agents/products, pricing, tech stack clues, user complaints | Google, ProductHunt, G2 |
| Community pulse | Frustrations, requests, praise | Reddit (domain subs + r/artificial + r/entrepreneur), HN, PH comments |
| Gap analysis | Cross-reference what exists vs. what people want | Synthesis of Track 1 + 2 |
| Trend signal | Hot sub-niches, enterprise hiring signals, regulatory changes (last 90 days) | News, blogs, LinkedIn job posts |
| Revenue benchmarks | Pricing data, revenue disclosures, earning threads | Google, Reddit, Indie Hackers |

**Gate 1 Synthesis Output:**
```
DOMAIN: [input phrase]
TOP 5 COMPETITORS: [name, positioning, key weakness]
KEY GAPS: [ranked list with evidence quotes]
HOTTEST SUB-NICHE: [recommendation + why]
REVENUE SIGNAL: [data points]
RECOMMENDED FOCUS: [1-sentence sharp positioning]
```

---

### Phase 2 — Tool Scout

Runs in the same autonomy window as Phase 1. Appended to Gate 1 output.

**Discovery method:** Live search of GitHub trending, ProductHunt (last 30 days), Futurepedia, There's An AI For That, and official changelogs for Anthropic, OpenAI, Vapi, Retell, LangChain, CrewAI, n8n, Relevance AI.

**Opinionated default stacks:**

| Agent Type | Default Stack |
|---|---|
| Voice agent | Vapi + Claude + Twilio |
| Web/research agent | Claude + Browserbase + MCP |
| Customer support | Claude + Zendesk MCP or custom RAG |
| Document/data agent | Claude + LlamaParse + Qdrant |
| Workflow automation | n8n + Claude API |
| Multi-agent | Claude SDK + Hive skill pattern |

Agent type is detected from the input phrase via keyword matching (e.g., "voice" → voice agent, "survey/form/data" → document agent, "support/help/customer" → customer support). If no clear match, the skill asks the user to confirm the type before proceeding. Stack is selected then validated against latest tool releases.

**Sparse results fallback:** If live tool search returns fewer than 3 relevant results for a domain, fall back to the curated default stack and flag it: "I couldn't find newer tools specific to this domain — using the validated default stack. You can override any tool."

**Tool Scout Output:**
```
RECOMMENDED STACK: [tools + versions]
WHY THIS STACK: [1-2 sentences per tool]
NEWER ALTERNATIVES FOUND: [if any, with tradeoffs]
ESCAPE HATCH: user can override any tool choice
```

---

### Phase 3 — Planning (Delegate)

1. Invoke `brainstorm` skill — pass structured context: domain phrase, recommended focus, stack, key gaps
2. Invoke `writing-plans` skill — produces step-by-step implementation plan
3. **Gate 2:** Present plan with three options:
   - Approve → proceed
   - Revise → loop back into brainstorm with specific feedback
   - Scope down → trim to MVP and re-present

Agent-forge owns context handoff and gate only. No planning logic reimplemented here.

---

### Phase 4 — Tool Setup

1. Generate setup checklist from approved stack
2. For each item: ask if user has it (yes / no / unsure)
3. For missing items, offer: Guide me / Just the link / Skip for now
4. Generate verification script (stack-appropriate test API calls)
5. Run verification — debug inline if anything fails
6. **No build starts until all non-deferred blockers are verified green**

---

### Phase 5 — Build (Delegate)

Complexity detection from approved plan:
- **Simple (1-2 integrations):** Delegate to `superbuilder` — checkpoint-gated iterative build
- **Complex/multi-agent:** Delegate to `hive` — multi-agent with Planner, Coder, Debugger, Reviewer

User can override the complexity recommendation. Agent-forge resumes as lifecycle coordinator after build skill completes.

---

### Phase 6 — Battle Test

Four tracks, all domain and stack specific:

| Track | What It Tests | Volume |
|---|---|---|
| Functional | Core happy-path scenarios | 10-15 cases |
| Adversarial | Jailbreaks, hallucination traps, out-of-scope, conflicting instructions | 10+ cases |
| Performance | Latency, cost per query, consistency across 10 identical prompts | Benchmarks |
| UX | Ambiguous inputs, mid-conversation switches, incomplete requests, graceful failures | 8-10 cases |

- Each failing test triggers a fix → retest loop
- All four tracks must pass before Phase 7 (user can override with documented reason)
- Output: `docs/battle-test-report.md`

---

### Phase 7A — Personal/Internal Deploy

- Containerize: Docker with minimal alpine/distroless base
- Secrets management: `.env` + Doppler or AWS Secrets Manager
- Hosting recommendation: cheapest option meeting latency requirements (Railway, Fly.io, AWS Lambda, VPS)
- Monitoring: logging, error alerting, API cost tracking
- Output: `docs/runbook.md`

---

### Phase 7B — Commercial/Product Launch

Six-step guidance:
1. **Packaging** — name, positioning statement, 1-paragraph pitch (from gap analysis)
2. **Pricing** — model recommendation (per-seat / usage-based / flat) from revenue benchmarks
3. **Marketplace listing** — step-by-step for relevant platforms (Relevance AI, AgentStore, Zapier, direct SaaS)
4. **Onboarding flow** — first 5 minutes of new user experience
5. **Support baseline** — FAQ doc, error messages audit
6. **Launch checklist** — legal (ToS, privacy policy), tech (uptime SLA, rate limiting), marketing (1 launch post draft for relevant community)

---

## Deliverables Per Run

| Artifact | Phase | Path |
|---|---|---|
| Research synthesis | Gate 1 | (in-conversation) |
| Build plan | Gate 2 | `docs/build-plan.md` |
| Battle test report | Phase 6 | `docs/battle-test-report.md` |
| Runbook (deploy path) | Phase 7A | `docs/runbook.md` |
| Launch checklist (sell path) | Phase 7B | `docs/launch-checklist.md` |

---

## Constraints & Principles

- Skill stays under 500 lines — delegate, don't reimplement
- No hardcoded tool lists — tool scout always runs live
- All stacks have an escape hatch — user can override any recommendation
- No phase starts until its prerequisite gate is approved
- Battle test is non-optional — it can be overridden but not silently skipped
- Follows user's CLAUDE.md: no speculative features, cost-conscious, modular

---

## Skills Called

| Skill | Phase | Purpose |
|---|---|---|
| `brainstorm` | Phase 3 | Agent design ideation |
| `writing-plans` | Phase 3 | Implementation plan |
| `superbuilder` | Phase 5 | Simple agent build |
| `hive` | Phase 5 | Complex/multi-agent build |

---

## Out of Scope

- The skill does not maintain state between separate invocations (each run is a fresh pipeline)
- The skill does not publish to marketplaces automatically — it guides, user executes
- The skill does not manage billing or API quota for third-party tools

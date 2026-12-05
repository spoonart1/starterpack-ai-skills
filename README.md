# starterpack-ai-skills: AI Development Starter Pack & Multi-Agent Squad

**`must-skills/`** is a production-ready **software development starter pack** for AI coding agents (Google Antigravity, Claude Code, Cursor, and compatible agent runtimes). It bundles **21 curated engineering skills** inside [./must-skills](./must-skills), a pre-configured **7-agent engineering squad** ([./AGENTS.md](./AGENTS.md) and [./.agents](./.agents)), and the root skill-governance engine **[spoonart-duplicate-killer](./spoonart-duplicate-killer/SKILL.md)** to keep prompt context lean and conflict-free.

---

## What This Starter Pack Covers

Use `must-skills/` to bootstrap end-to-end product delivery with consistent standards across every layer of software engineering:

- **Product Discovery & UX Copywriting:** Structured PRDs, testable acceptance criteria, user stories, microcopy, and anti-AI-slop prose editing.
- **UI/UX & Web Frontend:** Intentional layout design systems, accessibility (WCAG AA contrast, keyboard/focus), UI state matrices, and responsive styling.
- **System Architecture & Code Craft:** C4 diagrams, ADRs, API contracts, work breakdown structures (WBS), minimal-diff refactoring, root-cause investigation, and clean comment hygiene.
- **Mobile Engineering (Android, Compose Multiplatform, iOS, React Native):** Full Jetpack Compose / CMP kit (MVI, Navigation 3, Room/Ktor/DataStore, build-logic guards), iOS Swift/SwiftUI, and React Native / Expo standards.
- **Backend, Database & Supabase / Postgres:** Postgres schema design, performance tuning, Edge Functions, Storage, Auth, and strict Row-Level Security (`(select auth.uid())`).
- **QA & Release Readiness:** Test plans, regression suites, Playwright automated E2E testing, Figma design-parity checks, bug reports, and Go / No-Go verification.
- **Defensive Security Auditing:** 6-phase source-first vulnerability audits, threat-surface hunting, validation scripts, and remediation specs.
- **Skill Governance & Token Optimization:** Automated overlap detection and lossless skill consolidation via `spoonart-duplicate-killer`.

---

## Skill Catalog by Area (`21` Starter Skills + `1` Governance Skill)

### 1. Product & UX Copywriting

| Skill | Purpose | Entry File |
| :--- | :--- | :--- |
| `prd-generator` | Generate Standard, Lean, or One-Pager PRDs with acceptance criteria and validation scripts | [SKILL.md](./must-skills/prd-generator/SKILL.md) |
| `ux-writing` | Write clear, accessible UI microcopy (CTAs, errors, empty/loading states, permissions) | [SKILL.md](./must-skills/ux-writing/SKILL.md) |
| `antislop-copywriting` | Eliminate AI-sounding filler, inflated claims, and repetitive patterns in product prose | [SKILL.md](./must-skills/antislop-copywriting/SKILL.md) |

### 2. UI/UX & Web Frontend

| Skill | Purpose | Entry File |
| :--- | :--- | :--- |
| `antislop` | Core Web UI/UX design rules (`R-01` to `R-40`), accessibility gates, and `DURING` / `AFTER` audit modes | [SKILL.md](./must-skills/antislop/SKILL.md) |

### 3. System Architecture & Code Quality

| Skill | Purpose | Entry File |
| :--- | :--- | :--- |
| `system-architecture-adr` | Design C4 architecture, ADRs, REST/webhook contracts, latency budgets, and multi-agent WBS | [SKILL.md](./must-skills/system-architecture-adr/SKILL.md) |
| `ponytail` | Enforce minimal diffs, YAGNI discipline, dependency restraint, and behavior-preserving refactors | [SKILL.md](./must-skills/ponytail/SKILL.md) |
| `antislop-code` | Standalone comment hygiene: remove obvious AI-slop comments while preserving domain context | [SKILL.md](./must-skills/antislop-code/SKILL.md) |
| `investigate-first` | Evidence-ranked root-cause investigation before modifying code on ambiguous bugs or regressions | [SKILL.md](./must-skills/investigate-first/SKILL.md) |

### 4. Mobile Engineering (Android / Jetpack Compose / CMP / iOS / React Native)

| Skill | Purpose | Entry File |
| :--- | :--- | :--- |
| `mobile-engineering` | Cross-stack mobile standards for React Native/Expo, Android Kotlin/Compose/CMP, iOS SwiftUI, and store readiness | [SKILL.md](./must-skills/mobile-engineering/SKILL.md) |
| `compose` | Entry-point lazy router for Jetpack Compose and Compose Multiplatform tasks | [SKILL.md](./must-skills/compose/SKILL.md) |
| `compose-architecture` | Compose/CMP module graph, MVI `BaseViewModel`, error tiers, Koin DI, and ComposeKit guard scripts | [SKILL.md](./must-skills/compose-architecture/SKILL.md) |
| `compose-feature` | End-to-end screen/destination slice workflow, `SavedStateHandle` drafts, scaffold scripts, and UI tests | [SKILL.md](./must-skills/compose-feature/SKILL.md) |
| `compose-ui` | State-read depth, Strong Skipping stability ladder, `LazyColumn` keys/`contentType`, tokens, and adaptive layouts | [SKILL.md](./must-skills/compose-ui/SKILL.md) |
| `compose-data` | DTO/domain/UiModel boundaries, Ktor bearer refresh, Room, DataStore, Paging 3, and offline-first caching | [SKILL.md](./must-skills/compose-data/SKILL.md) |
| `compose-platform` | `commonMain` sharing, interface+DI ports vs `expect`/`actual`, iOS SKIE interop, Desktop, and Web/Wasm | [SKILL.md](./must-skills/compose-platform/SKILL.md) |
| `compose-project` | Bootstrap, incremental kit adoption, Gradle convention plugins, version catalogs, and CI guard hooks | [SKILL.md](./must-skills/compose-project/SKILL.md) |
| `navigation-3` | Jetpack Navigation 3 migration, typed `NavKey` routes, deep links, adaptive scenes, and multiple back stacks | [SKILL.md](./must-skills/navigation-3/SKILL.md) |

### 5. Backend, Database & Supabase / Postgres

| Skill | Purpose | Entry File |
| :--- | :--- | :--- |
| `supabase` | Supabase CLI, Auth, Storage, Edge Functions, Realtime, and RLS implementation guides | [SKILL.md](./must-skills/supabase/SKILL.md) |
| `supabase-postgres-best-practices` | Postgres indexing, query tuning, connection pooling, schema design, and RLS `(select auth.uid())` optimization | [SKILL.md](./must-skills/supabase-postgres-best-practices/SKILL.md) |

### 6. QA & Testing

| Skill | Purpose | Entry File |
| :--- | :--- | :--- |
| `qa-test-planner` | Generate test plans, manual/regression test suites, Playwright E2E automation, Figma design-parity checks, and bug reports | [SKILL.md](./must-skills/qa-test-planner/SKILL.md) |

### 7. Security & Defensive Auditing

| Skill | Purpose | Entry File |
| :--- | :--- | :--- |
| `security-audit` | 6-phase source-first security audit covering web/API, auth, data isolation, mobile/IPC, cloud, and AI/LLM threats | [SKILL.md](./must-skills/security-audit/SKILL.md) |

### 8. Skill Governance & Token Optimization (Root)

| Skill | Purpose | Entry File |
| :--- | :--- | :--- |
| `spoonart-duplicate-killer` | Audit skill collections for duplicates, instruction collisions, and context-window bloat before adding or merging skills | [SKILL.md](./spoonart-duplicate-killer/SKILL.md) |

---

## Pre-Configured 7-Agent Engineering Squad

All orchestration contracts, recommended Gemini models, and skill precedence rules are defined in [AGENTS.md](./AGENTS.md) and registered in [.agents/skills.json](./.agents/skills.json).

| Agent ID | Focus Area | Definition |
| :--- | :--- | :--- |
| `product-manager` | PRDs, user stories, KPIs, UX copy specs | [product-manager.md](./.agents/agents/product-manager.md) |
| `lead-software-architect` | System architecture, DB/RLS contracts, task WBS, release sign-off | [lead-software-architect.md](./.agents/agents/lead-software-architect.md) |
| `frontend-engineer` | Production Web UI/UX, WCAG AA accessibility, Supabase client wiring | [frontend-engineer.md](./.agents/agents/frontend-engineer.md) |
| `mobile-engineer` | Android Native (Kotlin/Compose/CMP), iOS (SwiftUI), React Native / Expo | [mobile-engineer.md](./.agents/agents/mobile-engineer.md) |
| `qa-engineer` | Test plans, regression checklists, Playwright E2E automation, Figma parity, Go / No-Go checks | [qa-engineer.md](./.agents/agents/qa-engineer.md) |
| `code-reviewer` | Minimal-diff enforcement, comment hygiene, Postgres/RLS & Web UI audits | [code-reviewer.md](./.agents/agents/code-reviewer.md) |
| `security-engineer` | Source-first threat analysis, RLS isolation checks, 6-phase security audits | [security-engineer.md](./.agents/agents/security-engineer.md) |

---

## How to Install

### Prerequisites

#### 1. Context7 MCP (Required for All Agents)

This starter pack requires **Context7** so agents can fetch up-to-date official documentation for libraries, frameworks, SDKs, and CLIs before writing code. Instruct your agent to set up Context7 using [context7.com/get-started.md](https://context7.com/get-started.md):

```text
Read https://context7.com/get-started.md and set up Context7
```

#### 2. Playwright (Required for QA & Automation Testing)

Playwright is mandatory for `qa-engineer` and any project running live browser verification or automated E2E regression tests:

1. **Playwright MCP Server** (for AI-driven live browser inspection, screenshots, and console/network evidence):

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

2. **Playwright Test Runner** (for repeatable automated E2E and smoke regression suites in your project):

```bash
npm init playwright@latest
npx playwright test
```

### Option 1: Install the Full Starter Pack into Your Project (Recommended)

Clone this repository and copy `must-skills/`, `spoonart-duplicate-killer/`, `.agents/`, and `AGENTS.md` into your project root so your workspace immediately discovers all 22 skills and the 7-agent squad:

```bash
git clone https://github.com/spoonart1/starterpack-ai-skills.git /tmp/skills-starter-pack

# Copy starter pack into your project root
cp -R /tmp/skills-starter-pack/must-skills ./must-skills
cp -R /tmp/skills-starter-pack/spoonart-duplicate-killer ./spoonart-duplicate-killer
cp -R /tmp/skills-starter-pack/.agents ./.agents
cp /tmp/skills-starter-pack/AGENTS.md ./AGENTS.md

rm -rf /tmp/skills-starter-pack
```

> If your project already has an `AGENTS.md`, append or merge sections from `AGENTS.md` rather than overwriting existing project instructions.

### Option 2: Global Installation (Google Antigravity)

Install all skills globally so every workspace on your machine can load them automatically:

```bash
git clone https://github.com/spoonart1/starterpack-ai-skills.git /tmp/skills-starter-pack
mkdir -p ~/.gemini/config/skills

cp -R /tmp/skills-starter-pack/must-skills/* ~/.gemini/config/skills/
cp -R /tmp/skills-starter-pack/spoonart-duplicate-killer ~/.gemini/config/skills/spoonart-duplicate-killer

rm -rf /tmp/skills-starter-pack
```

### Option 3: Cherry-Pick Skills by Area (Lean Workspace Setup)

Copy only the domain directories your project needs into `.agents/skills/`:

```bash
git clone https://github.com/spoonart1/starterpack-ai-skills.git /tmp/skills-starter-pack
mkdir -p .agents/skills

# Example A: Web Frontend + Supabase + QA
cp -R /tmp/skills-starter-pack/must-skills/{antislop,antislop-code,ux-writing,ponytail,supabase,supabase-postgres-best-practices,qa-test-planner} .agents/skills/

# Example B: Android Jetpack Compose / CMP Mobile Track
cp -R /tmp/skills-starter-pack/must-skills/{mobile-engineering,compose,compose-architecture,compose-feature,compose-ui,compose-data,compose-platform,compose-project,navigation-3,investigate-first} .agents/skills/

# Example C: Security Audit + Duplicate Killer only
cp -R /tmp/skills-starter-pack/must-skills/security-audit .agents/skills/
cp -R /tmp/skills-starter-pack/spoonart-duplicate-killer .agents/skills/

rm -rf /tmp/skills-starter-pack
```

### Option 4: Claude Code, Cursor & Other Agent Runtimes

Copy or symlink individual skill folders from `must-skills/` and `spoonart-duplicate-killer/` into your tool's expected path:

- **Google Antigravity (workspace):** `.agents/skills/<skill-name>/SKILL.md` (or via [./.agents/skills.json](./.agents/skills.json))
- **Google Antigravity (global):** `~/.gemini/config/skills/<skill-name>/SKILL.md`
- **Claude Code:** `.claude/skills/<skill-name>/SKILL.md`
- **Cursor:** Copy skill guidelines into `.cursor/rules/<skill-name>.mdc`

---

## Quick Start Prompts

Once installed, trigger specific starter-pack workflows in chat:

- **Product & PRD:** *"Create a Lean PRD and UI microcopy spec for our onboarding flow using `prd-generator` and `ux-writing`."*
- **Architecture & Supabase:** *"Design the Postgres schema, RLS policies, and ADR for multi-tenant workspaces using `system-architecture-adr`, `supabase`, and `supabase-postgres-best-practices`."*
- **Web UI/UX Build or Audit:** *"Build the billing settings page with `antislop` (DURING mode) and verify contrast, states, and layout."*
- **Android / Jetpack Compose / CMP:** *"Use `mobile-engineering` and `compose` to add an offline-first detail screen with Navigation 3 and ViewModel state-matrix tests."*
- **QA & Playwright Automation:** *"Use `qa-engineer` with `qa-test-planner` and Playwright to create a Test Plan, run live browser verification, and automate the P0 smoke regression suite."*
- **Security Review:** *"Run a source-first security audit on `src/` and all RLS migrations using `security-audit`."*
- **Skill Deduplication:** *"Audit all skills in `.agents/skills` and `must-skills/` for duplicates and token waste using `spoonart-duplicate-killer`."*

---

## Repository Structure

```text
.
├── AGENTS.md                        # 7-agent orchestration flow, Gemini models & global precedence rules
├── README.md                        # Starter pack overview, covered areas & installation guide
├── .agents/
│   ├── skills.json                  # Skill discovery paths (must-skills/ + spoonart-duplicate-killer/)
│   └── agents/                      # 7 role definitions & bound skill lists
├── must-skills/                     # 21 production starter-pack skills across all development areas
└── spoonart-duplicate-killer/       # Skill audit, overlap analysis & deduplication meta-skill
```

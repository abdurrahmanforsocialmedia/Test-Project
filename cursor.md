# Cursor Project Guide

> **Project:** Test Project  
> **Last updated:** July 2026

Ei file ta ei project e Cursor diye kaaj korar jonno mukhya guide. Naya member ba AI agent jodi project bujhte chay, prothome ei file ta poruk.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Language Conventions](#language-conventions)
3. [Cursor Setup](#cursor-setup)
4. [Project Structure](#project-structure)
5. [Rules & AI Context](#rules--ai-context)
6. [Working with the Agent](#working-with-the-agent)
7. [MCP & Integrations](#mcp--integrations)
8. [Git Workflow](#git-workflow)
9. [Best Practices](#best-practices)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

| Item | Details |
|------|---------|
| **Name** | Test Project |
| **Purpose** | *(project er uddeshyo ekhane likhun)* |
| **Runtime** | Node.js |
| **Language** | TypeScript |
| **Framework** | Next.js (App Router) |
| **Package manager** | npm *(pnpm/yarn use korle ekhane update korun)* |
| **Repo** | *(GitHub/GitLab URL thakle ekhane)* |

### Tech Stack

| Layer | Technology |
|-------|------------|
| **Runtime** | Node.js (LTS recommended) |
| **Language** | TypeScript (strict mode) |
| **Framework** | Next.js — React-based full-stack framework |
| **UI** | React + TypeScript |
| **Styling** | *(e.g. Tailwind CSS — decide korle ekhane likhun)* |
| **Linting** | ESLint |
| **Formatting** | Prettier *(optional)* |

### Goals

- *(Project er short-term goal gulo)*
- *(Project er long-term goal gulo)*

---

## Language Conventions

Project e dui rokom language rule follow korte hobe:

### Website (User-facing content)

**Default:** Website er sob kichu **English e** likhte hobe:

| Include | Examples |
|---------|----------|
| Page titles & headings | `Welcome`, `About Us` |
| Buttons & labels | `Sign In`, `Submit`, `Learn More` |
| Form placeholders | `Enter your email` |
| Error & success messages | `Invalid password`, `Saved successfully` |
| Navigation & footer text | `Home`, `Contact`, `Privacy Policy` |
| Meta tags & SEO | `title`, `description` in English |
| API error responses (user-facing) | `{ "error": "Not found" }` |

**Exception:** Jodi tumi **explicitly** website er content **Bangla te** likhte bolo, tokhon **বাংলা script e** likhbe — romanized Bangla na.

### Chat (Cursor AI conversation)

| Context | Language |
|---------|----------|
| User **Bangla te** likhle (roman ba বাংলা) | Agent **বাংলা script e** reply korbe |
| User **English e** likhle | Agent **English e** reply korbe |

Chat e Bangla reply **সবসময় বাংলা font/script e** hobe — "ami korchi" er moto romanized Bangla na. Technical term (Next.js, TypeScript, API, etc.) English e rakha jay.

> Ei rule `.cursor/rules/language-conventions.mdc` e persist kora ache — prottek session e apply hobe.

---

## Cursor Setup

### Requirements

- [Cursor](https://cursor.com) IDE installed
- [Node.js](https://nodejs.org) (LTS — v20+ recommended)
- npm (Node.js er sathe ashe)
- Git (optional, version control er jonno)
- Project folder open: `Test Project`

### First-time setup

```bash
cd "c:\Users\Sakib\Documents\Test Project"
npm install
npm run dev
```

Dev server: [http://localhost:3000](http://localhost:3000)

### Recommended Settings

Cursor Settings e ei gulo check korun:

| Setting | Recommendation |
|---------|----------------|
| **Model** | Task er upor depend kore — complex refactor er jonno stronger model |
| **Auto-run** | Terminal command gulo approve korar por run hobe |
| **Rules** | Project rules `.cursor/rules/` theke auto load hobe |

---

## Project Structure

Next.js (App Router) + TypeScript er recommended layout:

```
Test Project/
├── cursor.md              # Ei guide file
├── .cursor/
│   └── rules/             # AI rules (.mdc files)
├── app/                   # Next.js App Router — pages, layouts, API routes
│   ├── layout.tsx         # Root layout
│   ├── page.tsx           # Home page (/)
│   ├── globals.css        # Global styles
│   └── api/               # Route handlers (API endpoints)
├── components/            # Reusable React components
├── lib/                   # Utilities, helpers, shared logic
├── types/                 # Shared TypeScript types/interfaces
├── public/                # Static assets (images, favicon, etc.)
├── __tests__/             # Test files (optional)
├── docs/                  # Documentation
├── next.config.ts         # Next.js configuration
├── tsconfig.json          # TypeScript configuration
├── package.json
├── .env.local             # Local env vars (commit korben na)
└── README.md              # Public project overview
```

### Key conventions

| Path | Purpose |
|------|---------|
| `app/` | Routes, layouts, server/client components |
| `app/api/` | Backend API route handlers |
| `components/` | UI components — `PascalCase.tsx` |
| `lib/` | Pure functions, API clients, utils |
| `types/` | Shared `interface` / `type` definitions |

> **Note:** Project scaffold na thakle `npx create-next-app@latest . --typescript` diye initialize kora jay.

---

## Rules & AI Context

Cursor AI ke project-specific guidance dite `.cursor/rules/` folder e rule file banate hobe.

### Rule file format

```
.cursor/rules/
  language-conventions.mdc   # Website English + chat language rules
  typescript-standards.mdc
  nextjs-patterns.mdc
  api-conventions.mdc
```

Example rule:

```markdown
---
description: TypeScript & Next.js coding standards
globs: **/*.{ts,tsx}
alwaysApply: false
---

# TypeScript & Next.js Standards

- Use TypeScript strict mode — avoid `any`
- Prefer Server Components; add `"use client"` only when needed
- Use `interface` for object shapes, `type` for unions/intersections
- Async server components & route handlers — proper error handling
- Keep components small; extract logic to `lib/`
```

### Rule types

| Type | When it applies |
|------|-----------------|
| `alwaysApply: true` | Prottek chat/session e |
| `globs: **/*.{ts,tsx}` | TypeScript/React files open thakle |
| `globs: app/api/**` | API route handlers edit korar somoy |

### AGENTS.md (optional)

Root e `AGENTS.md` thakle agent ke high-level project instructions dewa jay — architecture, conventions, common commands.

---

## Working with the Agent

### Chat modes

| Mode | Use when |
|------|----------|
| **Agent** | Code likha, edit, run, implement |
| **Ask** | Shudhu question — kono change hobe na |
| **Plan** | Boro feature er age design/plan discuss |

### Effective prompts

**Bhalo prompt er dhoron:**

```
app/login/page.tsx e password validation add koro.
- minimum 8 character
- TypeScript type-safe validation use koro
- Server Component pattern follow koro
- test add koro na
```

**Kemne avoid korben:**

```
fix koro          → ki fix? kothay?
better koro       → better mane ki?
```

### Tips

1. **Context diye shuru korun** — kon file, kon feature, ki constraint
2. **Scope choto rakhen** — ekta task ekta request
3. **@ mention** — `@cursor.md`, `@src/`, specific file refer korte `@` use korun
4. **Review korun** — agent er change commit er age check korun

---

## MCP & Integrations

MCP (Model Context Protocol) diye external tools connect kora jay — database, GitHub, Slack, etc.

### Setup

1. Cursor Settings → **MCP**
2. Server add korun (e.g. GitHub, filesystem, custom API)
3. Chat e agent MCP tool use korte parbe

### Common use cases

- GitHub PR/issue check
- Database query
- API documentation fetch

> Project e kon MCP lagbe seta decide hole `.cursor/mcp.json` ba global MCP config e add korun.

---

## Git Workflow

| Action | Guideline |
|--------|-----------|
| **Branch** | Feature branch use korun (`feature/login`, `fix/bug-name`) |
| **Commits** | Choto, meaningful commit message |
| **PR** | Review er jonno pull request open korun |
| **Secrets** | `.env`, API key kono commit e na |

### Commit message style

```
fix: login validation error on empty password
feat: add user profile page
docs: update cursor.md with MCP section
```

---

## Best Practices

### TypeScript & Next.js

- **Server vs Client** — default Server Component; interactivity lagle `"use client"`
- **Types** — props, API response, env vars er jonno explicit types
- **Data fetching** — Server Components e direct fetch; client e `useEffect` avoid jodi server e kora jay
- **API routes** — `app/api/` e Route Handlers; proper HTTP status codes
- **Env vars** — client-side e shudhu `NEXT_PUBLIC_` prefix wala vars

### Code changes

- Existing style follow korun — naming, imports, patterns
- Unrelated file edit avoid korun
- Boro refactor er age plan mode e discuss korun

### Security

- Secret file commit korben na (`.env`, credentials)
- Agent ke production credential path dewa avoid korun

### Documentation

- Important decision `docs/` ba ei `cursor.md` te update korun
- New convention hole `.cursor/rules/` e rule add korun

### Testing

- Meaningful test add korun — trivial assertion avoid korun
- Agent ke bole din kon test run korte hobe

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Agent wrong file edit korche | `@file` diye exact file point korun; rule add korun |
| Rule apply hocche na | `.cursor/rules/` path check; `alwaysApply` / `globs` verify |
| Terminal command fail | Error message chat e paste korun |
| Context missing | Relevant file `@` mention korun ba `cursor.md` update korun |

---

## Quick Reference

```bash
# Project folder
cd "c:\Users\Sakib\Documents\Test Project"

# Dependencies install
npm install

# Dev server (http://localhost:3000)
npm run dev

# Production build
npm run build

# Production server (build er por)
npm run start

# Lint
npm run lint

# Type check
npx tsc --noEmit

# Git status (repo thakle)
git status
```

### Useful paths

| What | Where |
|------|-------|
| Home page | `app/page.tsx` |
| Layout | `app/layout.tsx` |
| API endpoint | `app/api/[route]/route.ts` |
| Shared component | `components/` |
| Utils | `lib/` |

---

## Changelog

| Date | Change |
|------|--------|
| 2026-07-25 | Language rules refined — বাংলা script in chat; Bangla website on request |
| 2026-07-25 | Language conventions — website English, chat Bangla/English |
| 2026-07-24 | Tech stack updated — Node.js, TypeScript, Next.js |
| 2026-07-24 | Initial Cursor project guide created |

---

*Ei guide update korar dorkar hole agent ke bolun: "cursor.md te [section] update koro"*

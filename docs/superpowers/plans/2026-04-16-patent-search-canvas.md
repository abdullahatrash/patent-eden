# Patent Search Canvas — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a node-based, AI-native patent search canvas — "Lens.org-grade search rendered as a node canvas" — on top of the existing chatbot (Next.js + AI SDK), powered by the flowleap-backend patent data services.

**Architecture:** An infinite Reactflow canvas hosting typed patent smart cards (Search, Patent, Family, Citations, Chart, etc.) and Eden-style plain cards (Note, Sticky, Header). Connections are visual annotations by default; auto-promote to typed data wires when output/input types match, triggering auto-run on upstream change. A right-docked AI co-pilot sees the entire canvas, handles `@`-mentions and `/`-commands, calls AI SDK tools that wrap flowleap-backend endpoints, and — in Deep Research mode — auto-builds whole sub-graphs from a single prompt. Multi-tenant SaaS on Vercel + Neon, authenticated via Clerk, billed via Polar.

**Tech Stack:** Next.js App Router · TypeScript (strict) · AI SDK (Vercel) · Vercel AI Gateway · Reactflow (`@xyflow/react`) · Clerk · Drizzle ORM + Neon Postgres · shadcn/ui + Tailwind · Zod · Vitest · Playwright · Chromatic (visual regression) · Biome (lint).

**Design spec:** `docs/superpowers/specs/2026-04-16-patent-search-canvas-design.md` — required reading before starting any task.

---

## Table of Contents

- [How to Read This Plan](#how-to-read-this-plan)
- [Phase Structure](#phase-structure)
- [Testing Philosophy](#testing-philosophy)
- [Universal Definition of Done](#universal-definition-of-done)
- [GitHub Label Scheme](#github-label-scheme)
- **[Phase 1 — Foundation (DETAILED)](#phase-1--foundation-detailed)**
- [Phase 2 — AI Co-Pilot (BROAD)](#phase-2--ai-co-pilot-broad)
- [Phase 3 — Smart Card Library (BROAD)](#phase-3--smart-card-library-broad)
- [Phase 4 — Deep Research + Export (BROAD)](#phase-4--deep-research--export-broad)
- [Phase 5 — Collab + Defensibility (BROAD)](#phase-5--collab--defensibility-broad)
- [Appendix A — Test Patterns Cookbook](#appendix-a--test-patterns-cookbook)
- [Appendix B — Canonical File Paths](#appendix-b--canonical-file-paths)
- [Appendix C — Edge Case Checklists](#appendix-c--edge-case-checklists)

---

## How to Read This Plan

- **Each top-level heading `##` is a phase.**
- **Each `### Epic N.M`** is a logically grouped body of work. In GitHub, create a parent issue per epic; each issue below is a child.
- **Each `### Issue N.M.K`** is a GitHub-issue-ready block. Title, labels, dependencies, file paths, acceptance criteria, test cases, TDD steps, and Definition of Done are all present. Copy/paste directly into a GitHub issue.
- **Phase 1 is detailed.** Every issue has full test + implementation code blocks.
- **Phases 2–5 are broad.** Epics specify acceptance criteria, files, and test cases. Code comes from whoever picks up the work; they re-read the spec section relevant to their epic and generate tasks in the Phase 1 style.
- **Read the design spec before starting any phase.** The plan says *what* to build; the spec says *why* and *what it means*.

---

## Phase Structure

| Phase | Weeks | Ships |
|---|---|---|
| 1 — Foundation | 3–4 | Auth + canvas runtime + persistence + 3 smart cards (Search, Query Builder, Patent) + 4 plain cards + minimal chat dock + tool surface scaffold |
| 2 — AI Co-Pilot | 2–3 | Full `@` mentions + full `/` slash menu + all v1 tools + per-card chat + multi-thread + Auto model routing |
| 3 — Smart Card Library | 4–5 | Remaining 13 smart cards + typed edge auto-promotion with full type system + cascade re-run semantics |
| 4 — Deep Research + Export | 2–3 | Deep Research planning agent + 5 built-in templates + PDF/CSV/RIS/.docx export + new flowleap endpoints (`/v1/wayback`, `/v1/translate`) |
| 5 — Collab + Defensibility | 2–3 | Share-by-link (read + co-edit) + audit log + cite-anchoring enforcement + "unverified" badge + Polar billing + DPA path |

Phases are **sequential** (Phase N depends on Phase N-1). Within a phase, many epics can run in parallel (noted per-epic).

---

## Testing Philosophy

**Durable tests** test *observable behavior* through public APIs / user-visible UI, not internal state. If a refactor changes structure but not behavior, tests should stay green.

**Test all edge cases** — every issue in Phase 1 lists concrete edge cases under "Test Cases". Treat the list as a contract: one test per listed case, no exceptions. For broad phases, epics list edge-case *categories* the implementer must cover.

**Test pyramid for this project:**
- **Unit (Vitest)** — schemas, type-compat checker, pure utilities, card executors with mocked tools. Target: 90%+ coverage on domain logic.
- **Integration (Vitest + MSW)** — API routes, Drizzle queries against a real test Postgres (Testcontainers), flowleap client against mocked HTTP.
- **Component (Vitest + React Testing Library)** — card components, inspector fields, chat dock message rendering. User-event based, not shallow render.
- **E2E (Playwright — already in chatbot)** — full user flows, real browser, seeded Postgres, mocked flowleap.
- **Visual regression (Chromatic or Percy)** — smart card + plain card rendering across states (idle/running/error/empty/full). One snapshot per card state.
- **AI evals** — golden-set prompts → expected tool calls, run nightly against the deployed AI Gateway. Catches model drift.

**Concurrency + streaming must be tested explicitly.** Cascade re-runs, parallel tool calls, stream cancellation, debouncing — each has a named test case in the relevant issue.

**No flaky tests.** If a test is non-deterministic (timers, async races), use `vi.useFakeTimers()` and explicit `await` on observable state. Tests that occasionally fail are plan violations.

See **[Appendix A — Test Patterns Cookbook](#appendix-a--test-patterns-cookbook)** for reusable patterns.

---

## Universal Definition of Done

Every issue must satisfy all of these before merging:

- [ ] All listed test cases have a corresponding test that fails before the implementation and passes after
- [ ] Unit coverage ≥ 90% on new code (`vitest --coverage`)
- [ ] Type-check clean (`pnpm tsc --noEmit`) — no `any`, no `@ts-ignore` without a linked GitHub issue
- [ ] Biome lint clean (`pnpm lint`)
- [ ] No placeholder TODOs, `console.log`, or commented-out code
- [ ] Public functions have JSDoc when the purpose isn't obvious from the name and type signature
- [ ] Commit messages follow Conventional Commits (`feat(scope):`, `fix(scope):`, `test(scope):`, etc.)
- [ ] PR description includes the acceptance-criteria checklist with items checked
- [ ] CI green on all required checks
- [ ] Reviewed by at least one other engineer

---

## GitHub Label Scheme

| Label family | Values |
|---|---|
| Phase | `phase-1`, `phase-2`, `phase-3`, `phase-4`, `phase-5` |
| Type | `type:feature`, `type:bug`, `type:test`, `type:refactor`, `type:docs`, `type:chore` |
| Epic | `epic:auth`, `epic:schema`, `epic:canvas-api`, `epic:runtime`, `epic:types`, `epic:inspector`, `epic:flowleap-client`, `epic:cards`, `epic:wiring`, `epic:chat-dock`, `epic:shell`, `epic:mentions`, `epic:slash`, `epic:tools`, `epic:deep-research`, `epic:templates`, `epic:export`, `epic:share`, `epic:audit`, `epic:billing` |
| Component | `comp:canvas`, `comp:chat`, `comp:card`, `comp:inspector`, `comp:toolbar`, `comp:sidebar`, `comp:server`, `comp:db` |
| Priority | `p0`, `p1`, `p2` |
| Size | `size:xs` (< 1h), `size:s` (1–4h), `size:m` (4h–1d), `size:l` (1–3d), `size:xl` (> 3d — split it) |

---

# Phase 1 — Foundation (DETAILED)

## Phase 1 Overview

**What ships:** A working canvas where an authenticated user creates a canvas, drops a Search card, searches patents across USPTO + EPO + BigQuery, drags a result row off as a standalone Patent card, drops Notes / Stickies / Headers to annotate, wires a Query Builder to a Search, opens the chat dock and asks "summarize these results" — everything persists to Neon, org-scoped, cite-anchored.

**What doesn't ship:** `@` mention picker (chat just uses canvas JSON as system prompt context), `/` slash menu, Family / Citations / Chart / NPL / Wayback / Report cards, Deep Research mode, export, share-by-link. Those are Phase 2–5.

**Parallelism within phase:**
- Epic 1.1 (auth) and Epic 1.2 (schema) can start simultaneously
- Epics 1.3, 1.4, 1.7 depend on 1.1 + 1.2
- Epics 1.5, 1.6 depend on 1.4
- Epic 1.8 (cards) depends on 1.5, 1.6, 1.7
- Epic 1.9 (wiring) depends on 1.8
- Epic 1.10 (chat dock) depends on 1.7, 1.8
- Epic 1.11 (shell) can run in parallel with 1.8 once 1.4 is done
- Epic 1.12 (acceptance) depends on everything

## Epic 1.0 — CI & Test Infrastructure

**Goal:** stand up the non-negotiable tooling so every downstream issue can follow TDD without fighting infra.

### Issue 1.0.1 — Install Vitest, MSW, React Testing Library, Testcontainers

**Labels:** `phase-1`, `epic:ci`, `type:chore`, `size:s`
**Depends on:** none
**Estimate:** 2–3h

#### Summary
Chatbot already has Playwright. Add Vitest + React Testing Library + MSW (API mocking) + @testcontainers/postgresql for integration tests against a real Postgres.

#### Files
- Modify: `package.json` (devDependencies + scripts)
- Create: `vitest.config.ts`
- Create: `vitest.setup.ts`
- Create: `tests/helpers/postgres-container.ts`
- Create: `tests/helpers/msw-server.ts`
- Modify: `tsconfig.json` (if path aliases not set)

#### Acceptance Criteria
- [ ] `pnpm test:unit` runs vitest in watch mode
- [ ] `pnpm test:unit --run` runs once (CI)
- [ ] `pnpm test:integration` runs with Testcontainers Postgres
- [ ] MSW server utility exists, used by flowleap client tests
- [ ] React Testing Library + @testing-library/user-event installed + `@testing-library/jest-dom` matchers auto-imported
- [ ] Sample test passes (proves infra works end-to-end)
- [ ] CI workflow `.github/workflows/test.yml` runs `pnpm test:unit` on PR

#### Test Cases
- Happy: `pnpm test:unit --run tests/smoke.test.ts` → pass
- Happy: `pnpm test:integration` boots Postgres container and runs a query
- Edge: Postgres container fails to start → descriptive error, not silent hang
- Edge: MSW missing handler for a request → test fails with actionable log

#### TDD Steps
- [ ] 1. Create `tests/smoke.test.ts` with `expect(1 + 1).toBe(2)`
- [ ] 2. Run `pnpm test:unit --run` → expect "command not found"
- [ ] 3. `pnpm add -D vitest @vitejs/plugin-react @testing-library/react @testing-library/user-event @testing-library/jest-dom msw @testcontainers/postgresql`
- [ ] 4. Write `vitest.config.ts`:

```ts
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';
export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./vitest.setup.ts'],
    globals: true,
    coverage: { provider: 'v8', reporter: ['text', 'lcov'] },
  },
  resolve: { alias: { '@': '/' } },
});
```

- [ ] 5. Write `vitest.setup.ts`:

```ts
import '@testing-library/jest-dom/vitest';
import { afterEach, vi } from 'vitest';
import { cleanup } from '@testing-library/react';
afterEach(() => { cleanup(); vi.restoreAllMocks(); });
```

- [ ] 6. Add scripts to `package.json`: `"test:unit": "vitest"`, `"test:integration": "vitest --config vitest.integration.config.ts"`
- [ ] 7. Run `pnpm test:unit --run` → pass
- [ ] 8. Commit: `chore(ci): add vitest + msw + testcontainers + rtl`

#### Definition of Done
See [Universal Definition of Done](#universal-definition-of-done) + CI workflow green on PR.

---

### Issue 1.0.2 — Biome lint + type-check CI gates

**Labels:** `phase-1`, `epic:ci`, `type:chore`, `size:xs`
**Depends on:** 1.0.1
**Estimate:** 1h

#### Summary
Wire `pnpm lint`, `pnpm tsc --noEmit`, and `pnpm test:unit --run` into GitHub Actions as required checks.

#### Files
- Create: `.github/workflows/test.yml`

#### Acceptance Criteria
- [ ] GitHub Actions runs on every PR
- [ ] Three jobs: `lint`, `typecheck`, `test` (parallel)
- [ ] Cache pnpm store keyed on `pnpm-lock.yaml`
- [ ] Failing any job blocks merge via branch protection (documented in issue, enforced in repo settings)

#### Test Cases
- Happy: push a good commit → all green
- Edge: introduce a type error → `typecheck` fails with exact file:line in log
- Edge: introduce a lint error → `lint` fails

#### TDD Steps
- [ ] 1. Write workflow YAML (see file below)
- [ ] 2. Push a branch with a deliberate type error → verify the `typecheck` job fails with the right error line
- [ ] 3. Fix, push again → verify all three jobs green
- [ ] 4. Commit: `chore(ci): enforce lint + typecheck + tests on PR`

```yaml
name: CI
on: [pull_request, push]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
  typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm tsc --noEmit
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
        with: { version: 9 }
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm test:unit --run --coverage
```

---

## Epic 1.1 — Clerk Auth Migration

**Goal:** replace chatbot's existing Auth.js with Clerk so identity, orgs, and billing hooks align with flowleap-backend. After this epic, users sign up via Clerk, each gets a default "personal" org, and every subsequent resource is org-scoped.

### Issue 1.1.1 — Install and configure Clerk

**Labels:** `phase-1`, `epic:auth`, `type:feature`, `size:s`
**Depends on:** 1.0.1
**Estimate:** 2h

#### Summary
Install `@clerk/nextjs`, mount `ClerkProvider`, configure `middleware.ts` to protect routes.

#### Files
- Modify: `package.json`
- Modify: `app/layout.tsx`
- Create: `middleware.ts` (replace existing if any)
- Modify: `.env.example` (add `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, `CLERK_WEBHOOK_SECRET`)

#### Acceptance Criteria
- [ ] `@clerk/nextjs` in dependencies
- [ ] `<ClerkProvider>` wraps `<html>` in root layout
- [ ] `clerkMiddleware()` runs on all routes except `/_next`, `/api/public`, static assets
- [ ] `/` and `/canvases*` require auth
- [ ] Unauthenticated visit to `/canvases` redirects to `/sign-in?redirect_url=/canvases`
- [ ] `.env.example` documents all required keys

#### Test Cases
1. Happy: authed user visiting `/` sees the app shell
2. Happy: unauthed user visiting `/canvases` → 302 to `/sign-in`
3. Happy: signing out clears session cookie
4. Edge: `CLERK_SECRET_KEY` missing at build → descriptive error (not a silent 500)
5. Edge: expired session → auto-refresh via Clerk, no user-visible error
6. Edge: visitor with invalid JWT → 401, logged as auth error (not 500)

#### TDD Steps
- [ ] 1. Write E2E test `tests/e2e/auth.spec.ts`:

```ts
import { test, expect } from '@playwright/test';
test('unauthed visitor is redirected to sign-in', async ({ page }) => {
  await page.goto('/canvases');
  await expect(page).toHaveURL(/\/sign-in/);
});
```

- [ ] 2. Run `pnpm playwright test tests/e2e/auth.spec.ts` → fail
- [ ] 3. `pnpm add @clerk/nextjs`
- [ ] 4. Create `middleware.ts`:

```ts
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server';
const isPublic = createRouteMatcher(['/sign-in(.*)', '/sign-up(.*)', '/api/public(.*)']);
export default clerkMiddleware(async (auth, req) => {
  if (!isPublic(req)) await auth.protect();
});
export const config = { matcher: ['/((?!_next|.*\\..*).*)', '/(api|trpc)(.*)'] };
```

- [ ] 5. Modify `app/layout.tsx`:

```tsx
import { ClerkProvider } from '@clerk/nextjs';
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <ClerkProvider>
      <html lang="en"><body>{children}</body></html>
    </ClerkProvider>
  );
}
```

- [ ] 6. Run E2E test → pass
- [ ] 7. Commit: `feat(auth): install and configure Clerk middleware`

#### Definition of Done
See [Universal Definition of Done](#universal-definition-of-done).

---

### Issue 1.1.2 — Clerk user ↔ Postgres user sync (webhook)

**Labels:** `phase-1`, `epic:auth`, `type:feature`, `size:m`
**Depends on:** 1.1.1, 1.2.1
**Estimate:** 4–6h

#### Summary
Clerk is the identity source of truth; our Postgres holds `users` + `orgs` rows that mirror Clerk's state so we can FK every domain resource. Create a webhook endpoint at `/api/webhooks/clerk` that handles `user.created`, `user.updated`, `user.deleted`, `organization.created`, `organization.updated`, `organization.deleted`, `organizationMembership.created`, `organizationMembership.deleted`.

#### Files
- Create: `app/api/webhooks/clerk/route.ts`
- Create: `lib/auth/sync.ts`
- Create: `lib/auth/__tests__/sync.test.ts`

#### Acceptance Criteria
- [ ] Webhook signature verified via `svix` (Clerk's signing library)
- [ ] Invalid signature returns 401 and does NOT write
- [ ] `user.created` inserts into `users` + creates a personal org named "Personal" if the user has none
- [ ] `user.updated` updates email + name (idempotent)
- [ ] `user.deleted` soft-deletes (sets `deleted_at`)
- [ ] `organization.*` events keep `orgs` row in sync
- [ ] `organizationMembership.*` events keep membership table in sync
- [ ] All writes happen in a single DB transaction

#### Test Cases
1. Happy: valid `user.created` payload → user + personal org inserted
2. Happy: valid `user.updated` → email updated, no duplicate row
3. Happy: valid `user.deleted` → `deleted_at` set, rows preserved
4. Edge: bad signature → 401, no DB writes (assert via row count)
5. Edge: duplicate `user.created` (Clerk retries) → idempotent, no error
6. Edge: `user.updated` for non-existent user → insert (recovery path)
7. Edge: malformed JSON body → 400
8. Edge: webhook with future `created_at` timestamp → accepted (no clock-skew rejection)
9. Race: two simultaneous `user.created` for same `user_id` → unique constraint catches, second call idempotently no-ops

#### TDD Steps
- [ ] 1. Write unit tests in `sync.test.ts` covering all 9 test cases
- [ ] 2. Run tests → fail
- [ ] 3. Implement `lib/auth/sync.ts` with `syncUserCreated`, `syncUserUpdated`, etc.

```ts
import { db } from '@/lib/db';
import { users, orgs, memberships } from '@/lib/db/schema';
import { eq } from 'drizzle-orm';

export async function syncUserCreated(evt: ClerkUserCreatedEvent) {
  await db.transaction(async (tx) => {
    const existing = await tx.select().from(users)
      .where(eq(users.clerkUserId, evt.id)).limit(1);
    if (existing.length) return; // idempotent
    const [user] = await tx.insert(users).values({
      clerkUserId: evt.id,
      email: evt.email_addresses[0].email_address,
      name: `${evt.first_name ?? ''} ${evt.last_name ?? ''}`.trim(),
    }).returning();
    const [org] = await tx.insert(orgs).values({
      name: 'Personal',
      ownerUserId: user.id,
      plan: 'free',
    }).returning();
    await tx.update(users)
      .set({ defaultOrgId: org.id })
      .where(eq(users.id, user.id));
    await tx.insert(memberships).values({
      userId: user.id, orgId: org.id, role: 'owner',
    });
  });
}
// + syncUserUpdated, syncUserDeleted, syncOrgCreated, etc.
```

- [ ] 4. Implement route handler `app/api/webhooks/clerk/route.ts`:

```ts
import { Webhook } from 'svix';
import { NextRequest, NextResponse } from 'next/server';
import { syncUserCreated, syncUserUpdated, syncUserDeleted } from '@/lib/auth/sync';

export async function POST(req: NextRequest) {
  const secret = process.env.CLERK_WEBHOOK_SECRET!;
  const headers = {
    'svix-id': req.headers.get('svix-id')!,
    'svix-timestamp': req.headers.get('svix-timestamp')!,
    'svix-signature': req.headers.get('svix-signature')!,
  };
  const body = await req.text();
  let evt;
  try { evt = new Webhook(secret).verify(body, headers); }
  catch { return NextResponse.json({ error: 'invalid signature' }, { status: 401 }); }
  switch (evt.type) {
    case 'user.created': await syncUserCreated(evt.data); break;
    case 'user.updated': await syncUserUpdated(evt.data); break;
    case 'user.deleted': await syncUserDeleted(evt.data); break;
    // ... org + membership handlers
    default: return NextResponse.json({ ok: true, ignored: evt.type });
  }
  return NextResponse.json({ ok: true });
}
```

- [ ] 5. Run tests → pass
- [ ] 6. Commit: `feat(auth): clerk webhook user+org sync`

---

### Issue 1.1.3 — Auth.js → Clerk data migration script

**Labels:** `phase-1`, `epic:auth`, `type:chore`, `size:m`
**Depends on:** 1.1.1, 1.1.2, 1.2.1
**Estimate:** 4–6h

#### Summary
One-time script that reads existing Auth.js users from chatbot's current `users` table and invites them into Clerk (or pre-creates their Clerk users via the Clerk Backend API), then runs `syncUserCreated` against each resulting Clerk ID to populate the new schema. Includes a **dry-run mode** that prints the migration plan without mutating.

#### Files
- Create: `scripts/migrate-auth-to-clerk.ts`
- Create: `scripts/__tests__/migrate-auth-to-clerk.test.ts`
- Modify: `package.json` (`"migrate:auth": "tsx scripts/migrate-auth-to-clerk.ts"`)

#### Acceptance Criteria
- [ ] `pnpm migrate:auth --dry-run` prints one line per user: `would migrate <email> → <new-clerk-user-id>`
- [ ] `pnpm migrate:auth --apply` actually invokes Clerk API + syncs
- [ ] Writes a CSV audit log at `scripts/out/auth-migration-<timestamp>.csv` with columns: old_user_id, email, clerk_user_id, status (ok/error/skipped), error_message
- [ ] Safe to re-run (idempotent — users already migrated are skipped)
- [ ] Errors on individual users don't abort the batch
- [ ] Handles rate limits via exponential backoff

#### Test Cases
1. Happy: 10 users, all migrate successfully → 10 rows in CSV with `ok`
2. Happy: re-run after successful migration → 10 rows with `skipped`
3. Edge: 1 user with invalid email → skipped with error, other 9 succeed
4. Edge: Clerk 429 rate limit → retries with backoff, eventually succeeds
5. Edge: Clerk 500 on user 5 of 10 → user 5 marked error, 6–10 continue
6. Edge: `--dry-run` never invokes Clerk API (verify via MSW call count)
7. Edge: duplicate email in Auth.js users table → second one marked error

#### TDD Steps
- [ ] 1. Write `migrate-auth-to-clerk.test.ts` with all 7 scenarios using MSW to mock Clerk
- [ ] 2. Run → fail
- [ ] 3. Implement the script:

```ts
import { clerkClient } from '@clerk/backend';
import { db } from '@/lib/db';
import { syncUserCreated } from '@/lib/auth/sync';
import fs from 'node:fs';
import path from 'node:path';

const DRY_RUN = process.argv.includes('--dry-run');
const APPLY = process.argv.includes('--apply');
if (!DRY_RUN && !APPLY) { console.error('Pass --dry-run or --apply'); process.exit(1); }

const auditRows: string[] = ['old_user_id,email,clerk_user_id,status,error_message'];

async function migrate() {
  const oldUsers = await db.query.oldAuthJsUsers.findMany();
  for (const u of oldUsers) {
    try {
      const existing = await clerkClient.users.getUserList({ emailAddress: [u.email] });
      if (existing.totalCount > 0) {
        auditRows.push(`${u.id},${u.email},${existing.data[0].id},skipped,already exists`);
        continue;
      }
      if (DRY_RUN) { auditRows.push(`${u.id},${u.email},DRYRUN,would_migrate,`); continue; }
      const created = await withBackoff(() => clerkClient.users.createUser({
        emailAddress: [u.email],
        firstName: u.name?.split(' ')[0],
        lastName: u.name?.split(' ').slice(1).join(' '),
      }));
      await syncUserCreated({ id: created.id, email_addresses: [{ email_address: u.email }], ... });
      auditRows.push(`${u.id},${u.email},${created.id},ok,`);
    } catch (e: any) {
      auditRows.push(`${u.id},${u.email},,error,${e.message}`);
    }
  }
  const outPath = path.join('scripts/out', `auth-migration-${Date.now()}.csv`);
  fs.mkdirSync('scripts/out', { recursive: true });
  fs.writeFileSync(outPath, auditRows.join('\n'));
  console.log(`Wrote ${outPath}`);
}
migrate().catch(console.error);
```

- [ ] 4. Run tests → pass
- [ ] 5. Commit: `chore(auth): auth.js → clerk migration script`

---

### Issue 1.1.4 — OrgSwitcher component

**Labels:** `phase-1`, `epic:auth`, `type:feature`, `comp:sidebar`, `size:s`
**Depends on:** 1.1.1
**Estimate:** 2–3h

#### Summary
Bottom-left of left sidebar: avatar + org name + chevron. Click → dropdown lists user's orgs + "Personal" + "Create org…". Uses Clerk's `<OrganizationSwitcher>` styled to match our design system.

#### Files
- Create: `components/auth/org-switcher.tsx`
- Create: `components/auth/__tests__/org-switcher.test.tsx`

#### Acceptance Criteria
- [ ] Renders current active org name + avatar
- [ ] Click opens dropdown with all orgs the user is a member of
- [ ] Selecting an org calls Clerk's `setActive({ organization: id })` and reloads canvas list
- [ ] "Create org" option opens Clerk's create-org modal
- [ ] "Personal" mode (no org selected) shows "Personal" label + user avatar
- [ ] Keyboard accessible (Tab, Enter, Esc)
- [ ] Visual regression snapshot added

#### Test Cases
1. Happy: user with 3 orgs sees all 3 in dropdown
2. Happy: switching orgs triggers navigation to `/canvases` refresh
3. Happy: personal-mode user sees "Personal"
4. Edge: user with 0 orgs sees only "Personal" + "Create org"
5. Edge: network error on `setActive` → inline error toast, no state corruption
6. Edge: user with a very long org name → truncates with ellipsis + tooltip
7. A11y: Tab focuses the switcher; Enter opens; Arrow keys navigate; Esc closes

---

### Issue 1.1.5 — E2E: full auth flow

**Labels:** `phase-1`, `epic:auth`, `type:test`, `size:m`
**Depends on:** 1.1.1, 1.1.2, 1.1.4
**Estimate:** 3h

#### Summary
Playwright test that runs the whole flow: sign up → email verify (using Clerk's test mode) → land on `/canvases` → see "Personal" org → create new org → switch → sign out → sign in again.

#### Files
- Create: `tests/e2e/auth-flow.spec.ts`

#### Acceptance Criteria
- [ ] Test uses Clerk's test mode (`CLERK_TEST_MODE=true`) with deterministic test email addresses
- [ ] No real emails sent
- [ ] Test is not flaky (run 20× in a row → 20 passes)
- [ ] Runs in CI on PR

#### Test Cases
1. Sign up with new email → lands on `/canvases`, sees "Personal" org, 0 canvases
2. Sign out → redirected to sign-in
3. Sign in again → canvases page loads with expected empty state
4. Create new org "Acme" → switcher shows Acme as active, canvases list is empty (org-scoped)
5. Switch back to Personal → previous canvases reappear
6. Negative: wrong password → error shown, no session created

---

## Epic 1.2 — Drizzle Schema + Migrations

**Goal:** codify the full v1 data model in Drizzle, write migrations, and verify org-scoping via integration tests against a real Postgres container.

### Issue 1.2.1 — orgs, users, memberships tables

**Labels:** `phase-1`, `epic:schema`, `type:feature`, `comp:db`, `size:s`
**Depends on:** 1.0.1
**Estimate:** 2h

#### Summary
Define the identity tables that mirror Clerk.

#### Files
- Create: `lib/db/schema/identity.ts`
- Create: `lib/db/schema/index.ts` (re-exports)
- Create: `lib/db/__tests__/identity.test.ts`

#### Acceptance Criteria
- [ ] `orgs` table: `id uuid pk`, `clerk_org_id text unique nullable`, `name text`, `plan text default 'free'`, `owner_user_id uuid fk`, `created_at/updated_at/deleted_at`
- [ ] `users` table: `id uuid pk`, `clerk_user_id text unique`, `email text`, `name text`, `default_org_id uuid fk`, `created_at/updated_at/deleted_at`
- [ ] `memberships` table: `id uuid pk`, `user_id fk`, `org_id fk`, `role text ('owner'|'admin'|'member'|'viewer')`, unique(user_id, org_id)
- [ ] All FKs cascade appropriately (delete user → delete memberships; delete org → cascade cards/canvases later)
- [ ] Indexes on `clerk_user_id`, `clerk_org_id`, `memberships.(user_id, org_id)`
- [ ] Schema tests (type-check only — no runtime)

#### Test Cases
1. Types compile: `typeof orgs.$inferInsert` has expected fields
2. Drizzle statement builder produces valid SQL (snapshot)
3. `memberships.role` accepts only allowed literals (Zod schema derived)

#### TDD Steps
- [ ] 1. Write failing `identity.test.ts`:

```ts
import { orgs, users, memberships } from '@/lib/db/schema';
import { expectTypeOf } from 'vitest';
test('orgs.$inferInsert has expected shape', () => {
  expectTypeOf<typeof orgs.$inferInsert>().toHaveProperty('name');
  expectTypeOf<typeof orgs.$inferInsert>().toHaveProperty('ownerUserId');
});
```

- [ ] 2. Run → fail (schema doesn't exist)
- [ ] 3. Implement `lib/db/schema/identity.ts`:

```ts
import { pgTable, uuid, text, timestamp, uniqueIndex, index } from 'drizzle-orm/pg-core';
import { sql } from 'drizzle-orm';

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  clerkUserId: text('clerk_user_id').notNull(),
  email: text('email').notNull(),
  name: text('name'),
  defaultOrgId: uuid('default_org_id'),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
  deletedAt: timestamp('deleted_at', { withTimezone: true }),
}, (t) => ({
  clerkIdx: uniqueIndex('users_clerk_user_id_idx').on(t.clerkUserId),
  emailIdx: index('users_email_idx').on(t.email),
}));

export const orgs = pgTable('orgs', {
  id: uuid('id').primaryKey().defaultRandom(),
  clerkOrgId: text('clerk_org_id'),
  name: text('name').notNull(),
  plan: text('plan').notNull().default('free'),
  ownerUserId: uuid('owner_user_id').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
  deletedAt: timestamp('deleted_at', { withTimezone: true }),
}, (t) => ({
  clerkIdx: uniqueIndex('orgs_clerk_org_id_idx').on(t.clerkOrgId),
}));

export const memberships = pgTable('memberships', {
  id: uuid('id').primaryKey().defaultRandom(),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
  orgId: uuid('org_id').notNull().references(() => orgs.id, { onDelete: 'cascade' }),
  role: text('role', { enum: ['owner', 'admin', 'member', 'viewer'] }).notNull(),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  userOrgIdx: uniqueIndex('memberships_user_org_idx').on(t.userId, t.orgId),
}));
```

- [ ] 4. Run → pass
- [ ] 5. Commit: `feat(db): identity schema (orgs, users, memberships)`

---

### Issue 1.2.2 — canvases table

**Labels:** `phase-1`, `epic:schema`, `type:feature`, `comp:db`, `size:s`
**Depends on:** 1.2.1
**Estimate:** 1h

#### Summary
Top-level work-unit table.

#### Files
- Create: `lib/db/schema/canvases.ts`
- Modify: `lib/db/schema/index.ts`

#### Acceptance Criteria
- [ ] `canvases`: `id uuid pk`, `org_id fk notnull`, `owner_user_id fk notnull`, `name text notnull`, `cover_url text`, `is_template bool default false`, `template_name text`, `shared_link_token text unique`, `shared_permissions jsonb default {}`, `created_at/updated_at/deleted_at`
- [ ] Index on `(org_id, deleted_at)` for fast list queries
- [ ] Index on `shared_link_token` (partial, where token is not null)
- [ ] `org_id` FK cascade-deletes canvases if org is deleted

#### Test Cases
1. Types compile
2. Insert happy row → returns id + created_at
3. Insert with missing `name` → DB-level NOT NULL error
4. Insert with duplicate `shared_link_token` → unique constraint error
5. Select where `deleted_at IS NULL` uses the index (EXPLAIN assertion)

---

### Issue 1.2.3 — cards + edges tables

**Labels:** `phase-1`, `epic:schema`, `type:feature`, `comp:db`, `size:s`
**Depends on:** 1.2.2
**Estimate:** 2h

#### Summary
Canvas content tables. `cards` holds smart + plain cards uniformly (polymorphic via `type` + `params/output` JSONB). `edges` are connections, with a boolean for "is this a typed data wire or pure annotation."

#### Files
- Create: `lib/db/schema/cards.ts`
- Modify: `lib/db/schema/index.ts`

#### Acceptance Criteria
- [ ] `cards`: `id uuid pk`, `canvas_id fk notnull`, `type text notnull`, `position jsonb notnull default '{"x":0,"y":0,"w":200,"h":120,"z":0,"rotation":0}'`, `params jsonb notnull default '{}'`, `output jsonb`, `output_hash text`, `status text default 'idle' enum('idle','running','cached','error','blocked')`, `error_message text`, `cached_at timestamp`, `created_at/updated_at`
- [ ] `edges`: `id uuid pk`, `canvas_id fk notnull`, `source_card_id fk notnull`, `target_card_id fk notnull`, `source_handle text`, `target_handle text`, `is_data_flow bool default false`, `created_at`
- [ ] FK to `canvases` cascade deletes
- [ ] FK source/target cards cascade (delete card → delete edges touching it)
- [ ] Indexes: `(canvas_id)` on cards, `(canvas_id)` + `(source_card_id)` + `(target_card_id)` on edges
- [ ] Check constraint: `source_card_id != target_card_id`

---

### Issue 1.2.4 — threads + messages tables

**Labels:** `phase-1`, `epic:schema`, `type:feature`, `comp:db`, `size:s`
**Depends on:** 1.2.2
**Estimate:** 2h

#### Summary
Chat threads attached to canvases + their messages.

#### Files
- Create: `lib/db/schema/chat.ts`
- Modify: `lib/db/schema/index.ts`

#### Acceptance Criteria
- [ ] `threads`: `id uuid pk`, `canvas_id fk notnull`, `name text`, `scoped_card_id fk nullable (for per-card chat)`, `created_at/updated_at`
- [ ] `messages`: `id uuid pk`, `thread_id fk notnull`, `role text enum('user','assistant','tool','system')`, `content jsonb notnull` (AI SDK's `CoreMessage` shape), `context_card_ids uuid[] default {}`, `tool_calls jsonb`, `audit jsonb default '{}'` (model, tokens, latency_ms), `created_at notnull default now`
- [ ] Index on `(thread_id, created_at)` for message retrieval
- [ ] FK cascade: delete canvas → delete threads → delete messages

---

### Issue 1.2.5 — pins + audit_log + result_cache tables

**Labels:** `phase-1`, `epic:schema`, `type:feature`, `comp:db`, `size:s`
**Depends on:** 1.2.3
**Estimate:** 2h

#### Summary
Three utility tables.

#### Files
- Create: `lib/db/schema/util.ts`
- Modify: `lib/db/schema/index.ts`

#### Acceptance Criteria
- [ ] `pins`: `id uuid pk`, `user_id fk`, `org_id fk`, `target_type text enum('patent','canvas','search','collection')`, `target_id uuid`, `label text`, `created_at`. Unique(user_id, target_type, target_id).
- [ ] `audit_log`: `id uuid pk`, `org_id fk`, `user_id fk nullable`, `action text` (e.g. `search.run`, `ai.respond`, `export.docx`, `share.create`), `resource_type text`, `resource_id uuid nullable`, `payload jsonb`, `ts notnull default now()`. Index on `(org_id, ts DESC)`.
- [ ] `result_cache`: `hash text pk`, `output jsonb notnull`, `source_tool text notnull`, `expires_at timestamp notnull`. Index on `expires_at` for TTL sweeper.

#### Test Cases
1. Types compile
2. `pins` unique constraint prevents double-pin
3. `audit_log` payload JSONB stores arbitrary nested object
4. `result_cache` insert/select round-trip preserves JSON
5. Expired cache entries removable via `DELETE FROM result_cache WHERE expires_at < NOW()`

---

### Issue 1.2.6 — Generate + apply migrations; rollback tested

**Labels:** `phase-1`, `epic:schema`, `type:chore`, `comp:db`, `size:m`
**Depends on:** 1.2.1–1.2.5
**Estimate:** 3–4h

#### Summary
Use `drizzle-kit generate` to produce migration files from the schema. Write an integration test that (a) boots an empty Postgres container, (b) applies all migrations, (c) inserts a sample row per table, (d) rolls back, (e) verifies clean state.

#### Files
- Create: `drizzle/0001_init.sql` (and any auto-generated successors)
- Create: `lib/db/__tests__/migrations.integration.test.ts`

#### Acceptance Criteria
- [ ] `pnpm drizzle-kit generate` produces deterministic migration files (committed)
- [ ] `pnpm drizzle-kit migrate` applies them cleanly against an empty DB
- [ ] Integration test proves forward + rollback are idempotent
- [ ] Migration file has no hand-edits that diverge from schema

#### Test Cases
1. Fresh DB → migrations apply → all tables + indexes exist (query `information_schema.tables`)
2. Apply twice → no-op on second run
3. Insert sample rows via schema → succeed
4. Rollback (`drizzle-kit drop`) → DB empty
5. `shared_link_token` partial unique index exists and allows multiple NULLs

---

## Epic 1.3 — Canvas API + Pages

**Goal:** REST endpoints + Next.js pages to list, create, open, rename, share, and delete canvases.

### Issue 1.3.1 — GET/POST /api/canvases

**Labels:** `phase-1`, `epic:canvas-api`, `type:feature`, `comp:server`, `size:m`
**Depends on:** 1.1.1, 1.2.2, 1.2.6
**Estimate:** 3h

#### Summary
List canvases for the current user's active org; create a new canvas.

#### Files
- Create: `app/api/canvases/route.ts`
- Create: `app/api/canvases/__tests__/route.test.ts`
- Create: `lib/api/canvases.ts` (shared handler logic for unit-testing)

#### Acceptance Criteria
- [ ] `GET /api/canvases` returns `{ canvases: Canvas[] }` scoped to active org, excluding deleted, newest first
- [ ] `POST /api/canvases` with `{ name, coverUrl? }` creates + returns the canvas
- [ ] Both enforce auth (401 if no Clerk session)
- [ ] Both enforce org membership (403 if user not member of active org)
- [ ] Pagination: `?cursor=<uuid>&limit=20` (default 20, max 100)
- [ ] `name` is required, min 1 char, max 200 chars, trimmed
- [ ] Zod validation errors return 422 with field-level details
- [ ] Writes an `audit_log` row `canvas.create`

#### Test Cases
1. Happy: authed user with org → GET returns their canvases
2. Happy: POST with valid body → 201 + canvas in DB
3. Edge: unauthenticated → 401
4. Edge: authed but not member of active org → 403
5. Edge: POST with empty name → 422 with `{ errors: { name: 'required' } }`
6. Edge: POST with 500-char name → 422
7. Edge: POST with only whitespace name → 422 (trimming applies before validation)
8. Edge: SQL injection attempt in name → stored safely as text (parameterized query)
9. Edge: list includes soft-deleted=false only (insert a deleted canvas, verify it's absent)
10. Edge: pagination cursor invalid UUID → 422
11. Race: two simultaneous POSTs → both succeed with distinct IDs
12. Audit: after POST, `audit_log` has a `canvas.create` row with the canvas_id

#### TDD Steps
- [ ] 1. Write `route.test.ts` with all 12 scenarios (see Appendix A for test patterns)
- [ ] 2. Run → fail
- [ ] 3. Implement `lib/api/canvases.ts`:

```ts
import { auth } from '@clerk/nextjs/server';
import { db } from '@/lib/db';
import { canvases, memberships, auditLog } from '@/lib/db/schema';
import { and, desc, eq, isNull, lt } from 'drizzle-orm';
import { z } from 'zod';

export const CreateCanvasSchema = z.object({
  name: z.string().trim().min(1).max(200),
  coverUrl: z.string().url().nullable().optional(),
});

export async function listCanvases(orgId: string, cursor?: string, limit = 20) {
  const conds = [eq(canvases.orgId, orgId), isNull(canvases.deletedAt)];
  if (cursor) conds.push(lt(canvases.id, cursor));
  return db.select().from(canvases)
    .where(and(...conds))
    .orderBy(desc(canvases.createdAt))
    .limit(Math.min(limit, 100));
}

export async function createCanvas(userId: string, orgId: string, input: z.infer<typeof CreateCanvasSchema>) {
  return db.transaction(async (tx) => {
    const membership = await tx.select().from(memberships)
      .where(and(eq(memberships.userId, userId), eq(memberships.orgId, orgId))).limit(1);
    if (!membership.length) throw new ForbiddenError();
    const [canvas] = await tx.insert(canvases).values({
      orgId, ownerUserId: userId, name: input.name, coverUrl: input.coverUrl ?? null,
    }).returning();
    await tx.insert(auditLog).values({
      orgId, userId, action: 'canvas.create',
      resourceType: 'canvas', resourceId: canvas.id,
      payload: { name: input.name },
    });
    return canvas;
  });
}
```

- [ ] 4. Implement `route.ts`:

```ts
import { NextRequest, NextResponse } from 'next/server';
import { auth } from '@clerk/nextjs/server';
import { CreateCanvasSchema, listCanvases, createCanvas } from '@/lib/api/canvases';
import { ZodError } from 'zod';

export async function GET(req: NextRequest) {
  const { userId, orgId } = await auth();
  if (!userId || !orgId) return NextResponse.json({ error: 'unauthenticated' }, { status: 401 });
  const { searchParams } = new URL(req.url);
  const cursor = searchParams.get('cursor') ?? undefined;
  const limit = Number(searchParams.get('limit') ?? 20);
  const canvases = await listCanvases(orgId, cursor, limit);
  return NextResponse.json({ canvases });
}

export async function POST(req: NextRequest) {
  const { userId, orgId } = await auth();
  if (!userId || !orgId) return NextResponse.json({ error: 'unauthenticated' }, { status: 401 });
  let body; try { body = CreateCanvasSchema.parse(await req.json()); }
  catch (e) {
    if (e instanceof ZodError) return NextResponse.json({ errors: e.flatten().fieldErrors }, { status: 422 });
    return NextResponse.json({ error: 'invalid body' }, { status: 400 });
  }
  try { const canvas = await createCanvas(userId, orgId, body); return NextResponse.json(canvas, { status: 201 }); }
  catch (e) { if (e instanceof ForbiddenError) return NextResponse.json({ error: 'forbidden' }, { status: 403 }); throw e; }
}
```

- [ ] 5. Run → pass
- [ ] 6. Commit: `feat(canvas-api): GET/POST /api/canvases`

---

### Issue 1.3.2 — GET/PATCH/DELETE /api/canvases/[id]

**Labels:** `phase-1`, `epic:canvas-api`, `type:feature`, `comp:server`, `size:m`
**Depends on:** 1.3.1
**Estimate:** 3h

#### Summary
Fetch a single canvas (with cards + edges hydrated), rename / update cover, soft-delete.

#### Files
- Create: `app/api/canvases/[id]/route.ts`
- Create: `app/api/canvases/[id]/__tests__/route.test.ts`

#### Acceptance Criteria
- [ ] `GET /api/canvases/:id` returns `{ canvas, cards, edges, threads }` hydrated in one request
- [ ] `PATCH` accepts `{ name?, coverUrl? }` (partial update, Zod-validated)
- [ ] `DELETE` sets `deleted_at`, returns 204
- [ ] All enforce auth + org scoping; 404 if canvas belongs to another org (NOT 403 — don't leak existence)
- [ ] Optimistic concurrency: PATCH accepts `If-Match: <updated_at>`, returns 412 if stale
- [ ] Audit log on PATCH + DELETE

#### Test Cases
1. Happy: GET by id → full hydration
2. Happy: PATCH name → updated
3. Happy: DELETE → `deleted_at` set, subsequent GET returns 404
4. Edge: GET for another org's canvas → 404 (not 403)
5. Edge: PATCH with invalid fields → 422
6. Edge: PATCH with stale `If-Match` → 412
7. Edge: DELETE twice → second returns 404
8. Edge: GET after DELETE → 404
9. Edge: canvas with 200 cards → GET returns all in <500ms (perf budget)

---

### Issue 1.3.3 — /canvases list page

**Labels:** `phase-1`, `epic:canvas-api`, `type:feature`, `comp:sidebar`, `size:m`
**Depends on:** 1.3.1, 1.1.4
**Estimate:** 3–4h

#### Summary
List page with card grid, "+ New canvas" button, empty state, loading skeleton, infinite scroll.

#### Files
- Create: `app/(canvas)/canvases/page.tsx`
- Create: `app/(canvas)/canvases/_components/canvas-grid.tsx`
- Create: `app/(canvas)/canvases/_components/canvas-card.tsx`
- Create: `app/(canvas)/canvases/_components/__tests__/canvas-grid.test.tsx`

#### Acceptance Criteria
- [ ] Grid view showing each canvas as a card (cover image, name, edited-relative-time, card count)
- [ ] "+ New canvas" button in top-right opens a modal; on submit, POST `/api/canvases` and navigate to `/canvases/[id]`
- [ ] Loading state (skeleton cards) while fetching
- [ ] Empty state: illustration + "Create your first canvas"
- [ ] Error state: retry button
- [ ] Infinite scroll (IntersectionObserver) appends page 2+
- [ ] Click a card navigates to `/canvases/[id]`

#### Test Cases
1. Happy: 5 canvases → 5 cards render
2. Happy: empty → empty state visible, 0 cards
3. Happy: click "+ New canvas" → modal opens
4. Happy: submit modal → navigates to new canvas page
5. Edge: API 500 → error state visible, skeleton hidden
6. Edge: API timeout → error state after 10s
7. Edge: click card mid-load → in-flight request cancelled (no navigation mid-skeleton)
8. A11y: Tab through cards with keyboard
9. Visual: grid at 1, 3, 10, 50 cards (snapshot)

---

### Issue 1.3.4 — /canvases/[id] canvas page shell

**Labels:** `phase-1`, `epic:canvas-api`, `type:feature`, `comp:canvas`, `size:m`
**Depends on:** 1.3.2, 1.4.1
**Estimate:** 3h

#### Summary
Full-page route for a single canvas: left sidebar, top bar, Reactflow canvas area, right panel (inspector or chat dock), bottom toolbar. Layout scaffolding only; actual runtime logic comes from Epic 1.4.

#### Files
- Create: `app/(canvas)/canvases/[id]/page.tsx`
- Create: `app/(canvas)/canvases/[id]/_components/canvas-shell.tsx`
- Create: `app/(canvas)/canvases/[id]/__tests__/page.test.tsx`

#### Acceptance Criteria
- [ ] Route renders the four regions (sidebar / topbar / canvas area / right panel)
- [ ] Loading skeleton while canvas data hydrates
- [ ] 404 page if canvas id invalid or not in user's org
- [ ] Data fetched server-side (RSC), passed to client component
- [ ] Page title = `<canvas-name> · flowleap Search`

#### Test Cases
1. Happy: valid id + member of org → renders all four regions
2. Edge: invalid id → 404
3. Edge: valid id but different org → 404
4. Edge: canvas soft-deleted → 404
5. Loading: skeleton visible during hydration

---

### Issue 1.3.5 — Cover image upload to Vercel Blob

**Labels:** `phase-1`, `epic:canvas-api`, `type:feature`, `comp:server`, `size:s`
**Depends on:** 1.3.2
**Estimate:** 2h

#### Summary
Small image uploader for canvas covers; uses Vercel Blob (already a chatbot dependency).

#### Files
- Create: `app/api/uploads/cover/route.ts`
- Create: `components/canvas/cover-uploader.tsx`
- Create: `components/canvas/__tests__/cover-uploader.test.tsx`

#### Acceptance Criteria
- [ ] Accepts PNG/JPEG/WebP ≤ 5 MB
- [ ] Rejects other mime types (415)
- [ ] Returns `{ url }` on success
- [ ] Uploader component: drag-drop + click-to-upload
- [ ] Progress indicator during upload
- [ ] Error toast on failure

#### Test Cases
1. Happy: PNG 500 KB → 200 + url
2. Edge: PDF → 415
3. Edge: 10 MB PNG → 413
4. Edge: corrupt image → 415
5. Edge: Vercel Blob 500 → 502 with retry hint
6. A11y: uploader has aria-label and keyboard focus

---

## Epic 1.4 — Reactflow Canvas Runtime

**Goal:** the canvas itself — Reactflow mounted, styled to look Eden-like, with custom node/edge types, persistence sync, pan/zoom/select/delete/undo-redo.

### Issue 1.4.1 — Install @xyflow/react and mount base Canvas

**Labels:** `phase-1`, `epic:runtime`, `type:feature`, `comp:canvas`, `size:s`
**Depends on:** 1.3.4
**Estimate:** 2h

#### Summary
Install `@xyflow/react` + mount a base `<ReactFlow>` with dot-grid background, minimap, and built-in controls. No custom nodes yet.

#### Files
- Modify: `package.json`
- Create: `components/canvas/canvas-root.tsx`
- Create: `components/canvas/__tests__/canvas-root.test.tsx`

#### Acceptance Criteria
- [ ] `@xyflow/react` installed
- [ ] Reactflow CSS imported globally
- [ ] `<CanvasRoot>` renders a working infinite canvas with pan + zoom
- [ ] Dot-grid background (`<Background variant="dots" gap={18} size={1} />`)
- [ ] Controls (zoom +/-/fit-to-screen) bottom-left
- [ ] Minimap optional (hidden by default, toggleable)

#### Test Cases
1. Happy: component renders a Reactflow instance
2. Happy: mouse wheel zooms in/out
3. Happy: drag background pans
4. Keyboard: `+` / `-` zooms, `1` fits-to-screen
5. A11y: canvas has role="application" and aria-label

---

### Issue 1.4.2 — Custom node types: SmartCardNode + PlainCardNode

**Labels:** `phase-1`, `epic:runtime`, `type:feature`, `comp:card`, `size:m`
**Depends on:** 1.4.1
**Estimate:** 3h

#### Summary
Two base node components that all cards extend. They handle: header, body slot, selection halo, resize handles, hover handles for connecting, drag.

#### Files
- Create: `components/canvas/nodes/smart-card-node.tsx`
- Create: `components/canvas/nodes/plain-card-node.tsx`
- Create: `components/canvas/nodes/__tests__/smart-card-node.test.tsx`
- Create: `components/canvas/nodes/__tests__/plain-card-node.test.tsx`

#### Acceptance Criteria
- [ ] `SmartCardNode` accepts `{ title, icon, status, children, statusBadge }` props
- [ ] `PlainCardNode` accepts `{ title?, icon?, children }`
- [ ] Both support: selection outline, delete key removes, right-click context menu, hover reveals edge-handles
- [ ] Status badge colors: idle (gray), running (blue pulse), cached (green), error (red), blocked (amber)
- [ ] Resizable via NodeResizer; min/max sizes per card type
- [ ] Visual regression snapshots for each status state

#### Test Cases
1. Renders with title + icon + body
2. Selecting + pressing Delete fires `onDelete`
3. Right-click opens context menu with [Duplicate, Delete, Rename, Chat about this card]
4. Status badge renders correct color per status
5. Resize handles respect min/max
6. Drag moves node
7. Edge handles appear on hover, not at rest

---

### Issue 1.4.3 — Custom edge type (curved, no visible handles)

**Labels:** `phase-1`, `epic:runtime`, `type:feature`, `comp:card`, `size:s`
**Depends on:** 1.4.2
**Estimate:** 2h

#### Summary
Curved bezier edges in Eden's style: light gray, slight shadow, arrow when typed (data-flow) / dashed when annotation.

#### Files
- Create: `components/canvas/edges/curved-edge.tsx`
- Create: `components/canvas/edges/__tests__/curved-edge.test.tsx`

#### Acceptance Criteria
- [ ] `CurvedEdge` renders a bezier path
- [ ] When `data.isDataFlow === true`: solid line, arrow head on target end
- [ ] When `data.isDataFlow === false`: dashed line, no arrow
- [ ] Hover reveals edge label showing data type if data-flow
- [ ] Click selects edge; Delete removes
- [ ] Smooth curvature; no sharp angles

#### Test Cases
1. Renders as bezier path
2. Data-flow styling + arrow
3. Annotation styling (dashed, no arrow)
4. Hover tooltip shows type (data-flow only)
5. Delete removes
6. Very long edge (1000px apart) still smooth

---

### Issue 1.4.4 — Canvas state persistence (debounced save)

**Labels:** `phase-1`, `epic:runtime`, `type:feature`, `comp:canvas`, `comp:server`, `size:m`
**Depends on:** 1.4.1, 1.3.2
**Estimate:** 4–5h

#### Summary
Client-side Reactflow state (nodes + edges + viewport) needs to persist to DB. Use a debounced autosave pattern: user edits → local state updates immediately → 500ms debounce → PATCH `/api/canvases/[id]/state`.

#### Files
- Create: `app/api/canvases/[id]/state/route.ts`
- Create: `lib/canvas/autosave.ts`
- Create: `lib/canvas/__tests__/autosave.test.ts`
- Create: `components/canvas/canvas-root.tsx` (wire autosave)

#### Acceptance Criteria
- [ ] Autosave triggers 500ms after last change
- [ ] Concurrent changes coalesce into a single request
- [ ] Save failures surface as toast + retry button; no data loss
- [ ] Version field prevents overwriting newer saves
- [ ] "Saved Xs ago" indicator in top bar updates after each successful save
- [ ] Works offline (queues changes, flushes on reconnect)

#### Test Cases
1. Happy: add card → 500ms → save request fires with new card
2. Happy: 5 rapid edits → 1 save request with last state
3. Edge: save fails with 500 → toast + unsaved changes preserved
4. Edge: save fails with 412 (conflict) → prompt user (someone else changed it)
5. Edge: offline → changes queued; flush on reconnect
6. Edge: network slow → save takes 3s, subsequent edits not blocked
7. Race: two rapid saves complete out of order → newer wins (version field)
8. Stress: 100 card adds in 1s → debounced to ≤ 2 requests

#### TDD Steps
- [ ] 1. Write `autosave.test.ts` covering 8 scenarios (use `vi.useFakeTimers()`)
- [ ] 2. Run → fail
- [ ] 3. Implement autosave hook:

```ts
import { useEffect, useRef, useState } from 'react';

export function useAutosave(canvasId: string, state: CanvasState) {
  const [savedAt, setSavedAt] = useState<Date | null>(null);
  const [error, setError] = useState<Error | null>(null);
  const versionRef = useRef<number>(0);
  const pending = useRef<CanvasState | null>(null);
  const timer = useRef<number | undefined>();
  useEffect(() => {
    pending.current = state;
    window.clearTimeout(timer.current);
    timer.current = window.setTimeout(async () => {
      const version = ++versionRef.current;
      try {
        const res = await fetch(`/api/canvases/${canvasId}/state`, {
          method: 'PATCH',
          headers: { 'Content-Type': 'application/json', 'X-Version': String(version) },
          body: JSON.stringify(pending.current),
        });
        if (!res.ok) throw new Error(`save failed: ${res.status}`);
        setSavedAt(new Date()); setError(null);
      } catch (e: any) { setError(e); }
    }, 500);
    return () => window.clearTimeout(timer.current);
  }, [state, canvasId]);
  return { savedAt, error };
}
```

- [ ] 4. Run → pass
- [ ] 5. Commit: `feat(canvas): debounced autosave with version guard`

---

### Issue 1.4.5 — Load canvas state from DB on mount

**Labels:** `phase-1`, `epic:runtime`, `type:feature`, `comp:canvas`, `size:s`
**Depends on:** 1.4.4
**Estimate:** 2h

Load cards + edges from `/api/canvases/[id]` (from Issue 1.3.2), hydrate Reactflow via `setNodes`/`setEdges`. Render skeleton during load.

#### Acceptance Criteria
- [ ] Skeleton visible while loading
- [ ] Nodes + edges populated from DB
- [ ] Viewport restored to last saved position (`viewport` stored in canvas metadata)
- [ ] Handles 500-card canvas in <1s

#### Test Cases
1. Happy: 10 cards load + render
2. Happy: 500 cards load + render in <1s
3. Edge: empty canvas → empty state overlay
4. Edge: canvas has invalid card type in DB → logs warning, renders valid cards
5. Edge: API 500 → error state with retry

---

### Issue 1.4.6 — Pan/zoom/select/multi-select/delete/undo-redo

**Labels:** `phase-1`, `epic:runtime`, `type:feature`, `comp:canvas`, `size:m`
**Depends on:** 1.4.5
**Estimate:** 4h

#### Summary
Keyboard + mouse interactions; Cmd+Z undo / Cmd+Shift+Z redo stack (client-only, up to 50 entries, cleared on page reload).

#### Files
- Create: `lib/canvas/undo-redo.ts`
- Create: `lib/canvas/__tests__/undo-redo.test.ts`
- Modify: `components/canvas/canvas-root.tsx`

#### Acceptance Criteria
- [ ] Shift+click = multi-select
- [ ] Drag-rectangle = marquee select
- [ ] Delete / Backspace removes selection
- [ ] Cmd+A selects all
- [ ] Cmd+C / Cmd+V copy/paste
- [ ] Cmd+Z / Cmd+Shift+Z undo/redo (last 50 state mutations)
- [ ] Undo after autosave = creates new autosave
- [ ] Arrow keys nudge selection 1px; Shift+Arrow nudge 10px

#### Test Cases
1. Marquee select 3 cards → all 3 selected
2. Delete selection → all 3 removed (+ edges touching them)
3. Cmd+Z → cards restored with edges
4. Cmd+Shift+Z → re-deleted
5. Undo stack capped at 50 (oldest dropped)
6. Copy single card → paste → new card at +20/+20 offset with new id
7. Arrow key moves by 1, Shift+Arrow by 10
8. Edge: undo after deleting everything then adding new cards → correct state restored

---

## Epic 1.5 — Type System + Card Registry

**Goal:** central place where every card type declares its input type, output type, UI component, inspector schema, and executor function. Type-compatibility checker used by edge auto-promotion.

### Issue 1.5.1 — Zod schemas for all v1 types

**Labels:** `phase-1`, `epic:types`, `type:feature`, `size:m`
**Depends on:** 1.0.1
**Estimate:** 3h

#### Summary
Define Zod schemas for every data type carried on wires. Single source of truth for runtime validation + static type inference.

#### Files
- Create: `lib/types/domain.ts`
- Create: `lib/types/__tests__/domain.test.ts`

#### Acceptance Criteria
- [ ] All 15 types from spec §6 defined: `Query`, `PatentRef`, `PatentList`, `Patent`, `Paper`, `PaperList`, `Entity`, `IPCCode`, `Document`, `ArchivedPage`, `StructuredClaim`, `SummaryText`, `TranslatedText`, `ReportDoc`, `StatusList`
- [ ] Each has: runtime Zod schema + `z.infer` TypeScript type + example fixture
- [ ] Every type includes an `id` field for cite-anchoring
- [ ] Round-trip: `schema.parse(schema.parse(x))` is stable
- [ ] Invalid inputs produce descriptive errors

#### Test Cases
1. Each schema parses its fixture
2. Each schema rejects `null`/`undefined` unless explicitly nullable
3. `PatentList` accepts empty array
4. `PatentList` accepts 10k items (no arbitrary cap)
5. `PatentRef.number` format: US/EP/WO/JP/CN/KR prefixes accepted; others rejected
6. `IPCCode` validates format (e.g. `H01M10/052`)
7. `ReportDoc` markdown content preserves headings + lists

#### TDD Steps
- [ ] 1. Write test fixtures + schema tests
- [ ] 2. Run → fail
- [ ] 3. Implement schemas (see Appendix D for full schema code)
- [ ] 4. Run → pass
- [ ] 5. Commit: `feat(types): zod schemas for domain types`

---

### Issue 1.5.2 — Type compatibility checker

**Labels:** `phase-1`, `epic:types`, `type:feature`, `size:s`
**Depends on:** 1.5.1
**Estimate:** 2h

#### Summary
Pure function `isAssignable(sourceType, targetType): boolean` implementing the compat table from spec §23 Appendix A.

#### Files
- Create: `lib/types/compat.ts`
- Create: `lib/types/__tests__/compat.test.ts`

#### Acceptance Criteria
- [ ] Exhaustive table lookup + documented coercions
- [ ] `PatentRef` coerces to `PatentList` (single-element list)
- [ ] `Document` with extracted claim text coerces to `ClaimExtractor.input`
- [ ] Unknown types → false (never throws)
- [ ] Exhaustively tested over the Cartesian product of type pairs

#### Test Cases
- One test per listed pair in spec §23 (15 × 15 = 225 pairs; parameterized test)
- Edge: unknown source type → false
- Edge: null/undefined → false

---

### Issue 1.5.3 — Card registry

**Labels:** `phase-1`, `epic:types`, `type:feature`, `size:m`
**Depends on:** 1.5.1, 1.4.2
**Estimate:** 3h

#### Summary
Central registry mapping `cardType` → `{ component, inspectorFields, inputSchema, outputSchema, executor, icon, label, category }`.

#### Files
- Create: `lib/cards/registry.ts`
- Create: `lib/cards/__tests__/registry.test.ts`
- Create: `lib/cards/types.ts`

#### Acceptance Criteria
- [ ] `CardDefinition<TInput, TOutput>` TypeScript interface
- [ ] `registerCard(type, definition)` + `getCard(type)`
- [ ] Registry is a typed map; lookups narrow types via overloads
- [ ] Throws if a card is registered twice
- [ ] `listCardsByCategory()` returns the "+ menu" grouping

#### Test Cases
1. Register + lookup
2. Duplicate register throws
3. Lookup unknown type returns undefined (no throw)
4. Category grouping: each category returns expected card types

---

## Epic 1.6 — Inspector + Right Dock

**Goal:** the right-side panel — mutex between Inspector (when a card is selected) and Chat Dock (toggled by button). Includes an editable field library for inspector config.

### Issue 1.6.1 — RightDock mutex container

**Labels:** `phase-1`, `epic:inspector`, `type:feature`, `comp:inspector`, `size:s`
**Depends on:** 1.4.2
**Estimate:** 2h

#### Summary
Container that shows Inspector OR Chat Dock, never both. Toggle button lives on the right edge and is always visible.

#### Files
- Create: `components/canvas/right-dock/right-dock.tsx`
- Create: `components/canvas/right-dock/__tests__/right-dock.test.tsx`

#### Acceptance Criteria
- [ ] When a card is selected AND chat is closed → Inspector
- [ ] When chat is open → Chat (card selection no longer swaps)
- [ ] Toggle button flips chat open/close
- [ ] State preserved across card-selection changes (closing chat then selecting card shows inspector)
- [ ] Smooth slide animation (reduced-motion respected)

#### Test Cases
1. No selection, chat closed → dock hidden (or minimal inspector placeholder)
2. Select card → inspector appears
3. Open chat → chat replaces inspector
4. Close chat → returns to inspector if card still selected
5. A11y: toggle is a real `<button>` with aria-pressed

---

### Issue 1.6.2 — Inspector field library

**Labels:** `phase-1`, `epic:inspector`, `type:feature`, `comp:inspector`, `size:m`
**Depends on:** 1.6.1
**Estimate:** 4h

#### Summary
Reusable form fields used by every card's inspector: text, number, select, multiselect, date-range, toggle, textarea, json-editor, patent-number-input (with format validation).

#### Files
- Create: `components/canvas/right-dock/fields/*.tsx` (one file per field)
- Create: `components/canvas/right-dock/fields/__tests__/*.test.tsx`

#### Acceptance Criteria
- [ ] 9 field components: Text, Number, Select, Multiselect, DateRange, Toggle, Textarea, JsonEditor, PatentNumberInput
- [ ] Each: controlled + uncontrolled modes, error state, helper text, label
- [ ] Each: forwards ref, keyboard-navigable, a11y labeled
- [ ] Debounced onChange (200ms) for text fields to avoid thrashing autosave
- [ ] Visual regression snapshot per field in default/focus/error states

#### Test Cases (per field)
1. Renders with value
2. Changing value fires onChange (debounced)
3. Error prop shows red border + message
4. Disabled prop prevents interaction
5. A11y: label ↔ input associated
6. Keyboard: Tab/Shift+Tab cycles correctly

Additional for specific fields:
- `PatentNumberInput`: accepts `US10,234,567`, `EP1234567B1`, `WO2021/123456` formats; rejects `123`, `abc`, empty
- `DateRange`: start ≤ end enforced; single-date mode; "clear" button
- `JsonEditor`: syntax-highlights; invalid JSON shows inline error without clearing value

---

### Issue 1.6.3 — Background color + layer controls

**Labels:** `phase-1`, `epic:inspector`, `type:feature`, `comp:inspector`, `size:s`
**Depends on:** 1.6.2
**Estimate:** 2h

Following Eden's inspector: 7 background color swatches (white + 6 tints) + layer arrows (move to top / up / down / to bottom).

#### Test Cases
1. Click swatch → card's background updates
2. Click "to top" → card z-index = max + 1
3. Layer changes persist via autosave
4. Keyboard: arrow keys cycle swatches

---

## Epic 1.7 — Flowleap-Backend Service Client + AI SDK Tool Scaffold

**Goal:** typed HTTP client for flowleap + a few AI SDK tool wrappers to be used in Phase 1 cards + chat dock.

### Issue 1.7.1 — lib/flowleap/client.ts

**Labels:** `phase-1`, `epic:flowleap-client`, `type:feature`, `comp:server`, `size:m`
**Depends on:** 1.5.1
**Estimate:** 3h

#### Summary
HTTP client with Org API Key auth, Zod response validation, automatic retry with exponential backoff, telemetry.

#### Files
- Create: `lib/flowleap/client.ts`
- Create: `lib/flowleap/schemas.ts` (response schemas)
- Create: `lib/flowleap/__tests__/client.test.ts` (MSW-based)

#### Acceptance Criteria
- [ ] `flowleapFetch<T>(path, init, schema)` handles auth + retries + Zod validation
- [ ] Retries on 429 / 500-504 with exponential backoff (3 attempts, starting 500ms)
- [ ] `AbortSignal` supported — callers can cancel long-running requests
- [ ] Errors thrown are typed: `FlowleapError` with `{ status, code, message, retryable }`
- [ ] Timeout default 30s, configurable per call
- [ ] Logs request duration + outcome (for observability)

#### Test Cases
1. Happy: 200 → parsed + returned
2. Retry: 429 once → retries → 200
3. Retry: 3× 500 → throws after 3 attempts
4. Abort: cancelled mid-flight → rejects with AbortError (no retry)
5. Timeout: 35s response → aborts at 30s
6. Zod: schema mismatch → throws `FlowleapError` with `code: 'response_invalid'`
7. Auth: missing API key → throws before network
8. 401: invalid API key → throws `FlowleapError` with `code: 'auth_failed'`
9. Concurrent: 10 parallel calls don't share state

---

### Issue 1.7.2 — AI SDK tools for Phase 1

**Labels:** `phase-1`, `epic:tools`, `type:feature`, `comp:server`, `size:m`
**Depends on:** 1.7.1
**Estimate:** 3h

#### Summary
Define AI SDK `tool(...)` wrappers for 3 data tools + 3 canvas tools used in Phase 1. Full tool surface comes in Phase 2.

Data tools: `searchPatents`, `getPatent`, `buildQuery`.
Canvas tools: `getCanvasState`, `addCard`, `runCard`.

#### Files
- Create: `lib/ai/tools/search-patents.ts`
- Create: `lib/ai/tools/get-patent.ts`
- Create: `lib/ai/tools/build-query.ts`
- Create: `lib/ai/tools/canvas/get-state.ts`
- Create: `lib/ai/tools/canvas/add-card.ts`
- Create: `lib/ai/tools/canvas/run-card.ts`
- Create: `lib/ai/tools/index.ts` (barrel export)
- Create: `lib/ai/tools/__tests__/*.test.ts`

#### Acceptance Criteria
- [ ] Each tool defined via AI SDK's `tool({ description, inputSchema, execute })`
- [ ] `inputSchema` is a strict Zod schema (no `any`)
- [ ] Tool execution logs to `audit_log` on success/failure
- [ ] Canvas tools enforce canvas-ownership (the AI can only mutate canvases the requesting user has access to)
- [ ] Tools return stable IDs in all outputs (for cite-anchoring)

#### Test Cases (per tool)
1. Happy: valid input → expected output + audit row
2. Edge: invalid input → Zod error surfaced to AI SDK (not a 500)
3. Edge: underlying HTTP failure → tool returns a typed error, AI model can react
4. Auth: user without canvas access → `addCard` rejects
5. Concurrent: 5 parallel `addCard` calls on same canvas → all 5 land, no lost writes

---

## Epic 1.8 — Smart Cards (Search, Query Builder, Patent) + Plain Cards (Note, Sticky, Header, Shape)

**Goal:** ship the three most important smart cards + a full plain-card library so the canvas is actually usable.

### Issue 1.8.1 — Search card body (tabbed result rendering)

**Labels:** `phase-1`, `epic:cards`, `comp:card`, `type:feature`, `size:m`
**Depends on:** 1.4.2, 1.5.3
**Estimate:** 4h

#### Summary
The Search card's body: Tabs (Patents / NPL / Inventors), active-filter chips, paginated result rows, count badge.

#### Files
- Create: `components/canvas/cards/search/search-card.tsx`
- Create: `components/canvas/cards/search/search-result-row.tsx`
- Create: `components/canvas/cards/search/__tests__/search-card.test.tsx`

#### Acceptance Criteria
- [ ] Three tabs with counts in parentheses: `Patents (847)`, `NPL (5)`, `Inventors (3)`
- [ ] Active filter chips row (date, jurisdictions) — chips removable
- [ ] Result rows: patent number (blue, clickable) · applicant · year
- [ ] Virtualized list (react-virtual) when results > 50
- [ ] Pagination: "Load more" button; hits API with cursor
- [ ] Empty state: "No results. Try broadening filters."
- [ ] Loading state: skeleton rows while fetching

#### Test Cases
1. Renders with 5 results → 5 rows visible
2. Tab switch → different results
3. Click chip X → filter removed + query re-runs
4. Click row → drag-off handler fires (actual drag tested in 1.9.3)
5. 1000 results → virtualized (assert only ~20 DOM nodes)
6. Load more → appends next page
7. Empty results → empty-state UI
8. Loading → skeleton rows
9. Error → inline error + retry

---

### Issue 1.8.2 — Search card inspector

**Labels:** `phase-1`, `epic:cards`, `comp:inspector`, `type:feature`, `size:s`
**Depends on:** 1.6.2, 1.8.1
**Estimate:** 2h

Inspector form with fields: query (textarea), sources (multiselect: USPTO/EPO/BQ/NPL), date range, jurisdictions (multiselect), IPC (multiselect with autocomplete), sort (relevance/date), limit (number).

#### Test Cases
1. Editing query → autosave + card re-runs
2. Unchecking all sources → validation error "pick at least one"
3. Invalid date range (end < start) → validation error
4. IPC autocomplete: typing "H01M" → suggestions
5. Changing sort → re-runs without re-fetching (client-side sort)

---

### Issue 1.8.3 — Search card executor + streaming + caching

**Labels:** `phase-1`, `epic:cards`, `type:feature`, `comp:card`, `size:m`
**Depends on:** 1.7.2, 1.8.1, 1.8.2
**Estimate:** 4h

#### Summary
When params change or user clicks Run, call `searchPatents` tool; stream results into the card body as they arrive; compute `output_hash` = SHA-256 of canonical params; hit `result_cache` on identical hash.

#### Files
- Create: `lib/cards/executors/search.ts`
- Create: `lib/cards/executors/__tests__/search.test.ts`

#### Acceptance Criteria
- [ ] Executor is an async generator that yields partial results
- [ ] Results render progressively (first page shows in <1s)
- [ ] `output_hash` deterministic across param reordering (canonicalize keys)
- [ ] Cache hit returns instantly + shows "cached Xs ago" badge
- [ ] Cache TTL: 1 hour (configurable)
- [ ] Abort signal cancels in-flight request when user changes params mid-stream
- [ ] Errors classified: network / auth / rate-limit / invalid-query / unknown

#### Test Cases
1. Happy: params → 50 results streamed in
2. Cache hit: identical params → 0ms, "cached 15s ago" badge
3. Cache miss: any param change → fresh fetch
4. Cache TTL: result 1h+ old → re-fetch
5. Abort: user edits query mid-stream → previous request cancelled
6. Error: 429 → retry with backoff
7. Error: auth fail → card shows error state with "Reconnect"
8. Error: invalid CQL → inline error "Query syntax: ..."
9. Concurrent: two runs fired in quick succession → only the latest renders (older cancelled)
10. Param canonicalization: `{q: "a", sources: ["US","EP"]}` and `{sources: ["EP","US"], q: "a"}` produce same hash

---

### Issue 1.8.4 — Query Builder card

**Labels:** `phase-1`, `epic:cards`, `type:feature`, `comp:card`, `size:m`
**Depends on:** 1.7.2, 1.4.2
**Estimate:** 3h

Natural-language → CQL/USPTO query. Body shows generated query string with syntax highlight + diff-from-previous. Inspector: NL prompt, target syntax, "edit and lock" toggle.

#### Test Cases
1. Prompt "OLED displays after 2018" → generates `"OLED" AND PD>20180101`
2. Locked mode: editing query body persists, regenerate disabled
3. Regenerate with same prompt → deterministic (use temperature=0)
4. Prompt too vague → model returns clarifying question, rendered as hint
5. Empty prompt → button disabled
6. Output wire emits `Query` type
7. Cache: identical prompt → cached result

---

### Issue 1.8.5 — Patent card fetch + tabbed body

**Labels:** `phase-1`, `epic:cards`, `type:feature`, `comp:card`, `size:m`
**Depends on:** 1.7.2, 1.4.2
**Estimate:** 4h

Body: 6 tabs (Bib / Claims / Description / Family / Citations / Legal). Bib default. Description is lazy-loaded (can be 100KB+). Claims render with element numbering. Inspector: patent number input + default tab selector.

#### Test Cases
1. Enter US10,234,567 → bib + claims load in <1s
2. Switch to Description → lazy-loads on first click
3. Family tab: lists INPADOC members
4. Citations tab: backward + forward split
5. Legal tab: status per jurisdiction
6. Invalid patent number in inspector → validation error
7. Patent not found in DB → card shows "Not found in USPTO/EPO/BQ" state
8. Non-Latin content (Chinese/Japanese abstract) renders correctly
9. Patent with no family → Family tab shows "No other family members"
10. Output wire emits `Patent` type
11. Cache: identical number → cached

---

### Issue 1.8.6 — Note plain card (markdown)

**Labels:** `phase-1`, `epic:cards`, `type:feature`, `comp:card`, `size:s`
**Depends on:** 1.4.2
**Estimate:** 2h

WYSIWYG markdown editor (use `@tiptap/react` or similar already-used in chatbot). Autosave. Supports: headings, lists, bold/italic, code, links, checkboxes.

#### Test Cases
1. Type → content saves
2. Markdown shortcuts: `# ` → H1, `- ` → list, `[ ] ` → checkbox
3. Paste markdown text → rendered, not literal
4. Very long note (10k chars) → performant
5. A11y: editor is focusable, announces formatting changes

---

### Issue 1.8.7 — Sticky plain card

**Labels:** `phase-1`, `epic:cards`, `type:feature`, `comp:card`, `size:xs`
**Depends on:** 1.4.2
**Estimate:** 1h

Small plain-text card, handwritten-feel font (Caveat), 6 color presets, slight random rotation (-3° to +3°). Max 300 chars. Fixed size.

#### Test Cases
1. Renders with text + color
2. Max 300 chars enforced
3. Random rotation applied once, persisted (not re-randomized on re-render)
4. Color picker in inspector

---

### Issue 1.8.8 — Section header + Shape plain cards

**Labels:** `phase-1`, `epic:cards`, `type:feature`, `comp:card`, `size:s`
**Depends on:** 1.4.2
**Estimate:** 2h

- **Section header:** single-line label + hash prefix, spans a region (resizable wide + short)
- **Shape:** rectangle / circle / arrow / line (Excalidraw-style primitives)

#### Test Cases
1. Header: renders text with `#` prefix
2. Shape: 4 variants render
3. Shape: stroke + fill color editable in inspector
4. Both: resizable

---

## Epic 1.9 — Edge Wiring, Type Promotion, Drag-Off

**Goal:** connections actually do something — compatible wires promote to data flow and trigger downstream re-run; dragging a search result row off spawns a Patent card with an annotation edge.

### Issue 1.9.1 — Edge creation + compatibility check + auto-promote

**Labels:** `phase-1`, `epic:wiring`, `type:feature`, `comp:canvas`, `size:m`
**Depends on:** 1.4.3, 1.5.2, 1.5.3
**Estimate:** 3h

#### Summary
When user drags from one card to another, create an edge. Check output type → input type via compat table. If compatible, set `is_data_flow=true` and wire the target's input. Otherwise, keep as annotation.

#### Files
- Create: `lib/canvas/wiring.ts`
- Create: `lib/canvas/__tests__/wiring.test.ts`

#### Test Cases
1. Search (PatentList) → Collection (PatentList input) → data wire
2. Patent (Patent) → Family (PatentRef input) → data wire (with implicit coercion)
3. Note (no output) → Search (Query input) → annotation only
4. Search → Search (two unrelated) → annotation
5. Attempting cycle → blocked with toast "Cycles not allowed"
6. Self-loop → blocked
7. Delete source card → edge removed via FK cascade
8. Multiple wires into same input → later wins (with toast explaining)

---

### Issue 1.9.2 — Cascade re-run with debounce + cache-skip

**Labels:** `phase-1`, `epic:wiring`, `type:feature`, `comp:canvas`, `size:m`
**Depends on:** 1.9.1, 1.8.3
**Estimate:** 4h

When a data wire's source output changes, re-run downstream — debounced 300ms, skip if output_hash unchanged.

#### Test Cases
1. Change Search params → wired downstream Chart re-runs
2. Change back to original → cache hit, no actual re-run
3. Rapid changes (5 in 1s) → 1 downstream re-run, not 5
4. Fan-out: one source wired to 3 downstream → all 3 re-run in parallel
5. Fan-in: 2 sources → Merge node — changing either triggers Merge
6. Downstream error → subsequent downstreams blocked
7. Toggle "auto-run off" in inspector → cascading skips this card
8. Long chain: 5 cards → mutation at root propagates correctly to leaf

---

### Issue 1.9.3 — Drag-off: search row → standalone Patent card

**Labels:** `phase-1`, `epic:wiring`, `type:feature`, `comp:canvas`, `size:m`
**Depends on:** 1.8.1, 1.8.5
**Estimate:** 3h

Drag a patent row out of the Search card body. On drop (outside the Search card), create a Patent card at the drop position + create an annotation edge Search→Patent.

#### Test Cases
1. Drag row + drop on empty canvas → Patent card spawns
2. Drag row + drop on another card → no-op
3. Drag row + drop back on same Search card → no-op
4. Patent card fetches the patent on spawn
5. Annotation edge created (is_data_flow=false)
6. Abort drag (Esc) → no card created

---

## Epic 1.10 — Minimal Chat Dock

**Goal:** a usable chat UI that streams AI responses, uses the canvas JSON as system-prompt context, supports the 6 Phase-1 tools. No `@` picker, no `/` menu yet — Phase 2.

### Issue 1.10.1 — ChatDock component

**Labels:** `phase-1`, `epic:chat-dock`, `type:feature`, `comp:chat`, `size:m`
**Depends on:** 1.6.1
**Estimate:** 3h

Right-dock UI; message list (virtualized); input box with "Plan, / coming soon" placeholder; auto-scroll on new message (unless user has scrolled up).

#### Test Cases
1. Message appears top-down, scrolls to bottom
2. User scrolls up → auto-scroll disabled until they scroll back down
3. Long message (2k chars) → renders with line wrapping
4. Markdown in assistant message → rendered
5. Keyboard: Enter sends, Shift+Enter newline
6. A11y: role="log", live regions for new messages

---

### Issue 1.10.2 — useChat integration with canvas context

**Labels:** `phase-1`, `epic:chat-dock`, `type:feature`, `comp:chat`, `size:m`
**Depends on:** 1.7.2, 1.10.1
**Estimate:** 4h

Wire chatbot's existing AI SDK setup to the Phase 1 tools. System prompt includes a compressed canvas JSON snapshot (< 4k tokens — use summarization if larger). User messages stream, tool calls render as collapsible blocks.

#### Test Cases
1. "What's on the canvas?" → AI calls `getCanvasState`, summarizes
2. "Search for OLED displays" → AI calls `addCard` (Search) + `runCard`
3. Tool call block shows inputs + collapsed outputs by default
4. Click to expand tool block → shows full outputs
5. Stream cancellation: close browser tab mid-stream → server stops generation
6. Rate-limit: 429 from model → toast "Slow down, try again in 10s"
7. Context too large (20k tokens) → summarized before send
8. Multi-turn: 10 exchanges preserved in thread

---

### Issue 1.10.3 — Tool rendering + execution loop

**Labels:** `phase-1`, `epic:chat-dock`, `type:feature`, `comp:chat`, `size:s`
**Depends on:** 1.10.2
**Estimate:** 2h

Render each tool call with: icon + name + 1-line summary of inputs + expandable full output JSON. Cite-anchored: patent numbers in output render as clickable card pills.

#### Test Cases
1. `searchPatents` call → "🔧 searchPatents → 47 results ▼"
2. `addCard` call → "🔧 addCard · type=search → id=abc123"
3. Expand → full JSON input + output
4. Click patent number pill → opens the Patent card on canvas
5. Streaming: tool call renders before it completes (shows spinner)

---

### Issue 1.10.4 — Audit writes on every AI turn

**Labels:** `phase-1`, `epic:audit`, `comp:server`, `type:feature`, `size:s`
**Depends on:** 1.10.2, 1.2.5
**Estimate:** 1–2h

Every user message + assistant response writes to `audit_log` with context, tool calls, model used, tokens, latency. Lay the foundation for Phase 5's enforcement.

#### Test Cases
1. User sends message → one `audit_log` row with `action='chat.user_message'`
2. Assistant response → one row with full tool call list
3. Failed model call → row with `action='chat.error'` + error details
4. Row includes: model, input_tokens, output_tokens, latency_ms

---

## Epic 1.11 — Shell UI

**Goal:** left sidebar, top bar, bottom-center toolbar with `+` menu, zoom controls, keyboard shortcuts. Everything around the canvas itself.

### Issue 1.11.1 — Left sidebar

**Labels:** `phase-1`, `epic:shell`, `type:feature`, `comp:sidebar`, `size:m`
**Depends on:** 1.3.3, 1.1.4
**Estimate:** 3h

Icon row (Home/Star/Library/Search) + Recents (last 5 canvases) + Workspace (current canvas expanded with card-type counts) + Templates (placeholders for v1) + Pinned (user's pinned items) + OrgSwitcher at bottom.

#### Test Cases
1. Recents shows last 5 opened canvases
2. Workspace shows current canvas name + card-type counts (e.g. "Searches (3)")
3. Click a recent → navigates to it
4. Templates list: 5 placeholders for v1 (Quick Prior Art / Landscape / Competitor Watch / Invalidity / FTO)
5. Search icon opens command palette (basic: filters by name)
6. A11y: full keyboard navigation

---

### Issue 1.11.2 — Top bar

**Labels:** `phase-1`, `epic:shell`, `type:feature`, `size:s`
**Depends on:** 1.3.4
**Estimate:** 2h

Breadcrumb (org / canvas), "Edited Xs ago" or "Saving…" (from autosave state), Share button (placeholder for Phase 5), Pin, Star, Info, ⋯ menu.

#### Test Cases
1. Breadcrumb navigable
2. "Saving…" appears during save; "Edited Xs ago" after
3. Share button exists but disabled in v1 with tooltip "Coming in v2"
4. ⋯ menu: Rename / Duplicate / Delete / Export canvas (all wired)

---

### Issue 1.11.3 — Bottom-center floating toolbar

**Labels:** `phase-1`, `epic:shell`, `type:feature`, `size:s`
**Depends on:** 1.4.2
**Estimate:** 2h

Pointer · `+` add · ✦ AI · A text · ▭ shape · ⊞ frame · 📁 folder · ▶ Run graph · 💾 Save as template. Active tool highlighted.

#### Test Cases
1. Clicking pointer switches cursor mode
2. Clicking `+` opens menu (from 1.11.4)
3. Clicking A text lets user click on canvas to place a text node
4. ▶ Run graph triggers all smart cards to re-run (respects cache)
5. 💾 Save as template opens a name-prompt modal; saves canvas as a template

---

### Issue 1.11.4 — `+` menu dropdown (grouped)

**Labels:** `phase-1`, `epic:shell`, `type:feature`, `size:s`
**Depends on:** 1.11.3, 1.5.3
**Estimate:** 2h

Groups: **Patent smart cards** (Phase 1: Search / Query Builder / Patent), **Plain** (Note / Chat-card-placeholder / Sticky / Header / Shape / Upload / Add from workspace), **AI** (Generate canvas from prompt — Phase 4).

#### Test Cases
1. Menu lists 3 smart cards + 6 plain + 1 AI (disabled)
2. Keyboard: Arrow keys navigate, Enter selects
3. Selecting a card drops it at canvas center + auto-focuses inspector
4. Accessible as `<menu>` with proper roles

---

### Issue 1.11.5 — Global keyboard shortcuts

**Labels:** `phase-1`, `epic:shell`, `type:feature`, `size:s`
**Depends on:** 1.11.4
**Estimate:** 2h

⇧S (Search), ⇧P (Patent), ⇧N (Note), ⇧Q (Query Builder), ⇧T (Sticky), ⇧H (Header), ⇧F (File upload — placeholder), ⇧/ (focus search), Cmd+K (command palette — basic), Esc (clear selection / close dock).

#### Test Cases
1. Each shortcut creates the right card
2. Shortcuts disabled in inputs (text fields, editors)
3. Shortcut overlay (⌘/?) shows help
4. Cmd+K command palette works (filters canvases + commands)

---

## Epic 1.12 — Phase 1 Acceptance

### Issue 1.12.1 — End-to-end acceptance test

**Labels:** `phase-1`, `epic:acceptance`, `type:test`, `size:m`
**Depends on:** ALL Phase 1 epics
**Estimate:** 3h

#### Summary
Single Playwright spec that runs the full user journey: sign up → create canvas → drop Search → configure query + filters → run → drag a row off as Patent → drop Note → wire Query Builder → Search → open chat dock → "summarize these results" → assistant responds with cited patents → logout → log back in → everything persisted.

#### Files
- Create: `tests/e2e/phase1-acceptance.spec.ts`

#### Acceptance Criteria
- [ ] Test completes in under 3 minutes
- [ ] No flakiness (100 runs = 100 passes)
- [ ] Screenshots captured at each major step (artifacts for review)
- [ ] Runs against a staged flowleap-backend (not production)

---

### Issue 1.12.2 — Performance + a11y audit

**Labels:** `phase-1`, `epic:acceptance`, `type:test`, `size:s`
**Depends on:** 1.12.1
**Estimate:** 2h

#### Acceptance Criteria
- [ ] Lighthouse: Performance ≥ 85, Accessibility ≥ 95, Best Practices ≥ 90 on `/canvases/:id` with 20 cards
- [ ] axe-core: zero serious/critical violations
- [ ] 60fps pan/zoom with 200 cards
- [ ] Initial canvas load < 2s on mid-range laptop

---

# Phase 2 — AI Co-Pilot (BROAD)

## Phase 2 Overview

**What ships:** The chat dock becomes fully featured — `@` picker resolves any card/patent/canvas, `/` slash menu drives canvas-mutation, the full data tool surface is live, per-card chat threads, multi-thread switching, and Auto model routing via Vercel AI Gateway.

**Dependencies:** Phase 1 complete.

**Parallelism:** Epics 2.1–2.5 are largely independent. 2.6 (Auto routing) should be last — tunes based on observed tool-call shapes.

## Epic 2.1 — `@` Mention System

### Goal
Typing `@` in any chat input opens a picker of cards/patents/canvases; selecting one pins it as a context pill on the message.

### Files
- Create: `components/canvas/chat/mention-picker.tsx`
- Create: `components/canvas/chat/mention-pill.tsx`
- Create: `lib/chat/mention-index.ts` (search index)
- Tests: corresponding `__tests__/*.test.tsx`

### Acceptance Criteria
- [ ] `@` opens picker at cursor
- [ ] Picker lists: cards on current canvas (grouped by type), recent searches, recent patents, other canvases in org
- [ ] Fuzzy search (MiniSearch or Fuse)
- [ ] Select inserts a pill (`@card:abc123`) into the message + shows under input
- [ ] Pills are removable before send
- [ ] Multiple mentions stack
- [ ] Max 10 mentions per message; 11th shows disabled-state + tooltip
- [ ] Keyboard: ↑↓ navigate, Enter select, Esc cancel

### Edge Cases to Test
- Empty canvas (no cards)
- 500+ cards (perf + virtualization)
- Cards with no title (use type + id)
- Deleted card referenced → "Unknown reference" in message
- Mention in middle of message vs. start vs. end
- Paste-in with `@` character literal (no picker)
- Mobile (touch selection)
- RTL text mentions

### Definition of Done
Universal DoD + Chromatic snapshots for picker open states + <100ms open latency on 500 items.

---

## Epic 2.2 — `/` Slash Command System

### Goal
Typing `/` opens a command menu of all Phase 1 actions (see spec §7 slash command table).

### Files
- Create: `components/canvas/chat/slash-menu.tsx`
- Create: `lib/chat/commands/*.ts` (one file per command)
- Create: `lib/chat/commands/registry.ts`

### Acceptance Criteria
- [ ] 12 v1 commands from spec (`/search`, `/patent`, `/family`, `/cite`, `/chart`, `/summarize`, `/translate`, `/explain`, `/improve-query`, `/template`, `/export`, `/build`)
- [ ] Each command has: name, description, argument schema (Zod), handler
- [ ] Arguments parsed after the command name (e.g. `/patent US10,234,567`)
- [ ] Handler either: (a) inserts into message + sends, or (b) opens a dialog for more args
- [ ] Fuzzy search on command name
- [ ] Shows inline help as user types (e.g. `/patent <number>`)

### Edge Cases to Test
- Unknown command → "Unknown. Did you mean /patent?"
- Missing args → prompt for them
- Too many args → warn + truncate
- Command inside text (not at start) → don't trigger menu
- `/search` with no query → use AI to generate query from recent context
- Escape after partial type → menu closes

### Definition of Done
Every v1 command has unit tests + an integration test verifying the action it triggers.

---

## Epic 2.3 — Complete Tool Surface

### Goal
Implement the remaining data + canvas-mutation tools beyond Phase 1's six.

### Tools to implement (11 data + 5 canvas)

**Data:** `searchNPL`, `getFamily`, `getCitations`, `getLegalStatus`, `extractClaim`, `translateText`, `summarize`, `searchWayback`.

**Canvas:** `wireCards`, `updateCardParams`, `runGraph`, `getCardData`, `addAnnotation`.

### Acceptance Criteria
- [ ] Each tool: Zod inputSchema + handler + audit_log write + unit tests + integration tests against MSW-mocked flowleap
- [ ] Every tool's output references stable IDs for cite-anchoring
- [ ] Canvas mutation tools all enforce ownership
- [ ] `runGraph` streams per-card status updates back to the client
- [ ] Parallelism: `runGraph` executes independent branches concurrently, sequential branches serially

### Edge Cases to Test (per tool)
See **Appendix C — Edge Case Checklists** for the full list; every tool must cover: empty input, oversized input, network error, rate limit, auth failure, partial results, cache hit/miss, concurrent calls, malformed response, unicode data, cancellation mid-call.

### Definition of Done
100% of v1 tool surface callable from the AI SDK, with audit-log rows proving execution.

---

## Epic 2.4 — Per-Card Chat

### Goal
Right-click a card → "Chat with this card" → new thread created with the card pre-pinned as the only context.

### Files
- Create: `components/canvas/cards/card-context-menu.tsx`
- Modify: chat dock to handle `scopedCardId`

### Acceptance Criteria
- [ ] Context menu item "Chat with this card"
- [ ] 💬 icon on card header when hovered (shortcut)
- [ ] Creates new thread with `scoped_card_id` set
- [ ] Dock title shows scoped card name
- [ ] Suggestions tailored to card type (e.g. "Explain this patent" / "What are the closest similar patents?")

### Edge Cases
- Scoped card deleted during chat → thread banners "This card was deleted" + still navigable for history
- Navigate away + back → thread persists
- Scoped chat can still `@` other cards (additional context)

### Definition of Done
Universal DoD + E2E test of the full per-card chat flow.

---

## Epic 2.5 — Multi-Thread Support

### Goal
Each canvas has 1+ threads; dock header has a thread switcher.

### Acceptance Criteria
- [ ] "+ New thread" creates empty thread
- [ ] Thread switcher dropdown lists all threads in canvas (most-recently-active first)
- [ ] Threads have auto-generated names from first user message (AI-summarized)
- [ ] Delete thread from the ⋯ menu
- [ ] Per-card chats show as nested in their card's context

### Edge Cases
- 100+ threads in one canvas → virtualized dropdown
- Delete active thread → fall back to most recent other thread
- Rename thread with empty name → rejected

### Definition of Done
Universal DoD + visual regression for thread switcher.

---

## Epic 2.6 — Auto Model Routing

### Goal
The "Auto" mode selects fast vs. slow model based on heuristics. Explicit user override always wins.

### Routing heuristics
- No tools expected + short context → Haiku 4.5 / Gemini Flash
- ≥1 tool call expected OR context > 8k tokens → Sonnet 4.6
- Multi-step tool plan OR "deep research" phrases → Opus 4.6
- User-forced model → use that, no override

### Acceptance Criteria
- [ ] Routing implemented as a pure function `route(message, context): ModelId`
- [ ] Unit-tested on 20 prompt scenarios with expected routes
- [ ] A/B testable via feature flag (A=old router, B=new)
- [ ] Observability: log chosen model per turn

### Edge Cases
- Context at exactly threshold → deterministic (no flapping)
- Empty context → default fast
- Gateway-level model unavailable → fall back to next-tier model + log
- Very long multi-turn (50 messages) → summarize context before send

### Definition of Done
Golden-set of 50 prompts with expected routes, nightly eval green.

---

# Phase 3 — Smart Card Library (BROAD)

## Phase 3 Overview

**What ships:** the remaining 13 smart cards so the canvas supports every v1 patent-search task end-to-end. Typed edge auto-promotion and cascade re-run semantics (scaffolded in Phase 1) become production-quality.

**Dependencies:** Phases 1 + 2.

**Parallelism:** Each card epic is independent of the others; multiple engineers can work in parallel.

## Epic 3.1 — Family + Citation Graph Cards

### Acceptance Criteria
- [ ] Family card: accepts `PatentRef`; shows INPADOC simple/extended family as a mini tree; scope toggle; jurisdiction filter; outputs `PatentList`
- [ ] Citation Graph card: accepts `PatentRef` or `PatentList`; renders force-directed graph (d3-force or react-force-graph); direction (back/fwd/both); depth 1–3; collapse-by-family toggle; outputs `PatentList` of cited/citing patents

### Files
- `components/canvas/cards/family/*`
- `components/canvas/cards/citation-graph/*`
- Executors: `lib/cards/executors/{family,citations}.ts`

### Edge Cases to Test
Patent with no family; family with 200+ members (virtualized); cyclic citations; forward citations for a 2-month-old patent (likely zero); `PatentList` with 100 patents (performance); network failure mid-graph-build; cancellation during render.

### Definition of Done
Universal DoD + Chromatic snapshots for empty/small/large states + force-graph a11y fallback (tabular view for screen readers).

---

## Epic 3.2 — Chart Card

### Acceptance Criteria
- [ ] Accepts `PatentList` or `PaperList`
- [ ] 4 chart types: by year / by top applicant / by jurisdiction / by IPC
- [ ] Inspector: chart type selector, bin size, top-N limit
- [ ] Renders via Recharts (chatbot already may have it) or visx
- [ ] Clicking a bar filters a downstream Filter card (if wired)

### Edge Cases
Empty input; single-datapoint; 10k patents (binning); very long applicant names; unicode IPC codes; assignees tied at rank N → stable ordering.

---

## Epic 3.3 — NPL / Scholar Card

### Acceptance Criteria
- [ ] Accepts `Query` + filters
- [ ] Uses existing `/v1/npl-search` (OpenAlex) + `/v1/academic-search` (arXiv + Semantic Scholar)
- [ ] Body: paginated paper rows (title, authors, year, citation count, open-access flag)
- [ ] Inspector: sources multiselect, date range, type (journal/chapter/proceedings/preprint), open-access toggle
- [ ] Outputs `PaperList`

### Edge Cases
Papers with no abstract; non-English titles; retracted papers (skip); identical DOIs across sources (dedupe).

---

## Epic 3.4 — Wayback Card + `/v1/wayback` endpoint

### Acceptance Criteria
- [ ] New flowleap endpoint `/v1/wayback` wraps Internet Archive CDX + Memento APIs
- [ ] Card accepts URL + date range
- [ ] Body: list of snapshots with thumbnail + crawl date
- [ ] Clicking a snapshot opens archived page in new tab
- [ ] Outputs `ArchivedPageList`

### Edge Cases
URL with no snapshots; URL with 10k snapshots (paginate); robots.txt exclusions; date range outside coverage; redirected URL.

---

## Epic 3.5 — File / Doc Card + OCR

### Acceptance Criteria
- [ ] Accepts PDF / DOCX / image uploads (≤ 25 MB)
- [ ] Calls existing `/v1/ocr` (Mistral Document AI)
- [ ] Body: filename + thumbnail + extracted text preview + word count
- [ ] OCR toggle (off for text-PDFs skips OCR, uses embedded text)
- [ ] Language hint
- [ ] Outputs `Document`

### Edge Cases
Corrupt PDF; password-protected PDF; 100-page PDF (perf); non-Latin scripts; scanned-but-skewed pages; DOCX with embedded images.

---

## Epic 3.6 — Collection Card

### Acceptance Criteria
- [ ] Accepts `PatentList` (via wire) OR manual drag-drop of Patent cards
- [ ] Body: patent rows + count + CSV/RIS export button
- [ ] Inspector: name, sort order, dedupe-by (number/family)
- [ ] Outputs `PatentList` (the curated set)

### Edge Cases
Drag-drop from multiple sources; duplicate patents across sources (dedupe); removing a patent via UI persists.

---

## Epic 3.7 — Claim Extractor Card

### Acceptance Criteria
- [ ] Accepts `PatentRef` + claim number(s)
- [ ] Uses existing `/v1/analyze-claim`
- [ ] Body: structured element list with numbered breakdown (preamble, elements a/b/c, limitations)
- [ ] Outputs `StructuredClaim`

### Edge Cases
Claim with 20+ elements; claim in Chinese/Japanese (translate first); method claim vs. apparatus claim formatting; dependent claim that references parent (auto-expand).

---

## Epic 3.8 — Legal Status Card

### Acceptance Criteria
- [ ] Accepts `PatentRef` or `PatentList`
- [ ] Uses existing `/v1/legal-search`
- [ ] Body: timeline per jurisdiction with color-coded statuses (pending / granted / expired / revoked / abandoned)
- [ ] Outputs `StatusList`

### Edge Cases
Patent with no legal data; patent revoked in EP but alive in US (jurisdiction split); very old patent (no digital record).

---

## Epic 3.9 — Translate + Summarize Cards + `/v1/translate` endpoint

### Acceptance Criteria
- [ ] New flowleap endpoint `/v1/translate` (LLM-mediated translation)
- [ ] Translate card: accepts text or `PatentRef`; auto-detects source lang; target lang selector (default EN); outputs `TranslatedText`
- [ ] Summarize card: accepts `PatentRef` / `PatentList` / text; style selector (executive / technical / plain / claims-focused); length selector; outputs `SummaryText`
- [ ] Both cache aggressively (same input + params = cache hit)
- [ ] Outputs are cite-anchored (reference back to source IDs)

### Edge Cases
Very long input (> 100k chars — summarize in chunks); mixed languages; domain-specific jargon; translation that changes patent number formats (preserve originals); summarize empty list → "nothing to summarize".

---

## Epic 3.10 — Merge + Filter Cards

### Acceptance Criteria
- [ ] Merge: 2+ `PatentList` inputs → deduped union; dedupe-by toggle (patent number / family); outputs merge stats (input counts, dedupe count, final count)
- [ ] Filter: 1 `PatentList` → filtered list; filter chips (date, jurisdiction, IPC, applicant); chainable

### Edge Cases
Merge of 2 disjoint lists; merge with overlap; filter resulting in empty list; filter with no active filters (pass-through).

---

## Epic 3.11 — Report Draft Card

### Acceptance Criteria
- [ ] Accepts mixed inputs (refs + queries + notes + charts)
- [ ] Template selector (Memo / Landscape / Executive / FTO / Invalidity — matching Phase 4 templates)
- [ ] Body: editable markdown preview with live re-generation when inputs change
- [ ] Every AI-generated paragraph is cite-anchored
- [ ] Outputs `ReportDoc`
- [ ] Export via toolbar button (Phase 4)

### Edge Cases
No inputs → template skeleton; input changes mid-draft → regenerate button prompt (don't auto-overwrite user edits); very large input (truncate with visible "..." notice).

---

## Epic 3.12 — All Remaining Plain Cards

### Acceptance Criteria
- [ ] Chat card (on-canvas chat bubble, different from chat dock)
- [ ] Link card (URL preview via OG tags; fallback to text URL)
- [ ] Image card (with optional OCR → Document wire)

### Edge Cases
Link with no OG tags; image > 10 MB (compress); broken image URL.

---

## Epic 3.13 — Typed Edge Auto-Promotion Production Quality

### Acceptance Criteria
- [ ] Hover preview shows compatibility ("✓ Compatible (PatentList → Collection)" or "— Annotation only")
- [ ] Invalid attempted wire shows why ("Search emits PatentList but Note has no input")
- [ ] Multi-slot targets (Merge, Compare) show slot picker on drop
- [ ] Cascading execution uses topological sort; reports cycles pre-emptively

### Edge Cases
100-node graph with long chains; fan-out of 20; cycle detection on graph mutation (not after).

---

# Phase 4 — Deep Research + Export (BROAD)

## Phase 4 Overview

**What ships:** The showcase feature — Deep Research mode — plus 5 built-in templates and .docx / PDF / CSV / RIS exports.

## Epic 4.1 — Deep Research Planning Agent

### Goal
User triggers `✦ AI` or `/build <prompt>`. AI agent plans → executes → populates canvas end-to-end.

### Architecture
- **Planner** (Opus) produces a structured plan: list of `{step, cardType, params, dependencies}` items
- **Plan preview UI** shows the checklist + allows edit/approve
- **Executor** walks the plan, calling canvas-mutation tools + data tools in order
- **Progress feed** streams each step's status to the chat dock
- **Interrupt/pause** buttons pause execution + let user refine

### Acceptance Criteria
- [ ] Planning uses a fixed system prompt (`lib/ai/prompts/deep-research-planner.ts`) version-controlled
- [ ] Plan validated against a Zod schema before execution
- [ ] Execution respects plan order + parallelism markers
- [ ] Failures in one step don't abort the whole plan (mark failed, continue)
- [ ] Final output: populated canvas + Report Draft card + chat summary
- [ ] Audit log records the plan + every executed step

### Edge Cases to Test
Vague prompt (ask clarifying question); adversarial prompt (prompt injection attempt — refused); plan with a cycle (reject at planning time); user interrupts mid-execution (partial canvas acceptable); model runs out of context mid-plan (summarize + continue); flowleap rate-limit during execution (backoff + retry, continue other steps).

### Definition of Done
E2E test for each of the 5 templates completing under 15 minutes.

---

## Epic 4.2 — Built-in Templates

### Goal
5 templates from spec §24: **Quick Prior Art**, **Landscape Report**, **Competitor Watch**, **Invalidity**, **FTO**.

### Files
- `lib/templates/quick-prior-art.ts`
- `lib/templates/landscape.ts`
- `lib/templates/competitor-watch.ts`
- `lib/templates/invalidity.ts`
- `lib/templates/fto.ts`

### Acceptance Criteria (per template)
- [ ] Machine-readable template DSL (`TemplateSpec`): list of cards + wires + sample params
- [ ] Renders as a clickable tile in the left sidebar Templates section
- [ ] `/template <name> <args>` slash command instantiates it at cursor position
- [ ] Each template has a golden-set E2E test with expected card count + types

### Edge Cases
Template with unavailable data source (e.g. Wayback down) → gracefully skip + annotate.

---

## Epic 4.3 — Export: PDF / CSV / RIS / .docx

### Acceptance Criteria
- [ ] Patent → PDF: renders Bib + Claims + Description + Family + Citations into a printable PDF (use `react-pdf` or Chromium + Puppeteer on server)
- [ ] Collection → CSV + RIS: standard fields (number, title, applicants, pub date, abstract)
- [ ] Report Draft → .docx: uses `docx` npm library; preserves headings, lists, bold, links, footnotes for citations
- [ ] Export respects cite-anchoring — patent numbers in the .docx are hyperlinks or footnoted

### Edge Cases
Patent with missing fields (e.g. no abstract) → export with "N/A"; CSV with Unicode (use UTF-8 BOM); RIS with 10k patents (stream-write); .docx > 1MB (warn user + offer ZIP download).

### Definition of Done
Each format has an E2E test that exports → downloads → re-parses → asserts structure.

---

## Epic 4.4 — New Flowleap Endpoints

### `/v1/wayback`
- [ ] Wraps Internet Archive CDX + Memento APIs
- [ ] Accepts URL + date range; returns list of snapshots
- [ ] Respects Wayback's rate limits
- [ ] Caches snapshots for 24h

### `/v1/translate`
- [ ] Wraps LLM (route via existing provider factory)
- [ ] Accepts text or patent ref + target lang
- [ ] Returns translated text + confidence scores
- [ ] Caches identical inputs for 7 days

### Acceptance Criteria
- [ ] Both endpoints: OpenAPI docs updated
- [ ] Clerk-auth protected (same as other endpoints)
- [ ] Rate-limited per org
- [ ] Integration tests

---

# Phase 5 — Collab + Defensibility (BROAD)

## Phase 5 Overview

**What ships:** team/firm-tier readiness — share-by-link, audit-log enforcement, cite-anchoring with "unverified" badges, Polar billing wiring, DPA / zero-retention LLM path.

## Epic 5.1 — Share-by-Link

### Acceptance Criteria
- [ ] `Share` button opens dialog: permission (read-only / co-edit) + expiration (never / 7d / 30d / 90d) + "Copy link"
- [ ] Shared link: `/canvases/shared/<token>` — visiting creates a canvas-scoped membership for the visitor's Clerk user
- [ ] Revoke from share dialog
- [ ] Audit-log entry on create/visit/revoke
- [ ] Shared canvases appear in visitor's sidebar under "Shared with me"

### Edge Cases
Visitor not signed in → sign-in flow then return to canvas; token expired → friendly error + revoke option for owner; co-edit by 2 users simultaneously → last-write-wins at the card level (no real-time conflict resolution in v1); link shared to someone who's already a member → no-op (upgrade permission if higher).

### Definition of Done
E2E for all 4 permission/expiration combos + cross-browser test (share from Chrome, open in Firefox).

---

## Epic 5.2 — Audit Log Enforcement

### Acceptance Criteria
- [ ] Every search, AI response, export, share-action, template-instantiation writes `audit_log`
- [ ] Audit-log viewer page (`/canvases/:id/audit`) for canvas owners
- [ ] CSV export of audit log
- [ ] Retention: audit_log keeps for plan-dependent TTL (Free/Pro: 30 days; Team: 1 year; Enterprise: configurable)
- [ ] Immutable rows (no UPDATE or DELETE in production; add constraint via pg revoke)

### Edge Cases
10k+ rows in a canvas — paginated + virtualized; user deletes canvas → audit entries retained but redacted to action-type + timestamp only.

### Definition of Done
Compliance checklist in the audit-log viewer (GDPR-right-to-erasure flow documented in docs).

---

## Epic 5.3 — Cite-Anchoring + "Unverified" Badge

### Acceptance Criteria
- [ ] Assistant response parser detects patent/paper number patterns + verifies each appears in the context pills or tool outputs for the turn
- [ ] Unverified references render with a red "⚠ unverified" badge + tooltip
- [ ] Verified references render as clickable `@card:<id>` pills
- [ ] Unverified-rate metric logged per turn for monitoring

### Edge Cases
Intentionally quoted but not cited (e.g. "US10,234,567 is too old" in user message) — don't flag user content, only assistant; non-standard patent number format → skip (don't false-positive); patent mentioned in summarized context but not in fresh tool output → flagged (context may be stale).

### Definition of Done
E2E: user asks "explain this patent" with a @ref → no unverified. User asks "find patents" and AI hallucinates one → unverified badge visible. Both automated.

---

## Epic 5.4 — Polar Billing Wiring

### Acceptance Criteria
- [ ] Flowleap-backend already integrates Polar — wire chatbot's auth context to it
- [ ] Tier-based feature gates (Free: 1 canvas, capped queries/day, no export; Pro: unlimited; Team: + share + audit viewer + .docx)
- [ ] Paywall UI on feature-gate encounter
- [ ] Upgrade flow redirects to Polar checkout
- [ ] Webhook handler for subscription events

### Edge Cases
Subscription lapses mid-session → graceful degrade with notice; org upgrade → all members get new features; downgrade at renewal (not immediate).

---

## Epic 5.5 — DPA / Zero-Retention LLM Path

### Acceptance Criteria
- [ ] AI Gateway config switchable between default and zero-retention endpoints (OpenAI / Anthropic enterprise keys)
- [ ] Per-org toggle in settings (default on for Team, off for Free/Pro — they consent via ToS)
- [ ] DPA-signed status indicator in org settings
- [ ] SOC2 readiness tracker (documented checklist of controls)

---

# Appendix A — Test Patterns Cookbook

## A.1 — Failing test first (TDD discipline)

```ts
// STEP 1: write the test first, assert the behavior you want
test('createCanvas rejects empty name', async () => {
  await expect(createCanvas(userId, orgId, { name: '' }))
    .rejects.toThrow(/required/);
});
// Run. Confirm it fails with the right error (not a compile error).
// Then implement.
```

## A.2 — Fake timers for debounce/throttle

```ts
import { describe, it, vi, expect } from 'vitest';
describe('autosave', () => {
  it('debounces multiple changes', async () => {
    vi.useFakeTimers();
    const save = vi.fn();
    const hook = makeAutosave(save, { debounceMs: 500 });
    hook.update({ n: 1 }); hook.update({ n: 2 }); hook.update({ n: 3 });
    await vi.advanceTimersByTimeAsync(500);
    expect(save).toHaveBeenCalledTimes(1);
    expect(save).toHaveBeenCalledWith({ n: 3 });
    vi.useRealTimers();
  });
});
```

## A.3 — MSW for flowleap client tests

```ts
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';
const server = setupServer(
  http.post('https://flowleap.dev/v1/patent-search', () =>
    HttpResponse.json({ success: true, total: 2, docs: [...] }))
);
beforeAll(() => server.listen()); afterEach(() => server.resetHandlers()); afterAll(() => server.close());
```

## A.4 — Testcontainers Postgres

```ts
import { PostgreSqlContainer } from '@testcontainers/postgresql';
import { migrate } from 'drizzle-orm/node-postgres/migrator';
let pg: PostgreSqlContainer;
beforeAll(async () => {
  pg = await new PostgreSqlContainer('postgres:16').start();
  process.env.DATABASE_URL = pg.getConnectionUri();
  await migrate(db, { migrationsFolder: './drizzle' });
});
afterAll(async () => { await pg.stop(); });
```

## A.5 — React Testing Library user-event

```ts
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
test('typing into query field triggers debounced onChange', async () => {
  const user = userEvent.setup();
  const onChange = vi.fn();
  render(<QueryField onChange={onChange} />);
  await user.type(screen.getByLabelText('Query'), 'OLED');
  await new Promise(r => setTimeout(r, 250)); // wait past debounce
  expect(onChange).toHaveBeenCalledWith('OLED');
});
```

## A.6 — Playwright canvas interactions

```ts
import { test, expect } from '@playwright/test';
test('drop a search card via + menu', async ({ page }) => {
  await page.goto('/canvases/test-canvas-id');
  await page.getByRole('button', { name: '+' }).click();
  await page.getByRole('menuitem', { name: /Search node/ }).click();
  const searchCard = page.getByTestId('card-search');
  await expect(searchCard).toBeVisible();
});
```

## A.7 — AI eval (golden set)

```ts
// tests/ai-evals/routing.eval.ts
const CASES = [
  { prompt: 'hi', expectedModel: 'haiku-4.5' },
  { prompt: 'build landscape for solid-state battery anodes', expectedModel: 'opus-4.6' },
  // ... 48 more
];
test.each(CASES)('routes "$prompt" to $expectedModel', ({ prompt, expectedModel }) => {
  expect(route(prompt, {})).toBe(expectedModel);
});
```

---

# Appendix B — Canonical File Paths

```
app/
  (auth)/            # sign-in / sign-up (from Phase 1)
  (canvas)/
    canvases/
      page.tsx                         # list
      [id]/
        page.tsx                       # canvas shell
        _components/                   # canvas-specific client components
  api/
    canvases/{GET,POST,[id]/{GET,PATCH,DELETE,state}}/route.ts
    webhooks/clerk/route.ts
    uploads/cover/route.ts
    chat/route.ts                      # existing chatbot route, reused
components/
  auth/              # OrgSwitcher, etc.
  canvas/
    canvas-root.tsx
    nodes/           # smart-card-node, plain-card-node
    edges/           # curved-edge
    cards/
      search/        # search-card, search-result-row, search-inspector
      query-builder/
      patent/
      family/        # Phase 3
      ...
    right-dock/      # mutex Inspector/Chat
    chat/            # mention-picker, slash-menu (Phase 2)
    toolbar/
  ui/                # shadcn primitives (existing)
lib/
  ai/
    tools/           # per-tool files
    prompts/         # system prompts, versioned
  auth/
    sync.ts
  canvas/
    autosave.ts
    wiring.ts
    undo-redo.ts
  cards/
    registry.ts
    types.ts
    executors/
  chat/
    commands/
    mention-index.ts
  db/
    schema/
      identity.ts canvases.ts cards.ts chat.ts util.ts index.ts
  flowleap/
    client.ts schemas.ts tools.ts
  templates/         # Phase 4
  types/
    domain.ts compat.ts
scripts/
  migrate-auth-to-clerk.ts
tests/
  e2e/               # playwright
  helpers/
    msw-server.ts postgres-container.ts fixtures/
docs/
  superpowers/
    specs/           # design docs (this plan + spec)
    plans/           # implementation plans
drizzle/             # generated migrations
```

---

# Appendix C — Edge Case Checklists

Every issue whose description says "standard edge case checklist" must cover at minimum the ones marked ★ for its category.

## C.1 — Every API route

- ★ Unauthenticated → 401
- ★ Wrong org → 404 (not 403 — don't leak existence)
- ★ Missing required field → 422 with field-level errors
- ★ Field exceeds max length → 422
- ★ SQL injection in text field → stored as literal text (parameterized query)
- ★ XSS payload in text field → stored literal, sanitized on render
- ★ Rate-limit hit → 429 with retry-after header
- ★ Concurrent identical writes → idempotent or last-write-wins (explicitly)
- Clock skew on client → server uses server clock
- Malformed JSON body → 400
- Huge body (> 1 MB) → 413
- Unsupported content-type → 415

## C.2 — Every card executor

- ★ Valid inputs → outputs render
- ★ Empty inputs → helpful empty state
- ★ Network error → retry + surface error state
- ★ Auth failure → reconnect prompt
- ★ Rate limit → backoff, visible "throttled" badge
- ★ Cache hit → instant + badge
- ★ Cache miss → fresh fetch
- ★ Param change mid-run → old request cancelled
- ★ Unicode in inputs/outputs
- Partial results (stream interrupted)
- Very large result set (pagination/virtualization)
- Upstream flowleap returns malformed → tool-level error, not crash
- Cancellation via abort signal
- Concurrent runs on same card → latest wins

## C.3 — Every UI component

- ★ Renders with valid props
- ★ Empty state
- ★ Loading state
- ★ Error state
- ★ Keyboard navigation
- ★ Screen reader labels (axe-core clean)
- ★ Reduced-motion respected
- ★ Dark mode
- Very long text (truncation)
- RTL languages
- High contrast
- Touch targets ≥ 44×44 (mobile, future)
- Viewport: narrow (320px) to wide (2560px)

## C.4 — Every edge/wire

- ★ Drag between compatible types → data wire
- ★ Drag between incompatible → annotation
- ★ Cycle attempt → blocked
- ★ Self-loop → blocked
- ★ Delete source card → edge cleaned up
- ★ Delete target card → edge cleaned up
- Multiple wires into same input → later wins with toast
- Fan-out (1 source → many) → all re-run in parallel
- Fan-in (many → Merge) → all satisfied before Merge runs
- Long chain (5+) → topological re-run order

## C.5 — Every AI tool

- ★ Valid input → expected output shape
- ★ Invalid input → Zod error surfaced
- ★ Underlying HTTP failure → typed tool error (not 500)
- ★ Auth required + missing → rejection before network
- ★ Concurrent calls → no shared state
- ★ Cancellation via abort signal
- ★ Audit-log row written
- Malformed response from upstream → tool error with details
- Cache hit → short-circuit
- Very long output (> model context) → truncated with notice
- Cite-anchoring: every returned ref has a stable ID

---

## Plan Self-Review

Read with fresh eyes against the spec. Findings:

### Spec coverage
- §1–3 (narrative, goals, users) — reflected in plan overview + Phase 1 scope
- §4 (IA) — Phase 1 Epic 1.3 (pages), Epic 1.11 (sidebar/topbar/toolbar)
- §5 (card catalog) — Phase 1 (3 smart cards) + Phase 3 (remaining 13) + plain cards in Phase 1 Epic 1.8
- §6 (data-flow) — Phase 1 Epic 1.9 (wiring) + Phase 3 Epic 3.13 (production quality)
- §7 (chat dock) — Phase 1 Epic 1.10 (minimal) + Phase 2 (full)
- §8 (tool surface) — Phase 1 Epic 1.7 (scaffold) + Phase 2 Epic 2.3 (complete)
- §9 (Deep Research) — Phase 4 Epic 4.1
- §10 (cite-anchoring) — Phase 1 Epic 1.10.4 (audit foundations) + Phase 5 Epic 5.3 (enforcement)
- §11 (model routing) — Phase 2 Epic 2.6
- §12 (Reactflow) — Phase 1 Epic 1.4
- §13 (data model) — Phase 1 Epic 1.2
- §14 (auth) — Phase 1 Epic 1.1
- §15 (integration) — Phase 1 Epic 1.7 (client scaffold) + Phase 2 Epic 2.3
- §16 (deployment) — Phase 5 Epic 5.5 + ops documented in spec
- §17 (error handling) — cross-cutting in every epic's "edge cases" sections
- §18 (testing) — top-level testing philosophy + Appendix A cookbook
- §19 (MVP cut) — plan phases align
- §20 (pricing) — Phase 5 Epic 5.4
- §21 (risks) — each risk mapped to a test/mitigation in relevant epic
- §22 (glossary) — carried through plan by same terms
- §23 (type compat) — Phase 1 Epic 1.5.2
- §24 (templates) — Phase 4 Epic 4.2

### Placeholder scan
No "TBD", "TODO", "implement later". Every Phase-1 issue has concrete tests and code. Phases 2–5 have acceptance criteria + edge-case lists rather than code, which is explicitly the requested format for broad phases.

### Type/method consistency
- `isAssignable(sourceType, targetType)` used consistently in 1.5.2, 1.9.1, 3.13
- `runCard(cardId)` and `runGraph(rootCardId?)` consistent across 1.7.2, 2.3
- `output_hash` field matches across 1.2.3 schema + 1.8.3 executor + 3.13 cache-skip

### Scope check
v1 is coherent and sequenceable as 5 phases. Phase 1 alone is ~3 weeks (53 issues averaging 3h each = 159h ÷ 40h/wk ≈ 4 weeks for one engineer; with two engineers in parallel where allowed, 2.5–3 weeks).

### Ambiguity fixes applied inline
- Phase 2 Epic 2.6 routing thresholds left tunable with A/B flag (spec said "rule-based on a/b/c" without thresholds)
- Phase 5 Epic 5.3 "unverified" badge detection mechanism specified (regex pattern match + context check)
- Phase 1 Epic 1.9.2 cascade debounce at 300ms (spec said "debounced" without figure — plan now matches spec §6 point 3 after the update)

---

*End of plan. Ready to transfer to GitHub issues.*

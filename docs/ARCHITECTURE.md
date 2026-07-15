# Sunday House CRM — Architecture & Hosting

**Status:** Draft v0.1 — companion to [REQUIREMENTS.md](./REQUIREMENTS.md)
**Last updated:** 2026-07-15

## 1. Recommended Stack (TL;DR)

| Layer | Choice | Why |
|---|---|---|
| Database, auth, storage, realtime | **Supabase** (managed Postgres) | Your stated preference — and the right call for this workload |
| Web app framework | **Next.js (App Router) + TypeScript** | First-class Supabase support, server components keep secrets off the client, huge ecosystem |
| Hosting | **Vercel** | Best-in-class Next.js hosting; preview deploys per PR; zero ops for a team without a dedicated platform engineer |
| UI | Tailwind CSS + shadcn/ui | Fast to build polished internal tools; accessible components (tables, kanban, calendar) |
| Background jobs | Supabase Edge Functions + `pg_cron` | Reminders, stalled-deal alerts, email sync — no separate job infrastructure |
| Email delivery | Resend (or Postmark) | Proposal links, notifications, digest emails |
| PDF generation | Server-side (e.g., `react-pdf` / headless Chromium in an Edge/serverless function) | Branded proposal PDFs from the same React components as the web view |
| Error/perf monitoring | Sentry + Vercel Analytics | Know when producers on set hit an error |

**Why Vercel over the alternatives:** For a Next.js + Supabase app maintained by a small team, Vercel removes an entire category of work (build pipelines, TLS, CDN, scaling, preview environments). Netlify and Cloudflare Pages are credible, but Vercel's Next.js support is the reference implementation, and preview-deploy-per-PR pairs perfectly with Supabase branch databases for safe iteration. Self-hosting (Fly.io, Railway, a VPS) only makes sense if you later need long-running processes — which this design avoids by keeping heavy work in Postgres and Edge Functions. Cost at your scale: Vercel Pro (~$20/seat for deployers, typically 1–2 seats) + Supabase Pro (~$25/mo) — roughly **$50–100/mo total** infrastructure.

## 2. System Overview

```mermaid
flowchart LR
    subgraph Users
        T[Team - browser and mobile web]
        C[Clients - review portal, Phase 3]
    end
    subgraph Vercel
        N[Next.js app - UI plus server actions and API routes]
    end
    subgraph Supabase
        A[Auth - Google SSO]
        P[(Postgres with RLS)]
        S[Storage - proposals, assets, thumbnails]
        E[Edge Functions plus pg_cron - jobs, webhooks]
        R[Realtime - live board updates]
    end
    subgraph External
        G[Gmail and Google Calendar]
        Z[ZoomInfo enrichment]
        Q[QuickBooks]
        SL[Slack]
        ES[E-signature]
    end
    T --> N
    C --> N
    N --> A
    N --> P
    N --> S
    N <--> R
    E --> P
    E <--> G
    E <--> Z
    E <--> Q
    E --> SL
    N <--> ES
```

Key principles:

1. **Postgres is the product.** All business logic that must be *true* (permissions, state transitions, audit) lives in the database as RLS policies, constraints, and triggers. The app layer is presentation + orchestration. This keeps the system correct even when accessed by future surfaces (mobile app, integrations, AI agents).
2. **No standing servers.** Vercel serverless + Supabase managed services = nothing to patch or scale by hand.
3. **Integrations are adapters at the edge.** Gmail/ZoomInfo/QuickBooks sync runs in Edge Functions writing to plain tables, so a broken integration never corrupts core data — worst case it stops syncing.

## 3. Data Model (core entities)

```mermaid
erDiagram
    ORGANIZATION ||--o{ CONTACT : employs
    ORGANIZATION ||--o{ ORG_RELATIONSHIP : "agency-of-record etc."
    ORGANIZATION ||--o{ OPPORTUNITY : "is client on"
    CONTACT ||--o{ OPPORTUNITY_CONTACT : "plays role in"
    OPPORTUNITY ||--o{ OPPORTUNITY_CONTACT : has
    OPPORTUNITY ||--o{ PROPOSAL : receives
    PROPOSAL ||--o{ PROPOSAL_LINE_ITEM : contains
    OPPORTUNITY ||--o| PROJECT : "becomes when won"
    PROJECT ||--o{ MILESTONE : has
    PROJECT ||--o{ TASK : has
    PROJECT ||--o{ DELIVERABLE : promises
    PROJECT ||--o{ CREW_ASSIGNMENT : books
    ACTIVITY }o--|| ORGANIZATION : "logged against"
    ACTIVITY }o--o| CONTACT : involves
    ACTIVITY }o--o| OPPORTUNITY : involves
    ACTIVITY }o--o| PROJECT : involves
    APP_USER ||--o{ TASK : assigned
    APP_USER ||--o{ CREW_ASSIGNMENT : fills
```

### Table sketch (MVP)

- **organizations** — `id, name, org_types text[] (brand|creative_agency|branding_firm), industry, size_band, region, website, status (target|researching|engaged|active_client|dormant|do_not_pursue), icp_score, owner_id, tags text[]`
- **contacts** — `id, organization_id, name, title, department, email, phone, linkedin_url, dossier, owner_id, reports_to_contact_id (self-FK for org mapping), do_not_contact bool`
- **org_relationships** — `id, from_org_id, to_org_id, kind (agency_of_record|branding_partner|referral_source|parent_company), notes` — the three-sided channel model from REQUIREMENTS §1
- **opportunities** — `id, name, client_org_id, partner_org_id nullable, deal_structure (direct|via_agency|agency_referred), project_type, production_tier, budget_band, est_value, source_channel, stage, probability, expected_close, revisit_at, lost_reason, owner_id`
- **opportunity_contacts** — `opportunity_id, contact_id, buying_role (economic_buyer|champion|influencer|end_user|blocker|referrer)`
- **stage_history** — `opportunity_id, from_stage, to_stage, changed_by, changed_at` (populated by trigger)
- **proposals** — `id, opportunity_id, version, status, title, valid_until, pdf_path, share_token, sent_at, viewed_at` + **proposal_line_items**
- **projects** — `id, opportunity_id, client_org_id, name, phase (pre_production|production|post_production|review|delivery|closed), start_date, delivery_date, budget` 
- **milestones**, **tasks** (`assignee_id`, contractor-visible), **deliverables** (`title, spec, format, due_date, status`), **crew_assignments** (`project_id, user_id, shoot_date, role, hold_status (hold|confirmed)`)
- **activities** — polymorphic-lite timeline: `id, kind (note|email|call|meeting|proposal_event|stage_change|system), body, occurred_at, created_by`, nullable FKs to org/contact/opportunity/project (constraint: at least one set)
- **app_users** — mirrors `auth.users`, adds `role (admin|producer|sales|pm|contractor)`, `active`
- **audit_log** — append-only, written by triggers on sensitive tables

Design notes:

- Use **enums via lookup tables** (not Postgres enums) for taxonomies admins can edit: project types, tiers, stages, lost reasons.
- **Soft delete** (`deleted_at`) on core entities; hard delete admin-only.
- **`updated_at` triggers** everywhere; every table gets `created_by`.
- Full-text search: Postgres `tsvector` over orgs/contacts/notes covers CRM-scale search; no external search engine needed.

## 4. Identity & Access

- **Authentication:** Supabase Auth with Google SSO as primary (the team is on Google Workspace) + email/password fallback. Restrict Google sign-in to the company domain; contractors are invited by email.
- **Authorization:** role stored on `app_users`, exposed to Postgres via a JWT custom claim. RLS policy pattern:
  - *admin / producer / sales / pm* → full read on CRM entities; write scoped by role (e.g., PM can't edit proposals).
  - *contractor* → visible rows limited to projects where they hold a `crew_assignment` or `task`; **column-level security** (via views or column grants) hides budgets and proposal values.
  - *client (Phase 3)* → separate portal policies scoped to `share_token`/project membership; never the same views as staff.
- **Service role key** exists only in Vercel server-side env vars, used solely by Edge Functions/server actions that must bypass RLS (e.g., webhook ingestion), each wrapped in explicit checks.
- **Audit:** `audit_log` trigger on proposals, opportunities, app_users, and deletes anywhere.

## 5. Integration Plan

| Integration | Phase | Mechanism |
|---|---|---|
| **Google Calendar** | 2 | OAuth per user; Edge Function sync of shoot days/milestones to a shared "Sunday House Production" calendar; webhook channel for inbound changes |
| **Gmail** | 2 | Start with BCC-to-CRM address (Edge Function inbound parse via Resend/Postmark inbound); upgrade to Gmail API thread sync if needed |
| **ZoomInfo** | 2 | On-demand enrichment button on org/contact records (server action calls ZoomInfo API, writes to enrichment columns with source + fetched_at) |
| **QuickBooks** | 2 | Accepted proposal → create QBO estimate/invoice; nightly job pulls invoice status onto the project |
| **Slack** | 2 | Outbound webhooks on deal won / proposal viewed / milestone at risk |
| **E-signature** | 2 | Dropbox Sign or DocuSign embedded signing on proposal acceptance |
| **Frame.io (if used)** | 3 | Link deliverables to review items instead of building review from scratch |

All integration credentials live in Supabase Vault / Vercel env — never in the database or client.

## 6. Application Structure

```
/app                  Next.js App Router
  /(auth)             sign-in, invite acceptance
  /(app)              authenticated shell
    /accounts         organizations + contacts + relationship map
    /pipeline         kanban, opportunity detail
    /proposals        builder, versions, share links
    /projects         phases, tasks, deliverables
    /calendar         unified production calendar
    /reports          dashboards
    /admin            users, roles, taxonomies, audit
  /share/[token]      public proposal view (no auth, token-gated)
/lib                  supabase clients, RBAC helpers, domain logic
/supabase
  /migrations         SQL migrations (source of truth for schema + RLS)
  /functions          edge functions (sync jobs, webhooks, digests)
```

- **Server components / server actions by default**; the browser gets the anon key only, and RLS makes that safe.
- **Realtime** subscriptions on the pipeline board and project boards so two producers never fight over stale state.
- **Optimistic UI** for drag-and-drop stage changes, reconciled via Realtime.

## 7. Environments & Delivery

- **Repo:** this GitHub repo, trunk-based. PRs get a **Vercel preview deploy** + **Supabase branch database** (schema migrated, seeded with fixture data) automatically.
- **Migrations:** Supabase CLI (`supabase migration new` / `db push`); CI (GitHub Actions) lints SQL, runs `supabase db reset` + integration tests against a shadow DB, then applies to prod on merge to `main`.
- **Environments:** `production` and per-PR previews. A standing staging env is unnecessary at this team size — previews cover it.
- **Backups:** Supabase Pro daily backups + PITR; quarterly restore drill.
- **Type safety end-to-end:** generate TypeScript types from the schema (`supabase gen types`) so the UI can't drift from the database.
- **Testing:** Playwright smoke tests for the critical paths (create opp → proposal → won → project); pgTAP or SQL tests for RLS policies (the tests that actually protect data).

## 8. Scale & Cost Reality Check

A production company CRM is small data: even at 10× ambition (~50k contacts, ~5k opportunities, years of activity), this fits comfortably in Supabase's Pro tier with headroom. The architecture above deliberately avoids premature complexity — no microservices, no queue infrastructure, no Kubernetes. The upgrade paths if ever needed are boring and incremental: bigger Supabase compute, read replicas, moving a heavy job to a dedicated worker.

## 9. Build Order (maps to REQUIREMENTS §7)

1. **Foundation:** repo scaffold, Supabase project, auth + roles + RLS skeleton, app shell, CI/CD
2. **CRM core:** organizations, contacts, relationships, activity timeline, CSV import
3. **Pipeline:** opportunities + classification, kanban, stage history
4. **Proposals:** templates, line items, PDF/share link
5. **Projects:** phases, tasks, deliverables, crew assignment, unified calendar
6. **Hardening:** dashboards, audit views, contractor role verification, backups drill
7. Then Phase 2 integrations in the order that hurts most without them (likely Calendar → Gmail → QuickBooks)

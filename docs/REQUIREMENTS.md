# Sunday House CRM — Initial Requirements

**Status:** Draft v0.1 — for review and iteration
**Last updated:** 2026-07-15

## 1. Context

Sunday House is a professional video production company producing commercials, purpose-built web videos, social media clips, and brand assets. Work arrives through three channel types:

1. **Branding firms** who bring Sunday House in on behalf of their clients
2. **Creative agencies** who subcontract or partner on production
3. **End customers** (brands) who engage Sunday House directly

This three-sided relationship model is the single most important thing a generic CRM gets wrong for this business, and it shapes the data model: an opportunity often involves *both* a partner firm *and* an end brand, each with their own contacts, and the same branding firm can be a referral source on one deal and the paying client on another.

## 2. Goals

Build an internal CRM that lets the team:

- **G1.** Identify and qualify target client entities (brands, agencies, branding firms)
- **G2.** Map and connect with the decision-makers and influencers inside those entities
- **G3.** Capture needs and surface specific project opportunities
- **G4.** Classify opportunities consistently (type, tier, budget, source)
- **G5.** Generate and send proposals against those opportunities
- **G6.** Track opportunities from first touch through project completion
- **G7.** Manage the forward production calendar and all client communications
- **G8.** Control who can see and do what (identity & access)

## 3. Users and Roles

| Role | Description | Typical access |
|---|---|---|
| **Owner / Admin** | Principal(s) running the business | Everything, incl. user management, financials, config |
| **Producer / Account Lead** | Owns client relationships and productions | Full CRM + projects; no user admin |
| **Sales / BD** | Prospecting and pipeline development | Accounts, contacts, opportunities, proposals |
| **Project Manager / Coordinator** | Runs the production calendar and deliverables | Projects, tasks, calendar; read-only pipeline |
| **Contractor / Freelancer** | Crew hired per-project | Only their assigned projects/tasks; no financials, no pipeline |
| **Client / Partner (Phase 3)** | External stakeholder using a review portal | Only their own projects' review items |

Access control is role-based (RBAC) and enforced at the database layer (see Architecture doc), so a leaked API call can never return rows a role shouldn't see.

## 4. Functional Requirements

### 4.1 Target Account Identification (G1)

- **FR-1.1** Maintain **Organizations** with type: `brand`, `creative_agency`, `branding_firm` (an org can hold multiple types), plus industry, size, region, website, socials.
- **FR-1.2** Support a defined **Ideal Client Profile (ICP)** with a fit score per organization (industry, revenue band, marketing maturity, video spend signals), editable by admins.
- **FR-1.3** Account status lifecycle: `target → researching → engaged → active_client → dormant → do_not_pursue`.
- **FR-1.4** Bulk import via CSV; enrichment via ZoomInfo (firmographics, contact discovery) as an integration.
- **FR-1.5** Tagging and saved segments/lists (e.g., "Austin healthcare brands," "agencies we've co-produced with").

### 4.2 Contact & Relationship Mapping (G2)

- **FR-2.1** **Contacts** belong to an organization, with title, department, email, phone, LinkedIn, and a free-form dossier (interests, history, how we met).
- **FR-2.2** **Buying-role classification** per contact *per opportunity*: `economic_buyer`, `champion`, `influencer`, `end_user`, `blocker`, `referrer`. The same person can be a champion on one deal and an influencer on another.
- **FR-2.3** Lightweight **org mapping**: reporting relationships between contacts within an organization (who reports to whom) to visualize the path to the decision-maker.
- **FR-2.4** **Cross-org relationships**: model that Contact A (branding firm) is the agency-of-record lead for Organization B (brand). This is how referral paths are tracked.
- **FR-2.5** Contact ownership: each contact has a relationship owner on the Sunday House team.
- **FR-2.6** Warm-path finder: given a target org, show any existing relationships that reach into it (past projects, referrers, shared partners).

### 4.3 Needs Discovery & Opportunity Identification (G3)

- **FR-3.1** Structured **discovery notes** on accounts/contacts: current video usage, brand refresh timing, campaign calendar, budget cycle, incumbent vendors.
- **FR-3.2** **Needs tags** (e.g., `product_launch`, `recruiting_video`, `social_refresh`, `brand_anthem`) that can later convert into opportunities.
- **FR-3.3** One-click **convert a need into an Opportunity**, carrying context forward.
- **FR-3.4** Reminder/next-action system so no engaged account goes quiet unintentionally (e.g., "no touch in 30 days" alerts).

### 4.4 Opportunity Classification (G4)

- **FR-4.1** Every opportunity carries a **project type** from a controlled taxonomy: `commercial`, `web_video`, `social_clip_package`, `brand_asset`, `event_coverage`, `series/retainer`, `other` (admin-editable).
- **FR-4.2** **Production tier** reflecting complexity/crew scale: `tier_1_full_production`, `tier_2_standard`, `tier_3_run_and_gun` (admin-editable, drives estimating templates).
- **FR-4.3** **Budget band** and estimated value; **source channel** (`referral_branding_firm`, `referral_agency`, `direct_outbound`, `inbound`, `repeat_client`).
- **FR-4.4** **Deal structure**: who contracts and who pays — `direct`, `via_agency` (agency is the customer), `agency_referred` (brand pays, agency referred) — with links to both the partner org and the end-brand org.
- **FR-4.5** Confidence/probability and expected close date for forecasting.

### 4.5 Proposals (G5)

- **FR-5.1** Generate proposals from an opportunity using **templates per project type/tier** with line items (pre-production, shoot days, post, licensing, travel).
- **FR-5.2** Versioning: revisions preserved, one version marked as sent/active.
- **FR-5.3** Proposal statuses: `draft → internal_review → sent → viewed → negotiating → accepted → declined → expired`.
- **FR-5.4** Output as branded PDF and/or shareable web link; view tracking on web links.
- **FR-5.5** Optional e-signature integration (Phase 2); accepted proposal snapshots the agreed scope onto the project.

### 4.6 Pipeline Tracking (G6)

- **FR-6.1** Kanban + list views over a configurable stage model, default: `identified → contacted → discovery → proposal → negotiation → won → lost / on_hold`.
- **FR-6.2** Stage history with timestamps (velocity reporting: time-in-stage, stalled-deal alerts).
- **FR-6.3** Win/loss capture with reason codes; lost deals can set a revisit date.
- **FR-6.4** Weighted pipeline forecast by month/quarter.
- **FR-6.5** Winning an opportunity **creates a Project** automatically, linked back to the opportunity, proposal, and all parties.

### 4.7 Production / Project Management (G7)

- **FR-7.1** **Projects** move through production phases: `pre_production → production → post_production → review → delivery → closed`, with per-phase milestone dates (creative approval, shoot dates, rough cut, final delivery).
- **FR-7.2** **Tasks** with assignee, due date, phase, and status; assignable to contractors with scoped visibility.
- **FR-7.3** **Deliverables register** per project: each promised asset (e.g., ":30 broadcast cut, :15 social cut, 3 verticals") with format, spec, due date, and delivery status.
- **FR-7.4** **Company calendar**: unified view of shoot days, milestones, holds, and client meetings across all projects; detect double-booked crew/dates.
- **FR-7.5** Crew/resource assignment per shoot day (who + role + hold vs. confirmed) — MVP is simple assignment, capacity planning is Phase 2.
- **FR-7.6** Two-way sync of key dates with Google Calendar (the team lives in Google Workspace).

### 4.8 Communications & Activity (G7)

- **FR-8.1** Unified **activity timeline** per contact, organization, opportunity, and project: emails, calls, meetings, notes, proposal events, stage changes.
- **FR-8.2** **Gmail integration**: log relevant email threads to the right account/opportunity (BCC-to-CRM address at minimum; API sync as an enhancement).
- **FR-8.3** Meeting notes with attendees (contacts) and follow-up actions that become tasks.
- **FR-8.4** @-mentions and internal comments on any record, with in-app + email notifications.

### 4.9 Identity & Access (G8)

- **FR-9.1** Sign-in with Google (the team's workspace) plus email/password fallback; MFA available.
- **FR-9.2** RBAC per §3, enforced with Postgres Row-Level Security — not just UI hiding.
- **FR-9.3** Admin screens for inviting users, assigning roles, deactivating accounts.
- **FR-9.4** **Audit log** of sensitive actions (deletes, permission changes, proposal sends, exports).
- **FR-9.5** Contractors see only records explicitly shared with them (their projects/tasks); financial fields (budgets, proposal values) are role-gated column-level.

### 4.10 Reporting & Dashboards

- **FR-10.1** Pipeline dashboard: value by stage, weighted forecast, aging.
- **FR-10.2** Source analysis: revenue and win rate by channel and by referring partner (which branding firms actually send business).
- **FR-10.3** Production dashboard: active projects by phase, upcoming shoot days, at-risk deliverables.
- **FR-10.4** Account health: last-touch recency across engaged/active accounts.

## 5. Suggested Additional Capabilities (recommended, phased)

These weren't in the original ask but fit this business:

1. **Client review & approval portal (Phase 3)** — clients view cuts, leave timecoded comments, and approve deliverables. Even a simple "approve/request changes" per deliverable removes email chaos. (If you already use Frame.io, integrate rather than rebuild.)
2. **QuickBooks handoff (Phase 2)** — push accepted proposals as estimates/invoices to QuickBooks; pull paid status back so producers see AR state on the project.
3. **Referral partner scorecards** — because partners are a primary channel, first-class reporting on what each branding firm/agency has referred, won, and is worth annually. Cheap to build once FR-4.4 exists.
4. **Retainer/series support** — recurring engagements (monthly social packages) as a project type with recurring deliverable schedules.
5. **AI assists (Phase 2/3)** — meeting-notes summarization into structured discovery fields, first-draft proposals from opportunity data, weekly pipeline digest email.
6. **Showcase/case-study library** — tag finished work by industry/type so BD can instantly pull relevant reel links for a pitch.
7. **Slack notifications** — deal won, proposal viewed, milestone slipping.

## 6. Non-Functional Requirements

- **NFR-1 Security:** All access authenticated; RLS on every table; secrets server-side only; principle of least privilege for contractor role.
- **NFR-2 Auditability:** Immutable audit trail on sensitive tables; soft-delete with recovery window.
- **NFR-3 Availability:** Managed-service targets (~99.9%); this is an internal tool, not a public product — favor simplicity over HA engineering.
- **NFR-4 Backups:** Daily automated backups, point-in-time recovery on the database.
- **NFR-5 Performance:** Interactive views < 1s for a dataset of ~10k organizations / 50k contacts / thousands of opportunities — modest scale; a single Postgres instance handles this easily for years.
- **NFR-6 Usability:** Responsive web app; producers will use it from phones on set.
- **NFR-7 Data portability:** CSV export of all core entities; no lock-in beyond standard Postgres.
- **NFR-8 Compliance:** Store only business-contact PII; honor unsubscribe/do-not-contact flags if outbound sequences are ever added.

## 7. Phasing Recommendation

| Phase | Scope | Outcome |
|---|---|---|
| **MVP (Phase 1)** | Orgs, contacts, relationship mapping, opportunities + classification, pipeline kanban, basic proposals (PDF from template), projects with milestones/tasks/deliverables, unified calendar view, auth + RBAC, activity notes, CSV import | The team runs the whole client lifecycle in one place |
| **Phase 2** | Gmail thread logging, Google Calendar 2-way sync, QuickBooks handoff, e-signature, ZoomInfo enrichment, dashboards/forecasting, AI meeting summaries, Slack notifications | The CRM connects to the tools the business already runs on |
| **Phase 3** | Client review portal, partner scorecards, capacity planning, retainer automation | External-facing polish and channel optimization |

## 8. Open Questions

1. How many internal seats at launch, and how many contractors per quarter? (Affects role design and pricing tier, not architecture.)
2. Is there an existing proposal template/branding to replicate for PDF output?
3. Frame.io (or similar) already in use for review? Integrate vs. build decides Phase 3 scope.
4. Any existing data to migrate (spreadsheets, HubSpot, Notion databases)?
5. Do proposals need line-item cost *and* margin tracking, or client-facing pricing only?

# HOA Voice: homeowner-first community proposals

**Status:** In development. Not deployed; all data is synthetic. Live AI is off and a mock provider is used until a validation run meets its quality bar.  
**Case study:** [operanteng.com/work/hoa-voice](https://operanteng.com/work/hoa-voice)

## Business problem

Homeowners who want an HOA rule changed have few tools short of door-knocking. Sign-up sheets and group chats cannot show who actually owns a home, anyone can question the count, and proposals are argued from memory of the governing documents.

## Solution

A multi-tenant web app (mobile-first) where verified owners propose changes, read a neutral AI assessment that cites the community's own governing documents, and register nonbinding support or opposition. Results count each home once, and every administrative action lands in a tamper-evident audit chain. The product is designed so that boards, organizers and platform staff have no feature to alter positions or suppress results.

## Architecture

```mermaid
flowchart LR
  U[Homeowner, mobile or desktop] --> R[Request: actor, community,<br/>Zod validation, policy check]
  R --> T[Transaction scoped to one community]
  T --> DB[(PostgreSQL<br/>row-level security,<br/>locking triggers)]
  T --> AU[Hash-chained audit log]
  P[Proposal + governing documents] --> AI[AI assessment<br/>citations checked,<br/>voting advice rejected]
  AI --> AP[Author approval]
  AP --> T
```

The mutation, its audit event and any outbox row commit together. Published wording and audit rows are protected by database triggers.

## Technology

TypeScript, Next.js 16, React 19, PostgreSQL 17, Drizzle ORM, Better Auth, Zod, Tailwind CSS, Claude API (behind a provider adapter), Vitest, Playwright.

## Built

- Passwordless email sign-in, with authenticator-app step-up for privileged roles
- Community creation, roster import, ownership verification and appeals decided by a different administrator
- Governing-document library with immutable, fingerprinted versions
- Proposals with locked wording once published, and versioned revisions
- AI assessment with evidence labels, citations and author approval
- Support, oppose and abstain positions; home-based results with hourly snapshots and small-number suppression
- Per-community hash-chained audit log with a member-facing view

## Verified

- Latest recorded run: 323 of 323 Vitest cases and 17 of 17 Playwright tests, against real PostgreSQL
- Independent security and correctness reviews at each checkpoint, with regression tests for every finding
- A capped live AI validation run missed its quality threshold, so live AI remains disabled.

## Limits stated plainly

Results are nonbinding and have no legal effect. Positions are confidential, not anonymous. The audit chain detects partial tampering but not a full rewrite by a database superuser. Petitions, notifications and formal ballots are not built yet.

## Screenshots

Synthetic seed data and the mock AI provider:

![Proposal overview](https://operanteng.com/portfolio/hoa-voice/proposal-overview.webp)
![AI assessment with citations](https://operanteng.com/portfolio/hoa-voice/ai-assessment.webp)

## My role

Product concept, domain research on Arizona HOAs, security and trust model, AI guardrails, checkpoint specifications and acceptance. Implementation was AI-assisted under that process.

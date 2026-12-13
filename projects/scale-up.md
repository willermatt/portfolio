# Scale-Up: operations platform for small contractors

**Status:** In development. Checkpoint 4 of 15; runs in a preview environment with a synthetic demo company. Not yet used by a contractor's business.  
**Case study:** [operanteng.com/work/scale-up](https://operanteng.com/work/scale-up)  
**Also known as:** Contractor Ops (internal name). Not related to the Contractor Acquisition Scanner.

## Business problem

Small landscaping and field-service businesses (roughly 2 to 20 employees) run on a CRM, a calendar, a spreadsheet of jobs, an invoicing tool and text messages, and none of them agree. Leads go cold because nobody owns the follow-up, and estimates are rebuilt from scratch and sent as a PDF with no simple way to say yes.

## Solution

One system, delivered in checkpoints, where a customer record carries its properties, leads, estimate appointments and estimates. Each business gets an isolated workspace. Office staff sign in with multi-factor authentication; crew members use phones the business has enrolled, unlocked with a PIN. Estimates are built on a phone or laptop, versioned, and sent as a secure link the customer accepts by typing their name.

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    A[Office web app]
    B[Crew phone]
    C[Customer estimate link]
  end
  subgraph App["Next.js modular monolith"]
    D[Auth and capability RBAC]
    E[CRM, imports, leads, estimates]
    F[Transactional outbox]
  end
  G[(PostgreSQL<br/>row-level security per tenant)]
  H[Email provider]
  A --> D
  B --> D
  C --> E
  D --> E
  E --> G
  E --> F
  F --> H
```

Every query runs in a transaction that sets the tenant, so PostgreSQL row-level security limits it to one organization even if an application filter is missed. Email is written to an outbox in the same transaction and delivered with an idempotency key.

## Technology

TypeScript, Next.js, PostgreSQL, Drizzle ORM, Better Auth, Vitest, Playwright, Vercel, plus managed services for email, file storage and rate limiting.

## Built and tested

- Customer and property records, with encrypted gate codes
- CSV and Excel customer import with field mapping and review
- Lead pipeline, estimate appointments and a lead intake API
- Estimates with a service catalog, versions and optional add-ons
- Customer estimate page with typed-name acceptance bound to the exact version sent
- Server-generated estimate PDFs and transactional email
- Owner, manager and crew roles; enrolled crew devices with credential rotation and reuse detection
- English and Spanish interface

## Verified

- Cross-tenant isolation tests that attempt reads across organizations
- Latest recorded run: 1,361 unit and integration tests, 77 end-to-end tests on Chromium and iPhone WebKit, all passing
- CI configured for typecheck, lint, tests against PostgreSQL, build and Playwright

## Not built yet

Jobs from accepted estimates, scheduling, the full crew field app, time tracking, invoicing and payments, and accounting sync. The project's own production-readiness review rates it not ready for real customers yet.

## Screenshots

Preview build with a synthetic demo company:

![Estimates list](https://operanteng.com/portfolio/scale-up/estimates-list.webp)
![Customer estimate page](https://operanteng.com/portfolio/scale-up/customer-estimate.webp)

## My role

Identified the problem, wrote the product and architecture specifications, chose the stack and the isolation model, defined acceptance criteria for each checkpoint, and reviewed and approved each delivery. Implementation was AI-assisted under that process.

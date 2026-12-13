# InspectOS: home inspection software, AI drafts and the inspector decides

**Status:** Prototype. A clickable field and review prototype runs on simulated data; the production architecture is written and awaiting approval. Not deployed and not used for real inspections.  
**Case study:** [operanteng.com/work/home-inspection-software](https://operanteng.com/work/home-inspection-software)

## Business problem

Home inspectors spend the day on site and the evening writing. Photos live on a phone, notes live on paper, and the report is assembled by hand. Describing the same defects in clear, consistent language report after report is repetitive.

## Proposed solution

Two large capture buttons drive field work: green records information, red records a defect and starts a voice note. AI drafts the wording in three tones (Soft, Standard, Strong) and suggests possible defects from photos. Nothing reaches the client until the inspector approves it, and a full inspection must remain possible with AI switched off.

## Designed architecture

```mermaid
flowchart LR
  P[Native field app<br/>local-first storage] -->|sync queue| API[Web backend]
  API --> DB[(PostgreSQL)]
  API --> J[AI jobs<br/>drafts only]
  J --> P
  API --> R[Web report and PDF]
  D[Desktop review queue] --> API
```

A native app was chosen over a web app in the field because phone browsers can evict stored data and cannot upload reliably in the background, which would put inspection evidence at risk.

## Technology

Prototype: dependency-free HTML, CSS and JavaScript modules over a shared, pure session model; Node test runner.
Planned: TypeScript, Expo, Next.js, PostgreSQL, SQLite on device.

## Built (prototype, simulated)

- Phone-sized field capture flow and desktop review queue
- Section checklists that flag missing required items without blocking
- Wording variants with inspector approval (canned prototype text)
- Private AI review list where suggestions become drafts only when accepted
- Company-locked settings and an AI on/off switch

## Verified

- Recorded runs: 69 of 69 for the prototype checkpoint and 49 of 49 for the architecture checkpoint

## Not built yet

Real camera, audio and storage; offline sync; AI provider integration; reports; business tools.

## Screenshots

Prototype with synthetic fixtures; camera, audio and AI output are simulated:

![Field capture prototype](https://operanteng.com/portfolio/home-inspection/prototype-capture.webp)
![Desktop review queue prototype](https://operanteng.com/portfolio/home-inspection/prototype-review-queue.webp)

## My role

Product specification from inspection-industry experience, regulatory and migration research direction, architecture review and approval, prototype walkthroughs. Implementation was AI-assisted under that process.

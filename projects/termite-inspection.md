# Termite Inspection Software: offline WDIIR field app

**Status:** In development. Runs in Expo Go on a test phone with synthetic data. Not in the App Store and not used for real inspections.  
**Case study:** [operanteng.com/work/termite-inspection-software](https://operanteng.com/work/termite-inspection-software)

## Business problem

A termite inspection for an Arizona home sale ends in a regulated state form, the Wood-Destroying Insect Inspection Report (WDIIR), with a hand-drawn property diagram. Inspectors sketch on paper, then re-enter findings, codes and conditions into office software. Errors such as a finding with no matching code are caught late or not at all.

## Solution

A phone app that works with no signal. The inspector opens the day's appointment, records each structure, marks conducive conditions and findings, and draws the diagram with snapping tools. The report form is derived from what was recorded rather than typed, and the app lists anything that blocks signing while the inspector is still on site.

## Architecture

```mermaid
flowchart LR
  S[Expo screens] --> R[Repository services]
  R --> DB[(SQLite on the phone<br/>WAL, one transaction per change)]
  subgraph Core["Pure TypeScript core (no React or Expo)"]
    I[Appointment import]
    G[Diagram geometry]
    F[Form derivation]
  end
  S --> Core
  DB --> F
  F --> O[Form items, legend,<br/>blocking issues]
```

The core has no React or Expo imports, which a source-scan test enforces, so all import, geometry and form logic runs in plain Node tests against in-memory SQLite.

## Technology

TypeScript, React Native, Expo, Expo Router, expo-sqlite, react-native-svg, Node test runner.

## Built

- Appointment import from CSV or pasted text, with preview, error reporting and duplicate detection
- Company, inspector, customer, property and inspection records stored on the phone
- Conducive-condition and finding capture using the state form's items and codes
- Diagram editor with walls, rectangles, labels, finding markers, snapping, undo and zoom; every change saved as a new version
- Form fields, legend and blocking issues derived by one deterministic function
- Fully offline: no backend, no network calls, no analytics

## Verified

- Latest recorded container run: 168 of 168 tests passing, including the checkpoint acceptance suite
- iOS and Android bundles build; device checks on an iPhone

## Not built yet

Photos, signing, PDF reports, App Store build, field pilot and integrations. Form details were checked against secondary copies of the state form.

## My role

Domain expertise in property inspections, product specification, data model and offline-first architecture decisions, acceptance criteria and device testing. Implementation was AI-assisted under that process.

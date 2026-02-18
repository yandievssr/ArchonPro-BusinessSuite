# TASK-002

## Title
Concretiseer Facturen header-export met echte exportflow

## Type
- [ ] Audit (read-only)
- [x] Bugfix
- [x] Feature wiring
- [ ] Refactor (small, related only)

## Goal (1 zin)
Maak de header-knop “Export” op Facturen functioneel met echte data-export inclusief loading, succes en foutfeedback.

## Scope
### In scope
- Pagina/route(s): `src/components/pages/FacturenPage.tsx`
- API route(s): bestaande facturen export endpoint of nieuw klein route-bestand onder `src/app/api/facturen/**/route.ts` (maximaal nodig)
- Controls:
  - Header button: Export

### Out of scope
- Geen dependency updates
- Geen schema/migraties
- Geen wijzigingen buiten Facturen-exportflow

## Expected Behavior (per control)
- Control label: Export
  - Type: mutation
  - Behavior: exporteert huidige gefilterde facturen naar bestand
  - Feedback: disabled + loading tijdens export, succesmelding bij download, foutmelding bij mislukking

## Constraints (hard)
- Max 10 files touched
- Max ~400 LOC diff
- No secrets
- No unrelated refactors

## Data/API Notes
- Input validation: valideer filters/payload server-side
- Error responses: duidelijke JSON fouten met passende HTTP status

## Acceptance Criteria
- [ ] Export-knop voert echte export uit
- [ ] Loading + error states aanwezig
- [ ] A11y ok: label/focus/keyboard
- [ ] Geen layout regressie

## Tests to Run (must)
- [ ] npm run typecheck
- [ ] npm run lint
- [ ] npm run build
- [ ] Playwright: `e2e/buttons-all-pages.spec.ts` + relevante facturen spec

## Deliverables
- Changed files list + per file summary
- Notes about anything blocked + next step

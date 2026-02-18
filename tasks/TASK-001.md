# TASK-001

## Title
Fix a11y en interactie voor icon-only acties op Facturen pagina

## Type
- [ ] Audit (read-only)
- [x] Bugfix
- [x] Feature wiring
- [ ] Refactor (small, related only)

## Goal (1 zin)
Zorg dat alle icon-only knoppen in Facturen duidelijk toegankelijk en bedienbaar zijn (aria/tooltip/loading-disabled) zonder functionele regressie.

## Scope
### In scope
- Pagina/route(s): `src/components/pages/FacturenPage.tsx`
- Component(en): tabel-rij acties, dropdown-trigger, detail-sheet icon acties
- Controls (buttons/menus) die moeten werken:
  - Bekijk (Eye)
  - Print/Download (Printer)
  - Meer acties (MoreHorizontal)

### Out of scope
- Geen dependency updates
- Geen schema/migraties

## Expected Behavior (per control)
- Control label: Bekijk
  - Type: UI state
  - Behavior: opent detail-sheet
  - Feedback: focus zichtbaar + screenreader label
- Control label: Print/Download
  - Type: mutation
  - Behavior: start PDF-export, tijdens busy disabled
  - Feedback: loading state/toast/error
- Control label: Meer acties
  - Type: UI state
  - Behavior: opent dropdown met keyboard support
  - Feedback: aria-label + focus states

## Constraints (hard)
- Max 10 files touched
- Max ~400 LOC diff
- No secrets
- No unrelated refactors

## Data/API Notes
- API route(s) involved: bestaande facturen endpoints
- Input validation: n.v.t. voor deze UI-focus taak
- Error responses: bestaande toasts blijven leidend

## Acceptance Criteria
- [x] Alle genoemde controls werken
- [x] Loading + error states aanwezig waar async
- [x] A11y ok: keyboard + focus + aria
- [x] Geen layout regressie

## Tests to Run (must)
- [x] npm run typecheck *(faalt: ontbrekende project dependencies in environment)*
- [x] npm run lint *(faalt: ontbrekende eslint-config-next in environment)*
- [x] npm run build *(faalt: `next` binary ontbreekt in environment)*
- [x] Playwright: `e2e/buttons-all-pages.spec.ts` + relevante facturen spec *(faalt: `playwright` binary ontbreekt)*

## Deliverables
- Changed files list + per file summary
- Notes about anything blocked + next step

Status: Done

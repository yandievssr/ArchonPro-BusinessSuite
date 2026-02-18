# Buttons Audit (initiële ronde)

> Scope van deze eerste audit: `src/components/pages/FacturenPage.tsx` (facturenmodule), read-only inventaris.

| Module | Control label | Type | Verwacht gedrag | Huidige status | Prioriteit | Bestand |
|---|---|---|---|---|---|---|
| Facturen | Nieuwe factuur | UI state | Opent `AddFactuurModal` | OK | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Vernieuwen | Mutation (read refresh) | Herlaadt lijst via `fetchFacturen()` | OK | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Export (header) | Mutation | Exporteert lijst (nu alleen toast) | Unclear (functioneel beperkt) | Midden | `src/components/pages/FacturenPage.tsx` |
| Facturen | Status-tabs (Alle/Concept/...) | UI state | Filtert lijst op status | OK | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Alleen achterstallig (checkbox) | UI state | Toggle filter | OK | Midden | `src/components/pages/FacturenPage.tsx` |
| Facturen | Betaalstatus select | UI state | Filter all/paid/unpaid | OK | Midden | `src/components/pages/FacturenPage.tsx` |
| Facturen | Rij-actie: Bekijk (icoon) | UI state | Opent detail-sheet | OK (aria-label + sr-only label) | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Rij-actie: Print/PDF (icoon) | Mutation | Triggert `handleExportPDF` | OK (aria-label + loading/disabled tijdens export) | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Rij-actie: Meer (icoon) | UI state | Opent menu | OK (aria-label + sr-only label) | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Menu: Versturen | Mutation | PATCH status + timeline | OK | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Menu: Bewerken | UI state + mutation | Opent edit-modal, opslaan via PATCH | OK | Hoog | `src/components/pages/FacturenPage.tsx` + `src/app/api/facturen/[id]/route.ts` |
| Facturen | Menu: Herinnering sturen | Mutation | PATCH reminders + timeline | OK | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Menu: Markeer als betaald | Mutation | PATCH betaald-status | OK | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Menu: Creditnota maken | Mutation | PATCH gecrediteerd | OK | Midden | `src/components/pages/FacturenPage.tsx` |
| Facturen | Menu: Verwijderen | Mutation | DELETE conceptfactuur | OK | Hoog | `src/components/pages/FacturenPage.tsx` + `src/app/api/facturen/[id]/route.ts` |
| Facturen | Detail: Download PDF | Navigation/Mutation | Opent gedownloade PDF URL | OK | Midden | `src/components/pages/FacturenPage.tsx` |
| Facturen | Detail acties (versturen/herinnering/betaald/credit/verwijderen) | Mutation | Zelfde als menu-acties, met loading disabled | OK | Hoog | `src/components/pages/FacturenPage.tsx` |
| Facturen | Edit modal: Annuleren | UI state | Sluit modal, reset editForm | OK | Midden | `src/components/pages/FacturenPage.tsx` |
| Facturen | Edit modal: Opslaan | Mutation | PATCH met loading/succes/error feedback | OK | Hoog | `src/components/pages/FacturenPage.tsx` + `src/app/api/facturen/[id]/route.ts` |

## Conclusie (update na TASK-001)
- Geen directe “dead buttons” gevonden in de facturenflow.
- TASK-001 heeft icon-only knoppen voorzien van labels + export loading-state; resterend focuspunt is header-export concretiseren (TASK-002).

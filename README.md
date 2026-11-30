# Hansen Façade Passport – demonstrator
Digital Façade Management & Golden Thread of Information
Digbeth – Building A, Birmingham · Contract DC0273 · Contractor Winvic · Architect Assael

> Every façade unit. Every fire safety element. Every piece of evidence. Connected.

This is a concept demonstrator for **one element** of a Golden Thread process. It is not a complete system for BSR compliance, and it does not show a Gateway 3 approval status.

---

## 1. How to run it (PL / EN)

**PL:** Rozpakuj ZIP do dowolnego folderu i otwórz dwuklikiem plik `index.html` w Google Chrome lub Microsoft Edge (aktualna wersja). Nie trzeba instalować ani uruchamiać serwera. Aplikacja działa offline. Model ładuje się w około 3–10 sekund.

**EN:** Unzip the package and double-click `index.html` in a current version of Chrome or Edge. You don't need a server or an installation, and it works offline.

- Navigation: left mouse orbits, right mouse pans, the wheel zooms, and a double-click zooms to the selection. Keys 1–6 switch the display modes. F fits the view, I isolates, H hides and Esc deselects.
- The **?** button in the top bar holds a step-by-step presentation script with direct links (corner panel, RH/RV/Magnelis records and so on).
- Demo edits (statuses, dates, deleted or added attachments, rules) are stored **only in this browser** (localStorage + IndexedDB). Use ⋯ → *Export demo changes* / *Import* to move them, and ⋯ → *Reset demo data* to go back to the delivered state.
- If you prefer a local server: `python -m http.server 8000` in this folder, then open http://localhost:8000.

## 2. Package contents
| Folder | Content |
|---|---|
| `index.html`, `lib/` | Application (Three.js r170 bundled; no external services) |
| `data/model.js` | Geometry from the IFC: quantised and gzip-compressed, instanced per IFC representation map |
| `data/data.js` | Operational data: panel register, fire-safety register, schedule, QA states and attachments, kept as separate structures |
| `docs/fire/` | 17 Fire Strategy sheets (one PDF per sheet, P01) |
| `docs/bay/` | Bay Study 05 drawings (C01) |
| `docs/qa/` | Ajour QA report split into 9 PDFs, one per QA note (Lancaster 1767). Content is unchanged; only image compression was applied |
| `docs/templates/` | EXAMPLE checklist templates (RH, RV, Magnelis, site). They contain no results or signatures |
| `img/` | Photographs extracted from the Ajour report (full size + thumbnails) |

## 3. Implemented functionality
- **3D model from the real IFC** (DC0273-HGL-AA-ZZ-M3-OD-00001.ifc): 126 unitised panels, 733 brackets, 338 cast-in channels, 4 start profiles and 1 cill. There are 1.65 M unique / 4.16 M instanced triangles, with no box substitutes. Each unit is one selectable object made of its IFC components. These components are split into layers: brick-slip, sawtooth cladding, mullions, transoms, other frame members, opening windows, glazing, back pans, vent plenum and pressings.
- **6 display modes:** Material, Lifecycle Status, Fire Strategy, QA Evidence (units or fire elements), Shipment Forecast and Installation Forecast. There is also an optional *Fire layer overlay* for the other modes.
- **Fire Strategy layer** generated from the PDF elevations, in the legend colours read from the PDF:
  - 252 RH50-30/30 horizontal barriers: one record per unit per line. The 8 corner panels carry both arms.
  - 16 RV 90/30 vertical barriers, placed only where they are drawn: 9 continuous lines and 7 spandrel segments.
  - 231 Magnelis ZM430 enclosures, kept as a separate category.
  - The RH50 intumescent strips are part of the RH record and are not modelled as separate objects.
- **Unit passport:** identification (Panel ID, IFC GUID, Revit ID, type, elevation, level, stage, revision), design, manufacturing, fire safety (clickable list of linked barriers), logistics and installation.
- **Fire element passport:** ID, category, product, orientation, parent panel (two-way navigation), location, nominal dimensions, drawing and revision, responsibility, inspection status and date, checklist, evidence, NCRs and attachments.
- **Attachments per object:** thumbnails, lightbox with a filmstrip, PDF preview (built-in browser viewer), open full size, download, add your own photo, PDF or URL, and remove attachments.
- **Viewer tools:** orbit and pan, fit, isometric / top / N-E-S-W elevation views, search (Panel ID / element ID / GUID), filters (level, elevation, status, panel type), isolate unit or fire element, hide, show all, reset, layer toggles, cladding transparency, horizontal section, exploded view of a unit, and screenshot.
- **Dashboard:** status counts, manufacturing / fire / installation evidence completeness (counting only where evidence is already required), open NCRs, and shipments in the next 7 / 14 / 30 days. Clicking a KPI highlights the matching objects in the model.
- **Schedule:** sortable and editable statuses and dates. A row click selects the panel, and the panel card's *Schedule* button scrolls to its row. Colours and KPIs update immediately.
- **Lifecycle logic:** Design panels have no production evidence. Forecasts appear only where they match the current stage; the rules can be edited (⋯ → *Forecast & evidence rules*). The status of a panel does not imply that its barriers have been inspected.
- **Gateway 3 evidence overview:** completeness per elevation and category, plus a clickable gap list. It is explicitly labelled as evidence preparation, not approval.

## 4. Real data vs demonstration data
| Real (from inputs) | Generated / demonstration |
|---|---|
| IFC geometry, GUIDs, Revit element IDs, type names (UA51…CA28), storeys, materials/styles | Panel IDs `A-L01-<Elev><nn>` (the IFC holds no production mark) |
| Fire Strategy positions of RH/RV/Magnelis, legend colours, drawing numbers and revisions (P01) | 3D depth of the barriers in the cavity (from Bay Study notes and IFC layer positions: brick back ≈ −0.458 m, back pan ≈ −0.213 m local) |
| Bay Study 05 drawings, titles and revisions (C01), system description | Statuses, dates, stages, pallets/trucks, QA states and NCRs (sequence North → East → South → West) |
| Ajour QA checklists & photos (Lancaster 1767, labelled ILLUSTRATIVE) | Barrier / enclosure / site checklists (EXAMPLE templates), "OK (demo)" checklist states |

## 5. Discrepancies, simplifications and limitations
- **Extent:** the IFC contains only the **Level 01 A** storey band (units ≈118.55–122.36 m AOD) around the whole perimeter. The Fire Strategy covers Levels 01–10. Only the L01 band is modelled; the upper sheets are linked as documents only.
- **Revisions differ:** Fire Strategy P01 *For Approval* (13.07.26), Bay Study C01 *For Construction* (28.07.26), and the IFC is S1 *Suitable for Coordination* (exported 29.09.26).
- **Sheet → façade mapping** was inferred from window counts, unit rhythm, lengths and gridlines, then aligned automatically by matching the blue outline edges to IFC unit joints. The *Data sources & assumptions* tab lists the match quality. North Sheets 1 and 3 overlap by about 7.8 m, and the RV line found on both was used as a cross-check (see `screenshots/19_…`).
- Elevation names follow the drawing titles. The building is rotated about 37–53° from grid north.
- **South Sheet 2:** the RH line at 118.66 m runs below units UA71/UA72, which start at about 120.04 m. Seven RH records are flagged "no IFC host – coordinate".
- **RV responsibility:** Bay Study 05 notes "vertical cavity barrier by others", so it is recorded as *by others* (to be confirmed for spandrel segments). RV segments of the Level 02 spandrel that start just below the top of the L01 units are not generated.
- **Component split:** the IFC has only the styles Brick / Aluminium / Glass / Default / Steel, so the sub-layers are classified by geometry heuristics. The IFC contains no insulation, GRC or fire elements.
- **Magnelis enclosures:** the PDF shows them as outlines in elevation. Their 3D depth and returns are schematic.
- Brackets and channels are real IFC objects but are not linked to individual panels.
- **No live integrations:** Revit, Logikal, CAMP, Ajour, Packing Matrix and Site QA are not connected. The data is organised around a stable Panel ID / IFC GUID so it can be integrated later.
- **Testing:** done in Chromium (headless and headed, SwiftShader software rendering). Model loading, picking, all modes, the cards, PDF preview, photo lightbox, editing, attachments, persistence after reload, filters, isolate/hide, section and exploded view were exercised. It has not been tested on the target office PCs or in Edge specifically, and real GPU performance was not measured (picking took about 2 s with software rendering; it is expected to be much faster on a GPU).

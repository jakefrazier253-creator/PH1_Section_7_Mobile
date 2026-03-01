# CLAUDE.md — Section 7 Site Recon Mobile Companion

## What This Is

`section7-companion-v4.html` is a **single, self-contained HTML file** (~630 lines) used by environmental consultants at Adapt Consulting during Phase I ESA site visits. It runs directly on a phone browser (no server, no build step — just open the file). It collects field observations, photos, and notes, then exports structured JSON for import into the desktop ESA Report Builder app (Electron/React).

**Critical constraint:** This file must remain a single HTML file with no external dependencies (other than the Google Fonts CDN for Inter). No npm, no bundler, no framework. Plain HTML + CSS + vanilla JS in `<style>` and `<script>` tags.

---

## File Structure

```
Lines 1–11      Meta tags, viewport, PWA hints, Google Fonts import
Lines 12–133    <style> block — all CSS using CSS custom properties
Lines 134–265   <body> HTML — header, 5 tab panels, tab bar
Lines 266–290   Constants (RECON_ITEMS, DIRECTIONS, COMPASS_SHORT, PHOTO_CATEGORIES, state)
Lines 291–340   Core functions: g(), save(), load(), switchTab()
Lines 349–389   Checklist: renderChecklist(), toggleObserved(), toggleDetail(), toggleCompass()
Lines 391–403   Adjacent properties: toggleAdjFields(), setAdjObserved(), buildAdjDirections()
Lines 405–503   Photos: addPhoto*, handlePhotoInput(), renderPhotoList(), updPhoto(), removePhoto()
Lines 505–513   Badges: updateBadges()
Lines 515–620   Export: buildSummary(), updateExport(), exportJSON(), exportText(), utilities
Lines 622–627   init() and startup
```

---

## Architecture

### Five Tabs

| Tab | Panel ID | Purpose |
|---|---|---|
| Info | `panel-info` | Inspector name, firm, date, weather, site contact, property info, access notes |
| Check | `panel-checklist` | 14 ASTM E1527-21 checklist items + general observations textarea |
| Adjacent | `panel-adjacent` | Adjacent property inspector info, environmental concerns toggle, 8-direction land use |
| Photos | `panel-photos` | Camera/roll capture, captions, categories, compass direction, linked findings |
| Export | `panel-export` | Stats, JSON preview, export JSON, export text, copy, clear all |

Tabs are switched by `switchTab(name)` which toggles `.active` class on panels and tab buttons.

### State Model

All app state lives in a single global object:

```javascript
let state = { items: {}, photos: [], adjObserved: null };
```

- `state.items` — Keyed by RECON_ITEMS id (e.g., `"ust_indications"`). Each: `{ observed: bool, notes: string, locations: string[] }`
- `state.photos` — Array of photo objects (see Photo Object below)
- `state.adjObserved` — `null` (not set), `true` (concerns), or `false` (no concerns)

Form fields (inspector name, date, weather, etc.) are read directly from DOM inputs via `g(id).value` — they are NOT in the state object. The `save()` function collects everything into one JSON blob for localStorage.

### Persistence

`save()` writes everything to `localStorage.setItem('siteRecon', ...)`. Called on every input change via a global `document.addEventListener('input', () => save())` and also on tab switches and explicit actions.

`load()` reads from localStorage on startup and populates all form fields and state.

If localStorage is full (photos can be large), `save()` catches the error and retries with photo base64 data stripped.

---

## Key Data Structures

### RECON_ITEMS (14 items)

```javascript
{ id: "ust_indications", label: "Above ground indications of USTs", heading: "Above Ground Indications of Underground Storage Tanks" }
```

The `id` is used as a key in `state.items` and in DOM element IDs (`ci-{id}`, `check-{id}`, `detail-{id}`, `notes-{id}`, `compass-{id}`).

The `heading` is the formal section heading used in the exported text and by the desktop app's AI generation.

### Photo Object

```javascript
{
  id: "unique_id",           // Generated: Date.now base36 + random
  data: "data:image/....",   // Base64 data URL (for display + localStorage)
  fileName: "IMG_1234.jpg",  // Original filename (browser may sanitize this)
  caption: "",               // User-entered caption
  category: "",              // From PHOTO_CATEGORIES list
  linkedItemId: null,        // RECON_ITEMS id or null
  compassDirection: "",      // From COMPASS_SHORT (N, NE, E, etc.)
  timestamp: "ISO string",   // When photo was added to the app
  fileSize: 1234567,         // file.size in bytes — CRITICAL for desktop matching
}
```

**`fileSize` is the primary mechanism for matching photos on desktop.** Mobile browsers rename files when selected via `<input type="file">`, but file size in bytes is preserved. The desktop app uses exact byte-count matching to pair manifest entries with transferred photo files.

### Export JSON Structure

```javascript
{
  version: "2.0",
  type: "section7-recon",      // Desktop app validates this
  exportDate: "ISO string",
  siteVisit: { inspector, firm, date, weather, contact: {name, title}, property: {name, description}, areasNotAccessed },
  generalObservations: "...",
  reconItems: [{ id, label, heading, observed, locations, notes }],
  adjacentProperties: { sameInspector, inspector, date, concernsObserved, notes, directions: {North: "...", ...} },
  photoManifest: [{ fileName, caption, category, compassDirection, linkedItemId, timestamp, fileSize }],
}
```

The `photoManifest` contains metadata only — no base64 image data. Actual photos are transferred separately via AirDrop/USB/cable.

---

## CSS Design System

Mobile-native clean design using CSS custom properties:

```css
--bg: #f2f2f7          /* Page background (light gray) */
--surface: #ffffff      /* Card/input background */
--accent: #1a3a6b      /* Navy blue — header, active states, links */
--green: #248a3d       /* Success, "no concerns" */
--yellow: #a05a00      /* Warning, observed items */
--red: #d70015         /* Destructive actions */
--radius: 10px         /* Card corners */
--radius-sm: 6px       /* Input/button corners */
```

Key CSS classes:
- `.card` — White rounded container
- `.sec-title` — Uppercase section header with navy underline
- `.field` / `.field label` / `.field input` — Form field pattern (label is uppercase 11px)
- `.btn` / `.btn-primary` / `.btn-default` / `.btn-green` / `.btn-red` — Button variants
- `.checklist-item` / `.checklist-item.observed` — Checklist row (yellow border when observed)
- `.checklist-check` / `.checklist-check.on` — Circular checkbox (navy fill when on)
- `.compass-btn` / `.compass-btn.selected` — Direction toggle (navy fill when selected)
- `.toggle-pair` — Side-by-side Yes/No button pair

**Touch targets:** All inputs use `font-size: 16px` (prevents iOS auto-zoom) and `padding: 10px 12px`. Buttons use `padding: 12px 16px`.

---

## Important Patterns

### 1. DOM ID Convention
Form fields use simple IDs: `inspectorNames`, `reconDate`, `weather`, `adjSame`, etc.
Checklist items use prefixed IDs: `ci-{itemId}`, `check-{itemId}`, `detail-{itemId}`, `notes-{itemId}`, `compass-{itemId}`.
Adjacent direction textareas: `adj-{Direction}` (e.g., `adj-North`).

### 2. Checklist Rendering
`renderChecklist()` rebuilds the entire checklist container via `innerHTML`. This means any event listeners must be inline (`onclick="..."`) — not `addEventListener`. After re-render, form values in note textareas are set from `state.items`.

### 3. Photo Input Flow
Two pairs of hidden `<input type="file">` elements:
- `photoCameraInput` / `photoRollInput` — for general photo capture (Photos tab)
- `itemPhotoCameraInput` / `itemPhotoRollInput` — for checklist item photos

The global `pendingItemId` variable tracks which checklist item (if any) triggered the photo input. `handlePhotoInput(input, linkedItemId)` reads files as base64 data URLs and pushes to `state.photos`.

### 4. Save-on-Everything
Nearly every action calls `save()`. The global input listener catches form typing. Tab switches, checkbox toggles, photo operations, and compass selections all explicitly call `save()`.

### 5. No GPS
GPS was intentionally removed. The `navigator.geolocation` API requires HTTPS, and this file runs from `file://` protocol on phones. There is no GPS-related code in the file.

---

## Common Edit Scenarios

### Adding a new checklist item
Add an entry to `RECON_ITEMS` array (line ~267). It needs `id` (snake_case, unique), `label` (short display text), and `heading` (formal section heading). The item will automatically appear in the checklist, export, and summary. Update the header badge denominator if it's hardcoded anywhere (currently uses `RECON_ITEMS.length`).

### Adding a new form field
1. Add the HTML input inside the appropriate panel
2. Add save logic in `save()` — read `g('fieldId').value`
3. Add load logic in `load()` — set `g('fieldId').value = d.fieldId`
4. Add to `exportJSON()` in the appropriate section of the export object
5. Add to `buildSummary()` for the text export

### Adding a new photo metadata field
1. Add the field to the photo object in `handlePhotoInput()`
2. Add a form control in `renderPhotoList()` with `onchange="updPhoto(${i},'fieldName',this.value)"`
3. Add to `photoManifest` in `exportJSON()`

### Changing the visual theme
All colors are in `:root` CSS variables (lines 13–22). Button styles, card styles, and component-specific styles all reference these variables. Changing a variable updates everywhere.

---

## Desktop Integration Points

The desktop app (App.jsx, `handleImportFieldData()`) parses the JSON export and maps fields:

| Mobile JSON path | Desktop field |
|---|---|
| `siteVisit.inspector` | `project.reconnaissance.inspectorNames` |
| `siteVisit.date` | `project.reconnaissance.reconDate` (reformatted to "Month DD, YYYY") |
| `siteVisit.weather` | `project.reconnaissance.weather` |
| `siteVisit.contact.name/title` | `project.reconnaissance.escortName/escortTitle` |
| `siteVisit.areasNotAccessed` | `project.reconnaissance.accessNotes` |
| `generalObservations` | `project.reconnaissance.generalObservations` |
| `reconItems[].observed/locations/notes` | `project.reconnaissance.items[id].*` |
| `adjacentProperties.*` | `project.reconnaissance.adj*` fields |
| `photoManifest[].fileSize` | Used to match against files in a user-selected folder |

**If you rename or restructure export fields, the desktop import will break.** The desktop validates `type === "section7-recon"` and expects the exact structure shown in the Export JSON Structure section above.

---

## Testing

Open the file directly in a phone browser (Safari/Chrome). No server needed. Test the full flow:
1. Fill in site visit info
2. Mark several checklist items as observed, add notes and compass directions
3. Capture photos and link them to checklist items
4. Set adjacent property concerns
5. Go to Export tab, verify JSON preview looks correct
6. Export JSON — verify the file downloads
7. Close and reopen the file — verify all data persists from localStorage
8. Transfer exported JSON + photos to computer, import into desktop app

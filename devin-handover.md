# Dreamlog — handover to Devin

**Status:** Complete through P0/P1 and the smaller polish items. Private repo: <https://github.com/sunnyskyess420/Dreamlog> — keep it private.
**Artifact:** one file, `dreamlog.html`, plus this document. No build step.
**Owner context:** personal, private tool. The owner works in short sessions and reviews changes by opening the file, so keep diffs small and self-contained.

---

## 1. What the app is

A private dream journal with two jobs:

1. **Record** a dream within seconds of waking, tagging who was in it and how it felt.
2. **Rewrite** recurring dreams — imagery-rehearsal style: name the moment that sticks, write an alternate version, hear it read back before sleep, then track whether the dream returned.

There is a **Patterns** view that surfaces which people recur, the emotional shape of the entries, and the weekly rhythm.

The owner's dreams are sensitive and recurring. Treat the content as confidential: no analytics, no telemetry, no error reporting, no cloud anything. The app's core promise — stated in the UI — is *"Stays in this browser on this device. No account, no upload, nothing sent anywhere."* Do not weaken that.

---

## 2. Hard constraints (do not break)

| Constraint | Detail |
|---|---|
| Single file | Everything in `dreamlog.html`. No build step, no bundler, no `node_modules`. It must open by double-click and work offline. |
| No network | No CDNs, web fonts, images, or fetch calls. System font stacks only. `file://` must work. |
| No dependencies | Vanilla JS, ES5-flavoured style (`var`, function declarations). No frameworks, no TypeScript. |
| Storage | `localStorage`, key `dreamlog.v1`, one JSON array. Do not rename the key; migrate if the schema changes. |
| No accounts / sync / analytics | Explicitly declined. |
| No PIN / lock screen / panic-hide | Explicitly declined by the owner. Do not add. |
| Hosting | Vercel static hosting approved for PWA packaging. Keep the app offline-capable and localStorage-only; no backend. |
| Language | UI copy is English, sentence case, no emoji, no exclamation marks. Calm, non-clinical, never diagnostic. |
| Sample data | Never insert example dreams containing sexual or family content. Use neutral, invented imagery if you need fixtures. |

Voice: the app reads a rewrite aloud using `speechSynthesis` with a pace control (device voice, nothing recorded, no microphone). Dictation/speech-recognition was removed at the owner's request — do not re-add it.

---

## 3. Run and test

```powershell
# no build; either open directly
start dreamlog.html
# or serve it if you want a stable origin for localStorage
python -m http.server 8080
```

- Data lives in `localStorage['dreamlog.v1']`. To reset: DevTools → Application → Local Storage → delete the key, or `localStorage.removeItem('dreamlog.v1')`.
- `file://` localStorage is scoped to the browser profile; iOS Safari can behave inconsistently with `file://`, so test in Chrome/Edge desktop and one mobile browser over `http://localhost`.

### Manual test script (run after every change)

1. Fresh storage → both tabs show an empty state; no console errors.
2. Record a dream with only a person → saves.
3. Record one with only text → title is derived, preview line is suppressed.
4. Tap the same scale dot twice → deselects; save keeps `null`.
5. Reload → entries persist in order.
6. Expand a card, delete it, confirm → list and Patterns both update.
7. Patterns: person counts equal the number of entries containing that person; "unsettling" counts only `tone <= 2`.
8. Rewrite a dream → "rewritten" badge appears; Save closes the studio; the card stays open.
9. "Hear it" → speaks, button toggles to "Stop", pressing again stops.
10. "Yes, it did" / "Not once" → counter increments, card stays open.
11. Export → valid JSON, all fields present.
12. DevTools Network tab stays empty through all of the above.
13. Restore a backup → confirmation shows add/update/skip counts, merges by `id`, never deletes.
14. Edit dream → preserves `id`, original `at`, and `rewrite`; auto-titled dreams refresh the derived title.
15. Close capture mid-draft → reopen restores it; saving clears it.
16. Search filters title/text; a Patterns person row filters Dreams and shows the tone trend; Clear restores all.
17. Saving a second rewrite keeps `history`; Print opens a printable page; Pace changes read-aloud rate.

---

## 4. Architecture

One file, three sections in this order:

```
<style>   CSS custom properties + component blocks (see markers below)
<body>    header (brand, count, tabs) → main (#viewList, #viewPatterns)
          → .fab (Record) → two .sheet overlays → .toast
<script>  one IIFE, 'use strict'
```

### CSS map (search these comment markers)

`/* ---------- header ---------- */`, `list`, `empty`, `record button`, `sheet`, `tabs`, `patterns`, `check-in`, `rewrite`, `studio`, `toast`.

Design tokens on `:root`: near-black `--bg: #0a0912`, `--ink`, `--dim`, `--faint`, `--line`, accent `--accent: #b6a8ff`, serif stack `--serif` for dream text and titles, `--sans` for UI. Dark only; `color-scheme: dark`. Radii 14–18px. Motion is short and eased; `prefers-reduced-motion` is honoured.

### Sheets

Three fixed overlays using the same pattern: `.sheet` (`#sheet` = capture, `#studio` = rewrite, `#nsiSheet` = weekly check-in), toggled with class `.open`, `aria-hidden`, and a `visibility` delay for the transform transition. `showSheet(el)` / `hideSheet(el)` manage `body` overflow — `hideSheet` only clears overflow when no sheet remains open. Esc closes the topmost sheet; unsaved content triggers `confirm()`.

### Data model

```json
{
  "id": "uuid",
  "at": "2026-11-24T18:38:00.044Z",
  "title": "A hallway with too many doors",
  "autoTitle": true,
  "text": "free text, newlines preserved",
  "people": ["father", "M."],
  "scales": { "tone": 2, "intensity": 4, "vivid": 5 },
  "rewrite": {
    "stuck": "the last door",
    "text": "the alternate version",
    "at": "2026-11-24T18:40:00.000Z",
    "checks": [{ "at": "2026-11-24T20:00:00.000Z", "returned": false }],
    "history": [{ "stuck": "the last door", "text": "previous version", "at": "2026-11-24T18:30:00.000Z" }]
  }
}
```

- Array order is newest-first (`unshift` on save); it is the display order.
- `autoTitle: true` means the title was derived from `text` at save time, so the card hides the duplicate preview line. In edit mode an auto-titled dream shows a blank title field with the derived title as placeholder.
- `scales` values are integers `0–6` or `null` (unanswered). Bucket labels live in `SCALES[].words`.
- `rewrite` is optional. `checks` is appended, never replaced. `history` is optional, newest-first, capped at 5 previous versions.
- Capture drafts autosave to `sessionStorage['dreamlog.capture.v1']` with an in-memory fallback, and are cleared on save.
- Weekly check-ins are a separate collection in `localStorage['dreamlog.nsi.v1']` (newest-first): `{ id, at, a: [9 ints 0–5], subs: [4 ints], total: 0–20 }`. Each `subs[i]` is the highest answer in its group; `total` is their sum. Question stems and scoring follow the Nightmare Severity Index as described in Maruani et al. 2026; the answer wording and anchors are the app's own. The two keys stay separate — a check-in never touches `dreamlog.v1`.

### Function map (all inside the IIFE)

| Area | Functions |
|---|---|
| Storage | `load()`, `persist()` — both wrapped in try/catch; quota and blocked-storage failures fall back to memory and toast |
| Helpers | `$`, `esc`, `uid`, `dayKey`, `dayLabel`, `timeLabel`, `truncate`, `toast`, `ago`, `byId` |
| Scales | `SCALES`, `buildScales()`, `paintScales()`, `scaleSummary()`, `cleanScales()` |
| List | `render()`, `cardHTML()`, `visibleEntries()`, `filterBarHTML()`, `clearFilters()`, `personEntries()`, `toneTrendHTML()` |
| Patterns | `peopleStats()`, `weekly()` (calendar weeks), `renderPatterns()`, `setView()` |
| Check-in | `NSI`, `nsiScore()`, `buildNsi()`, `paintNsi()`, `openNsi()`, `closeNsi()`, `renderCheckin()`, `nudgeHTML()`, `mergeCheckins()`, `loadNsi()`, `persistNsi()` |
| Capture | `openSheet()`, `openEditSheet()`, `closeSheet()`, `isDirty()`, `applySnapshot()`, `entrySnapshot()`, `syncCaptureDraft()`, `readCaptureDraft()`, `clearCaptureDraft()`, `renderChips()`, `peopleCounts()`, `renderSuggest()`, `addPerson()` |
| Import/export/print | `cleanEntry()`, `cleanRewrite()`, `cleanHistory()`, `planImport()`, `importRows()`, export handler, `printRewrite()` |
| Studio | `openStudio()`, `closeStudio()`, `speak()`, `stopSpeech()` |
| Misc | `toggle` capture listener keeps `openId` so re-renders preserve the expanded card; person-row clicks set `activePersonKey`/`activePersonLabel` |

Rendering is string concatenation with `esc()` on every user value. If you introduce templating, keep the escaping.

### Keyboard / a11y notes already in place

Scale dots are `role="radio"` inside a `role="radiogroup"` with `aria-checked`; tabs are `role="tab"` with `aria-selected`; `summary` elements handle expand/collapse; focus-visible rings on summary/dots; toast is `role="status" aria-live="polite"`.

---

## 5. What works today

- Capture: people chips with typed entry, Enter/comma to commit, Backspace to remove, suggestions ranked by frequency, deduplicated case-insensitively.
- Optional title; auto-title from text with word-boundary truncation.
- Three 7-point scales, tap again to clear.
- Draft rescue via `sessionStorage`/memory; capture sheet doubles as edit mode for originals.
- Paged list grouped Today / Yesterday / weekday, time stamp, 2-line preview, people pills with `+N`, mood summary.
- On-this-day memories from the same calendar date in earlier years.
- Search over title and text; multi-person filter (Patterns rows or People checklist) with tone trend; tone/when/rewrite filters, custom date range, and sort modes.
- Expand for full text, delete with timed undo, edit original dream.
- Patterns: headline count and span, top person sentence, up to 8 clickable people with counts, "unsettling" tally and last-seen, people × tone distributions, recurring words/symbols, tone/intensity/vividness distribution bars with modal word, calendar-week rhythm bars.
- Rewrite studio: stuck moment, six prompt angles, new version, read-aloud with pace control, save, edit later, "has it come back" check-ins, up to 5 previous versions, printable page.
- Export/import JSON backup; import merges by `id` and reports skipped rows.
- Light/dark theme toggle persisted in `localStorage` (`dreamlog.theme.v1`), defaulting to `prefers-color-scheme`.

---

## 6. Known gaps

1. **Speech voices vary** by OS/browser; pace is controllable, voice choice is not.
2. **`localStorage` is ~5 MB**; quota failures warn clearly and large libraries get an export reminder, but there is still no automatic export.
3. Empty `title` on old/seeded entries falls back to a text snippet; new saves always carry a title.
4. `file://` localStorage is browser-profile scoped; iOS Safari can behave inconsistently, so keep testing over `http://localhost` on mobile.

---

## 7. Roadmap

### Done

- **P0 safety loop:** JSON import with validation/merge-by-`id`, edit-original mode, draft rescue.
- **P1 usefulness:** free-text search, multi-person filter with tone trend.
- **Polish:** quota/failure toast, read-aloud pace control, calendar-week rhythm labels, rewrite version history (5), printable rewrite page, delete undo, Dreams filters/sort/custom date range, on-this-day memories, paging, large-library export note.
- **Removed:** dictation/speech-recognition at the owner's request.
- **PWA/hosting:** manifest, icons, service worker, `vercel.json`, `.vercelignore`; deployed to Vercel at `https://dreamlog-pi.vercel.app`.
- **Vercel git auto-deploy:** `sunnyskyess420/Dreamlog` connected; pushes to `master` deploy production.

### Parked

- None currently.

---

## 8. Non-goals

- Interpretation or advice generated by an LLM. The app deliberately offers angles and structure, not meaning.
- Clinical claims, scores, diagnoses, "sleep health" features.
- Social features, sharing, multi-user, sync, accounts.
- Gamification (streaks exist only as data, not as badges or nagging).
- Any new dependency or build step.

---

## 9. Definition of done for the next release

- `dreamlog.html` still opens by double-click and runs with the Network tab empty.
- All manual checks in §3 pass.
- Existing `dreamlog.v1` data loads unchanged; no migration needed, or a migration that runs once and is idempotent.
- No new globals outside the IIFE; no `console.log` left in.
- Copy stays calm and non-clinical; no emoji.

---

## 10. Open questions for the owner

Resolved:

1. Import merges by `id` and never deletes local entries.
2. Person-level filtered view was wanted and is implemented.
3. Rewrites keep a simple history of up to 5 previous versions.

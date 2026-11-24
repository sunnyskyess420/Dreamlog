# Dreamlog — handover to Devin

**Status:** Sessions 1–3 complete and browser-tested. Usable today; unfinished in a few specific places listed below.
**Artifact:** one file, `dreamlog.html` (~45 KB, ~1,140 lines). No repo yet — initialise one containing this file and this document.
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
| No hosting/deploy work | Explicitly declined. Do not deploy. |
| Language | UI copy is English, sentence case, no emoji, no exclamation marks. Calm, non-clinical, never diagnostic. |
| Sample data | Never insert example dreams containing sexual or family content. Use neutral, invented imagery if you need fixtures. |

Voice: the app reads a rewrite aloud using `speechSynthesis` (device voice, nothing recorded, no microphone). The optional "Dictate" button uses the browser's own speech-recognition service and warns the user that audio goes to that provider — keep that warning if you touch it.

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

`/* ---------- header ---------- */`, `list`, `empty`, `record button`, `sheet`, `tabs`, `patterns`, `rewrite`, `studio`, `toast`.

Design tokens on `:root`: near-black `--bg: #0a0912`, `--ink`, `--dim`, `--faint`, `--line`, accent `--accent: #b6a8ff`, serif stack `--serif` for dream text and titles, `--sans` for UI. Dark only; `color-scheme: dark`. Radii 14–18px. Motion is short and eased; `prefers-reduced-motion` is honoured.

### Sheets

Two fixed overlays using the same pattern: `.sheet` (`#sheet` = capture, `#studio` = rewrite), toggled with class `.open`, `aria-hidden`, and a `visibility` delay for the transform transition. `showSheet(el)` / `hideSheet(el)` manage `body` overflow — `hideSheet` only clears overflow when no sheet remains open. Esc closes the topmost sheet; unsaved content triggers `confirm()`.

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
    "checks": [{ "at": "2026-11-24T20:00:00.000Z", "returned": false }]
  }
}
```

- Array order is newest-first (`unshift` on save); it is the display order.
- `autoTitle: true` means the title was derived from `text` at save time, so the card hides the duplicate preview line.
- `scales` values are integers `0–6` or `null` (unanswered). Bucket labels live in `SCALES[].words`.
- `rewrite` is optional. `checks` is appended, never replaced.

### Function map (all inside the IIFE)

| Area | Functions |
|---|---|
| Storage | `load()`, `persist()` — both wrapped in try/catch; failure falls back to an in-memory array and a toast |
| Helpers | `$`, `esc`, `uid`, `dayKey`, `dayLabel`, `timeLabel`, `truncate`, `toast`, `ago`, `byId` |
| Scales | `SCALES`, `buildScales()`, `paintScales()`, `scaleSummary()` |
| List | `render()`, `cardHTML()` |
| Patterns | `peopleStats()`, `weekly()`, `renderPatterns()`, `setView()` |
| Capture | `openSheet()`, `closeSheet()`, `isDirty()`, `renderChips()`, `peopleCounts()`, `renderSuggest()`, `addPerson()` |
| Studio | `openStudio()`, `closeStudio()`, `speak()`, `stopSpeech()` |
| Misc | export handler (`#exportBtn`), `toggle` capture listener that keeps `openId` so a re-render preserves the expanded card |

Rendering is string concatenation with `esc()` on every user value. If you introduce templating, keep the escaping.

### Keyboard / a11y notes already in place

Scale dots are `role="radio"` inside a `role="radiogroup"` with `aria-checked`; tabs are `role="tab"` with `aria-selected`; `summary` elements handle expand/collapse; focus-visible rings on summary/dots; toast is `role="status" aria-live="polite"`.

---

## 5. What works today

- Capture: people chips with typed entry, Enter/comma to commit, Backspace to remove, suggestions ranked by frequency, deduplicated case-insensitively.
- Optional title; auto-title from text with word-boundary truncation.
- Three 7-point scales, tap again to clear.
- List grouped Today / Yesterday / weekday, time stamp, 2-line preview, people pills with `+N`, mood summary.
- Expand for full text, delete with confirmation.
- Patterns: headline count and span, top person sentence, up to 8 people with counts, "unsettling" tally and last-seen, tone/intensity/vividness distribution bars with modal word, rolling 8-week rhythm bars.
- Rewrite studio: stuck moment, six prompt angles, new version, read-aloud, save, edit later, "has it come back" check-ins with a running tally.
- Export to JSON download.
- Optional dictation with an explicit provider warning.

---

## 6. Known gaps

1. **No import.** Export exists; a restored backup cannot be loaded. This is the biggest data-loss risk.
2. **No way to edit an original dream** (title, text, people, scales). Only rewrites are editable.
3. **No draft recovery** — closing the capture sheet mid-sentence offers discard or nothing; the text is lost either way.
4. **No quota guard** beyond a toast. `localStorage` is ~5 MB; text-only entries are small, but audio was deliberately avoided.
5. **Patterns uses rolling 7-day buckets**, not calendar weeks — labels say so ("8 weeks ago … this week") but it can read oddly.
6. **No search or paging**; fine up to a few hundred entries.
7. **Speech voices vary** by OS/browser; no rate control in the UI (rate is fixed at 0.82, pitch 0.95).
8. **Restoring an open card** depends on `openId` plus `data-id`; any new re-render path must preserve it or the card collapses mid-interaction.
9. Empty `title` on old/seeded entries falls back to a text snippet; new saves always carry a title.

---

## 7. Roadmap

### P0 — finish the safety loop

**1. Import a backup**
- `<input type="file" accept="application/json">`, read with `FileReader`.
- Parse, validate it is an array of objects with string `id` and `at`; skip malformed rows and report `imported N, skipped M`.
- Merge by `id`: never overwrite an existing entry with an older `at`; never delete anything.
- Re-sort newest-first, `persist()`, `render()`, refresh Patterns if visible.
- Show a confirmation with counts before writing.

**2. Edit an original dream**
- Reuse the capture sheet in an edit mode (`editingId`), prefilled, header title "Edit dream", Save updates in place and preserves `id`, `at`, `rewrite`.
- Delete stays where it is (card body), not in the sheet.

**3. Draft rescue**
- Keep the in-progress capture in memory (or `sessionStorage`) and restore it if the sheet is dismissed accidentally; clear on save.

### P1 — make the pattern view useful for one person

- Tap a person in Patterns → filtered list of that person's dreams, plus their tone trend over time.
- Free-text search over `title` and `text` in the Dreams tab.

### P2 — only if the owner asks

- Installability (manifest + service worker) — requires hosting, which was declined, so treat as parked.
- Export a rewrite as a printable page.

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
- All 12 manual checks in §3 pass.
- Existing `dreamlog.v1` data loads unchanged; no migration needed, or a migration that runs once and is idempotent.
- No new globals outside the IIFE; no `console.log` left in.
- Copy stays calm and non-clinical; no emoji.

---

## 10. Open questions for the owner

1. Should importing a backup merge or fully replace? (Recommend merge by `id`.)
2. Is a person-level filtered view actually wanted, or is the current summary enough?
3. Should rewrites be able to reference an earlier rewrite (version history), or is one current version sufficient?

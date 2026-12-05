# Handoff — weekly check-in feature (2026-12-05)

**One-line status:** the code is written, committed and pushed to `master` (commit `516a179`). It is **not deployed**. Production still serves the build from 11 days ago.

## What is left

Deploy `master` of `sunnyskyess420/Dreamlog` to the Vercel project **dreamlog** (team `adl2026`). Nothing else.

Working path — Vercel dashboard, no CLI:

1. Open the `dreamlog` project → Deployments.
2. Find the deployment built from commit `516a179` (or trigger “Redeploy” on `master`).
3. Promote it to Production.

CLI path, from a fresh clone:

```powershell
vercel link --project dreamlog
vercel deploy --prod
```

## Why it is not done

`vercel deploy --prod` from this machine hangs: no output, killed at the 4-minute mark, twice, both with and without `--project dreamlog`, both with `CI=1`. `vercel whoami` and `vercel project ls` work fine, so auth is good. The deploy never appears in the project's deployment list.

Two other things were observed, both worth fixing while you are in there:

- Pushing to `master` **does** create a deployment, but it does not receive the production alias. The production aliases (`dreamlog-pi.vercel.app`, `dreamlog-adl2026.vercel.app`) still point at `dreamlog-jdm6omak9` from 11 days ago. Check the project's Production Branch setting and any deployment-protection settings.
- A stray project **`dreamlog-repo`** (`dreamlog-repo.vercel.app`) was created by accident during this session when the CLI was run from an unlinked folder. It is empty of anything worth keeping — delete it.

## What changed in the app

- New third tab **Check-in** (`#viewCheckin`), overlay `#nsiSheet`.
- Nine 0–5 items in four groups: frequency, emotional impact, daytime impact, night-time impact. Each part scored by its highest answer; total 0–20.
- Shows the latest score, four part bars, a plain-language comparison with the first check-in (25 / 33 / 50 % thresholds), a trend strip once there are three, and a deletable history.
- A prompt card on the Dreams list when the last check-in is 7+ days old; suppressed while filters are active.
- Storage: `localStorage['dreamlog.nsi.v1']`, newest-first, `{ id, at, a: [9], subs: [4], total }`. Separate from `dreamlog.v1` — never merged into entries.
- Backup export is now `{ app, version: 2, exported, entries, checkins }`. Restore accepts the new object **and** the old bare array, and merges check-ins by `id`.
- CSS block is under the `/* ---------- check-in (nightmare severity) ---------- */` marker, written against the theme tokens so light mode works.

## What was tested (local, Chrome, both themes)

Fresh storage empty state; scoring maths (13/20 for a known answer set); save → view; second check-in delta; 7-day prompt appears and clears; delete with confirm; unanswered question blocks the save; Esc closes the sheet; light/dark rendering; export object shape; restore from object shape (check-in merged) and from a legacy array. Existing features re-checked: record, list, Patterns, filters.

Not tested: real iOS Safari, the service worker after deploy, print styles in the check-in view.

## Files

- `dreamlog.html` — the feature.
- `README.md` — one feature bullet.
- `devin-handover.md` — data model, function map, CSS map updated for the check-in.

The clone used here has untracked `.vercel/`, `.env.local` and a CLI-generated `.gitignore` — do not commit them.

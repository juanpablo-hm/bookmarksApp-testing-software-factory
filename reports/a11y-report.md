2 blockers, 0 non-blockers

# Accessibility report: home page

Source: `reports/a11y.md` (scan of 2026-12-23). Both blockers come from the axe rule `color-contrast` and appear only in the light color scheme, with and without bookmarks. The dark scans found no violations.

| Blocker | Element | Contrast (required 4.5:1) | Owner | Task |
| --- | --- | --- | --- | --- |
| 1 | `.tagline` | 4.44:1 | frontend-dev | `tasks/020-web-tagline-contrast.md` |
| 2 | `.status.status-ok` | 4.48:1 | frontend-dev | `tasks/021-web-status-ok-contrast.md` |

## Blocker 1: `color-contrast` on `.tagline`

- **AC violated:** no AC. No spec in `/specs` covers color contrast. The rule is WCAG 2 AA, 1.4.3 Contrast (Minimum).
- **Impact:** serious
- **Expected:** a contrast of at least 4.5:1.
- **Actual:** 4.44:1, `#6b7385` on `#f6f7fb`, for "Keep the links worth coming back to." (`web/src/App.tsx:22`).
- **Steps to reproduce:**
  1. Run the app and set the browser or system to the light color scheme.
  2. Open http://localhost:5173/, with or without bookmarks.
  3. Run axe, or inspect the contrast of the tagline under the "Bookmarks" heading.
- **Evidence:** `reports/a11y.md`, "Violations", row 1. It links no screenshot or raw axe output.
- **Suspected owner:** frontend-dev. The color is the light `--muted` in `web/src/styles.css:6`, used by `.tagline` at line 82.
- **Suggested fix:** `--muted: #636b7d` in the light scheme, 4.99:1 by calculation. Not applied or rescanned. The variable also colors other text; the task lists those uses.

## Blocker 2: `color-contrast` on `.status.status-ok`

- **AC violated:** no AC. No spec in `/specs` covers color contrast. The rule is WCAG 2 AA, 1.4.3 Contrast (Minimum).
- **Impact:** serious
- **Expected:** a contrast of at least 4.5:1.
- **Actual:** 4.48:1, `#15803d` on `#e7f6ec`, for "Status: ok (db: ok)" (`web/src/App.tsx:31`).
- **Steps to reproduce:**
  1. Run the app and set the browser or system to the light color scheme.
  2. Open http://localhost:5173/ and wait until the header shows "Status: ok (db: ok)".
  3. Run axe, or inspect the contrast of that status text.
- **Evidence:** `reports/a11y.md`, "Violations", row 2. It links no screenshot or raw axe output.
- **Suspected owner:** frontend-dev. The color is the light `--success` in `web/src/styles.css:12`, used only by `.status-ok` at line 100.
- **Suggested fix:** `--success: #13793a` in the light scheme, 4.91:1 by calculation. Not applied or rescanned.

## Non-blockers

None.

## Open observation, without a task

**Low-contrast placeholders.** This is a note in `reports/a11y.md` from reading the CSS. It is not an axe violation and is not in the counts above. By calculation, input placeholders are about 2.6:1 in light and 3.6:1 in dark, below 4.5:1, because of `opacity: 0.7` in `web/src/styles.css:168` and `:482`. Fixing blocker 1 does not remove that opacity. Someone needs to decide whether to fix it.

## Not covered by the scan

- Hover and focus, form and loading errors, active search, tag filter, "Favorites only" on, and small screens.
- Keyboard use, screen readers and zoom.

Axe finds only some accessibility problems, so this report does not show that the rest of the page is accessible.

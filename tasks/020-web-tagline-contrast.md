# 020-web-tagline-contrast
Owner: frontend-dev
Inputs: reports/a11y-report.md (blocker 1), reports/a11y.md, web/src/styles.css, web/src/App.tsx:22
Covers: no AC (no spec covers color contrast); WCAG 2 AA 1.4.3, axe rule `color-contrast`
Do: In web/src/styles.css:6, darken the light-scheme `--muted` so `.tagline` has a contrast of at least 4.5:1 on `--bg` (`#f6f7fb`). Today `#6b7385` gives 4.44:1. Suggested value: `#636b7d` (4.99:1 on `--bg`, 5.34:1 on `--surface`, by calculation).
  - Leave the dark-scheme `--muted` (line 29) as it is.
  - `--muted` also colors other text and icons. Check in the light scheme that they still look right: `.status` ("Checking…"), `.muted`, input placeholders, `.field-hint`, `.button-icon`, `.button-toggle`, `.bookmark-host`, `.search-status` and `.filter-indicator`.
Done when: a11y-auditor no longer reports `color-contrast` on `.tagline`; `npm run test:web` passes (paste the output)
Out of scope: `.status.status-ok` (task 021); the placeholders' `opacity: 0.7`; dark-scheme values; changes to /contracts, /specs or existing tests
If blocked: write to tasks/blocked.md and stop

# 021-web-status-ok-contrast
Owner: frontend-dev
Inputs: reports/a11y-report.md (blocker 2), reports/a11y.md, web/src/styles.css, web/src/App.tsx:31
Covers: no AC (no spec covers color contrast); WCAG 2 AA 1.4.3, axe rule `color-contrast`
Do: In web/src/styles.css:12, darken the light-scheme `--success` so `.status.status-ok` has a contrast of at least 4.5:1 on `--success-soft` (`#e7f6ec`). Today `#15803d` gives 4.48:1. Suggested value: `#13793a` (4.91:1, by calculation). Only `.status-ok` uses this variable. Leave the dark-scheme `--success` (line 35) as it is.
Done when: a11y-auditor no longer reports `color-contrast` on `.status.status-ok`; `npm run test:web` passes (paste the output)
Out of scope: `.tagline` and `--muted` (task 020); dark-scheme values; changes to /contracts, /specs or existing tests
If blocked: write to tasks/blocked.md and stop

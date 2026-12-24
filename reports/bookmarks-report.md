468 passed, 60 failed (1 app bugs, 0 flaky, 0 env, 0 needs decision); 18 tests repaired by test-fixer.

> **Status update (23 Dec 2026):** everything listed as open or pending below has since been resolved. The ftp bug was fixed in `9f263fa`; AC27 and the web tests were updated in `4b640cc`. Final results: server 215/215, web 177/177, e2e 136/136. The rest of this document describes the state before those fixes. The files under `reports/evidence/` are not included in the repo.

The other 59 of the 60 failures are `test-bug`: 18 E2E, already repaired, and 41 web, **not repaired**. 42 failures remain open: 1 `app-bug` and 41 `test-bug`.

| Suite | Original run | Repaired | Still open |
|---|---|---|---|
| server | 214 passed, 1 failed | 0 | 1 (`app-bug`) |
| web | 136 passed, 41 failed | 0 | 41 (`test-bug`) |
| e2e | 118 passed, 18 failed | 18 | 0 |

- Original run: branch practica/fix-ftp, commit b24a420, before any change.
- New full E2E run after the repair: 136 passed, 0 failed (reports/evidence/e2e-after-button-fix.json). The triage has no new server or web run, because nothing changed there.
- No E2E test mentions ftp: a green E2E run does not mean that bug is fixed.

## Open failures

### 1. app-bug: POST /bookmarks accepts ftp:// URLs

- Failing test: `POST /bookmarks rejects a url that is ftp` (server/src/bookmarks.test.ts:56-69)
- AC violated: none; the specs don't say which protocols are allowed. The contract is violated, in `NewBookmark.url`.
- Expected:
  - contracts/openapi.yaml:315: "Absolute http or https URL."
  - contracts/openapi.yaml:203-206, 400 response of `POST /bookmarks`: "Validation failed (or the body is not valid JSON). Nothing is created."
- Actual: it returns 201 instead of 400. Error: `AssertionError: expected 201 to be 400 // Object.is equality`.
- Steps to reproduce:
  1. Start the app with `npm run dev` (the server uses port 3001 by default).
  2. Send `POST http://localhost:3001/bookmarks` with the JSON body `{"url": "ftp://example.com", "title": "ok"}`.
  3. The response is 201; it should be 400 with `error.fields.url`.
  - With the test: `npm run test:server`. The manual steps are derived from the test; they were not run for this report.
- Cause: server/src/bookmarks.ts:88 validates the protocol with `/^(https?|ftp)$/`. According to the triage, before b24a420 it was `/^https?$/`. The error message on that same line still says "http:// or https://".
- Evidence:
  - reports/evidence/server-full-run.json (full run)
  - reports/evidence/repro-server-web.json (run alone: fails 4 of 4 times)
  - Vitest produces no trace or screenshot.
- Suspected owner: backend-dev, because the validation is in the server code and the test fails against the API, without going through the web app.
- Task: tasks/019-server-reject-ftp-urls.md

### 2. test-bug: 41 web tests look for "Save bookmark" (pending)

All 41 share one cause, so they are in a single section. They don't count as repaired and have no task: the user left them for later.

- AC violated: none by the app's behavior. The button name does differ from the wording of AC27 (see "Other pending items").
- Expected by the tests: a button named "Save bookmark".
- Actual: the button is named "Add bookmark" (web/src/Bookmarks.tsx:429). The user confirmed that the change is intentional.
- Error: `Unable to find an accessible element with the role "button" and name "Save bookmark"`
- Steps to reproduce: `npm run test:web`.
- Lines to update: web/src/App.test.tsx:40 and web/src/Bookmarks.test.tsx:28, 340, 690, 1153 and 1767, plus the test title on line 330.
- Why they are still open: they are in web/src, which test-fixer cannot edit.
- Evidence: reports/evidence/web-full-run.json and reports/evidence/repro-server-web.json (each one fails 4 of 4 times when run alone).
- Suspected owner: frontend-dev, because the tests are in web/src.
- Full list of the 41 tests: section "Failures: web" of reports/triage.md.

## Other pending items

- AC27 (specs/bookmark-tags.md:104) still says: 'Then the "Save bookmark" button is disabled.' It no longer matches the button name. The specs belong to the PM. No task, by user decision.

## Tests repaired by test-fixer

There are 18, all E2E, and all 18 pass in the new run. The changes are uncommitted.

- **Change A**: in tests/e2e/helpers.ts:37, the shared button selector changes from "Save bookmark" to "Add bookmark".
- **Change B**: in tests/e2e/favorites.spec.ts:556, the expected text changes from `["Save bookmark"]` to `["Add bookmark"]`. This changes an expected value, not just a selector, but the assertion is just as strict.
- **Why**, for all of them: the button was renamed on purpose (user decision) and the tests were looking for the old name.

| Test | What changed | Why |
|---|---|---|
| bookmark-tags.spec.ts:19, AC23: creating with `work, reading` sends and shows exactly those tags and clears the form | A | Button renamed |
| bookmark-tags.spec.ts:43, AC24: creating with `work,, reading ,` shows exactly `work` and `reading`, also after reload | A | Button renamed |
| bookmark-tags.spec.ts:57, AC26: a 31-character tag shows the server error under Tags and keeps the values | A | Button renamed |
| bookmark-tags.spec.ts:134, AC41, AC42: creating a matching bookmark keeps the filter; a non-matching one clears it | A | Button renamed |
| bookmark-tags.spec.ts:155, AC42: creating a bookmark with no tags while filtered clears the filter | A | Button renamed |
| favorites.spec.ts:547, AC38: the add form has no favorite control and a saved bookmark is not a favorite | A and B | Button renamed |
| favorites.spec.ts:566, AC39: creating with no filter on adds the bookmark at the top as not a favorite | A | Button renamed |
| favorites.spec.ts:579, AC40: creating with Favorites only on turns it off and shows the full list with the new one on top | A | Button renamed |
| favorites.spec.ts:597, AC41: creating `Work, news` with both filters on turns favorites off and keeps the work filter | A | Button renamed |
| favorites.spec.ts:621, AC42: creating with `home` with both filters on turns both off and shows the full list | A | Button renamed |
| favorites.spec.ts:621, AC42: creating with no tags with both filters on turns both off and shows the full list | A | Button renamed |
| search-bar-extra.spec.ts:512, AC30: a 400 ValidationError for the search shows the load alert, keeps the box, and Clear search recovers | A | Button renamed |
| search.spec.ts:964, AC54: creating Reading tips during search `read` keeps the search and puts it at the top | A | Button renamed |
| search.spec.ts:979, AC55: creating Tax forms during search `read` clears the search and shows the full list | A | Button renamed |
| search.spec.ts:994, AC56: creating Reading tips (tag work) with search, tag and Favorites only on turns off favorites only | A | Button renamed |
| search.spec.ts:1018, AC57: creating Tax forms (tag home) with search `read` and tag work clears both and shows the full list | A | Button renamed |
| search.spec.ts:1051, AC54: D25 creating a matching bookmark before the pause ends uses the typed query, with no late debounce request | A | Button renamed |
| search.spec.ts:1078, AC55: D25 creating a non-matching bookmark before the pause ends clears the typed query, with no late request | A | Button renamed |

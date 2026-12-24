# Triage

server: 214 passed, 1 failed
web: 136 passed, 41 failed
e2e: 118 passed, 18 failed

> **Status update (23 Dec 2026):** everything listed as open or pending below has since been resolved. The ftp bug was fixed in `9f263fa`; AC27 and the web tests were updated in `4b640cc`. Final results: server 215/215, web 177/177, e2e 136/136. The rest of this document describes the state before those fixes. The files under `reports/evidence/` are not included in the repo.

The totals above are from the original full run: branch practica/fix-ftp, commit b24a420, before any change.

- Result: 60 failures from two causes. 1 `app-bug` (cause A, ftp) and 59 `test-bug` (cause B, button name: 41 web and 18 e2e).
- Reclassification: cause B was `app-bug` in the first version of this triage. It is now `test-bug` because the user decided that the change from "Save bookmark" to "Add bookmark" is intentional.
- Fixed: the 18 e2e failures.
- Pending: the 41 web failures, the server failure (cause A) and the wording of AC27. See "Pending".

## New E2E run, after updating the button name

e2e: 136 passed, 0 failed

- Full `npm run test:e2e`, in the repo, on 23 Dec 2026, with the normal timeout and no retries.
- Saved result: reports/evidence/e2e-after-button-fix.json
- Changes in /tests, uncommitted:
  - tests/e2e/helpers.ts:37: the button selector changes from "Save bookmark" to "Add bookmark".
  - tests/e2e/favorites.spec.ts:556: `toHaveText(["Save bookmark"])` becomes `toHaveText(["Add bookmark"])`. This is an expected value, changed because of the user's decision; the assertion is just as strict.

## Pending

- Web, 41 tests: they still look for "Save bookmark". They are in web/src, which test-fixer cannot edit. Lines: web/src/App.test.tsx:40 and web/src/Bookmarks.test.tsx:28, 340, 690, 1153 and 1767 (also the test title on line 330).
- Spec: AC27 (specs/bookmark-tags.md:104) still says "Save bookmark". It needs updating.
- Server, 1 test: cause A is still an `app-bug`. The fix belongs in server/src/bookmarks.ts:88, not in the test.

## Where the evidence comes from

- All the original runs were done in a temporary copy of the repo with the same code (checked with `diff -rq` on server/src, web/src, tests, specs and contracts), to avoid emptying test-results/. That is why the paths inside the JSON files and traces point to the copy.
- `full-run.json` and the 18 `*-chromium` folders in reports/evidence/ are from one full E2E run with the normal timeout (30 s).
- `server-full-run.json` and `web-full-run.json`: full Vitest runs.
- `repro-server-web.json` and `repro-e2e.json`: each failing test run alone, 4 times. The E2E repeats used a timeout reduced to 8 s; the Vitest ones used the normal timeout.
- `e2e-after-button-fix.json`: the new E2E run, done in the repo.
- `previous-interrupted-run/`: an E2E run that was already in the repo (22 Dec, 21:22), interrupted: 42 passed, 7 failed, 87 skipped. Not used for the totals.

## Cause A: the server accepts ftp URLs

- Contract: contracts/openapi.yaml:315, "Absolute http or https URL". The specs don't say which protocols are allowed.
- Code: server/src/bookmarks.ts:88 uses `/^(https?|ftp)$/`; before b24a420 it was `/^https?$/`. The error message on that same line still says "http:// or https://".
- The contract did not change in b24a420, so this is not a `spec-change`.

## Cause B: the save button says "Add bookmark"

- Classification: `test-bug` (outdated selector).
- Code: web/src/Bookmarks.tsx:429 says "Add bookmark"; before b24a420 it said "Save bookmark".
- User decision: the rename is intentional, so the app is right and the tests were looking for the old name.
- Not a `spec-change`: neither the spec nor the contract changed in git. AC27 (specs/bookmark-tags.md:104) still says 'the "Save bookmark" button is disabled' and is pending an update.
- The affected tests failed because they could not find the button, not because of the behavior they check.

## Checking the causes

In the copy, reverting only those two lines gave server 215/215, web 177/177 and e2e 136/136. The copy was then put back to the unfixed code. That check only served to confirm the causes; those lines have not been reverted in the repo.

## Failures: server

### POST /bookmarks rejects a url that is ftp

- AC: none in the specs; contract NewBookmark.url (contracts/openapi.yaml:315)
- Classification: app-bug (cause A)
- Evidence:
  - File: server/src/bookmarks.test.ts
  - Error: `AssertionError: expected 201 to be 400 // Object.is equality`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/server-full-run.json (Vitest produces no trace or screenshot)
- Changes: none

## Failures: web

### shows the bookmarks section on the home page

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/App.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### posts a new bookmark, puts it at the top and clears the form

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### shows field errors from a 400 response and keeps the input

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### shows a general error when saving fails

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input AC23: sends the tags, shows them on the new bookmark and clears all inputs

- AC: AC23 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input AC24: drops empty pieces and trims each tag

- AC: AC24 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input does not dedupe or otherwise validate tags itself (D20)

- AC: D20 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input AC25: sends an empty list and shows no tags when Tags is empty

- AC: AC25 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input shows the tags the server returns, not what was typed

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input AC26: shows fields.tags under the input and keeps every value

- AC: AC26 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input clears the tags error after a successful save

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input AC27: disables Save bookmark while the request is in flight

- AC: AC27 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input AC28: shows the alert banner and keeps every value on a non-400 error

- AC: AC28 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tags input AC28: shows the alert banner and keeps every value on a network failure

- AC: AC28 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tag filter AC41: a new bookmark with the filter tag (any case) goes to the top and the filter stays

- AC: AC41 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tag filter does not duplicate a new bookmark the filtered list already includes when the POST resolves late

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tag filter AC42: a new bookmark with a different tag clears the filter and reloads the full list

- AC: AC42 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tag filter AC42: a new bookmark with no tags clears the filter and reloads the full list

- AC: AC42 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tag filter refetches the filtered list when a matching bookmark is created while it is still loading

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tag filter refetches the filtered list when a matching bookmark is created after it failed

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### tag filter refetches the full list when a bookmark is created while it loads after Clear filter

- AC: the test names none
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### star button (favorites) AC38: the add form has no favorite control and the POST body is unchanged

- AC: AC38 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### star button (favorites) AC38, AC39: a new bookmark appears at the top with an unpressed star

- AC: AC38, AC39 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### favorites only view AC40: creating a bookmark turns the view off and refetches the full list

- AC: AC40 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### favorites only view AC40: refetches even when the favorites list is still loading

- AC: AC40 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### favorites only view D11: a create that resolves after the view was turned on turns it off and refetches the full list

- AC: D11 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### favorites only view AC41: a new bookmark with the tag (any case) turns the view off, keeps the tag and refetches it

- AC: AC41 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### favorites only view AC42: a new bookmark with a different tag turns the view off, clears the tag and refetches the full list

- AC: AC42 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### favorites only view AC42: a new bookmark with no tags turns the view off, clears the tag and refetches the full list

- AC: AC42 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### favorites only view AC39: with the view off, creating still prepends without a refetch

- AC: AC39 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching AC54: a new bookmark matching the search goes to the top and the search stays, without a refetch

- AC: AC54 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching AC55: a new bookmark not matching the search clears it and reloads the full list

- AC: AC55 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching AC56: with search, tag and Favorites only on, a matching bookmark with the tag keeps search and tag

- AC: AC56 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching AC57: with search and tag on, a bookmark matching neither clears both and reloads the full list

- AC: AC57 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching D22: with search and tag on, a matching bookmark without the tag keeps the search and clears the tag

- AC: D22 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching D25: a create while the pause is pending cancels it and uses the current input for D22

- AC: D25, D22 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching D25: the cancelled pause does not retry a failed refetch after a create

- AC: D25 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching D25: a pending query that the new bookmark doesn't match is cleared, and the pause sends nothing

- AC: D25 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching D26: the match is checked on the bookmark the server returned, not on the typed title

- AC: D26 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching D22: a create while the search list is still loading refetches with the cleared search

- AC: D22 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

### search with the other filters and changes while searching D22: a matching create after the search failed refetches with the search

- AC: D22 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: web/src/Bookmarks.test.tsx
  - Error: `TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Save bookmark"`
  - Alone, 4 runs: 4 of 4 fail (reports/evidence/repro-server-web.json)
  - Full run: reports/evidence/web-full-run.json (Vitest produces no trace or screenshot)
- Changes: none. PENDING: the test is in web/src, outside what test-fixer can edit

## Failures: e2e

### AC41, AC42: creating a matching bookmark keeps the filter; a non-matching one clears it

- AC: AC41, AC42 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/bookmark-tags.spec.ts:134
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/bookmark-tags-bookmark-tag-bd920--non-matching-one-clears-it-chromium/trace.zip
  - Screenshot: reports/evidence/bookmark-tags-bookmark-tag-bd920--non-matching-one-clears-it-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/bookmark-tags-bookmark-tag-bd920--non-matching-one-clears-it-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC42: creating a bookmark with no tags while filtered clears the filter

- AC: AC42 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/bookmark-tags.spec.ts:155
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/bookmark-tags-bookmark-tag-1daf3--filtered-clears-the-filter-chromium/trace.zip
  - Screenshot: reports/evidence/bookmark-tags-bookmark-tag-1daf3--filtered-clears-the-filter-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/bookmark-tags-bookmark-tag-1daf3--filtered-clears-the-filter-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC23: creating with `work, reading` sends and shows exactly those tags and clears the form

- AC: AC23 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/bookmark-tags.spec.ts:19
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/bookmark-tags-bookmark-tag-19636-se-tags-and-clears-the-form-chromium/trace.zip
  - Screenshot: reports/evidence/bookmark-tags-bookmark-tag-19636-se-tags-and-clears-the-form-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/bookmark-tags-bookmark-tag-19636-se-tags-and-clears-the-form-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC24: creating with `work,, reading ,` shows exactly `work` and `reading`, also after reload

- AC: AC24 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/bookmark-tags.spec.ts:43
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/bookmark-tags-bookmark-tag-3da06-d-reading-also-after-reload-chromium/trace.zip
  - Screenshot: reports/evidence/bookmark-tags-bookmark-tag-3da06-d-reading-also-after-reload-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/bookmark-tags-bookmark-tag-3da06-d-reading-also-after-reload-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC26: a 31-character tag shows the server error under Tags and keeps the values

- AC: AC26 (specs/bookmark-tags.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/bookmark-tags.spec.ts:57
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/bookmark-tags-bookmark-tag-11be5-r-Tags-and-keeps-the-values-chromium/trace.zip
  - Screenshot: reports/evidence/bookmark-tags-bookmark-tag-11be5-r-Tags-and-keeps-the-values-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/bookmark-tags-bookmark-tag-11be5-r-Tags-and-keeps-the-values-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC38: the add form has no favorite control and a saved bookmark is not a favorite

- AC: AC38 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/favorites.spec.ts:547
  - Error: `Error: expect(locator).toHaveCount(expected) failed` / `Locator:  locator('form').filter({ has: getByRole('button', { name: 'Save bookmark' }) })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/favorites-favorites-UI-AC3-26fcc--bookmark-is-not-a-favorite-chromium/trace.zip
  - Screenshot: reports/evidence/favorites-favorites-UI-AC3-26fcc--bookmark-is-not-a-favorite-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/favorites-favorites-UI-AC3-26fcc--bookmark-is-not-a-favorite-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37 and expected text in tests/e2e/favorites.spec.ts:556. Passes in the new run

### AC39: creating with no filter on adds the bookmark at the top as not a favorite

- AC: AC39 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/favorites.spec.ts:566
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/favorites-favorites-UI-AC3-fc99a-t-the-top-as-not-a-favorite-chromium/trace.zip
  - Screenshot: reports/evidence/favorites-favorites-UI-AC3-fc99a-t-the-top-as-not-a-favorite-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/favorites-favorites-UI-AC3-fc99a-t-the-top-as-not-a-favorite-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC40: creating with Favorites only on turns it off and shows the full list with the new one on top

- AC: AC40 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/favorites.spec.ts:579
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/favorites-favorites-UI-AC4-b6a12-ist-with-the-new-one-on-top-chromium/trace.zip
  - Screenshot: reports/evidence/favorites-favorites-UI-AC4-b6a12-ist-with-the-new-one-on-top-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/favorites-favorites-UI-AC4-b6a12-ist-with-the-new-one-on-top-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC41: creating `Work, news` with both filters on turns favorites off and keeps the work filter

- AC: AC41 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/favorites.spec.ts:597
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/favorites-favorites-UI-AC4-e1c72-f-and-keeps-the-work-filter-chromium/trace.zip
  - Screenshot: reports/evidence/favorites-favorites-UI-AC4-e1c72-f-and-keeps-the-work-filter-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/favorites-favorites-UI-AC4-e1c72-f-and-keeps-the-work-filter-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC42: creating with `home` with both filters on turns both off and shows the full list

- AC: AC42 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/favorites.spec.ts:621
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/favorites-favorites-UI-AC4-3dafe-off-and-shows-the-full-list-chromium/trace.zip
  - Screenshot: reports/evidence/favorites-favorites-UI-AC4-3dafe-off-and-shows-the-full-list-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/favorites-favorites-UI-AC4-3dafe-off-and-shows-the-full-list-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC42: creating with no tags with both filters on turns both off and shows the full list

- AC: AC42 (specs/favorites.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/favorites.spec.ts:621
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/favorites-favorites-UI-AC4-65fed-off-and-shows-the-full-list-chromium/trace.zip
  - Screenshot: reports/evidence/favorites-favorites-UI-AC4-65fed-off-and-shows-the-full-list-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/favorites-favorites-UI-AC4-65fed-off-and-shows-the-full-list-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC30: a 400 ValidationError for the search shows the load alert, keeps the box, and Clear search recovers

- AC: AC30 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/search-bar-extra.spec.ts:512
  - Error: `Error: expect(locator).toBeEnabled() failed` / `Locator: getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/search-bar-extra-search-ba-70539-x-and-Clear-search-recovers-chromium/trace.zip
  - Screenshot: reports/evidence/search-bar-extra-search-ba-70539-x-and-Clear-search-recovers-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/search-bar-extra-search-ba-70539-x-and-Clear-search-recovers-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC54: creating Reading tips during search `read` keeps the search and puts it at the top

- AC: AC54 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/search.spec.ts:964
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/search-search-UI-AC54-crea-d4668-arch-and-puts-it-at-the-top-chromium/trace.zip
  - Screenshot: reports/evidence/search-search-UI-AC54-crea-d4668-arch-and-puts-it-at-the-top-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/search-search-UI-AC54-crea-d4668-arch-and-puts-it-at-the-top-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC55: creating Tax forms during search `read` clears the search and shows the full list

- AC: AC55 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/search.spec.ts:979
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/search-search-UI-AC55-crea-1b64a-rch-and-shows-the-full-list-chromium/trace.zip
  - Screenshot: reports/evidence/search-search-UI-AC55-crea-1b64a-rch-and-shows-the-full-list-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/search-search-UI-AC55-crea-1b64a-rch-and-shows-the-full-list-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC56: creating Reading tips (tag work) with search, tag and Favorites only on turns off favorites only

- AC: AC56 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/search.spec.ts:994
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/search-search-UI-AC56-crea-29f04-on-turns-off-favorites-only-chromium/trace.zip
  - Screenshot: reports/evidence/search-search-UI-AC56-crea-29f04-on-turns-off-favorites-only-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/search-search-UI-AC56-crea-29f04-on-turns-off-favorites-only-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC57: creating Tax forms (tag home) with search `read` and tag work clears both and shows the full list

- AC: AC57 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/search.spec.ts:1018
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/search-search-UI-AC57-crea-61402-oth-and-shows-the-full-list-chromium/trace.zip
  - Screenshot: reports/evidence/search-search-UI-AC57-crea-61402-oth-and-shows-the-full-list-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/search-search-UI-AC57-crea-61402-oth-and-shows-the-full-list-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC54: D25 creating a matching bookmark before the pause ends uses the typed query, with no late debounce request

- AC: AC54, D25 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/search.spec.ts:1051
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/search-search-UI-AC54-D25--acad1-th-no-late-debounce-request-chromium/trace.zip
  - Screenshot: reports/evidence/search-search-UI-AC54-D25--acad1-th-no-late-debounce-request-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/search-search-UI-AC54-D25--acad1-th-no-late-debounce-request-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

### AC55: D25 creating a non-matching bookmark before the pause ends clears the typed query, with no late request

- AC: AC55, D25 (specs/search.md)
- Classification: test-bug (cause B; intentional rename, user decision)
- Evidence:
  - File: tests/e2e/search.spec.ts:1078
  - Error: `Error: locator.click: Test timeout of 30000ms exceeded.` / `waiting for getByRole('button', { name: 'Save bookmark' })`
  - Alone, 4 runs (8 s timeout): 4 of 4 fail (reports/evidence/repro-e2e.json)
  - Trace: reports/evidence/search-search-UI-AC55-D25--3b69c--query-with-no-late-request-chromium/trace.zip
  - Screenshot: reports/evidence/search-search-UI-AC55-D25--3b69c--query-with-no-late-request-chromium/test-failed-1.png
  - Page state (shows `button "Add bookmark"`): reports/evidence/search-search-UI-AC55-D25--3b69c--query-with-no-late-request-chromium/error-context.md
- Changes: button selector in tests/e2e/helpers.ts:37. Passes in the new run

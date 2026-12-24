# 019-server-reject-ftp-urls
Owner: backend-dev
Inputs: contracts/openapi.yaml v0.5.0 (POST /bookmarks, `NewBookmark.url` at line 315: "Absolute http or https URL", and the 400 response), server/src/bookmarks.ts, server/src/bookmarks.test.ts, reports/bookmarks-report.md
Covers: no AC (the specs don't say which URL protocols are allowed); contract rule `NewBookmark.url`
Do: In server/src/bookmarks.ts:88, make `newBookmarkSchema` reject `ftp://` URLs again, so only http and https are accepted. The protocol pattern is now `/^(https?|ftp)$/`; before commit b24a420 it was `/^https?$/`. Today `POST /bookmarks` with `{ "url": "ftp://example.com", "title": "ok" }` returns 201; it must return 400 with `fields.url` set, and create nothing. Do not change the test: it is correct.
Done when: `POST /bookmarks rejects a url that is ftp` passes (server/src/bookmarks.test.ts, run with `npm run test:server`; paste the output); the other server tests still pass
Out of scope: changes to /contracts or /specs; the web tests that still look for "Save bookmark"; the wording of AC27 in specs/bookmark-tags.md; ftp bookmarks that may already be stored
If blocked: write to tasks/blocked.md and stop

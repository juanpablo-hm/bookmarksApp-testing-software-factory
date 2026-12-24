# Exploratory report: search

- Date: 2026-12-23
- Spec: specs/search.md. Contract: contracts/openapi.yaml v0.5.0. Charters: workshop/track-a.md.
- Setup: the real server and web app on ports 3001 and 5173, Chromium through Playwright, and new temporary
  database files. The real database was not used.
- "Fixture" means the spec's bookmarks A, B, C and D (D = "Weekend reading list", a favorite).

## Summary

| # | Finding | Charter | Classification | Reproduced | Likelihood in normal use |
|---|---|---|---|---|---|
| 1 | A NUL character in a search is not matched literally | 1 | bug | 3/3, confirmed | Very low |
| 2 | A deleted bookmark comes back in the results | 3 | bug | 3/3, confirmed (order of responses forced) | Low |
| 3 | An unmarked favorite comes back, starred, in the results | 3 | bug | 3/3, confirmed (order of responses forced) | Low |
| 4 | The "Could not delete bookmark" alert stays after the search and tag change | 3 | needs-decision | 3/3, confirmed (failure forced) | Low |

Findings 2 and 3 share one cause. No problem was found with ordinary accents, emoji or symbols, or with
changing filters quickly.

## Charter 1: accents, emoji and symbols

> Explore the search box with accents, emoji and symbols like % and _ to discover matching errors.

Tried:

- 192 API searches over 34 bookmarks, compared with an independent literal matcher: every printable ASCII symbol,
  `%`, `_` and `\` alone and combined, composed and decomposed accents, `ß`, `İ`, Japanese, Arabic, emoji with
  skin tones, joined families and flags, invisible characters, 100 different terms, and 200-character queries.
- 17 raw query strings, including broken percent-encoding, and repeated or bracketed parameters.
- 40 searches through the search box, checking list, count and status text.
- Creating a bookmark during 8 special-character searches, to compare the browser's match check with the server's.

Found: finding 1. All 5 API mismatches involved a NUL character (in the query, or in a stored title). All 40 box
searches and all 8 creates were correct.

### Finding 1: a NUL character in a search is not matched literally (bug)

Steps:

1. Start with an empty database and create the fixture.
2. Send `GET /bookmarks?search=%00zzz`. Or copy the text NUL + `zzz` and paste it into the search box.

Expected: no results, because no bookmark contains that text.

- Contract: "Literal: every character is matched literally."
- Spec, Scope: "Every character in the query is matched literally."

Actual: 200 with every bookmark. The UI shows all of them, with "5 results for" the pasted text (the fixture plus one
extra bookmark). Related results from the same runs:

| Search | Expected | Actual |
|---|---|---|
| NUL alone | none | all 4 |
| `pasta` + NUL | none | "Pasta recipes" |
| `title`, with a stored title of `nul` + NUL + `title` | that bookmark | none |

Reproduced: 3 of 3 through the API and 3 of 3 with a real clipboard paste, each on a new database.

Likely cause (from reading the code, not tested separately): SQLite's `LIKE` stops reading at a NUL, so the pattern
is cut to `%` and matches everything. `escapeLike` in server/src/bookmarks.ts handles only `\`, `%` and `_`.

Impact: wrong results only. No data was lost and no request failed. People rarely type or paste this character.

## Charter 2: search with tag and favorites filters, changed quickly

> Explore search combined with tag and favorites filters by changing them quickly to discover stale or wrong results.

Tried:

- 18 random sequences of 9 actions (typing, Enter, Escape, Clear search, Favorites only, tags, Clear filter), with
  random delays before and after the server's answer. At the end, the list, stars, count and status text were
  compared with a new API request for the filters shown on the page.
- Favorites only clicked 4 and 5 times in a row with a search still pending, and typing before a tag's list arrived.
- Failed loads followed by Enter, an edit, or Escape, and going back in the browser.

Found: nothing. Each sequence ended with the correct list, count and status text.

## Charter 3: search while adding, deleting and unfavoriting

> Explore search while adding, deleting and unfavoriting bookmarks to discover lists or counts that are out of date.

Tried:

- 53 random sequences like those in charter 2, plus creating, deleting, starring and unstarring. All ended correct.
- Creating a bookmark and searching at once, with the create or the list slowed down, matching and not matching.
- Two deletes at once, deleting during the 300 ms pause, removing the last result, and deleting or starring a
  bookmark that was already gone.
- A search with 300 matches, to check the count.
- Failed creates and deletes while searching.
- Lists read before a change but delivered after it.

Found: findings 2, 3 and 4.

### Finding 2: a deleted bookmark comes back in the results (bug)

Steps:

1. Create the fixture and open the page. Click the tag `Reading`.
2. Delete "Weekend reading list" and, before the delete finishes, search `read`.
3. Make the responses arrive in this order: the server reads the list, the server deletes the bookmark, the page gets
   the delete response, the page gets the list. Playwright held the requests to force this order.

Expected: only "100% Rust", with a count of 1.

- specs/bookmark-tags.md, Edge cases: "Deleting a bookmark while a filter is active removes it from the filtered list."

Actual: the page shows "Weekend reading list" and "100% Rust", a count of 2 and "2 results for “read”", but the server
has only "100% Rust". It was still wrong about 2 seconds later, and nothing triggers a reload. In an earlier run,
deleting the leftover row again removed it.

Reproduced: 3 of 3 with the order forced, each on a new database. Without added delays, 3 of 3 runs were correct.

Likely cause: in web/src/Bookmarks.tsx, a delete that finishes while the list is loading changes nothing, because
there is no list yet. The older list then arrives and is shown as it is.

### Finding 3: an unmarked favorite comes back, starred, in the results (bug)

Steps:

1. Create the fixture and open the page. Search `read` and turn on "Favorites only".
2. Unmark "Weekend reading list" and, before that finishes, search `weekend`.
3. Force the same order as in finding 2, with the unmark request in place of the delete.

Expected: no results.

- specs/search.md, Edge cases: "With "Favorites only" on, it's removed, as specified in AC31 of specs/favorites.md."

Actual: with "Favorites only" on, the page shows "Weekend reading list" with a filled star, a count of 1 and
"1 result for “weekend”". The server returns nothing for the same filters.

With "Favorites only" off, the bookmark correctly stays, but its star stays filled. The same edge case says "it stays
in the results with its star updated".

Reproduced: 3 of 3 for each variant with the order forced, each on a new database. Without added delays, 3 of 3 runs
of the "Favorites only" variant were correct.

This is not the accepted race in tasks/010-web-star-button.md. That one is a newly *marked* favorite missing from
"Favorites only". The cause is the same as in finding 2.

### Finding 4: the delete alert stays after the search and tag change (needs-decision)

Steps:

1. Create the fixture and search `read`.
2. Delete "100% Rust" and make the request fail with a 500.
3. Search `react`, then click the tag `frontend`.

Expected: not defined. The search, tag and favorites specs don't say when this alert should go away.

Actual: "Could not delete bookmark: Request failed (500)" is still shown above results that no longer include that
bookmark. In the code, only starting another delete clears it.

Reproduced: 3 of 3, each on a new database.

Question for the PM: should a new search or filter clear this alert, or should it stay until the next delete?

## Checked and not reported as findings

- Composed and decomposed accents (`é` as one character or two) look the same but don't match each other. The spec
  says Unicode characters are "matched exactly".
- `É` doesn't match `é`. The spec doesn't require case folding for non-ASCII letters.
- Escape in an empty box after a failed load sends nothing. AC35 says so, although D24 lists Escape as a retry.
- Marking a favorite and turning on "Favorites only" at once can leave it out. This is the accepted race in task 010.
- Half of an emoji (a lone surrogate) set by script left the page on "Loading bookmarks…". A real clipboard paste
  replaced it with a valid character, so no way for a user to cause it was found.
- Clicking a tag and "Clear search" inside one script step gave a wrong list. Real clicks are separate events, so
  this was treated as an artifact of the script.

## Limits

- Findings 2 and 3 need a specific order of responses. The random runs never produced it, so how often it happens on
  a real network is unknown.
- Only Chromium was used. Firefox, Safari, input method editors (such as Japanese typing) and real screen readers
  were not tested.
- Several tabs changing bookmarks at once were not explored, because the favorites spec excludes live updates.

# Bookmarks App: Software Testing Factory

A small bookmarks app used as a test bench for a team of AI agents that find, triage, report and fix software defects.

The app is the excuse. This repo is about the process: what each agent does, how work passes from one to the next, what they found, what went wrong, and what it cost.

> Built on [renan-ua/bookmarks](https://github.com/renan-ua/bookmarks), from the workshop "How to build a Software Testing Factory?" by Renan Ugalde (MuukLabs). The app, its specs and the original agents come from the workshop. My work here is running the QA loop, adding two agents, extending a third, and the fixes and analysis below.

## At a glance

| | |
|---|---|
| Failing tests at the start | 60, from 2 root causes |
| Tests passing after the fixes | 528: 215 server, 177 web, 136 end-to-end |
| New problems found by the two added agents | 6: 5 bugs or blockers, 1 open product question |
| Agent runs measured | 9, about 460k tokens in total |

## How the work flows

Agents don't call each other. A main Claude Code session launches each one, a person makes the judgment calls, and the agents hand work over through files in the repo.

```mermaid
flowchart TD
    T[Failing tests] --> F[test-fixer]
    F -->|reports/triage.md| H{Person confirms intent}
    H --> R[failure-reporter]
    X[exploratory-tester] -->|reports/search-exploratory.md| P{Bug or product decision?}
    A[a11y-auditor] -->|reports/a11y.md| R
    R -->|tasks/*.md| D[backend-dev / frontend-dev]
    D --> V[Tests run again]
```

| Agent | Role | Must not |
|---|---|---|
| `test-fixer` | Classifies each failure and repairs only broken tests | Edit app code or weaken assertions |
| `failure-reporter` (extended) | Turns triage and accessibility results into a report and tasks | Fix anything |
| `exploratory-tester` (added) | Explores the running app from written charters and repeats each finding | Edit code or tests |
| `a11y-auditor` (added) | Scans pages with axe | Edit code or tests |
| `backend-dev`, `frontend-dev` | Make the change they are assigned | Work outside their area |
| `pm` | Owns the specs | Write code |

The repo also has `architect`, `test-designer` and `reviewer`, which this exercise did not use. All definitions are in [.claude/agents](.claude/agents).

## What they found

### Fixed

| Problem | Type | Fix |
|---|---|---|
| `POST /bookmarks` accepted `ftp://` URLs, against the API contract | App bug (planted) | [Task 019](tasks/019-server-reject-ftp-urls.md), `9f263fa` |
| 59 tests looked for a "Save bookmark" button that now says "Add bookmark" | Outdated tests and spec (planted) | `4b640cc` |

The `ftp://` test was never edited. Changing it would have turned the suite green and hidden a real bug.

### Still open

| Problem | Type | Tracked in |
|---|---|---|
| A deleted bookmark can come back if an older list response arrives late | Bug, low likelihood | [Exploratory report](reports/search-exploratory.md) |
| An unmarked favorite can come back, same cause | Bug, low likelihood | Same report |
| A NUL character in a search is not matched literally | Bug, very low likelihood | Same report |
| The "Could not delete bookmark" alert stays after a new search | Needs a product decision | Same report |
| Tagline contrast is 4.44:1; WCAG AA asks for 4.5:1 | Accessibility blocker | [Task 020](tasks/020-web-tagline-contrast.md) |
| "Status: ok" contrast is 4.48:1 | Accessibility blocker | [Task 021](tasks/021-web-status-ok-contrast.md) |

The two "comes back" bugs were reproduced 3 out of 3 times by forcing the order of the responses. They did not appear without that. I confirmed the tagline contrast by hand in Chrome.

## What went wrong

**The triage reached the wrong conclusion by following the right rule.** `test-fixer` classified all 60 failures as app bugs, including the 59 caused by the renamed button. The rename was intentional, but the spec still said "Save bookmark", and the agent's rule is "The spec decides who is right".

I count this as a process failure. The button changed and the spec did not, and nothing in the repo told the agent it was on purpose. It took a person to say so. Two lessons:

- A change to visible text should update the spec in the same commit.
- When a commit looks deliberate but contradicts the spec, the agent should ask, not just classify.

**Smaller incidents**

- The `pm` agent has no edit tool, so it rewrote a whole spec file to change one word.
- `triage.md` has 60 entries for 2 causes. Every later agent that needed it had to read all of it.
- The added agents are told to write only in `/reports`, but their tools would let them write anywhere. That limit is an instruction, not a lock, so I checked it with `git status`.

## What it cost

Tokens are each agent's context size when it finished. This is not the billed amount: every call reads the context again, mostly from cache. The main session is not included.

| Agent | Work done | Tokens |
|---|---|---|
| `exploratory-tester` | 3 charters, 4 findings | 105.8k |
| `test-fixer` | First triage of 60 failures | 83.6k |
| `failure-reporter` | Failure report and task 019 | 63.9k |
| `test-fixer` | 2 changed lines, plus the triage update | 53.9k |
| `a11y-auditor` | 4 scans, 2 blockers | 52.5k |
| `failure-reporter` | Accessibility report and 2 tasks | 36.1k |
| `pm` | 1 changed word | 31.5k |
| `backend-dev` | 1 changed line | 19.8k |
| `frontend-dev` | 7 changed lines | 12.8k |

Exploration and triage were expensive, but they produced knowledge. The poor value is in the small edits: each agent starts at about 7k to 8k tokens before doing anything.

## Next step: agents or skills?

An agent brings its own context and permissions. A skill is a set of instructions loaded into a conversation that is already open. My hypothesis, **not measured yet**, is that some of these agents should be skills:

| Keep as an agent | Try as a skill | Try as an agent that uses a skill |
|---|---|---|
| `exploratory-tester`, `test-fixer` for triage: noisy work that benefits from an independent view | `failure-reporter`, and small edits by `pm`, `backend-dev` or `frontend-dev` | `a11y-auditor`: a skill starts the app and runs axe, the agent interprets the results |

Other improvements to try:

- Group triage entries by root cause instead of by test.
- Share one "start the app with a temporary database" skill between the two agents that need it.
- Repeat the same tasks with skills and compare tokens and quality.

---

# Running the app

TypeScript monorepo (npm workspaces):

- `server/` — Express API backed by SQLite (`better-sqlite3`):
  - `GET /health`
  - `GET /bookmarks`, optionally filtered with `?tag=<tag>`, `?favorite=true` and/or `?search=<words>` (trimmed, up to 200 characters; every word must match the title, URL or a tag; combines with `tag` and `favorite`)
  - `POST /bookmarks` (url, title, optional tags)
  - `PATCH /bookmarks/{id}` (mark or unmark a favorite)
  - `DELETE /bookmarks/{id}`
- `web/` — React + Vite app: server health, a form to save bookmarks with tags, and the saved list with a search box, tag filters, favorite stars and a "Favorites only" view
- `contracts/` — `openapi.yaml` (v0.5.0) and the shared TypeScript types
- `specs/`, `tasks/` — feature specs and task briefs (see `CLAUDE.md`)
- `tests/e2e/` — Playwright end-to-end tests

## Requirements

- Node.js 20+ (22.12+ for the accessibility scan)
- npm 10+

## Setup

```sh
npm install
```

## Run

```sh
npm run dev
```

- API: http://localhost:3001/health
- Web: http://localhost:5173 (Vite proxies `/health` and `/bookmarks` to the API)

Environment variables for the server: `PORT` (default `3001`), `DB_PATH` (default `data.db`). Existing database files are upgraded in place when the server starts.

## Test

```sh
npm test            # both workspaces
npm run test:server # server only
npm run test:web    # web only
```

End-to-end tests (Playwright, against the real server and a fresh temporary database):

```sh
npm run e2e:install # once: installs the Chromium browser
npm run test:e2e
```

`test:e2e` starts its own servers on ports 3001, 3002 and 5173, so stop `npm run dev` first. It runs only on macOS and Linux.

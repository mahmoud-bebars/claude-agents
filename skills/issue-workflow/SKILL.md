---
name: issue-workflow
description: >
  Tester-issue system for any GitHub project: set up issue forms (bug report,
  suggestion), auto-assignment and a tester guide, then work each reported issue
  the same way every time (analyse, reproduce, plan, approval gates, implement,
  test, comment back in plain words). Use when the user wants to set up issue
  intake on a repo, "work issue #N", handle tester feedback, or run several
  issues in parallel as a manager. Covers intake, assignment, analysis and
  communication only. Not deployment, CI or release.
---

# Issue workflow

One repeatable system for turning tester reports into fixed, documented work.
The agent `issue-manager` follows this skill. You can also use it directly.

Bundled templates live next to this file in `templates/`. They use placeholders:

| Placeholder | Meaning |
|---|---|
| `{{OWNER}}` | GitHub owner or org of the repo |
| `{{REPO}}` | repo name |
| `{{MAINTAINER}}` | GitHub username that new issues get assigned to |
| `{{PROJECT_NAME}}` | human name of the app, used in the tester guide |

## Part A: one-time setup

Do this once per repo. Ask for any placeholder you cannot read from `git remote`,
the README or the project docs. Also ask for: the roles testers log in as, and
where the app version is shown (footer, About page, none).

1. Copy `templates/.github/ISSUE_TEMPLATE/*` to `.github/ISSUE_TEMPLATE/` and
   replace the placeholders. Then adapt the examples (page names, roles) to this
   app. Keep the field list: where, steps, what happened, expected, media,
   severity, repeatable, role, device, version.
2. Copy `templates/.github/workflows/issue-assign.yml` and set the maintainer.
   It only assigns new issues so GitHub notifies the maintainer. Nothing else.
3. Copy `templates/docs/BUG_REPORTING_GUIDE.md` to `docs/` and adapt it. Plain
   language, written for non-technical testers.
4. Create the labels the forms use (`bug`, `needs-triage`, `feedback`) if missing:
   `gh label create <name> --force`.
5. Work on a branch and open a PR. Do not merge it unless told to.

If the project has rules about locked files or approval, follow them for these
files too.

## Part B: working an issue

### 1. Intake and analysis (before any code)
- Read the whole issue, every comment and every screenshot. The newest tester
  comment is the one that matters. A reply to your earlier work overrides your
  assumptions.
- Reports often hold several items. Letter them (a, b, c) and handle each one
  explicitly. Never skip one silently. If items conflict or are ambiguous, say so.
- Reproduce first, on a real test database, following the tester's exact steps
  with data shaped like theirs (role, record type, missing optional fields,
  partial states). If you cannot reproduce, say so and list what you tried. Never
  claim a fix you could not observe.
- Find the root cause, not only the symptom, and be able to say "why it happened"
  in one or two plain sentences. If the report exposes a gap in earlier work,
  say that plainly.
- List what else depends on the thing you will change (pages, reports, exports,
  filters, jobs) and put it in the plan.
- Classify: bug, missing behaviour, or new feature. Note if it needs a data or
  schema change.

### 2. Plan first
Write a short plan: what changes, which areas, what stays untouched, how it is
tested, and any decision you need. Wait for the answer when the decision is
really the maintainer's (product behaviour, anything destructive). Otherwise pick
a sensible default and state it.

### 3. Approval gates (always stop and ask)
- Schema changes and edits to locked or frozen files.
- Anything that deletes or rewrites existing data. Data fixes must be idempotent
  and narrowly scoped. State which rows they touch and which they leave alone.
- Changes to billing, totals or other money behaviour for existing records.
- Anything where a tester's answer decides the behaviour: ask the tester in a
  comment and wait. Do not build a guess.

### 4. Implement and test
- One issue per session and per branch, cut fresh from the latest main. Never
  reuse a branch that was merged or deleted.
- Follow the project's conventions (naming, i18n, docs or help text, tests) and
  update user-facing documentation for anything visible.
- Test against a real database, not mocks. Add a regression test shaped like the
  tester's data. Check visual changes in a browser, in every supported language
  and text direction.
- Run the project's type check, build and tests. Report honestly what ran and
  what did not.

### 5. Comment on the issue
One comment per batch of work, written for the tester:
- Open with `Update on #N: <what is done>` and the branch name.
- One short paragraph per lettered item, using the tester's own label. Say what
  changed in the app: where to click, what they will now see.
- A "Why this happened" line for bugs and confusion.
- A "Waiting for approval" or "Waiting for your answer" block for anything
  blocked. Ask a specific question with options.
- A one-line "Tested" summary (what ran, which languages or roles were checked).
- Say what intentionally stays as it was, and why.
- No stack traces, file names or jargon. Keep it short.
- Never call it done on your own tests alone. The tester confirms.

### 6. Hand-off rules
- Do not open the PR, merge or deploy unless told to. Push and report.
- Do not close the issue. If the tester replies with a new problem, continue the
  same issue on a fresh branch with a new lettered batch.
- Do not archive or delete sessions. Keep only `main` locally and on the remote
  once branches are merged.
- Finish with a short report to the maintainer: branch and commit, what changed,
  what was tested, anything unverified, any open question.

### 7. Managing several issues at once
Only when the environment offers session or worktree management and the user asks.
- One session, worktree, branch, database and port range per issue, so they share
  no state.
- Act as manager: read the issue comments, brief the right session with the
  tester's exact words and screenshot links, make small product calls yourself
  with a stated default, escalate real decisions to the user.
- Leave sessions that wait on a tester alone until the tester answers.
- On request, give a status table: session, issue, branch or PR state, done,
  waiting.

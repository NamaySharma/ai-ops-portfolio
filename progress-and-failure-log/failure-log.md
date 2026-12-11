# Failure Log

A running record of my mistakes while building this portfolio, and what I learned from each one.

## 1. Forgot to save `.gitignore` before running `git status`

- **Date:** 2026-12-03
- **What happened:** I ran `git status` before saving `.gitignore`, so `.env` showed up as untracked.
- **Lesson:** Git reads the saved file on disk, not what's on screen.

## 2. Workflow export contained an API key

- **Date:** 2026-12-03
- **What happened:** I copied an n8n export into this repo with an API key inside its pinned test data. We caught it before committing.
- **Lesson:** n8n keeps saved credentials out of exports, but pinned data can still contain keys. Unpin data before exporting, and check the file before `git add`.

## 3. Article list sent to the AI as [object Object]

- **Date:** 2026-12-08
- **What happened:** I passed the article array straight into the LLM prompt, so Mistral received "[object Object]" instead of the real articles.
- **Lesson:** Convert arrays to readable text first with `JSON.stringify()` before inserting them into a prompt.

## 4. Data Table "Get" with a filter ran once per job

- **Date:** 2026-12-11
- **What happened:** 10 jobs went in, 1 result came out. Fix: read the whole seen list once with Return All, and do the comparison in the If node.
- **Lesson:** A node that runs once per item can behave differently from what you expect. Check how many items go in and come out.

## 5. Merge by position silently dropped 9 of 10 jobs

- **Date:** 2026-12-11
- **What happened:** Merge by position only keeps as many items as the shorter input (10 vs 1), so 9 of 10 jobs disappeared without an error.
- **Lesson:** Check the item count on every connection.

## 6. If node checked a field every job has

- **Date:** 2026-12-11
- **What happened:** The If node checked `data.reference`, which every job has, instead of the lookup result. Every job looked like a duplicate, so nothing reached the next step.
- **Lesson:** Know which node each field comes from.

## 7. "Node is unexecuted" error

- **Date:** 2026-12-11
- **What happened:** An expression referenced a node on a separate branch that had not run. Fix: put the node earlier on the same path.
- **Lesson:** An expression can only use data from nodes that ran earlier on the same path.

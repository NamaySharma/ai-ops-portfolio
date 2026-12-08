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

# Project 2 — Job Tracker with AI Scoring

## Problem
Checking job boards every day for new roles is slow, and judging each posting by hand is inconsistent. I want a workflow that finds only the new postings and scores how well each one fits my profile.

## How it works
An n8n workflow reads the list of jobs it has already seen, fetches the latest matching jobs from Welcome to the Jungle, keeps only the new ones, records them as seen, asks Mistral to score each job against a CV, and exports the jobs scoring 7/10 or more as a CSV file.

## Workflow nodes (in order)
1. Manual Trigger — starts the run
2. Get_Seen_Jobs (Data Table, Get, Return All) — reads every job reference already stored, once per run
3. Get_Jobs_WTTJ (HTTP Request, Execute Once) — calls WTTJ's public jobs endpoint, filtered to AI Ops / Product / Deployment Strategist roles, 0–3 years' experience, Paris and Île-de-France
4. Split_to_Indv_Jobs (Split Out) — turns the response into one item per job
5. If — keeps a job only if its reference is not in the seen list
6. Add_To_Seen_Jobs (Data Table, Insert) — stores each new job's reference so it's never processed again
7. Keep_Job_Info (Edit Fields) — keeps reference, title and company
8. Aggregate — combines new jobs into one list, so Mistral is called once instead of once per job
9. Score_Jobs (Basic LLM Chain + Mistral Small + Structured Output Parser) — scores each job 1–10 with a one-line reason, returned as JSON
10. Split_Scored_Jobs (Split Out) — one item per scored job
11. Keep_Score_7_Plus (Filter) — keeps jobs scoring 7 or more
12. Convert to CSV — produces a downloadable shortlist

## Key design decisions
- Job source: WTTJ's public JSON endpoint, found by inspecting the site's network requests in browser DevTools. No scraping of LinkedIn or Google (both block automation and breach their terms).
- Duplicate check: the job's `reference` (a permanent unique ID), not the title or slug, which can change when a posting is edited.
- Read the whole seen list once, then compare each job against it, instead of looking each job up one by one (see failure log).
- One Mistral call for all new jobs, to avoid paying for the same instructions once per job.
- Structured output (JSON) so the score can be filtered by a normal node.
- The CV in the prompt is fictional, so no personal data is published in this repo.

## What I learned
- Many websites load their data from a hidden JSON endpoint you can find in the DevTools Network tab
- n8n forgets everything between runs; Data Tables are how a workflow remembers
- Some nodes run once per item, others run once for the whole batch — check item counts on every connection
- An expression can only use data from nodes that ran earlier on the same path
- Merge by position keeps only as many items as the shorter input
- Structured Output Parser forces the model to answer in a fixed JSON shape

## Limitations
- Only reads the first page of results (10 jobs per run)
- Scores are based on title and company only; the endpoint has no full job description
- Jobs are marked as seen before scoring, so if the Mistral call fails, those jobs are never scored
- Runs manually; self-hosted n8n only runs while my laptop and Docker are on

## Architecture diagram
![Project 2 n8n workflow](architecture-diagram.png)
